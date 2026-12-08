---
title: "Agentic Workflow Patterns with Quarkus Flow and Quarkus LangChain4j, Part 1"
date: 2026-12-07 22:00:00 -0300
tags: [building-effective-agents, langchain4j, agents, workflow, quarkus-flow, quarkus-langchain4j]
description: "Implement the workflow patterns from Anthropic's Building Effective Agents (prompt chaining, routing, parallelization, orchestrator-workers, and evaluator-optimizer) in Java with Quarkus Flow and Quarkus LangChain4j."
toc: true
author: Matheus Cruz
image: https://images.unsplash.com/photo-1525338078858-d762b5e32f2c?q=80&w=2370&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D
---

## 1. Overview

In 2024, Anthropic published [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents), an article that became a starting point for anyone building AI agents.
It separates agentic systems into two groups: **workflows**, where LLMs and tools follow paths defined in code, and **agents**, where the LLM directs its own process.
It also describes the workflow patterns that appear most often in the solutions Anthropic has worked on.

In this post, we implement each workflow pattern in Java, using Quarkus LangChain4j for the LLM calls and Quarkus Flow to orchestrate them.

This is the first part of a series about building agentic systems with Quarkus. In this part, we orchestrate the LLM calls explicitly with the Quarkus Flow DSL.
In the next parts, we will implement the same patterns with the LangChain4j agentic annotations, take these workflows to production, and move on to fully autonomous agents.

By the end of this post, you will know how to:

- Implement prompt chaining, routing, parallelization, orchestrator-workers, and evaluator-optimizer with Quarkus Flow
- Pass data between LLM calls with Java records
- Start each workflow through a REST endpoint

### 1.1. Quarkus LangChain4j and Quarkus Flow

[Quarkus LangChain4j](https://docs.quarkiverse.io/quarkus-langchain4j/dev/index.html) brings [LangChain4j](https://docs.langchain4j.dev/) to Quarkus and is the go-to extension for talking to LLMs from a Quarkus application.
You declare an interface annotated with `@RegisterAiService`, describe the prompt with annotations, and inject it like any other CDI bean.
The method return type can be a `String`, an enum, or a record, and Quarkus LangChain4j maps the model answer to it.
Every agent in this post is one of these interfaces.

[Quarkus Flow](/posts/a-brief-introduction-to-quarkus-flow) is a lightweight workflow engine for Quarkus, built on the [Open Workflow Specification](https://open-workflow-specification.org/), a CNCF sandbox project.
You describe a workflow with a fluent Java DSL (or YAML), as a list of tasks, and Quarkus Flow runs it inside your application, with no external orchestration server.
It provides the building blocks that the patterns need, such as running tasks in sequence, branching, running branches in parallel, iterating, and looping.

In short, Quarkus LangChain4j turns each LLM call into a typed Java method, and Quarkus Flow decides when each call runs and what data it receives.

## 2. Prerequisites

Before starting this tutorial, ensure you have:

- **Java 21 or later** installed
- **Maven 3.9+** for dependency management
- **Quarkus CLI** (optional but recommended). See the [installation guide](https://quarkus.io/guides/cli-tooling)
- Basic familiarity with Quarkus Flow. If you are new to it, start with [A brief introduction to Quarkus Flow](/posts/a-brief-introduction-to-quarkus-flow)
- **[Ollama](https://ollama.com/download)** running locally, to run the models

## 3. Project Setup

Let us create a project with [Quarkus CLI](https://quarkus.io/guides/cli-tooling):

```shell
quarkus create app guru.quarkus:building-effective-agents -xrest-jackson
```

This command creates a Quarkus project with the [REST Jackson](https://quarkus.io/guides/rest#what-is-quarkus-rest) extension installed.

Let us add the Quarkus Flow and Quarkus LangChain4J BOMs into the `pom.xml` file:

```xml
<dependencyManagement>
    <dependencies>
            <dependency>
                <groupId>io.quarkiverse.flow</groupId>
                <artifactId>quarkus-flow-bom</artifactId>
                <version>1.5.0</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
            <dependency>
                <groupId>io.quarkiverse.langchain4j</groupId>
                <artifactId>quarkus-langchain4j-bom</artifactId>
                <version>1.15.1</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
    </dependencies>
</dependencyManagement>
```

Next, add the `io.quarkiverse.flow:quarkus-flow` and `io.quarkiverse.langchain4j:quarkus-langchain4j-ollama` dependencies:

```xml
<dependency>
    <groupId>io.quarkiverse.flow</groupId>
    <artifactId>quarkus-flow</artifactId>
</dependency>
<dependency>
    <groupId>io.quarkiverse.langchain4j</groupId>
    <artifactId>quarkus-langchain4j-ollama</artifactId>
</dependency>
```

By default, Quarkus LangChain4j uses the `llama3.2` model from Ollama. To use another model, set it in `src/main/resources/application.properties`:

```properties
quarkus.langchain4j.ollama.chat-model.model-id=qwen3:8b
```

## 4. Workflow Patterns

### 4.1. Prompt Chaining

This is the simplest pattern. It splits a task into a sequence of steps, where the output of each step becomes the input of the next one, until the final step produces the result.

<img src="/posts/agentic-workflow-patterns-with-quarkus-flow-and-quarkus-langchain4j-part-1/prompt-chaining.webp" alt="Prompt chaining in PromptChainingFlow: the product info goes to the MarketingAgent in the marketing task, its marketing copy goes to the TranslationAgent in the translation task, which returns the translated copy" width="1600" height="474" loading="lazy"/>

Use when: It is ideal "where the task can be easily and cleanly decomposed into fixed subtasks".

Let us create the `MarketingAgent`:

```java
package guru.quarkus.workflwos.promptchaining;

import dev.langchain4j.service.SystemMessage;
import dev.langchain4j.service.UserMessage;
import io.quarkiverse.langchain4j.RegisterAiService;

@RegisterAiService
public interface MarketingAgent {

    @SystemMessage("""
            You are a marketing copywriter.
            Create engaging marketing copy based on the
            product information provided.
            """)
    String generate(@UserMessage String productInfo);
}
```

Let us create the `TranslationAgent`:

```java
package guru.quarkus.workflwos.promptchaining;


import dev.langchain4j.service.SystemMessage;
import dev.langchain4j.service.UserMessage;
import io.quarkiverse.langchain4j.RegisterAiService;

@RegisterAiService
public interface TranslationAgent {

    @SystemMessage("""
            You are a professional marketing translator.
            Translate the provided marketing copy into
            the requested language.
            Preserve the original meaning and tone.
            Return only the translated text.
            """)
    String translate(@UserMessage String request);
}
```

And finally, let us orchestrate it with Quarkus Flow:

```java
package guru.quarkus.workflwos.promptchaining;

import io.quarkiverse.flow.Flow;
import io.quarkiverse.flow.dsl.FlowDSL;
import io.quarkiverse.flow.dsl.FlowWorkflowBuilder;
import io.serverlessworkflow.api.types.Workflow;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

import static io.quarkiverse.flow.dsl.FlowDSL.agent;

@ApplicationScoped
public class PromptChainingFlow extends Flow {

    @Inject
    MarketingAgent marketingAgent;

    @Inject
    TranslationAgent translationAgent;

    @Override
    public Workflow descriptor() {
        return FlowWorkflowBuilder.workflow("promptChaining", "guru-quarkus", "1.0.0")
                .tasks(
                        agent("marketing", (uniqueId, productInfo) -> {
                            return marketingAgent.generate(productInfo);
                        }, String.class),
                        agent("translation", (uniqueId, copy) ->  {
                            return translationAgent.translate(copy);
                        }, String.class)
                )
                .build();
    }
}
```

### 4.2. Routing

Routing classifies an input and sends it to a specialized follow-up task. Each specialized task has its own prompt, so improving the answer for one category does not hurt the others.

<img src="/posts/agentic-workflow-patterns-with-quarkus-flow-and-quarkus-langchain4j-part-1/routing.webp" alt="Routing in RoutingFlow: the TicketClassifierAgent classifies the ticket in the classify task, and the route task sends it to the BillingAgent, the TechnicalSupportAgent, or, by default, the GeneralSupportAgent, which returns the answer" width="1600" height="803" loading="lazy"/>

Use when: It works well for "complex tasks where there are distinct categories that are better handled separately".

In this example, a customer support ticket is classified as billing, technical, or general, and then answered by the agent that specializes in that category. Let us start with the categories:

```java
package guru.quarkus.workflwos.routing;

public enum TicketCategory {
    BILLING,
    TECHNICAL,
    GENERAL
}
```

The classifier returns one of these categories. Quarkus LangChain4j maps the model answer to the enum for us:

```java
package guru.quarkus.workflwos.routing;

import dev.langchain4j.service.SystemMessage;
import dev.langchain4j.service.UserMessage;
import io.quarkiverse.langchain4j.RegisterAiService;

@RegisterAiService
public interface TicketClassifierAgent {

    @SystemMessage("""
            You are a customer support triage assistant.
            Classify the customer ticket into exactly one category:
            BILLING for payments, invoices, refunds, or subscriptions;
            TECHNICAL for bugs, errors, or problems using the product;
            GENERAL for anything else.
            """)
    TicketCategory classify(@UserMessage String ticket);
}
```

Each category has its own specialized agent. They are very similar. The only difference is the system message.

```java
package guru.quarkus.workflwos.routing;

import dev.langchain4j.service.SystemMessage;
import dev.langchain4j.service.UserMessage;
import io.quarkiverse.langchain4j.RegisterAiService;

@RegisterAiService
public interface BillingAgent {

    @SystemMessage("""
            You are a billing specialist.
            Answer the customer ticket about payments, invoices, refunds, or subscriptions.
            Be clear about the next steps and never ask for full card numbers.
            """)
    String answer(@UserMessage String ticket);
}
```

```java
package guru.quarkus.workflwos.routing;

import dev.langchain4j.service.SystemMessage;
import dev.langchain4j.service.UserMessage;
import io.quarkiverse.langchain4j.RegisterAiService;

@RegisterAiService
public interface TechnicalSupportAgent {

    @SystemMessage("""
            You are a technical support engineer.
            Help the customer troubleshoot the problem described in the ticket
            with short, numbered steps.
            """)
    String answer(@UserMessage String ticket);
}
```

```java
package guru.quarkus.workflwos.routing;

import dev.langchain4j.service.SystemMessage;
import dev.langchain4j.service.UserMessage;
import io.quarkiverse.langchain4j.RegisterAiService;

@RegisterAiService
public interface GeneralSupportAgent {

    @SystemMessage("""
            You are a friendly customer support agent.
            Answer the customer ticket politely and concisely.
            """)
    String answer(@UserMessage String ticket);
}
```

The routed agents still need the original ticket, not only the category. For this reason, the classification step returns a record with both:

```java
package guru.quarkus.workflwos.routing;

public record ClassifiedTicket(TicketCategory category, String ticket) {
}
```

And finally, let us orchestrate it with Quarkus Flow:

```java
package guru.quarkus.workflwos.routing;

import io.quarkiverse.flow.Flow;
import io.quarkiverse.flow.dsl.FlowWorkflowBuilder;
import io.serverlessworkflow.api.types.FlowDirectiveEnum;
import io.serverlessworkflow.api.types.Workflow;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

import static io.quarkiverse.flow.dsl.FlowDSL.agent;
import static io.quarkiverse.flow.dsl.FlowDSL.caseDefault;
import static io.quarkiverse.flow.dsl.FlowDSL.caseOf;
import static io.quarkiverse.flow.dsl.FlowDSL.switchCase;

@ApplicationScoped
public class RoutingFlow extends Flow {

    @Inject
    TicketClassifierAgent classifierAgent;

    @Inject
    BillingAgent billingAgent;

    @Inject
    TechnicalSupportAgent technicalSupportAgent;

    @Inject
    GeneralSupportAgent generalSupportAgent;

    @Override
    public Workflow descriptor() {
        return FlowWorkflowBuilder.workflow("routing", "guru-quarkus", "1.0.0")
                .tasks(
                        agent("classify", (uniqueId, ticket) -> {
                            return new ClassifiedTicket(classifierAgent.classify(ticket), ticket);
                        }, String.class),
                        switchCase("route",
                                caseOf((ClassifiedTicket t) -> t.category() == TicketCategory.BILLING,
                                        ClassifiedTicket.class).then("billing"),
                                caseOf((ClassifiedTicket t) -> t.category() == TicketCategory.TECHNICAL,
                                        ClassifiedTicket.class).then("technical"),
                                caseDefault("general")),
                        agent("billing", (uniqueId, t) -> {
                            return billingAgent.answer(t.ticket());
                        }, ClassifiedTicket.class).then(FlowDirectiveEnum.END),
                        agent("technical", (uniqueId, t) -> {
                            return technicalSupportAgent.answer(t.ticket());
                        }, ClassifiedTicket.class).then(FlowDirectiveEnum.END),
                        agent("general", (uniqueId, t) -> {
                            return generalSupportAgent.answer(t.ticket());
                        }, ClassifiedTicket.class)
                )
                .build();
    }
}
```

The `classify` task returns a `ClassifiedTicket`, and the `route` task uses `switchCase` to jump to the task that matches the category, falling back to `general` with `caseDefault`. The `billing` and `technical` tasks use `then(FlowDirectiveEnum.END)` to finish the workflow, otherwise the workflow would continue to the next task in the list.

### 4.3. Parallelization

In parallelization, LLMs work on a task at the same time and their outputs are aggregated programmatically. The article describes two variations: **sectioning**, where a task is split into independent subtasks, and **voting**, where the same task runs several times to get diverse outputs.

<img src="/posts/agentic-workflow-patterns-with-quarkus-flow-and-quarkus-langchain4j-part-1/parallelization.webp" alt="Parallelization in ParallelizationFlow: the review fork task sends the code to three CodeReviewerAgent calls in parallel, for security, performance, and readability, and the aggregate task combines the map of reviews into a report" width="1600" height="803" loading="lazy"/>

Use when: It is effective when "the divided subtasks can be parallelized for speed", or when multiple perspectives are needed.

In this example, we use sectioning to review a piece of Java code. Security, performance, and readability are reviewed at the same time, each one by a call focused on a single aspect. Since the reviews differ only by the aspect, one agent is enough:

```java
package guru.quarkus.workflwos.parallelization;

import dev.langchain4j.service.SystemMessage;
import dev.langchain4j.service.UserMessage;
import dev.langchain4j.service.V;
import io.quarkiverse.langchain4j.RegisterAiService;

@RegisterAiService
public interface CodeReviewerAgent {

    @SystemMessage("""
            You are a senior Java code reviewer.
            Review only the \{aspect} of the provided code.
            Ignore every other aspect and answer with a short list of findings.
            """)
    String review(@V("aspect") String aspect, @UserMessage String code);
}
```

Each branch returns a `Review`, so the aggregation step knows which aspect each feedback belongs to:

```java
package guru.quarkus.workflwos.parallelization;

public record Review(String aspect, String feedback) {
}
```

And finally, let us orchestrate it with Quarkus Flow:

```java
package guru.quarkus.workflwos.parallelization;

import com.fasterxml.jackson.databind.JsonNode;
import io.quarkiverse.flow.Flow;
import io.quarkiverse.flow.dsl.FlowWorkflowBuilder;
import io.serverlessworkflow.api.types.Workflow;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

import java.util.Map;
import java.util.TreeMap;
import java.util.stream.Collectors;

import static io.quarkiverse.flow.dsl.FlowDSL.agent;
import static io.quarkiverse.flow.dsl.FlowDSL.fork;
import static io.quarkiverse.flow.dsl.FlowDSL.function;

@ApplicationScoped
public class ParallelizationFlow extends Flow {

    @Inject
    CodeReviewerAgent reviewerAgent;

    @Override
    public Workflow descriptor() {
        return FlowWorkflowBuilder.workflow("parallelization", "guru-quarkus", "1.0.0")
                .tasks(
                        fork("review",
                                agent("security", (uniqueId, code) -> {
                                    return new Review("security", reviewerAgent.review("security", code));
                                }, String.class),
                                agent("performance", (uniqueId, code) -> {
                                    return new Review("performance", reviewerAgent.review("performance", code));
                                }, String.class),
                                agent("readability", (uniqueId, code) -> {
                                    return new Review("readability", reviewerAgent.review("readability", code));
                                }, String.class)),
                        function("aggregate", (JsonNode branches) -> {
                            Map<String, JsonNode> reviews = new TreeMap<>();
                            branches.forEach(branch -> branch.properties()
                                    .forEach(entry -> reviews.put(entry.getKey(), entry.getValue())));
                            return reviews.values().stream()
                                    .map(review -> "## " + review.get("aspect").asText() + "\n\n" + review.get("feedback").asText())
                                    .collect(Collectors.joining("\n\n"));
                        })
                )
                .build();
    }
}
```

The `fork` task runs each branch in parallel, and every branch receives the same input, the code to review. When all branches finish, `fork` combines their outputs into a JSON array, in the order the branches completed. Each element is an object with a single key, the branch name (`branch-0`, `branch-1`, and so on), and the branch output as the value:

```json
[
  \{ "branch-0": \{ "aspect": "security", "feedback": "..." } },
  \{ "branch-2": \{ "aspect": "readability", "feedback": "..." } },
  \{ "branch-1": \{ "aspect": "performance", "feedback": "..." } }
]
```

The `aggregate` task receives this array as a `JsonNode`, sorts the reviews by branch name to restore the declaration order, and turns them into a single report.

### 4.4. Orchestrator-Workers

In the orchestrator-workers workflow, a central LLM (the orchestrator) breaks the task down dynamically, delegates the subtasks to worker LLMs, and the results are synthesized at the end. The key difference from parallelization is that the subtasks are not defined in code. The orchestrator decides them based on the input.

<img src="/posts/agentic-workflow-patterns-with-quarkus-flow-and-quarkus-langchain4j-part-1/orchestrator-workers.webp" alt="Orchestrator-workers in OrchestratorWorkersFlow: the OrchestratorAgent plans the article sections, the write forEach task calls the WorkerAgent once per section, and the synthesize task joins the drafts into the article" width="1600" height="753" loading="lazy"/>

Use when: It is well-suited for "complex tasks where you can't predict the subtasks needed".

In this example, the orchestrator plans the sections of a blog article, and a worker writes each section. The orchestrator returns a `Plan`:

```java
package guru.quarkus.workflwos.orchestratorworkers;

import java.util.List;

public record Plan(List<String> sections) {
}
```

```java
package guru.quarkus.workflwos.orchestratorworkers;

import dev.langchain4j.service.SystemMessage;
import dev.langchain4j.service.UserMessage;
import io.quarkiverse.langchain4j.RegisterAiService;

@RegisterAiService
public interface OrchestratorAgent {

    @SystemMessage("""
            You are the editor of a technical blog.
            Break the requested article topic into three to five section titles,
            in the order they should appear in the article.
            """)
    Plan plan(@UserMessage String topic);
}
```

The worker writes one section at a time:

```java
package guru.quarkus.workflwos.orchestratorworkers;

import dev.langchain4j.service.SystemMessage;
import dev.langchain4j.service.UserMessage;
import dev.langchain4j.service.V;
import io.quarkiverse.langchain4j.RegisterAiService;

@RegisterAiService
public interface WorkerAgent {

    @SystemMessage("""
            You are a technical writer.
            Write only the requested section of an article in Markdown,
            starting with the section title as a level-two heading.
            """)
    @UserMessage("""
            Article topic: \{topic}
            Section to write: \{section}
            """)
    String write(@V("topic") String topic, @V("section") String section);
}
```

The `Article` record carries the topic, the planned sections, and the drafts written so far:

```java
package guru.quarkus.workflwos.orchestratorworkers;

import java.util.ArrayList;
import java.util.List;

public record Article(String topic, List<String> sections, List<String> drafts) {

    public Article withDraft(String draft) {
        List<String> newDrafts = new ArrayList<>(drafts);
        newDrafts.add(draft);
        return new Article(topic, sections, newDrafts);
    }
}
```

And finally, let us orchestrate it with Quarkus Flow:

```java
package guru.quarkus.workflwos.orchestratorworkers;

import io.quarkiverse.flow.Flow;
import io.quarkiverse.flow.dsl.FlowWorkflowBuilder;
import io.serverlessworkflow.api.types.Workflow;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

import java.util.List;

import static io.quarkiverse.flow.dsl.FlowDSL.agent;
import static io.quarkiverse.flow.dsl.FlowDSL.forEach;
import static io.quarkiverse.flow.dsl.FlowDSL.function;

@ApplicationScoped
public class OrchestratorWorkersFlow extends Flow {

    @Inject
    OrchestratorAgent orchestratorAgent;

    @Inject
    WorkerAgent workerAgent;

    @Override
    public Workflow descriptor() {
        return FlowWorkflowBuilder.workflow("orchestratorWorkers", "guru-quarkus", "1.0.0")
                .tasks(
                        agent("plan", (uniqueId, topic) -> {
                            Plan plan = orchestratorAgent.plan(topic);
                            return new Article(topic, plan.sections(), List.of());
                        }, String.class),
                        forEach("write",
                                (Article article) -> article.sections(),
                                (Article article, String section) -> {
                                    return article.withDraft(workerAgent.write(article.topic(), section));
                                }),
                        function("synthesize", (Article article) -> {
                            return String.join("\n\n", article.drafts());
                        })
                )
                .build();
    }
}
```

The `plan` task asks the orchestrator for the sections. The `write` task uses `forEach` to iterate over them, and the output of each iteration becomes the input of the next one, which is why each iteration returns the `Article` with one more draft. The `synthesize` task joins the drafts into the final article.

Note that `forEach` runs the iterations sequentially. If the subtasks are independent, you can trade it for parallel execution, at the cost of a more complex synthesis step.

### 4.5. Evaluator-Optimizer

In the evaluator-optimizer workflow, one LLM call generates a response while another evaluates it and provides feedback in a loop.

<img src="/posts/agentic-workflow-patterns-with-quarkus-flow-and-quarkus-langchain4j-part-1/evaluator-optimizer.webp" alt="Evaluator-optimizer in EvaluatorOptimizerFlow: the TranslatorAgent translates the text in the translate task, the EvaluatorAgent evaluates it in the evaluate task, and the review task goes back to the TranslatorAgent while the verdict is REVISE and there are fewer than three attempts, otherwise it returns the translation" width="1600" height="613" loading="lazy"/>

Use when: It is particularly effective "when we have clear evaluation criteria", and when iterative refinement provides measurable value.

The article mentions literary translation as an example, so let us translate a text and let an evaluator review it. The evaluator answers with an `Evaluation`:

```java
package guru.quarkus.workflwos.evaluatoroptimizer;

public record Evaluation(Verdict verdict, String feedback) {

    public enum Verdict {
        APPROVE,
        REVISE
    }
}
```

The translator receives the feedback from the previous attempt, if any:

```java
package guru.quarkus.workflwos.evaluatoroptimizer;

import dev.langchain4j.service.SystemMessage;
import dev.langchain4j.service.UserMessage;
import dev.langchain4j.service.V;
import io.quarkiverse.langchain4j.RegisterAiService;

@RegisterAiService
public interface TranslatorAgent {

    @SystemMessage("""
            You are a literary translator.
            Translate the text into the requested language, preserving its meaning, tone, and style.
            If feedback from a previous attempt is provided, address it.
            Return only the translated text.
            """)
    @UserMessage("""
            Language: \{language}
            Feedback: \{feedback}
            Text: \{text}
            """)
    String translate(@V("text") String text, @V("language") String language, @V("feedback") String feedback);
}
```

```java
package guru.quarkus.workflwos.evaluatoroptimizer;

import dev.langchain4j.service.SystemMessage;
import dev.langchain4j.service.UserMessage;
import dev.langchain4j.service.V;
import io.quarkiverse.langchain4j.RegisterAiService;

@RegisterAiService
public interface EvaluatorAgent {

    @SystemMessage("""
            You are a meticulous translation reviewer.
            Compare the translation with the original text.
            Set the verdict to APPROVE if the translation is accurate and natural,
            otherwise set it to REVISE and explain what must change in the feedback.
            """)
    @UserMessage("""
            Original text: \{text}
            Translation into \{language}: \{translation}
            """)
    Evaluation evaluate(@V("text") String text, @V("language") String language,
            @V("translation") String translation);
}
```

The `Translation` record carries the state of the loop: the original text, the target language, the latest translation, its evaluation, and the number of attempts:

```java
package guru.quarkus.workflwos.evaluatoroptimizer;

public record Translation(String text, String language, String translation, Evaluation evaluation, int attempts) {

    public static Translation of(String text, String language) {
        return new Translation(text, language, null, null, 0);
    }

    public Translation withTranslation(String translation) {
        return new Translation(text, language, translation, evaluation, attempts + 1);
    }

    public Translation withEvaluation(Evaluation evaluation) {
        return new Translation(text, language, translation, evaluation, attempts);
    }

    public String feedback() {
        return evaluation == null ? "None, this is the first attempt." : evaluation.feedback();
    }
}
```

And finally, let us orchestrate it with Quarkus Flow:

```java
package guru.quarkus.workflwos.evaluatoroptimizer;

import io.quarkiverse.flow.Flow;
import io.quarkiverse.flow.dsl.FlowWorkflowBuilder;
import io.serverlessworkflow.api.types.FlowDirectiveEnum;
import io.serverlessworkflow.api.types.Workflow;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

import static io.quarkiverse.flow.dsl.FlowDSL.agent;
import static io.quarkiverse.flow.dsl.FlowDSL.switchWhenOrElse;

@ApplicationScoped
public class EvaluatorOptimizerFlow extends Flow {

    private static final int MAX_ATTEMPTS = 3;

    @Inject
    TranslatorAgent translatorAgent;

    @Inject
    EvaluatorAgent evaluatorAgent;

    @Override
    public Workflow descriptor() {
        return FlowWorkflowBuilder.workflow("evaluatorOptimizer", "guru-quarkus", "1.0.0")
                .tasks(
                        agent("translate", (uniqueId, t) -> {
                            return t.withTranslation(translatorAgent.translate(t.text(), t.language(), t.feedback()));
                        }, Translation.class),
                        agent("evaluate", (uniqueId, t) -> {
                            return t.withEvaluation(evaluatorAgent.evaluate(t.text(), t.language(), t.translation()));
                        }, Translation.class),
                        switchWhenOrElse("review",
                                (Translation t) -> t.evaluation().verdict() == Evaluation.Verdict.REVISE
                                        && t.attempts() < MAX_ATTEMPTS,
                                "translate", FlowDirectiveEnum.END, Translation.class)
                )
                .build();
    }
}
```

The `review` task uses `switchWhenOrElse` to go back to the `translate` task while the evaluator asks for a revision, and ends the workflow otherwise. The `MAX_ATTEMPTS` limit is important. Without it, a strict evaluator could keep the loop running (and spending tokens) forever.

## 5. Running the Workflows

To start the workflows, let us expose each one through a REST endpoint. Every `Flow` bean provides the `instance` method, which creates a new workflow instance with the given input. Calling `start()` runs it and returns a `CompletableFuture`, and `join()` waits for the workflow to finish:

```java
package guru.quarkus;

import guru.quarkus.workflwos.evaluatoroptimizer.EvaluatorOptimizerFlow;
import guru.quarkus.workflwos.evaluatoroptimizer.Translation;
import guru.quarkus.workflwos.orchestratorworkers.OrchestratorWorkersFlow;
import guru.quarkus.workflwos.parallelization.ParallelizationFlow;
import guru.quarkus.workflwos.promptchaining.PromptChainingFlow;
import guru.quarkus.workflwos.routing.RoutingFlow;
import io.serverlessworkflow.impl.WorkflowModel;
import jakarta.inject.Inject;
import jakarta.ws.rs.POST;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.core.Response;

@Path("/workflows")
public class WorkflowResource {

    @Inject
    PromptChainingFlow promptChaining;

    @Inject
    RoutingFlow routing;

    @Inject
    ParallelizationFlow parallelization;

    @Inject
    OrchestratorWorkersFlow orchestratorWorkers;

    @Inject
    EvaluatorOptimizerFlow evaluatorOptimizer;

    @POST
    @Path("/prompt-chaining")
    public Response promptChaining(PromptChainingRequest request) {
        WorkflowModel model = promptChaining.instance(request.productInfo()).start().join();
        return Response.ok(model.asText().orElseThrow()).build();
    }

    @POST
    @Path("/routing")
    public Response routing(RoutingRequest request) {
        WorkflowModel model = routing.instance(request.ticket()).start().join();
        return Response.ok(model.asText().orElseThrow()).build();
    }

    @POST
    @Path("/parallelization")
    public Response parallelization(ParallelizationRequest request) {
        WorkflowModel model = parallelization.instance(request.code()).start().join();
        return Response.ok(model.asText().orElseThrow()).build();
    }

    @POST
    @Path("/orchestrator-workers")
    public Response orchestratorWorkers(OrchestratorWorkersRequest request) {
        WorkflowModel model = orchestratorWorkers.instance(request.topic()).start().join();
        return Response.ok(model.asText().orElseThrow()).build();
    }

    @POST
    @Path("/evaluator-optimizer")
    public Response evaluatorOptimizer(EvaluatorOptimizerRequest request) {
        WorkflowModel model = evaluatorOptimizer
                .instance(Translation.of(request.text(), request.language()))
                .start()
                .join();
        return Response.ok(model.as(Translation.class).orElseThrow()).build();
    }

    public record PromptChainingRequest(String productInfo) {}

    public record RoutingRequest(String ticket) {}

    public record ParallelizationRequest(String code) {}

    public record OrchestratorWorkersRequest(String topic) {}

    public record EvaluatorOptimizerRequest(String text, String language) {}
}
```

Start the application in dev mode:

```shell
quarkus dev
```

And call each workflow:

```shell
# Prompt chaining
curl -X POST http://localhost:8080/workflows/prompt-chaining \
  -H 'Content-Type: application/json' \
  -d '{"productInfo": "A stainless steel water bottle that keeps drinks cold for 24 hours"}'

# Routing
curl -X POST http://localhost:8080/workflows/routing \
  -H 'Content-Type: application/json' \
  -d '{"ticket": "I was charged twice for my subscription this month. Can I get a refund?"}'

# Parallelization
curl -X POST http://localhost:8080/workflows/parallelization \
  -H 'Content-Type: application/json' \
  -d '{"code": "public String find(String id) \{ return jdbc.query(\"SELECT * FROM users WHERE id = \" + id); }"}'

# Orchestrator-workers
curl -X POST http://localhost:8080/workflows/orchestrator-workers \
  -H 'Content-Type: application/json' \
  -d '{"topic": "Getting started with Quarkus Flow"}'

# Evaluator-optimizer
curl -X POST http://localhost:8080/workflows/evaluator-optimizer \
  -H 'Content-Type: application/json' \
  -d '{"text": "The old house kept its secrets the way the sea keeps its drowned ships.", "language": "Portuguese"}'
```

## 6. Best Practices

Anthropic recommends "finding the simplest solution possible, and only increasing complexity when needed".
Before adding a new pattern, check whether a single LLM call with a good prompt is enough.
When you do need a workflow, keep each agent focused on a single job, like the agents in this post, and always limit loops, like `MAX_ATTEMPTS` in the evaluator-optimizer.

The examples in this post run in memory and finish in a few seconds. In production, you also need durability, observability, and an audit trail of every LLM call. Quarkus Flow provides all of them, and they are the subject of a future part of this series.

## 7. Conclusion

In this first part, we implemented the workflow patterns from Building Effective Agents with Quarkus Flow and Quarkus LangChain4j, covering:

- Prompt chaining, with tasks that run in sequence
- Routing, with `switchCase` sending each ticket to a specialized agent
- Parallelization, with `fork` running independent reviews at the same time
- Orchestrator-workers, with `forEach` iterating over subtasks planned by an LLM
- Evaluator-optimizer, with `switchWhenOrElse` creating a bounded feedback loop

Quarkus LangChain4j turns each LLM call into a typed Java method, and Quarkus Flow turns the calls into explicit workflows.

### 7.1. Next Steps

The next parts of this series will cover:

- The same workflow patterns with the LangChain4j agentic annotations, backed by Quarkus Flow
- Taking agentic workflows to production with durability, observability, and auditing
- Fully autonomous agents, where the LLM directs its own process and tool usage

### 7.2. Further Reading

- [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)
- [Quarkus Flow documentation](https://docs.quarkiverse.io/quarkus-flow/dev/index.html)
- [Quarkus LangChain4j documentation](https://docs.quarkiverse.io/quarkus-langchain4j/dev/index.html)
- [Durable Workflows with Quarkus Flow](/posts/durable-workflows-with-quarkus-flow)
