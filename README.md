# AI Design Patterns for Enterprise Systems

Design patterns for running AI agents in production enterprise systems: governance, audit, access control, cost, and failure handling. Each pattern starts with a real production problem, shows one diagram, says when to use it and when not to, gives a generic example plus Python, C#, and Spring sketches, and lists the failure modes honestly.

Portal: https://vinayduvvada.github.io/patterns.html (placeholder until the hub page is deployed)

## Catalog

### Agent control

| Pattern | Status | Anchor |
|---|---|---|
| [Tool Gateway](patterns/tool-gateway.md) | published | spring-mcp-gateway |
| Per-Tool RBAC, Deny by Default | planned | spring-mcp-gateway |
| Approval Gate | planned |  |
| Bounded Autonomy | planned |  |
| Sandbox First | planned |  |

### Context and retrieval

| Pattern | Status | Anchor |
|---|---|---|
| Deterministic Graph Context | planned | spring-graph |
| Context Budgeting | planned | toolledger |
| Retrieval with Evidence | planned |  |
| Freshness Stamp | planned |  |

### Governance and safety

| Pattern | Status | Anchor |
|---|---|---|
| Hashed Audit Log | planned | spring-mcp-gateway |
| Prompt Injection Firewall | planned |  |
| Data Boundary | planned |  |
| Cost Guardrail | planned |  |

### Evaluation

| Pattern | Status | Anchor |
|---|---|---|
| Drift Watch | planned | toolledger |
| Golden Task Set | planned | SERA benchmark |
| Shadow Mode | planned |  |

### Reliability

| Pattern | Status | Anchor |
|---|---|---|
| Graceful Degradation | planned | spring-mcp-gateway federation |
| Structured Output Contract | planned |  |
| Verifier Agent | planned |  |
| Fallback Ladder | planned |  |
| Idempotent Tools | planned |  |

### Human experience

| Pattern | Status | Anchor |
|---|---|---|
| Explain the Action | planned |  |
| Undo Everywhere | planned |  |
| Escalation Handoff | planned |  |

## How to read a pattern

Story first, then diagram, when to use, when not to use, how it works, example in Python, C#, and Spring, failure modes, try it, and three recall questions.

## Licence

Text is licensed under CC BY 4.0, see LICENSE-CC-BY.md. Code examples are licensed under MIT, see LICENSE-MIT.

## Contributing

See CONTRIBUTING.md. One pattern per file in patterns/, following patterns/template.md.
