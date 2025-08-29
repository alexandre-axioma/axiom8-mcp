# Local-Only MCP Variant

This variant removes all n8n management and execution tools (`n8n_*`) and exposes only the documentation, search, template, and validation tools. It is ideal when you do not want or cannot connect to a running n8n instance, and just need local knowledge + validation.

## What Changed

- MCP server no longer lists or routes any `n8n_*` tools.
- A dedicated Dockerfile builds a clean local-only image: `Dockerfile.local-only`.
- A dual-compose file lets you run the full and local-only images side-by-side.

## Tools: Included vs Removed

- Included (22):
  - Search & Docs: `tools_documentation`, `list_nodes`, `search_nodes`, `list_ai_tools`, `get_node_essentials`, `get_node_info`, `get_node_documentation`, `search_node_properties`, `get_database_statistics`
  - Templates: `list_node_templates`, `get_template`, `search_templates`, `get_templates_for_task`, `list_tasks`, `get_node_for_task`
  - Validation: `validate_node_minimal`, `validate_node_operation`, `get_property_dependencies`, `validate_workflow`, `validate_workflow_connections`, `validate_workflow_expressions`
- Removed (17):
  - Workflow: `n8n_create_workflow`, `n8n_get_workflow`, `n8n_get_workflow_details`, `n8n_get_workflow_structure`, `n8n_get_workflow_minimal`, `n8n_update_full_workflow`, `n8n_update_partial_workflow`, `n8n_delete_workflow`, `n8n_list_workflows`, `n8n_validate_workflow`
  - Executions: `n8n_trigger_webhook_workflow`, `n8n_get_execution`, `n8n_list_executions`, `n8n_delete_execution`
  - System: `n8n_health_check`, `n8n_list_available_tools`, `n8n_diagnostic`

## Build Images

```bash
# Full image (with n8n_* tools; they appear only if N8N_API_URL/N8N_API_KEY are set)
docker build -t axiom8-mcp:full -f Dockerfile .

# Local-only image (no n8n_* tools at all)
docker build -t axiom8-mcp:local-only -f Dockerfile.local-only .
```

## Run Side-by-Side

```bash
export AXIOM8_OLD_IMAGE=axiom8-mcp:full
export OLD_AUTH_TOKEN=old-secret
export NEW_AUTH_TOKEN=new-secret
# Optional: set OPENAI_API_KEY / COHERE_API_KEY for semantic search

docker compose -f docker-compose.dual.yml up -d
```

- Old (full): `http://localhost:3000/mcp` (Bearer `old-secret`)
- New (local-only): `http://localhost:3001/mcp` (Bearer `new-secret`)

## Claude Registration (stdio)

- Local-only:
```bash
claude mcp add-json axiom8-mcp-local '{
  "command": "docker",
  "args": [
    "run","-i","--rm",
    "-e","MCP_MODE=stdio",
    "-e","ENABLE_SEMANTIC_SEARCH=true",
    "-e","OPENAI_API_KEY=your-key-here",
    "-e","COHERE_API_KEY=your-key-here",
    "axiom8-mcp:local-only"
  ]
}'
```

- Full (only shows `n8n_*` if you set N8N_API_*):
```bash
claude mcp add-json axiom8-mcp-full '{
  "command": "docker",
  "args": [
    "run","-i","--rm",
    "-e","MCP_MODE=stdio",
    "-e","ENABLE_SEMANTIC_SEARCH=true",
    "-e","OPENAI_API_KEY=your-key-here",
    "-e","COHERE_API_KEY=your-key-here",
    "-e","N8N_API_URL=https://your-n8n.example.com",
    "-e","N8N_API_KEY=your-n8n-api-key",
    "axiom8-mcp:full"
  ]
}'
```

## Developer Notes

- Branch: `feat/local-only-mcp`
- Key change: `src/mcp/server.ts` no longer imports or registers `tools-n8n-manager` and their handlers; tool list and routing are local-only.
- Docker: `Dockerfile.local-only` mirrors the existing image build but uses the updated server that excludes management tools.

