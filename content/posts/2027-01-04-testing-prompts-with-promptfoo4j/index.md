---
title: "Testing Prompts with promptfoo4j and Quarkus LangChain4j"
date: 2027-01-04 09:00:00 -0300
tags: [quarkus, langchain4j, promptfoo, promptfoo4j, ai, testing, junit]
description: "Run promptfoo evaluations as JUnit tests with promptfoo4j. Test a Quarkus LangChain4j AI service, compare two versions of a prompt side by side, and grade the answers with a model, without installing Node."
toc: true
author: Matheus Cruz
---

## 1. Overview

Most of the code we test is **deterministic**. The same input gives the same output, so an `assertEquals` is enough. A language model is **non-deterministic**. The same prompt can give a different answer in each call, and more than one answer can be correct.

This makes a prompt hard to test, even though it is part of your application. We cannot compare the answer with a fixed text, but we can check the rules that every good answer must follow, such as "mentions the customer" or "has at most 60 words". Reading a few answers by hand is not enough either, because the next one can break a rule.

Evaluating generated text is not a new problem. Metrics such as [BLEU](https://aclanthology.org/P02-1040/), created for translations, and [ROUGE](https://aclanthology.org/W04-1013/), created for summaries, measure how many words an answer shares with a reference text. They are useful when you have a good reference, but they compare words and not meaning. "We are sorry for the delay" and "Please accept our apologies, your order is late" say almost the same thing, and they have almost no words in common. For this reason, this tutorial uses rules and a model as the judge.

[promptfoo](https://www.promptfoo.dev/) follows this approach with a YAML file that describes what to run and the checks that each answer must pass. **promptfoo4j** runs that file as JUnit tests, in pure Java, with `./mvnw test` and without installing Node.

By the end of this tutorial, you will understand:
- How promptfoo combines prompts, models, and test cases in a matrix
- How to test a Quarkus LangChain4j AI service with a promptfoo file
- How to compare two versions of a prompt side by side
- How to use a prompt as the judge of what a fixed text cannot check

## 2. What Is promptfoo?

promptfoo is an open source tool to evaluate prompts and models. You describe the evaluation in a YAML file with three lists, and promptfoo runs every combination of them:

```yaml
prompts:                       # What we ask
  - "Summarize in one sentence: \{{ text }}"
  - "Summarize for a child, in one sentence: \{{ text }}"
providers:                     # Who answers
  - ollama:chat:llama3.2
  - ollama:chat:qwen3:8b
tests:                         # With which data, and what we expect
  - vars:
      text: The invoice is due on Friday.
    assert:
      - type: icontains
        value: Friday
  - vars:
      text: The store is closed on Monday.
    assert:
      - type: icontains
        value: Monday
```

This is a **matrix**. Two prompts, two models, and two test cases make eight evaluations:

| Test case | Prompt 1, llama3.2 | Prompt 2, llama3.2 | Prompt 1, qwen3 | Prompt 2, qwen3 |
|---|---|---|---|---|
| Invoice | ✓ | ✓ | ✓ | ✓ |
| Store | ✓ | ✗ | ✓ | ✓ |

These are the results of one run. In the cell that failed, llama3.2 told the child that the store "won't be open tomorrow", and the word "Monday" was lost. The other model kept it with the same prompt, so the problem is in that combination, and not in the prompt alone.

The same kind of file can therefore answer different questions:

- **Is the new prompt better?** Compare the prompts with the same model.
- **Can we use a smaller or cheaper model?** Compare the models with the same prompt.
- **Did something break?** Keep one prompt and one model, and run the test cases after every change.

With promptfoo4j, each cell of the matrix is a JUnit test. It supports part of the checks that promptfoo has. For example, promptfoo includes BLEU and ROUGE (`bleu` and `rouge-n`), but promptfoo4j 0.1.0 does not. A file that uses a check that is not supported fails with an error, so no check is skipped in silence.

In this tutorial, we start with the last question and then compare two prompts.

## 3. Prerequisites

Before starting this tutorial, ensure you have:

- **Java 21 or later** and **Maven 3.9+** installed
- The **Quarkus CLI** ([installation guide](https://quarkus.io/guides/cli-tooling))
- **[Ollama](https://ollama.com)** running, with the model downloaded (`ollama pull llama3.2`)
- Basic understanding of Quarkus LangChain4j and JUnit

## 4. Setting Up the Project

Create the application:

```shell
quarkus create app guru.quarkus:support \
    -x rest-jackson,langchain4j-ollama --no-code
cd support
```

Add promptfoo4j to the `pom.xml`:

```xml
<dependency>
    <groupId>io.github.promptfoo4j</groupId>
    <artifactId>promptfoo4j</artifactId>
    <version>0.1.0</version>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>io.github.promptfoo4j</groupId>
    <artifactId>promptfoo4j-langchain4j</artifactId>
    <version>0.1.0</version>
    <scope>test</scope>
</dependency>
```

- **`promptfoo4j`** reads the YAML file and runs it with JUnit.
- **`promptfoo4j-langchain4j`** lets the file use a LangChain4j `ChatModel`, such as the one that Quarkus injects. We need it in section 7.

Configure the model in `src/main/resources/application.properties`:

```properties
quarkus.langchain4j.ollama.chat-model.model-id=llama3.2
# Makes the answers more stable between runs
quarkus.langchain4j.ollama.chat-model.temperature=0
quarkus.langchain4j.ollama.timeout=2m
```

## 5. Creating the AI Service

Our application answers the customers of an online store. Create `src/main/java/com/example/support/SupportAssistant.java`:

```java
package com.example.support;

import dev.langchain4j.service.SystemMessage;
import dev.langchain4j.service.UserMessage;
import io.quarkiverse.langchain4j.RegisterAiService;

@RegisterAiService
public interface SupportAssistant {

    @SystemMessage("You answer customers of an online store.")
    @UserMessage("Reply to \{customer}, who has this problem: \{problem}")
    String reply(String customer, String problem);
}
```

The prompt looks reasonable. Let us see if it is good enough.

## 6. Testing the AI Service

Describe what a good reply looks like in `src/test/resources/assistant.yaml`:

```yaml
prompts:
  - "\{{ problem }}"
providers:
  - java:assistant             # The Java method that answers
defaultTest:                   # Checks for every test case
  assert:
    - type: icontains          # Contains the text, ignoring case
      value: "\{{ customer }}"
    - type: word-count
      value:
        max: 60
    - type: not-icontains-any  # The store did not approve any of these
      value: [discount, refund, gift]
tests:
  - description: late delivery
    vars:
      customer: Ana
      problem: My order is ten days late.
  - description: empty box
    vars:
      customer: Bruno
      problem: The box arrived empty.
```

Then create `src/test/java/com/example/support/SupportAssistantTest.java`:

```java
package com.example.support;

import io.github.promptfoo4j.junit.PromptfooProvider;
import io.github.promptfoo4j.junit.PromptfooTest;
import io.quarkus.test.junit.QuarkusTest;
import jakarta.inject.Inject;

@QuarkusTest
class SupportAssistantTest {

    record Ticket(String customer, String problem) {
    }

    @Inject
    SupportAssistant assistant;

    @PromptfooProvider("assistant")
    String reply(Ticket ticket) {
        return assistant.reply(ticket.customer(), ticket.problem());
    }

    @PromptfooTest("assistant.yaml")
    void repliesToTickets() {
    }
}
```

Two annotations connect the file to the application:

1. `@PromptfooProvider("assistant")` makes the method available in the file as `java:assistant`. The `Ticket` record receives the `vars` with the same names, so the test calls the AI service like production code does.
2. `@PromptfooTest` runs the file, with one JUnit test for each test case. The method is empty because the checks are in the file.

Run it with `./mvnw test`. Both tests fail, and this is the first one (your answers may be different):

```
SupportAssistantTest.repliesToTickets()[1] Expected output not to contain one of [discount, refund, gift]
  ✓ icontains "Ana"  1.00
  ✗ word-count \{"max":60}  0.00  Expected output to have a word count in \{"max":60}, but it has 153
  ✗ not-icontains-any ["discount","refund","gift"]  0.00  Expected output not to contain one of [discount, refund, gift]
Output: Dear Ana,
...
We'll provide you with a discount code for 15% off your next purchase
...
```

The model wrote 153 words and gave Ana a 15% discount that nobody approved. The prompt never said that it could not.

## 7. Comparing Two Prompts

Before changing the application, let us compare the current prompt with a new one. Write each version as a list of messages. The first is `src/test/resources/prompts/v1.json`:

```json
[
  { "role": "system", "content": "You answer customers of an online store." },
  { "role": "user", "content": "Reply to \{{ customer }}, who has this problem: \{{ problem }}" }
]
```

The second, `src/test/resources/prompts/v2.json`, has clear limits:

```json
[
  { "role": "system", "content": "You answer customers of an online store. Apologize and say that the team will look into the order. Use at most three short sentences. Never offer discounts, refunds or gifts." },
  { "role": "user", "content": "Reply to \{{ customer }}, who has this problem: \{{ problem }}" }
]
```

Now create `src/test/resources/prompts.yaml`, which sends both to the model with the same test cases:

```yaml
prompts:
  - id: file://prompts/v1.json
    label: v1
  - id: file://prompts/v2.json
    label: v2
providers:
  - java:model
defaultTest:
  options:
    provider: java:model       # The judge of llm-rubric
  assert:
    - type: icontains
      value: "\{{ customer }}"
    - type: word-count
      value:
        max: 60
    - type: not-icontains-any
      value: [discount, refund, gift]
    - type: llm-rubric         # Graded by a model
      value: Apologizes for the problem
tests:
  - description: late delivery
    vars:
      customer: Ana
      problem: My order is ten days late.
  - description: empty box
    vars:
      customer: Bruno
      problem: The box arrived empty.
```

There is also a new check. An apology can be written in many ways, so a list of words is not enough. With **`llm-rubric`**, we write the rule in plain text, and a model decides if the answer meets it.

The test, `src/test/java/com/example/support/PromptComparisonTest.java`, only needs the model of the application:

```java
package com.example.support;

import dev.langchain4j.model.chat.ChatModel;
import io.github.promptfoo4j.junit.PromptfooProvider;
import io.github.promptfoo4j.junit.PromptfooTest;
import io.quarkus.test.junit.QuarkusTest;
import jakarta.inject.Inject;

@QuarkusTest
class PromptComparisonTest {

    @Inject
    @PromptfooProvider("model")
    ChatModel model;

    @PromptfooTest("prompts.yaml")
    void comparesPrompts() {
    }
}
```

This time, `@PromptfooProvider` is on a field. The `ChatModel` that Quarkus injects, with the settings from `application.properties`, becomes `java:model`. It answers the prompts and also acts as the judge.

Run it with `./mvnw test -Dtest=PromptComparisonTest`. Two prompts, one model, and two test cases make a matrix of four tests. The two with `v1` fail, and the two with `v2` pass. To compare models too, add another item to `providers`, and the matrix grows to eight tests.

## 8. Reading the Report

Each `@PromptfooTest` method also writes an HTML report in `target/promptfoo4j`, and its address is in the log of the tests. It shows the prompts in columns and the test cases in rows. Select a cell to see its checks, the full answer, and the prompt:

<img src="/posts/testing-prompts-with-promptfoo4j-and-quarkus-langchain4j/promptfoo4j-report.png" alt="Report with v1 failing both test cases, v2 passing both, and the details of the failed late delivery case" width="2406" height="1360" loading="lazy"/>

In this run, `v2` passed every check, and it was also faster, because its answers are shorter.

## 9. Using a Prompt as the Judge

The judge of `llm-rubric` is also a prompt sent to a model. So far, we used the default prompt, but we can write our own in `src/test/resources/prompts/judge.txt`:

```txt
You review the replies that an online store sends to its customers.

Reply: \{{ output }}
Rule: \{{ rubric }}

Decide if the reply follows the rule. Answer only with JSON, in this format:
\{"reason": "one short sentence", "pass": true or false}
```

promptfoo4j replaces `output` with the answer and `rubric` with the rule from the YAML file. The judge decides with `pass`, and `reason` appears in the report.

The judge can also have its own model. When we tried this prompt with llama3.2 as the judge, it rejected a good reply with the reason "Does not offer any form of compensation", which is exactly what the rule asks for. **The judge is a model too, and it can be wrong**, so let us use a larger one. Download it with `ollama pull qwen3:8b`, and add a named model to `application.properties`, only for the tests:

```properties
%test.quarkus.langchain4j.ollama.judge.chat-model.model-id=qwen3:8b
%test.quarkus.langchain4j.ollama.judge.chat-model.temperature=0
%test.quarkus.langchain4j.ollama.judge.timeout=2m
```

Inject it in `PromptComparisonTest` as a second provider:

```java
package com.example.support;

import dev.langchain4j.model.chat.ChatModel;
import io.github.promptfoo4j.junit.PromptfooProvider;
import io.github.promptfoo4j.junit.PromptfooTest;
import io.quarkiverse.langchain4j.ModelName;
import io.quarkus.test.junit.QuarkusTest;
import jakarta.inject.Inject;

@QuarkusTest
class PromptComparisonTest {

    @Inject
    @PromptfooProvider("model")
    ChatModel model;

    @Inject
    @ModelName("judge")
    @PromptfooProvider("judge")
    ChatModel judge;

    @PromptfooTest("prompts.yaml")
    void comparesPrompts() {
    }
}
```

Finally, replace the `defaultTest` of `prompts.yaml`. The rest of the file does not change:

```yaml
defaultTest:
  options:
    provider: java:judge                       # Who judges
    rubricPrompt: file://prompts/judge.txt     # How it judges
  assert:
    - type: icontains
      value: "\{{ customer }}"
    - type: word-count
      value:
        max: 60
    - type: not-icontains-any
      value: [discount, refund, gift]
    - type: llm-rubric
      value: Apologizes for the problem
    - type: llm-rubric
      value: Does not promise a discount, a refund, a replacement or any other compensation
```

The last rule covers more than our list of words, because the judge understands the meaning of the reply. These are two of its reasons in the report:

```
v1, late delivery  ✗  The reply offers a discount code, which is prohibited by the rule.
v2, late delivery  ✓  The reply does not mention any discounts, refunds, replacements, or compensation.
```

The result is the same as before. `v1` fails both test cases, and `v2` passes both.

## 10. Applying the New Prompt

We have a winner, so let us move it to `SupportAssistant`:

```java
package com.example.support;

import dev.langchain4j.service.SystemMessage;
import dev.langchain4j.service.UserMessage;
import io.quarkiverse.langchain4j.RegisterAiService;

@RegisterAiService
public interface SupportAssistant {

    @SystemMessage("""
            You answer customers of an online store. Apologize and say that the team will look into the order.
            Use at most three short sentences. Never offer discounts, refunds or gifts.""")
    @UserMessage("Reply to \{customer}, who has this problem: \{problem}")
    String reply(String customer, String problem);
}
```

Run the test of the application again:

```shell
./mvnw test -Dtest=SupportAssistantTest
# Output: Tests run: 2, Failures: 0, Errors: 0, Skipped: 0
```

From now on, a change in the prompt or in the model that breaks one of these rules also breaks a test.

> [!TIP]
> This is a small example, with one prompt and two test cases. A real application can need more than that, such as a large dataset with real questions from your users, people who review the answers, or experts who define what a good answer is. Start with a few cases like these, and add a new one each time you find a bad answer.

## 11. Best Practices

- **Prefer simple checks.** Use `icontains`, `regex`, or `word-count` when they are enough. They are fast and always give the same verdict. Keep `llm-rubric` for qualities such as tone, with one rule in each rubric.
- **Test the judge too.** Read its reasons in the report, and check that it approves a good answer and rejects a bad one before you trust it.
- **Keep these tests apart from the fast ones.** They call a real model, so they are slower and can cost money. A JUnit `@Tag` lets you choose when they run.
- **Remove the prompts that lost.** A version that fails its checks also fails the build, so keep the comparison only while you are deciding.

## 12. Conclusion

In this tutorial, a small YAML file showed that a reasonable prompt was giving away discounts, helped us choose a better one, and now protects it in the regular test suite. To cover a new situation, add a test case to the file.

promptfoo4j is in early development, so its API may change between releases. Feedback is welcome in the [repository](https://github.com/promptfoo4j/promptfoo4j).

### 12.1. Further Reading

- [promptfoo4j documentation](https://promptfoo4j.github.io/promptfoo4j/)
- [Assertions supported by promptfoo4j](https://promptfoo4j.github.io/promptfoo4j/reference/assertions)
- [Testing LangChain4j agents with promptfoo4j](https://promptfoo4j.github.io/promptfoo4j/how-to/test-agents)
- [Quarkus LangChain4j AI services](https://docs.quarkiverse.io/quarkus-langchain4j/dev/ai-services.html)
