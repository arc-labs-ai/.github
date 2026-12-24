## Brain — a memory database for AI agents

Brain stores what an agent learns — memories, entities, statements and relations, with provenance, confidence and bi-temporal validity — and recalls it by fusing semantic, lexical and entity-graph retrieval. One Rust core, one wire protocol.

### What's here

| | Repository | What it is |
|---|---|---|
| **Engine** | [brain-db](https://github.com/arc-labs-ai/brain-db) | The database server, its specification and its container image |
| | [brain-edge](https://github.com/arc-labs-ai/brain-edge) | Self-hostable HTTP/JSON front door that translates `/v1/*` to Brain's wire protocol |
| **Clients** | [brain-sdk](https://github.com/arc-labs-ai/brain-sdk) | Rust, Python and TypeScript SDKs, over the native wire or HTTP |
| | [brain-shell](https://github.com/arc-labs-ai/brain-shell) | `brain`, an interactive REPL and one-shot CLI, in the spirit of `psql` |
| | [brain-mcp](https://github.com/arc-labs-ai/brain-mcp) | MCP server exposing Brain's tenant surface as MCP tools over Streamable HTTP |
| | [brain-kit](https://github.com/arc-labs-ai/brain-kit) | `npx @brain-db/cli` — connects the MCP clients on your machine to Brain |
| **Tooling** | [brain-eval](https://github.com/arc-labs-ai/brain-eval) | Benchmark harness: LongMemEval, LoCoMo and DMR over the real wire protocol |
| | [agentkit](https://github.com/arc-labs-ai/agentkit) | A model-neutral runtime and harness foundation for Python agents |

### Quick start

Run Brain from its published container image:

```bash
docker run -d --name brain \
  -p 8080:8080 -p 9091:9091 \
  --security-opt seccomp=unconfined --ulimit memlock=-1 \
  -e BRAIN__ADMIN__TOKEN="$(openssl rand -hex 32)" \
  -v brain-data:/var/lib/brain/data \
  ghcr.io/arc-labs-ai/brain-db:0.4.3

curl -fsS http://127.0.0.1:9091/readyz   # 200 once every shard serves
```

Then install a client and connect with a key minted as described in [DEPLOY.md](https://github.com/arc-labs-ai/brain-db/blob/main/DEPLOY.md#connecting-a-client):

```bash
pip install brain-db-sdk      # Python 3.10+
npm install @brain-db/sdk     # Node 24+, ESM only
cargo add brain-db-sdk        # Rust
```

Brain is pre-release: pin an exact image tag and read the [changelog](https://github.com/arc-labs-ai/brain-db/blob/main/CHANGELOG.md) before upgrading.

### Links

[Documentation](https://docs.arc-labs.ai) · [Playground](https://playground.arc-labs.ai) · [arc-labs.ai](https://arc-labs.ai)

The repositories above are licensed under [Apache-2.0](https://github.com/arc-labs-ai/brain-db/blob/main/LICENSE).
