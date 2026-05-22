---
name: code-generation
description:
  Guide for generating Elasticsearch code during onboarding. Covers source verification via Docs MCP, the write
  confirmation protocol, client library references, bulk ingestion best practices, notebook output, and idiomatic code
  generation principles. Focused on Elasticsearch resource operations, not generic application code.
---

# Elasticsearch Code Generation

This reference applies to all code the agent generates during onboarding that interacts with Elasticsearch resources:
index creation, mapping configuration, ingestion, queries, pipelines, synonym sets, and API key management. It does
**not** cover generic application setup (frameworks, routing, project scaffolding) — the agent's default tools handle
that.

## Verify API Docs Before Generating

Before generating any Elasticsearch code, verify the API syntax against the developer's cluster version using the
**Elastic Docs MCP server**. If the Docs MCP is not connected, set it up — the agent cannot reliably generate
version-correct code without it.

Check whether the `elastic-docs` MCP server is available. If not, load [mcp-setup](../mcp-setup/mcp-setup.md) and follow
the Elastic Docs MCP Server section to configure it.

Use the Docs MCP to verify before generating:

- **Elasticsearch REST API syntax** — Endpoint paths, request body structure, required vs. optional fields. APIs change
  across versions; do not assume syntax from memory.
- **Client library methods** — Method signatures, connection patterns, and constructor arguments for the developer's
  chosen language.
- **Inference and ML APIs** — Model IDs, inference endpoint configuration, `semantic_text` field syntax. These evolve
  rapidly.
- **Ingest pipeline processors** — Available processors, their parameters, and version availability.

Key Docs MCP tools:

- `search_docs` — Search by topic (e.g., "bulk API Python client", "semantic_text field type")
- `get_document_by_url` — Fetch a specific doc page when you know the URL

## Client Library References

Generate code using the official Elasticsearch client for the developer's language. Use the Docs MCP to look up current
method signatures; do not rely on memorized APIs.

| Language              | Client docs                                                                                 |
| --------------------- | ------------------------------------------------------------------------------------------- |
| Python                | [Python client](https://www.elastic.co/docs/reference/elasticsearch/clients/python)         |
| JavaScript/TypeScript | [JavaScript client](https://www.elastic.co/docs/reference/elasticsearch/clients/javascript) |
| Java                  | [Java client](https://www.elastic.co/docs/reference/elasticsearch/clients/java)             |
| Go                    | [Go client](https://www.elastic.co/docs/reference/elasticsearch/clients/go)                 |
| .NET                  | [.NET client](https://www.elastic.co/docs/reference/elasticsearch/clients/dotnet)           |
| Ruby                  | [Ruby client](https://www.elastic.co/docs/reference/elasticsearch/clients/ruby)             |
| PHP                   | [PHP client](https://www.elastic.co/docs/reference/elasticsearch/clients/php)               |

For the full client overview: [Elasticsearch clients](https://www.elastic.co/docs/reference/elasticsearch-clients)

## Write Confirmation Protocol

Before executing any write operation against the cluster (creating an index, ingesting documents, configuring a
pipeline, creating a synonym set), follow this protocol:

**For initial ingest (Steps 1-3) — keep it light.** The auto-mapped index is temporary:
> I'll create an index called `products` and load your data. Go?

Wait for confirmation, then proceed. No need to show the full mapping JSON at this stage.

**For final mapping and structural changes (Step 6+) — show the full call:**

1. Use the Docs MCP to verify the correct API syntax for the developer's Elasticsearch version.
2. Show the developer the exact API call:
   > I'll create the index with this call:
   >
   > ```http
   > PUT /products-v1
   > { "mappings": { ... }, "aliases": { "products": {} } }
   > ```
   >
   > Want me to execute this, or would you prefer a code snippet in [their language] you can run yourself?
3. Wait for confirmation before executing. If they want a code snippet, generate it following the principles below.

## Bulk Ingestion Best Practices

Bulk ingestion is the first code the developer runs in the ingest-first flow. Get it right — a bad first experience
with data loading kills momentum.

### Fetch One Record First

Before bulk loading, **always fetch and display a single record** from the data source. Show it to the developer and
confirm the shape:

> Here's one record from your data:
> ```json
> { "title": "Running Shoes", "price": 89.99, "category": "footwear", "description": "..." }
> ```
> This has 4 fields — title, price, category, description. Does that look right, or is anything missing?

This prevents ingesting thousands of malformed documents.

### Automatic Batch Sizing

Size bulk batches based on document size, not a fixed count:

| Average Doc Size | Recommended Batch | Rationale |
| ---------------- | ----------------- | --------- |
| < 1 KB           | 1,000–5,000 docs  | Small docs — large batches are efficient |
| 1–10 KB          | 500–1,000 docs    | Standard sweet spot |
| 10–100 KB        | 100–500 docs      | Larger docs — keep request size under 100 MB |
| > 100 KB         | 50–100 docs       | Large documents — avoid request timeouts |

Include a comment in generated code explaining the batch size choice.

### Bulk Ingest Pattern

Every bulk ingest script should include:

1. **`refresh=false` during bulk operations** — Disable refresh during loading for throughput. Elasticsearch's default
   1-second refresh interval creates overhead during bulk loads.
2. **Progress output** — Print progress every N documents so the developer knows it's working:
   `Indexed 500/2,847 documents...`
3. **Error handling for partial failures** — The Bulk API can partially succeed. Check `errors: true` in the response
   and report which documents failed and why.
4. **Force merge after completion** — For initial data loads, run a force merge to optimize segment count:
   `POST /index-name/_forcemerge?max_num_segments=1`
5. **Final refresh** — After all bulk operations complete, trigger a refresh:
   `POST /index-name/_refresh`

### Example Bulk Pattern (Python)

```python
from elasticsearch import Elasticsearch, helpers

es = Elasticsearch(cloud_id="...", api_key="...")

def bulk_ingest(documents, index_name, batch_size=500):
    actions = [
        {"_index": index_name, "_source": doc}
        for doc in documents
    ]

    success_count = 0
    error_count = 0

    for ok, result in helpers.streaming_bulk(
        es, actions, chunk_size=batch_size, refresh=False
    ):
        if ok:
            success_count += 1
        else:
            error_count += 1

        if (success_count + error_count) % 500 == 0:
            print(f"Progress: {success_count + error_count}/{len(documents)}")

    es.indices.refresh(index=index_name)
    print(f"Done. {success_count} indexed, {error_count} errors.")

    if success_count > 5000:
        es.indices.forcemerge(index=index_name, max_num_segments=1)
```

Adapt this pattern to the developer's language and client library.

## Notebook Output Option

For Python users doing multi-step work (ingestion + queries + validation), **produce a Jupyter notebook at the end**
as the persistent learning artifact. The chat is ephemeral — the notebook stays.

**When to create it:** After Step 7 (Test and Validate), once the full flow is working. Generate the complete notebook
with all steps in order — connection, ingestion, verification, search queries, results.

**Announce and open it:**
> "Everything's working. I've saved the full flow as `elasticsearch-product-search.ipynb` — opening it now. You can
> re-run any cell independently or share it with your team."

When generating a notebook:

- **One cell per logical step** — connection, ingestion, verification, search query, results inspection
- **Markdown cells between code cells** — brief explanation of what each step does and why
- **Output cells preserved** — so the developer can see results without re-running
- Name it descriptively (e.g., `elasticsearch-product-search.ipynb`)

For non-Python languages, generate a well-commented script file instead. Don't ask about format — just produce the
notebook (Python) or script (other languages) as the default artifact.

## Code Generation Principles

### Explain the API pattern, then implement it

When generating Elasticsearch code, briefly explain the language-agnostic API pattern before showing the
language-specific implementation. The developer should understand the underlying REST operation so they can adapt it to
any client or use `curl`/Dev Tools directly. Keep the explanation to one or two sentences — don't lecture.

### Generate focused, minimal code

Each snippet should do one thing well. Avoid combining unrelated operations into a single block. If the developer needs
index creation, ingestion, and a search endpoint, generate them as separate, clearly labeled snippets — not a monolithic
script.

### Write idiomatic code for the developer's language

Use the conventions of the developer's chosen language and its Elasticsearch client:

- Python — `elasticsearch-py`, async patterns where appropriate, context managers
- JavaScript/TypeScript — `@elastic/elasticsearch`, promises/async-await, proper error types
- Java — `elasticsearch-java`, builder patterns, typed responses
- Go — `go-elasticsearch`, idiomatic error handling

Do not transliterate Python into another language. Look up the client's actual API surface via the Docs MCP.

### Connection setup

Use the Elasticsearch URL + `api_key` for connection. Include self-managed alternatives in a comment.

When generated code includes a connection block, tell the developer where to find their credentials:

- **Elasticsearch URL** — In Kibana: help icon (?) → **Connection details**. Also at <https://cloud.elastic.co> →
  deployment overview.
- **API key** — In Kibana: **Management → Security → API keys → Create API key**. Copy the **Encoded** value.
- **Self-managed** — Use `hosts=["https://your-host:9200"]` with `api_key` or `basic_auth`.

The developer already has a cluster — never suggest signing up.

### Use versioned index names with aliases

Create indices with a versioned name (e.g., `products-v1`) and an alias (`products`). All queries and writes go through
the alias. This enables zero-downtime reindexing when mappings change.

### Bulk operations for ingestion

Use the Bulk API for any multi-document write. Single-document indexing is acceptable only for one-off examples. Follow
the Bulk Ingestion Best Practices section above.

### Error handling

Include error handling relevant to the Elasticsearch operation: bulk API partial failures, index-not-found, version
conflicts, timeouts. Don't add generic try/catch boilerplate unrelated to the Elasticsearch interaction.
