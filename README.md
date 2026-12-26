### Abdullah (`fx2y`)

Systems engineer focused on deterministic agent infrastructure: microVM sandboxes, durable workflows, content-addressed ledgers, and contract-verified harnesses.

| Layer | Repo | Stack | Focus |
| :--- | :--- | :--- | :--- |
| Isolation | [`virmux`](https://github.com/fx2y/virmux) | Go, Firecracker, SQLite | KVM microVM harness, `virtio-vsock` tool appliance, immutable image locks |
| Runtime | [`qyrox`](https://github.com/fx2y/qyrox) | Python, DBOS, FastAPI | Typed durable agent library, AST-enforced layer DAG, SSE resume |
| Control Plane | [`forkloom`](https://github.com/fx2y/forkloom) | TypeScript, Postgres, DBOS | Multi-tenant RLS control plane, S3 CAS artifacts, RPC runtime |
| Evidence | [`kairosweave`](https://github.com/fx2y/kairosweave) | Python, Temporal, pgvector | Immutable decision-trace ledger, OpenAPI SoT, Schemathesis fuzzing |
| Evaluation | [`aynilo`](https://github.com/fx2y/aynilo) | Python, Pydantic, BLAKE3 | Deterministic RLFT rollout & judge kernel with sandbox ABI |
| Edge | [`cloudflare-agents-production-starter`](https://github.com/fx2y/cloudflare-agents-production-starter) | TypeScript, Workers, DO | Stateful Cloudflare Durable Objects agents, MCP, OAuth gateway |
