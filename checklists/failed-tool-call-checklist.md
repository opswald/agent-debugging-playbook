# Failed Tool Call Checklist

Use this when an agent tool fails, times out, returns partial data, or succeeds without durable proof.

- [ ] What tool was called?
- [ ] What arguments were passed?
- [ ] Was approval required?
- [ ] Was approval still valid at execution time?
- [ ] Did the tool return success, failure, timeout, or partial success?
- [ ] Was the response schema valid?
- [ ] Did the agent inspect the actual tool result before responding?
- [ ] Did downstream state update from the tool receipt or from the agent's intent?
- [ ] Was a retry attempted? Was it safe/idempotent?
- [ ] Was the final user response grounded in durable evidence?
