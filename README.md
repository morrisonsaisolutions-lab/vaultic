# Vaultic

[![M8ven Score](https://m8ven.ai/badge/mcp/morrisonsaisolutions-lab/vaultic)](https://m8ven.ai/mcp/morrisonsaisolutions-lab/vaultic?s=readme) [![Launch Llama Tools](https://tools.launchllama.co/featured-badge.png?v=2)](https://tools.launchllama.co/products/vaultic?utm_source=badge&utm_medium=referral)

**Encrypted, local memory your AI agent keeps between sessions.**

Vaultic is a local-first MCP memory server. It stores transcripts, searchable memories, a knowledge graph and a relationship ledger in SQLite on your own machine, with supported content fields encrypted at rest using AES-256-GCM. No account, no telemetry, no licence server.

Current release: **0.1.5** · Linux x64, Windows x64, macOS Apple Silicon, macOS Intel · €109.75 + VAT (€135 incl. Irish VAT)

<!-- PLACEHOLDER: 30–60s demo. Register Vaultic in an MCP client, save a harmless test fact with remember, open a fresh session, ask for it back, then open the desktop viewer with open_gui. Use real output only. -->

## Benchmark

On the public LoCoMo benchmark (1,527 questions), Vaultic's first result contained the relevant evidence 54.75% of the time, against 40.73% for Mem0 OSS 2.2.1. Within the first 20 results: 85.99% against 82.38%. Mem0 was faster (median retrieval 49.61 ms against 365.16 ms).

- This was our own internal run on development source, not the final 0.1.5 customer package, and it has not been independently reproduced.
- Vaultic used its reranker; Mem0 ran with reranking off.
- It measures whether the right evidence comes back, not the answer a language model gives from it.

Full method, charts and limits: [benchmark results](https://morrisonsaisolutions.ie/benchmarks/)

## What it stores

| Kind | What it is |
|------|-----------|
| **Transcripts** | Source conversation records. |
| **Memories** | Distilled facts, preferences, decisions and next steps, found with hybrid search. |
| **Knowledge graph** | People, projects and ideas, and the links between them. |
| **Relationship ledger** | Claims linked to their evidence. |

Corrections keep their history: an outdated memory can be superseded and a ledger claim refuted, and forgetting archives a memory rather than silently erasing it.

## Tools: 36 by default, 111 in the full set

By default Vaultic loads 36 MCP tools: 34 core tools plus 2 routers that let the agent find and call the rest. The full set is 111. Your client controls how tool descriptions enter its context.

The tools you will use day to day:

| Tool | What it does |
|------|--------------|
| `remember` | Save a useful fact, decision or next step. |
| `recall` | Find saved information with semantic and encrypted keyword search. |
| `retrieve_context` | Bring relevant memories, graph context and available source evidence into the current task. |
| `open_gui` | Open the desktop viewer so you can inspect your local memory. |

## Search

Semantic retrieval works alongside encrypted keyword search. Keyword search supports English word-form matching and bounded prefixes, not positional phrase search.

## Security and privacy limits

- **Local storage.** Memories and supporting records stay in local stores on your machine. There is no required Vaultic cloud account, telemetry or licence server.
- **Encrypted content.** Supported content fields are encrypted at rest with AES-256-GCM by default. Keys are kept separately from the data.
- **What is not encrypted.** Metadata, embeddings and keyed keyword fingerprints are not covered, so this is not whole-database encryption.
- **Your AI client.** Your client may send retrieved context to its model provider. If you configure an external embedding API, content is sent to the provider you choose.
- **Backups.** Back up all configured local stores and the separate encryption keys. Lost keys cannot be recovered.
- **Offline.** Each package bundles its own Python runtime, dependencies and the default embedding model, so installation and normal operation need no internet connection.

Details: [privacy policy](https://morrisonsaisolutions.ie/legal/privacy/)

## Requirements

- One of: Linux x64, Windows x64, macOS Apple Silicon, macOS Intel.
- An AI app that supports MCP over stdio.
- No system Python, uv or internet connection is needed for installation.
- The desktop viewer needs a local graphical desktop.

## Platforms

The Windows and Mac packages are built and checked, not yet tested on real Windows/Mac hardware. The Mac desktop interface has not been tested on a physical Mac, and the Mac packages are not Apple-notarised.

## Install and connect

1. **Download** Vaultic 0.1.5 from your Gumroad purchase and extract the package for your system. The package includes the embedding model, an Agent Manual and reference hooks.
2. **Install** with the included offline installer, following INSTALL.txt.
3. **Register** the installed `vaultic-mcp` command in your MCP client, at user/global scope if you want it in every project. The installer does not change any client configuration. Client formats vary; this example is for clients that use `mcpServers`:

    {
      "mcpServers": {
        "vaultic": {
          "command": "/ABSOLUTE/PATH/TO/vaultic-mcp"
        }
      }
    }

4. **Set up capture and recall.** Registration makes the tools available. Automatic capture and recall also need a working host integration. The included reference hooks cover Claude Code; other hosts need their own supported configuration. You can give the Agent Manual to your AI assistant and let it help. Your AI app may ask you to approve some steps.
5. **Test it.** Save a harmless test fact, open a new session and ask for it.

Vaultic speaks MCP over stdio or configured loopback HTTP.

## Honest limitations

- Recall, de-duplication and contradiction detection use heuristics. They do not guarantee complete recall or understanding.
- Automatic capture depends on host events and configuration. Interruptions or unavailable storage can leave gaps.
- Built for one local user. Persona and user scopes do not provide multi-tenant authorisation.
- Encrypted keyword search supports English word-form matching and bounded prefixes, not positional phrase search.
- The relationship safety check is a pattern list, not a semantic classifier.
- Windows and Mac packages are built and checked, not yet tested on real Windows/Mac hardware.

## Pricing

**€109.75 + VAT (€135 incl. Irish VAT).** One payment, no subscription. All 0.x updates included. Per-person licence. 14-day money-back guarantee.

**[Buy Vaultic on Gumroad →](https://morrisonai.gumroad.com/l/wwrjzs)**

## Links

- **Product page:** [morrisonsaisolutions.ie/products/vaultic/](https://morrisonsaisolutions.ie/products/vaultic/)
- **Support:** [morrisonsaisolutions.ie/support/](https://morrisonsaisolutions.ie/support/)
- **Refund policy:** [morrisonsaisolutions.ie/legal/refund/](https://morrisonsaisolutions.ie/legal/refund/)

## Licence

Vaultic is commercial software. See the [EULA](https://morrisonsaisolutions.ie/legal/eula/) for terms.

Built by [Morrisons AI Solutions](https://morrisonsaisolutions.ie/), Boyle, Co. Roscommon, Ireland.
