---
title: "Taking Agentic Workflows to Production with Quarkus Flow"
date: 2026-12-21 22:00:00 -0300
draft: true
tags: [building-effective-agents, langchain4j, agents, workflow, quarkus-flow, quarkus-langchain4j]
description: "Make the agentic workflows built with Quarkus Flow and Quarkus LangChain4j ready for production, with durability, observability, auditing, and workflow execution listeners."
toc: true
author: Matheus Cruz
image: https://images.unsplash.com/photo-1525338078858-d762b5e32f2c?q=80&w=2370&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D
---

<!-- DRAFT: content moved from "Agentic Workflow Patterns with Quarkus Flow and Quarkus LangChain4j, Part 1". Review the date, the image, the Prerequisites, Testing, and Conclusion before publishing. -->

## 1. Overview

In [Agentic Workflow Patterns with Quarkus Flow and Quarkus LangChain4j, Part 1](/posts/agentic-workflow-patterns-with-quarkus-flow-and-quarkus-langchain4j-part-1), we implemented the workflow patterns from Anthropic's [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents).
Those examples run in memory and finish in a few seconds. This is fine for learning, but production asks for more.

When a workflow calls an LLM several times, you need to know what happened in each step, how long it took, which steps fail, and what happens when the application restarts in the middle of an execution.
This is where Quarkus Flow goes beyond orchestration.

By the end of this post, you will know how to:

- Make workflows survive crashes and restarts with persistence
- Observe workflows with execution tracing, metrics, and OpenTelemetry
- Keep an audit trail of every LLM call
- Handle the workflow lifecycle and the task data programmatically with listeners

## 2. Prerequisites

<!-- TODO: review -->

- The project from [Part 1](/posts/agentic-workflow-patterns-with-quarkus-flow-and-quarkus-langchain4j-part-1)

## 3. Durability

By default, Quarkus Flow executes workflows entirely in memory. If the application crashes, restarts, or is scaled down, the running instances are lost, together with the LLM calls (and tokens) already spent on them.

With a persistence provider, Quarkus Flow writes the workflow state to a datastore every time a task completes or pauses. When the application starts again, it resumes the interrupted instances from their last checkpoint. Quarkus Flow provides Redis, JPA, and MVStore providers. For example, to use Redis:

```xml
<dependency>
    <groupId>io.quarkiverse.flow</groupId>
    <artifactId>quarkus-flow-redis</artifactId>
</dependency>
```

If some workflows do not need persistence, you can exclude them with the `quarkus.flow.persistence.exclude-workflows` property. For a hands-on guide, see [Durable Workflows with Quarkus Flow](/posts/durable-workflows-with-quarkus-flow).

## 4. Observability

Quarkus Flow offers three complementary ways to see what your workflows are doing:

- **Execution tracing**: logs a line every time a workflow or task starts, completes, or fails, with the workflow instance ID in the MDC. It is enabled by default in dev and test modes, and disabled in production. Enable it with `quarkus.flow.tracing.enabled=true`, and combine it with JSON logging (`quarkus-logging-json`) to filter the logs by instance ID in tools like Kibana, Datadog, or Loki.
- **Metrics**: add the `quarkus-micrometer-registry-prometheus` dependency, and Quarkus Flow exposes meters such as `quarkus_flow_workflow_faulted_total` and `quarkus_flow_task_started_total`, tagged by workflow and task. Since every task in these workflows is an LLM call, you can see which step fails most and how often each one runs.
- **OpenTelemetry**: add the `quarkus-flow-opentelemetry` dependency, and each workflow instance produces a span, with one child span per task. This extension is in tech preview.

## 5. Auditing

LLMs are not deterministic. When a customer asks why the support workflow answered a ticket in a certain way, "the model decided" is not a good answer. You need a record of every execution.

Quarkus Flow can emit every workflow and task lifecycle event (`workflow.instance.started`, `workflow.task.started`, `workflow.instance.faulted`, and so on) as structured JSON logs. A log forwarder, like Fluent Bit or Vector, then ships these events to PostgreSQL, Elasticsearch, S3, or any other destination, without coupling your application to the storage:

```properties
quarkus.flow.structured-logging.enabled=true
quarkus.flow.structured-logging.include-task-payloads=true

quarkus.log.handler.file."FLOW_EVENTS".enable=true
quarkus.log.handler.file."FLOW_EVENTS".format=%s%n
quarkus.log.handler.file."FLOW_EVENTS".path=target/quarkus-flow-events.log
quarkus.log.category."io.quarkiverse.flow.structuredlogging".handlers=FLOW_EVENTS
quarkus.log.category."io.quarkiverse.flow.structuredlogging".use-parent-handlers=false
```

By default, workflow payloads are included and task payloads are excluded. Including task payloads records the output of each LLM call, which is what an audit trail usually needs. Keep in mind that these payloads may contain personal or sensitive data, and that large payloads are truncated (10 KB by default). See the [structured logging guide](https://docs.quarkiverse.io/quarkus-flow/dev/structured-logging.html) for the full list of events and options.

## 6. Handling the Workflow Lifecycle Programmatically

Logs are great for operations, but sometimes you need the execution data inside your application. For example, to store each LLM call in your own audit table, to show the progress of a workflow in a UI, or to trigger business logic when a task finishes.

For this, Quarkus Flow lets you implement a listener and expose it as a CDI bean. Quarkus Flow discovers the bean at build time and calls it on every workflow and task lifecycle event, such as `onWorkflowStarted`, `onWorkflowCompleted`, `onWorkflowFailed`, `onTaskStarted`, `onTaskCompleted`, and `onTaskFailed`. There are two interfaces: `WorkflowExecutionListener`, whose methods return `void`, and `WorkflowExecutionCompletableListener`, whose methods return a `CompletableFuture`, for listeners that do asynchronous work. Both provide default methods, so you only override the events you care about.

Each event gives you typed access to the execution: the workflow definition, the instance ID, and, for task events, the task name, its input, its output, and when it started and completed. Since every task in these workflows wraps an LLM call, the task input and output are exactly the prompt data and the model answer.

Let us record every task execution in an audit trail. First, the `AuditEntry` record:

```java
package guru.quarkus.audit;

import java.time.Instant;

public record AuditEntry(String instanceId, String workflow, String task,
                         Object input, Object output, String error,
                         Instant startedAt, Instant finishedAt) {
}
```

The `AuditTrail` keeps the entries in memory to keep the example short. In a real application, this is where you would write with a reactive database client, send a message to Kafka, or call your audit system, all of which can return a `CompletionStage`:

> [!TIP]
> If you only need to send the lifecycle events to a broker, you do not need to write this code. With a Quarkus Messaging connector on the classpath (like `quarkus-messaging-kafka`), set `quarkus.flow.messaging.lifecycle-enabled=true`, and Quarkus Flow publishes the workflow and task lifecycle events as CloudEvents to the `flow-lifecycle-out` channel. Map this channel to a Kafka topic or an AMQP address with the usual MicroProfile Reactive Messaging properties, and other applications can consume the events. See the [messaging guide](https://docs.quarkiverse.io/quarkus-flow/dev/messaging.html) for details.

```java
package guru.quarkus.audit;

import jakarta.enterprise.context.ApplicationScoped;

import java.util.List;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.CompletionStage;
import java.util.concurrent.CopyOnWriteArrayList;

@ApplicationScoped
public class AuditTrail {

    private final List<AuditEntry> entries = new CopyOnWriteArrayList<>();

    public CompletionStage<Void> record(AuditEntry entry) {
        return CompletableFuture.runAsync(() -> entries.add(entry));
    }

    public List<AuditEntry> entries() {
        return List.copyOf(entries);
    }
}
```

And finally, the listener. Since `AuditTrail` is asynchronous, it implements `WorkflowExecutionCompletableListener` and returns the future of each write:

```java
package guru.quarkus.audit;

import io.serverlessworkflow.impl.lifecycle.TaskCompletedEvent;
import io.serverlessworkflow.impl.lifecycle.TaskFailedEvent;
import io.serverlessworkflow.impl.lifecycle.WorkflowExecutionCompletableListener;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

import java.util.concurrent.CompletableFuture;

@ApplicationScoped
public class AuditListener implements WorkflowExecutionCompletableListener {

    @Inject
    AuditTrail auditTrail;

    @Override
    public CompletableFuture<?> onTaskCompleted(TaskCompletedEvent event) {
        var task = event.taskContext();
        return auditTrail.record(new AuditEntry(
                event.workflowContext().instanceData().id(),
                event.workflowContext().definition().id().name(),
                task.taskName(),
                task.input().asJavaObject(),
                task.output().asJavaObject(),
                null,
                task.startedAt(),
                task.completedAt())).toCompletableFuture();
    }
}
```

After a prompt chaining execution, the audit trail has one entry for the `marketing` task,
with the product info as input and the marketing copy as output, and one entry for the `translation` task,
with the marketing copy as input and the translated copy as output.

Because the listener returns a `CompletableFuture`, it does not block the workflow thread while the entry is written.
Keep in mind that Quarkus Flow still waits for the future to complete before moving on to the next task.
This guarantees that every task is recorded before the workflow moves forward, but a slow audit system still adds latency to the workflow.
If a write fails, Quarkus Flow logs the error and the workflow continues.

## 7. Testing

<!-- TODO -->

## 8. Conclusion

<!-- TODO: summary, next steps, further reading -->
