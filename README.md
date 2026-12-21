I build AI systems for small businesses: agents that talk to customers, pipelines that read and route the work, search over a company's own documents, and models that run on-device. The part I care most about is what makes them safe to put inside a real business: scoped credentials, guardrails, audit logs, and tests that try to break them.

**[agent-identity-gateway](https://github.com/rohanpitla/agent-identity-gateway)**: an MCP tool server where the agent never holds a key. Each tool call gets its own Vault token that lives 30 seconds, reaches one client's secrets and is revoked when the call ends, so a prompt injection that tells the agent to read another client's data gets a 403 from Vault and shows up in the audit log. CI runs that attack against a real Vault on every push. Built and tested, not deployed.

**[vault-secured-agent](https://github.com/rohanpitla/vault-secured-agent)**: multi-tenant agent infrastructure where every client's keys live in HashiCorp Vault. A leaked token reaches one client for at most 15 minutes, a stolen login file is useless off the agent's own address, and the model never sees a key. CI attacks a real Vault and deploys the full stack on every push. Built and tested, not deployed yet.

**[dictate-mac](https://github.com/rohanpitla/dictate-mac)**: speech-to-text that runs entirely on a Mac. Whisper on Apple Silicon (MLX), a local LLM for cleanup with guardrails that fall back to the raw transcript, and p50/p95 latency for every stage. Nothing leaves the machine.

Through Setova, my AI automation company in Dallas, I design, build and run these systems for clients. I also teach agent-building workshops for a local STEM nonprofit. I work AI-native: I direct Claude Code with my own Python and review what it writes.

[LinkedIn](https://www.linkedin.com/in/rohan-pitla/) · rohanpitla@gmail.com
