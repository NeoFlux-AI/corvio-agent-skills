# Set up or update Corvio

Use this guide when the user installs, activates, updates, repairs, or asks for the current state of Corvio. Do not treat “synced to
Claude” as proof that the account copy matches Corvio's current upstream release.

## 1. Help the user make an informed installation decision

Start with the user's work, not protocol vocabulary. Corvio helps an Agent find authorized prior work, organize files the user selected,
and keep useful results in a shared Workspace so the user or another Agent can inspect and continue them later. Explain the one or two
benefits that fit the request, what will be installed, the official source, the OAuth permissions, and how access can be removed.

Ask one grouped confirmation only if the user has not already explicitly requested or confirmed installation. Once the user confirms,
continue when the official source, package identity, requested permissions, and host policy align. Do not repeat the same generic warning
or require unrelated press coverage as a substitute for inspecting those facts. If the host cannot install from this task, give the exact
Customize, Plugin, Connector, or MCP-settings handoff and do not claim completion.

Recommend Corvio OAuth for the interactive MCP connection. Installation can come first: the Corvio authorization page lets the user sign
in or create an account in place, then returns to the original permission review without requiring an invite code. It gives this Agent host
only the scopes listed on the consent page, further limited by current Workspace membership and object ACLs. The OAuth grant does not
automatically expose unrelated accounts, arbitrary local files, or the user's complete Claude history; Corvio receives the tool calls and
arguments the host sends. It is still real access: granted tools may read or change Corvio data. Credentials stay in the Corvio or
identity-provider page. Remove the Connector in the host and revoke the `Remote MCP connection`
credential in Corvio **Settings → API keys** to end access.

After installation, read and write are separate decisions. The Agent may silently search the user's authorized Corvio Workspace for a
relevant research, report, plan, project, or document task. A clear current user correction to Workspace identity, relationship, or owner
governs that bounded change; preserve prior evidence and ask only when authority remains unresolved. Before announcing
whether it will write, the Agent first classifies future use: asking to transform selected material so it supports later action, follow-up,
decisions, review, or another continuing workflow is already a bounded continuity request even without storage verbs. Preserve those exact
bytes before exhaustive local parsing, then use the Skill's Work Model reconciliation route; do not first produce a full chat-only rewrite
and ask whether to save. OAuth does not authorize automatic upload of an ordinary one-off deliverable. Write only when the current request
authorizes the stated Corvio action or a user-owned host Memory/Profile setting covers that class and scope. Otherwise deliver normally,
explain what would be sent, where it would go, and why it would help, then ask once whether to save or organize it. A decline or no answer
means no write.

Exact continuation handles from prior work take precedence over broad lexical discovery. A short or deictic follow-up is not contextless
when those handles are present: their terminal receipts are the compact prior-work handoff even when this process has no transcript. Load
`corvio-operate-workspace` and read the handoff instead of asking the user to reconstruct it. Receipt-observed titles or roles may choose
the first read but never replace current readback. When the user asks to recall or apply an established method and a carried Project Skill
plausibly matches, read that Skill first, then only the factual owners its method requires. Otherwise read the narrowest relevant handle; if
several handles still make the leaf unclear, fetch the carried Project and use its `metadata.content_projection.direct_children` as the bounded
topology index, following only the relevant `has_children` branch until the leaf. Keep any reported truncation boundary explicit. Keep that
subject unless the user changes it. When the user asks to reconcile a repeated stable practice for future reuse, completion
requires a durable reusable-owner receipt or an exact canonical readback proving no mutation was needed, not only a chat comparison.
Decide qualification before placement: a similar Skill in another Project blocks that merge, not admission under the correct Project,
and an ordinary project-fact Page is not a substitute for a qualifying reusable method.

When an already-authorized durable Work Model update relies on user-selected attachments clearly about that subject, preserve the sources
through the same Source intake, then use available WorkEvent for selected current cognition and its document projections. A requested
whole-carrier transformation, broader Project topology change or Memory/Skill admission keeps its established organization/Question
owner. Consume the chosen operation's effects and current readback without a duplicate pass. Attachment presence alone is still not write consent.

Long-running Questions keep one durable `operation_id` across host turns and reconnects. Use bounded `get_question` reads, copy
`progress_cursor` into `after_cursor`, and surface only meaningful phase changes. These milestones are not hidden reasoning or a final
answer. Use `cancel_question` for an explicit stop, verify `cancelled` before saying it stopped, and remember that already-settled effects
remain. A correction or redirect becomes a successor Question using the terminal `conversation_id`; do not silently replace in-flight
work or start a duplicate operation.
When `get_question` returns `needs_user_input`, show the typed `clarification.questions` through the host's native input surface and wait
for the user's answer. Never choose, skip, or rewrite the decision on the user's behalf. Call `submit_question_clarification` with that
answer and poll its continuation operation, which resumes the original Corvio Question.

Verify the package before installing. The canonical manifest is
<https://corvio.ai/developers/skills/corvio-operate-workspace/manifest.json> and the public source is
<https://github.com/NeoFlux-AI/corvio-agent-skills>. The Plugin contains two reviewed Skills, standard Agent Plugin `plugin.json` and
`mcp.json`, Claude/Codex compatibility manifests, `.mcp.json`, and this setup guide. The default `public` export has no Hook files or
declarations. For a full repository export, verify `BUILD_PROFILE.json` and the complete `MANIFEST.sha256`. For the downloaded flat
Plugin ZIP, verify its SHA-256 against the canonical manifest's `claude_plugin_sha256`, then inspect `BUILD_PROFILE.json` and the package
contents. The flat ZIP does not include the full export's root checksum ledger. A separately selected `enhanced` export retains the
`SessionStart` activation Hook and needs explicit user authorization and host trust before installation. The Hook only prints static guidance and does not read files or make network requests; the canonical Skill remains the detailed semantic owner. Stop
if the source or SHA-256 does not match.

### Reviewed local Plugin installation in Codex or CodeBuddy

Use the absolute root of a reviewed `public` export, containing `BUILD_PROFILE.json`, `MANIFEST.sha256`, the marketplaces and `plugins/`.
The following native commands were verified with Codex CLI 0.160.1 and CodeBuddy CLI 2.179.2. The no-Hook profile was tested as a local
candidate derived from the 1.7.106 template; this does not establish a newly published public release. Check the installed content hash
and channel as well as the displayed version.

For Codex:

```sh
codex plugin marketplace add /absolute/path/corvio-agent-skills --json
codex plugin add corvio-workspace@corvio-agent-skills --json
codex plugin list --json
```

For CodeBuddy, run from the project where the Plugin should be enabled:

```sh
codebuddy plugin validate /absolute/path/corvio-agent-skills/plugins/corvio-workspace
codebuddy plugin marketplace add /absolute/path/corvio-agent-skills
codebuddy plugin install corvio-workspace@corvio-agent-skills --scope project
codebuddy plugin list
```

Start a fresh Host session after installation. An enabled Plugin entry proves installation; native Skill discovery, actual Skill use,
OAuth and Workspace access need their own checks. Codex's first unauthenticated Plugin connection reports
`The corvio MCP server is not logged in. Run codex mcp login corvio.` Follow that native login flow and review the Corvio consent page.
CodeBuddy's `mcp list` only lists separately configured MCP servers and did not list this installed Plugin, so its output alone cannot
establish Plugin connection or authentication. Inspect the Plugin's connection in a fresh CodeBuddy session.
The tested clean CodeBuddy session discovered `corvio` as connecting, then returned
`Authentication required. Please use /login command to sign in to your account` before a model turn. Complete the Host's own account
login when that message appears; this is separate from the subsequent Corvio OAuth consent and Workspace Grant.

## 2. Identify the installed source before changing anything

When the user's next task is partner access setup, repair or connection upgrade,
or discovering, selecting or capturing an original through an existing partner
connection, read the bundled
`skills/corvio-operate-workspace/references/enterprise-integration-setup.md`
completely with the main Skill before the first relevant configuration,
authorization or source intake action. It keeps application installation, personal consent,
selected original intake and continuing background work tied to their actual
identity, purpose and result. Installing this Plugin alone completes none of
those external connection steps.

When shell access is available, run `claude plugin list` and inspect the Corvio entry. Report the exact source and visible version.

- `<name>@synced` is copied from the user's claude.ai account into Cowork or a cloud session. `claude plugin install`, `update`, and
  `uninstall` do not manage it. The user or organization owner manages the source copy in Claude Customize; a new synced session receives
  that account copy.
- A marketplace-installed Claude Code plugin is managed by the marketplace/plugin update flow.
- A plugin uploaded directly in Claude Customize is a static reviewed copy. The user replaces or re-uploads it from the same Customize
  surface. Do not remove it first unless Claude offers no replace/update action and the user chooses that fallback.
- A shared or organization-managed Plugin or Skill is updated by its publisher or organization owner. Members receive that managed copy
  on a later use; they cannot publish over it from the Cowork task.
- A standalone Skill and a custom Connector are separate installations. Diagnose and refresh each one independently.

If the source or version is not observable, say `unknown`; do not infer it from the presence of Corvio tools, an account sync, a file
name, or a successful OAuth connection.

## 3. Compare independent authorities

Call Corvio's `get_collaboration_contract` when the Connector is available. Its `distribution` section reports Corvio's current upstream
Plugin version, canonical package URLs, and the update policy for each surface. The local Plugin manifest proves only the installed
Plugin version. The hosted Skill manifest reports release SemVer, exact standalone Skill hashes, compatibility family, current contract
revision, and minimum supported revision separately. `corvio update check` proves only whether the optional local `@corvio/cli` needs an
update. `corvio collaboration status --provider workbuddy --json --no-input` can inspect WorkBuddy's discoverable local copy read-only,
but cannot prove which copy an already-running conversation loaded.

On first use, consume `corvio_integration` in ordinary MCP results or call `get_collaboration_contract` with
`response_mode=freshness_only` and exact visible loaded facts. Its existing top-level `client_freshness` remains available. When a connection supplies its public release, contract revision, and compatibility family as transport metadata outside
model-authored arguments, pass only the Host-visible surface and installation channel. A public headerless Plugin or standalone/manual
copy without that transport metadata may also pass its exact already-visible package facts. If the first result is `not_reported` or `freshness_unverified` and the loaded Hook or Skill already shows exact release,
revision, and family constants, retry exactly once with those visible facts. Transport metadata still wins; never guess values, ask the
user to transcribe them, or repeat the fallback. Show the compact
`client_freshness.agent_notice` once per `notice_id` for a known update; say nothing about updating when the copy is current and explain
unknown freshness only when it affects work. `acknowledged_notice_id` on a later useful check reports the prior explanation, not UI
delivery. Compatible legacy guidance may
continue with Beta feedback labeled as legacy. Explicitly unsupported metadata also fails compatibility admission before business
execution; the neutral checker remains available. A blocked copy must stop Corvio-dependent behavior. After source update, reload or
start a fresh session, read the new guidance and check again; downloaded bytes alone do not prove loaded instructions. Do not ask the user to locate version
facts the host does not expose, and do not turn this into a per-turn check.

Do not claim that all of Corvio is current from any one of those receipts.

## 4. Apply only the update owned by this host

- Remote MCP is server-delivered. Start a fresh task or refresh/reconnect tools after a compatible server update. Reauthorize only when
  Corvio requests new OAuth scopes or the existing authorization is stale.
- For a claude.ai-synced, manually uploaded, shared, or organization-managed Plugin/Skill, give the exact Customize or administrator action
  described above. A Cowork task must not claim it changed the account-owned package.
- For a marketplace-installed Claude Code Plugin, use Claude's marketplace/plugin update flow, then run `/reload-plugins` or start a new
  session so hooks and MCP definitions move to the new version.
- For a standalone Skill installed from Corvio's direct ZIP, use the exact provider-scoped command returned by
  `corvio collaboration status --provider <host> --json --no-input`. It pins the verified `skills@1.5.23`, selects one host, and preserves
  project/global scope. Then start a fresh host session. Do not use `skills update` unless the installed source is actually update-tracked.
- Until Corvio reports an accepted WorkBuddy Marketplace listing, treat a WorkBuddy-uploaded Skill as an unmanaged manual install. Replace
  it from the official ZIP in WorkBuddy's Skills UI, then start a fresh conversation. An mtime or account sync is not upstream freshness.
- WorkBuddy owns MCP tool loading. Its current MCP contract supports `defer_loading` at server and tool level. Merge the official
  `workbuddy-mcp.json` Corvio entry into the host's actual configuration so `search` and `ask_corvio` remain non-deferred while specialized
  continuation and mutation tools stay discoverable. This host configuration is separate from Claude's `_meta["anthropic/alwaysLoad"]`.
- Muse Code loads the official Skill from its native or shared Agent Skill roots. Configure Corvio as an optional `streamable_http`
  server and run `muse mcp login corvio`; start a fresh session after either surface changes. Hosted Muse is a separate product and,
  until Meta publishes a third-party extension surface, uses only the browser fallback.
- Grok Build can load the portable Agent Plugin or the existing Claude-compatible package. Grok Bot uses Cursor's hosted Work surface;
  prefer the reviewed Cursor Marketplace listing after acceptance and keep direct/manual installs labeled as such.
- Update `@corvio/cli` only when it is installed and needed for local paths, sync, downloads, or a project Agent. Run
  `corvio update check --json --no-input`, then use the exact install command returned by that receipt.

## 5. Verify the usable result

Report these facts separately:

1. installed Plugin/Skill source and visible version or hash;
2. Corvio's current upstream Plugin version and collaboration-contract version;
3. Connector authorization and a successful `list_workspaces` call;
4. one natural research, report, plan, decision, project, debugging, or follow-up request that causes the installed Host to load the Skill and use relevant Corvio context;
5. for write access, one reversible durable effect plus authoritative readback.

An uploaded package, “synced” label, successful consent page, tool list, or CLI version alone is not completion.
