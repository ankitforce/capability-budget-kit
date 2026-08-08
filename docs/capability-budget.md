# Capability Budget

A capability budget is the explicit operating allowance for a model or agent.

It records what the system is allowed to do before it acts:

- model and serving mode
- highest-risk capability allowed
- tools, skills, plugins, MCP servers, and APIs
- identities and tokens
- data and network boundaries
- context size and source classes
- request, token, and tool-call limits
- required evidence
- stop and revocation path

## Budget Tiers

- Tier 0: read-only helper with no external action.
- Tier 1: internal workflow agent with narrow write access.
- Tier 2: production, customer, financial, privileged, or regulated-system access.
- Tier 3: external autonomous action, security testing, code deployment, identity changes, or frontier-risk cyber/biology work.

## Launch Rule

An agent should not move from prototype to scheduled, customer-facing, production, or external-action mode until its budget is complete for its tier and an accountable owner accepts the residual risk.
