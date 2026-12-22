# AI-Assistant — Claude Code instructions

This public repository holds the plugin and the directory listings of the Gastro Cockpit AI assistant. The MCP
server itself lives in the private app repository (`backend/apps/assistant/`, overview in `docs/MCP_SERVER.md`
there) and runs at `https://mcp.gastro-cockpit.de/mcp`. Nothing here is server code.

## Layout

| Path                                    | What                                                                                                                                                          |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `plugin/`                               | The plugin folder: what both directories ship, and the only folder Claude's directory scans                                                                   |
| `plugin/.claude-plugin/plugin.json`     | Plugin manifest for Claude                                                                                                                                    |
| `plugin/.mcp.json`                      | The one remote MCP server the plugin connects, for Claude                                                                                                     |
| `plugin/plugin.json`, `plugin/mcp.json` | The same plugin and server for ChatGPT (Agent Plugins format), with the listing, review cases, countries and German translation under `extensions.com.openai` |
| `plugin/skills/<name>/SKILL.md`         | One folder per skill; the folder name equals the skill's `name`                                                                                               |
| `plugin/README.md`, `plugin/LICENSE`    | Both directories require them; the README is the listing text of the Claude plugin                                                                            |
| `README.md`                             | The repository README on GitHub; it points to `plugin/README.md`, and its License section repeats the one there; change both                                  |
| `LICENSE`                               | A copy of `plugin/LICENSE` for the rest of the repository, at the root where GitHub shows it; change both                                                     |
| `icon.png`                              | The app icon, 1024 px; outside `plugin/`, where Claude's directory refuses images; the OpenAI ZIP adds it, `server.json` links it on `main`                   |
| `listings/`                             | What we enter in the Claude and ChatGPT portals, English with a German version                                                                                |
| `server.json`                           | The entry `de.gastro-cockpit/mcp` in the official MCP Registry                                                                                                |
| `.github/workflows/publish-mcp.yml`     | Publishes `server.json` to the registry when a `v*` tag is pushed                                                                                             |
| `.oxfmtrc.json`                         | The oxfmt config; it keeps a format config outside the repository from applying                                                                               |
| `.github/workflows/lint.yml`            | Runs the checks below on every push to `main` and every pull request                                                                                          |

## Rules

- **Public repository.** No credentials, tokens, reviewer passwords or customer data, ever. Reviewer access goes
  into the portals' secure forms only.
- **`name` in both plugin manifests is permanent** (`gastro-cockpit`): people install the plugin by it. Raise
  `version` on every release.
- **Two manifests, one plugin.** The root `plugin.json` repeats the root fields of `.claude-plugin/plugin.json`
  (`name`, `version`, `description`, `author`, …), and `mcp.json` repeats the server of `.mcp.json`: change both.
  OpenAI reads only the root pair, Claude only the other. The listing links differ by place: Claude's directory reads
  `documentationUrl`, `supportUrl`, `privacyPolicyUrl` and `termsOfServiceUrl` from `.claude-plugin/plugin.json`,
  OpenAI the URLs in `extensions.com.openai.interface`.
- **One version, one tag.** `server.json` and both plugin manifests carry the same `version`; `lint.yml` checks it.
  Pushing the tag `v<version>` publishes it to the MCP Registry; the workflow refuses a tag that differs from any of
  the three, and the registry never takes a version twice. A published version keeps its icon URL, so moving the
  icon breaks it there until the next tag publishes the new path.
- **Registry key.** The registry trusts the Ed25519 key in the `v=MCPv1` TXT record on the apex of
  `gastro-cockpit.de` (`configs/gastro-cockpit-de.zone` in the Documentation repository). Its private half is
  `MCP_PRIVATE_KEY` in the `mcp-registry` environment, which admits `v*` tags only; it can publish every server
  under `de.gastro-cockpit`. To rotate it, replace the TXT record (the registry tries a stale record first and
  fails) and the secret. Take the 64 hex characters with
  `openssl pkey -in key.pem -outform DER | tail -c 32 | xxd -p -c 64`: the `grep -A3 priv:` line of the registry
  docs also catches `pub` when OpenSSL prints 16 bytes per line.
- **Skills only.** No commands, agents, hooks or `bin/`: OpenAI drops commands and agents, refuses hooks, and a
  top-level `bin/` stops claude.ai from installing the plugin.
- **Only Markdown, text, JSON and YAML in `plugin/`.** Claude's directory scans only that folder and refuses a
  version from an organization it has not verified when a file there is of another type, starts with `#!`, is a
  package manager config such as `pnpm-workspace.yaml`, is a `CLAUDE.md` or `AGENTS.md`, or is not UTF-8. It also
  refuses an image or a font that the live version does not carry, since its check cannot read them; the live
  version (1.0.2) carries none, so no image may go in. It holds a version for a reviewer when a file there downloads code or
  reads a secret. Everything the plugin does not ship, this file and the workflows included, stays outside
  `plugin/`.
- **Provider-neutral skills.** Never name Claude or ChatGPT in a skill; write "the person" for the user. The text
  instructs the model in English and keeps the German example phrases in the `description`, because those are
  what the model matches against.
- **Skills restate the server's prompts** (`PROMPTS` in the app's `backend/apps/assistant/mcp/instructions.py`,
  which points back here). Change both together. A skill names only tools the server registers and carries no
  business rule of its own (hours, limits, eligibility): the backend decides those, the skill only orders the
  steps.
- **Listing limits:** Claude one-liner ≤ 200 and description ≤ 2,000 characters; ChatGPT `displayName` and
  `shortDescription` ≤ 30, `longDescription` ≤ 4,000, starter prompts ≤ 128, exactly five positive and three
  negative review cases. Count before you change a text.
- **The README** needs at least 40 words outside code blocks and says what the plugin does, how to use it and
  what data it sends. "What it can do in your name" names everything the server's write tools send, publish,
  delete or change; Claude's directory refuses a version without it. The tools are in the app's
  `backend/apps/assistant/tools/`, whose `registry.py` points back here.
- **Facts come from the app repository,** not from memory: who may connect (`connectable_location_q`), what the
  assistant never sees (the data policy in `backend/apps/assistant/tools/registry.py`), and the privacy policy at
  <https://gastro-cockpit.de/datenschutz-app/> (section 13).

## Checks

- `lint.yml` must pass. Run its steps locally before a commit:
  - `pnpm dlx oxfmt@0.74.0 --check .` checks Markdown, JSON and YAML; without `--check` it fixes the format. Keep
    the version the same as in `lint.yml`: another version rewrites files that CI then rejects.
  - `claude plugin validate plugin` must print `✔ Validation passed`.
  - The version check at the end of `lint.yml`.
- The OpenAI upload is a ZIP of `plugin.json`, `mcp.json`, `skills/`, `README.md` and `LICENSE` of `plugin/` and of
  the root `icon.png`, from the last commit, at the root of the ZIP; uncommitted changes stay out:

  ```sh
  mkdir -p dist && git show HEAD:icon.png > dist/icon.png && git archive --format=zip --add-file=dist/icon.png \
    -o "dist/gastro-cockpit-$(jq -r .version plugin/plugin.json).zip" \
    HEAD:plugin plugin.json mcp.json skills README.md LICENSE
  ```

## Commits

Conventional Commits with a sentence-case subject (`docs: Add …`, `feat: …`), no co-author lines. Never push
without being asked.
