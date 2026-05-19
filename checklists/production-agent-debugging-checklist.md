# Production Agent Debugging Checklist

When an agent fails, capture this before changing code or rerunning the workflow.

## 1. Run Identity

- [ ] Run ID / trace ID
- [ ] Agent name and version
- [ ] Model and provider
- [ ] Prompt/template version
- [ ] Tool registry version
- [ ] Deployment SHA or build ID

## 2. Trigger and Context

- [ ] User request or system event
- [ ] Relevant memory/context snippets
- [ ] Retrieved documents and scores
- [ ] Active permissions/capabilities
- [ ] User/account/org identifiers, redacted where needed

## 3. Decision Evidence

- [ ] Model response or redacted reasoning summary where available
- [ ] Selected tool and arguments
- [ ] Skipped alternatives if available
- [ ] Guardrail checks and results
- [ ] Policy constraints active at the time

## 4. Tool Evidence

- [ ] Request payload
- [ ] Response payload
- [ ] Latency
- [ ] Retry count
- [ ] Error class and message
- [ ] External receipt ID, transaction ID, or durable confirmation

## 5. State Transitions

- [ ] Before/after state
- [ ] Approvals
- [ ] Suspends/resumes
- [ ] Retries
- [ ] Rollback or compensation actions
- [ ] Final user-visible response

## 6. Replay Readiness

- [ ] Deterministic inputs captured
- [ ] External calls mocked, snapshotted, or safely replayable
- [ ] Secrets redacted
- [ ] Timestamps normalized where needed
- [ ] Regression assertion written
