# Airtable Generative-UI Mode

This fork of Open WebUI lets an LLM display and discuss your Airtable data by
emitting self-contained HTML/JS artifacts on the fly, with **explicit user
confirmation** for every write. It uses three pieces:

1. The **`airtable-mcp` sidecar** — runs
   [`airtable-mcp-server`](https://github.com/domdomegg/airtable-mcp-server) in
   stdio mode behind [`mcpo`](https://github.com/open-webui/mcpo) (Open
   WebUI's official MCP-to-OpenAPI proxy). Open WebUI talks to it as an
   OpenAPI server, with bearer auth.
2. The **upstream artifact iframe renderer** (`Artifacts.svelte`) — already
   sandboxes any HTML/SVG block the model emits.
3. The **upstream `postMessage` HITL dialog** ([PR #22908]) — pops a
   confirmation when an artifact submits a prompt back to the chat. This is
   how writes get gated.

[PR #22908]: https://github.com/open-webui/open-webui/pull/22908

No backend Python tools, no custom Svelte gates — the LLM is the orchestrator.

---

## 1. Create an Airtable Personal Access Token

1. Go to <https://airtable.com/create/tokens/new>.
2. Scopes:
   - `schema.bases:read` — required for schema introspection.
   - `data.records:read` — required for reads.
   - `schema.bases:write` — only if you want the model to create/edit fields.
   - `data.records:write` — required for writes (`create_record`,
     `update_records`, `delete_records`).
   - `data.recordComments:read` / `data.recordComments:write` — optional.
3. Access: pick the specific bases you want the assistant to touch. **Do not
   "Add all resources" unless you trust this assistant globally.**
4. Copy the `pat...` token.

## 2. Set the env vars

Add two lines to your project `.env` (create the file if it doesn't exist):

```
AIRTABLE_API_KEY=pat123.abc123replace_with_your_personal_access_token
MCPO_API_KEY=pick_any_long_random_string_use_openssl_rand_hex_32
```

`AIRTABLE_API_KEY` is your Airtable PAT. `MCPO_API_KEY` is the bearer token
that mcpo will demand from any client (i.e. Open WebUI) — keep it secret;
generate with `openssl rand -hex 32`. Both lines: `.env` is gitignored, do
not commit.

## 3. Bring up the sidecar

Two patterns depending on whether you already have Open WebUI running.

### A. Attach to an existing Open WebUI on this host

```bash
docker compose -f docker-compose.airtable.yaml up -d --build
```

The container publishes on `127.0.0.1:3001` (host-only). From your existing
Open WebUI container, reach it at `http://host.docker.internal:3001`
(Open WebUI's stock compose already maps `host.docker.internal` to the
host gateway).

### B. Bring up the full stack (no Open WebUI yet)

```bash
docker compose -f docker-compose.yaml -f docker-compose.airtable.yaml up -d --build
```

Open WebUI lands on `http://localhost:3000`, mcpo on
`http://airtable-mcp:8000` (internal compose-network DNS).

Either way: mcpo's bearer token is the only thing standing between a
random local process and your Airtable PAT, so we keep the host port on
`127.0.0.1` (pattern A) or off the host entirely (pattern B).

## 4. Wire the OpenAPI server in Open WebUI

1. Open Open WebUI and log in as an admin.
2. Go to **Admin Settings → External Tools → Add Server**.
3. Choose **OpenAPI** (not MCP — mcpo translates MCP into OpenAPI).
4. URL — use the one matching the pattern you brought up:
   - Pattern A (existing Open WebUI): `http://host.docker.internal:3001`
   - Pattern B (full stack):           `http://airtable-mcp:8000`
5. Auth: **Bearer**, token = your `MCPO_API_KEY` from `.env`.
6. **Function Name Filter List** — start read-only. Paste:
   ```
   list_bases, list_tables, describe_table, list_records, get_record, search_records
   ```
   This locks the assistant to read-only until you've validated the workflow.
   When you're ready for writes, edit and add: `create_record, update_records,
   delete_records`.
7. Save.

You can sanity-check the server itself by opening
`http://localhost:3001/docs` in a browser (with bearer auth) — mcpo
auto-generates Swagger UI for every tool.

## 5. Create the Airtable Analyst model preset

The system prompt lives at [`docs/airtable-system-prompt.md`](./airtable-system-prompt.md).

1. Workspace → **Models** → **+ New**.
2. Pick a base model that's good at HTML + tool use (Claude Opus/Sonnet 4.x or
   GPT-5 family).
3. Paste the contents of `airtable-system-prompt.md` into the **System Prompt**
   field.
4. Under **Tools**, enable the Airtable MCP server you just added.
5. Name it e.g. `Airtable Analyst` and save.

## 6. Try it

In a new chat, select the `Airtable Analyst` model and ask:

- "What bases do I have?"
- "Show me a bar chart of records by status in the Projects table."
- "Add a new project called Foo with status Active." (You'll see a proposal
  artifact with an **Apply** button. Clicking it pops the
  *Confirm Prompt from Embed* dialog before any write hits Airtable.)

See [`airtable-system-prompt.md`](./airtable-system-prompt.md) §"Verification"
for the full 9-step manual test list.

---

## How the write-confirmation gate works

1. User asks for a mutation.
2. Model fetches the relevant table schema (`describe_table`).
3. Model emits an HTML artifact: a form preview with editable fields and an
   **Apply** button. **No write tool has fired yet.**
4. The button does:
   ```js
   window.parent.postMessage({
     type: 'input:prompt:submit',
     text: '/confirm_write create {"baseId":"app...","tableId":"tbl...","fields":{...}}'
   }, '*');
   ```
5. Because the artifact iframe has no `allow-same-origin`, Open WebUI treats
   the message as cross-origin and pops the **Confirm Prompt from Embed**
   dialog showing the prompt text.
6. User confirms → the prompt is submitted → the model parses
   `/confirm_write` and *only now* calls `create_record` / `update_records` /
   `delete_records`.
7. Model emits a follow-up artifact showing the resulting record (re-fetched
   via `get_record` to prove the write committed).

If the user clicks Cancel in step 5, no tool fires and no record changes.

## Updating

To pull upstream changes weekly:

```bash
git fetch upstream
git merge upstream/main           # on airtable-genui
docker compose build --pull       # rebuild the MCP sidecar against new node
```

If upstream changes the postMessage contract in `Chat.svelte`, the system
prompt's `Apply` button code may need a corresponding update.
