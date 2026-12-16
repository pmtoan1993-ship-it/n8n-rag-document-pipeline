# n8n RAG Document Pipeline (Table-Safe Markdown & JSON Chunks)

Ready-to-import **n8n workflow JSON** and **MCP configuration** for converting **PDF, DOCX, XLSX, PPTX, and HTML** files into **clean GFM Markdown + table-safe RAG chunks** (`page`, `headingPath`, `table_id`, `row_range` metadata) ready for **Qdrant, Pinecone, Supabase, or Weaviate**.

> **Disclosure:** I built the underlying Apify Actor ([`toanpham1993/doc-to-rag-markdown-chunker`](https://apify.com/toanpham1993/doc-to-rag-markdown-chunker)) used in this template. The workflow JSON, MCP config, and sample outputs in this repository are MIT-licensed and free to reuse or adapt to any parser endpoint.

## Why Table-Safe Chunking Matters in RAG

Standard recursive character splitters break Markdown tables mid-row, separating data values from their column headers and causing LLM retrieval hallucinations.

This pipeline keeps **GFM tables and fenced code blocks intact** inside token-sized chunks (`chunkSize`, `chunkOverlap`) while attaching `page`, `headingPath`, and `source` metadata to every chunk. Starting in **v1.1.0**, oversized tables exceeding `chunkSize` automatically split on **row boundaries** with repeated headers, escaped literal `|` pipes, and `table_id` / `row_range` provenance metadata (100% backward-compatible with the included n8n workflow).

### Pipeline Architecture

```text
Webhook (POST { fileUrl })
  └─▶ Apify HTTP Request (outputMode: "per_chunk", extractTables: true)
        └─▶ Flat JSON Rows (1 row = 1 chunk with text + page + headingPath + optional table_id/row_range)
              └─▶ Map for Vector Store (Qdrant / Pinecone / Supabase)
```

## Quick Start (n8n)

1. Download [`n8n-rag-workflow.json`](./n8n-rag-workflow.json).
2. In n8n, open **Workflows → Import from File** and select `n8n-rag-workflow.json`.
3. Add your `APIFY_TOKEN` environment variable (or replace `={{ $env.APIFY_TOKEN }}` in the HTTP Request node).
4. Activate the workflow and send a test `POST` request to the Webhook URL:

```bash
curl -X POST https://your-n8n-instance/webhook/ingest-document \
  -H "Content-Type: application/json" \
  -d '{"fileUrl": "https://arxiv.org/pdf/1706.03762.pdf"}'
```

5. Connect the final `Map Chunk for Vector Store` node directly to your preferred Embeddings + Vector Store node.

## Quick Start (MCP for Claude Desktop / Cursor)

Copy [`mcp/claude_desktop_config.json`](./mcp/claude_desktop_config.json) into your MCP client config so your AI agent can parse and chunk public documents on demand:

```json
{
  "mcpServers": {
    "apify-doc-to-rag": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "toanpham1993/doc-to-rag-markdown-chunker"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

## Sample Input & Output (Table-Safe Proof)

See [`samples/sample-output-per-chunk.json`](./samples/sample-output-per-chunk.json) for a real `per_chunk` JSON output where a financial GFM table stays intact inside a single chunk with `headingPath` and `page` metadata preserved.

## Changelog

### v1.1.0 (2026-12-16)
- **Row-Boundary Oversized Table Splitting:** Tables exceeding `chunkSize` split strictly on row boundaries with the normalized GFM header + separator repeated in every fragment.
- **Table Provenance Metadata:** Table chunks emit optional `table_id` and 1-based `row_range` (`[startRow, endRow]`) fields while keeping all 12 v1.0 `per_chunk` fields unchanged.
- **No Cross-Table Mixing & Pipe Escaping:** Consecutive tables never mix into the same chunk, and literal `|` pipes in HTML/DOCX cells are escaped to `\|`.

## Measured Reference Performance (Apify Cloud, 512 MB RAM)

- `sample.pdf` (1 page): **3.53s**, **72.4 MB** peak RAM
- ArXiv `1706.03762.pdf` (15 pages, `per_chunk`): **4.52s**, **100.8 MB** peak RAM
- 2 HTML URLs: **12.25s**, **78.7 MB** peak RAM

**Limits:** Up to **25 MB/file** and **100 pages/run**; text-based PDFs only (no OCR in v1.0/v1.1).

**Actor Page:** https://apify.com/toanpham1993/doc-to-rag-markdown-chunker
