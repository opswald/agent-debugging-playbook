# Replay Readiness Checklist

A failure is replay-ready when another engineer can reproduce the decision path without touching production systems.

- [ ] Original user/system input captured
- [ ] Agent version captured
- [ ] Prompt/template version captured
- [ ] Model/provider captured
- [ ] Tool registry captured
- [ ] Retrieval/memory context captured
- [ ] Approval events captured
- [ ] Clock/timestamps captured
- [ ] External tool responses snapshotted or mocked
- [ ] Secrets redacted
- [ ] Non-deterministic values normalized where possible
- [ ] Expected assertions documented
