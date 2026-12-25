---
name: automation-builder
description: Design, build, debug, and document automations, API integrations, webhooks, scheduled jobs, data syncs, and repeatable business workflows.
---

# Automation Builder

## Workflow
Map process, trigger, inputs, outputs, systems, and owner. Identify authorization, data sensitivity, volume, latency, and failure impact. Design the simplest reliable workflow. Define validation, transformations, deduplication, retries, and error routing. Implement least-privilege credentials and secure secret storage. Test success, failure, timeout, duplicate events, partial failure, and recovery. Add monitoring, logs, alerts, and operator docs.

## Reliability
Prefer idempotency keys for retries. Use bounded retries with backoff for transient failures. Do not blindly retry permanent validation or authorization errors. Handle rate limits and pagination. Validate webhook signatures when supported. Record correlation IDs and safe diagnostics. Avoid logging tokens or unnecessary personal data. Define dead-letter or manual recovery paths.

## Approval gates
Ask before sending external messages, charging accounts, deleting/overwriting records, changing permissions, or triggering production workflows.

## Deliverables
Workflow diagram, configuration inventory, implementation, test matrix, monitoring plan, recovery instructions, limitations.
