# WordPress AI — Open Issues Dossier (Companion Reference)

> Deep per-issue documentation for all **58 non-Done WordPress/ai issue cards** on [Project #240](https://github.com/orgs/WordPress/projects/240), current to **2026-11-01 06:34 UTC**. Companion to the [roadmap](./wordpress-ai-roadmap.md), [delivery plan](./wordpress-ai-planned-work.md), and [repository/dependency radar](./wordpress-ai-cross-repo-dependencies.md).
>
> | | |
> |---|---|
> | **Data snapshot** | 2026-11-01 06:34 UTC; live board, repository census and issue metadata |
> | **Active scope** | **58 WordPress/ai issues**; every open plugin issue is carded |
> | **Historical scope** | **82 recently board-Done dossiers** retained, plus **18 removed-board references**; neither contributes to the active 58 |
> | **Excluded from active dossiers** | 21 non-Done PR cards; two provider issue cards; upstream issue backlogs |
> | **Plugin issue sections** | In discussion 17 · In progress 18 · Backlog 5 · To do 11 · Triage 1 · Needs review 6 |

**Grouped by status:** [In discussion (17)](#in-discussion--needs-decision-17) · [In progress (18)](#in-progress-18) · [Backlog (5)](#backlog-5) · [To do (11)](#to-do-11) · [Triage (1)](#triage-1) · [Needs review (6)](#needs-review-6) · [Retained Done history](#recently-board-done-since-the-2026-06-15-snapshot) · [Removed-board references](#removed-from-project-240-reference).

**This window:** plugin issue dossiers **64 → 58**. The plugin's open census gained **19** issues and lost **25**. Nine old active dossiers moved to the recently board-Done set; 16 moved to removed-board references. Eleven newly carded closed issues were added to the retained Done set. Their repository states were fetched independently: #339, #643 and #890 are `NOT_PLANNED`, not shipped work.

The board still has **60 active issue cards**: these 58 plugin issues plus [Google-provider #23](https://github.com/WordPress/ai-provider-for-google/issues/23) (In discussion / Needs decision, provider milestone 1.3.0) and [Anthropic-provider #3](https://github.com/WordPress/ai-provider-for-anthropic/issues/3) (Needs review, provider milestone 1.1.0). Both provider cards remain in the [delivery plan](./wordpress-ai-planned-work.md#residual-cards-under-shipped-milestones-4); deep dossiers are limited to `WordPress/ai`.

**Status moves:** #188 Backlog → In progress; #189 Backlog → Needs review; #282 In progress → Needs review; #324 In discussion → To do; #953 Triage → Needs review; #954/#956 Triage → To do; #957 Triage → In progress; #962 In discussion → To do; #40/#918/#971/#994/#1006 Triage → In discussion. The only issue left in Triage is #1017. Metadata below is current; retained earlier narrative is explicitly dated.

**Implementation links:** only GitHub `closingIssuesReferences` is authoritative. The plugin has **18 closing-linked off-board PRs** plus **#1238 → #1188 from fallback-branch**, all counted under linked-board-issue coverage. The branch link is labeled in the #1188 dossier but does not become a closing claim. Direct PR #494 also has fallback-title evidence to #238; its title alone does not establish authoritative closure.

**Releases and dependencies:** plugin **1.5.0** shipped after **1.4.0**; release issue #1236 remains open. Abilities API is now **archived**, while #160 remains open. Upstream issues stay census-only. The separate watchlist has **16 reachable items (9 open / 4 closed / 3 merged)**; activity changed on Gutenberg #72734/#75221/#77230, and #77230 is now titled “Guidelines built on Knowledge” and labeled a tracking issue.

## In discussion / Needs decision (17)

### #21 — How to best support hundreds or thousands of abilities
**Status:** In discussion / Needs decision · **Milestone:** Future Release · **Labels:** [Type] Question · **Assignee(s):** — · **Updated:** 2026-10-14 · **Comments:** 11 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/21

**Live refresh (2026-11-01).** No open authoritative closing PR for this issue appears in the primary-repository census.

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** LLM tool selection degrades sharply past ~10 tools, yet sites with many plugins could register hundreds or thousands of abilities. Surfacing abilities 1-to-1 as MCP tools (or model function declarations) will overwhelm models. Needs a discovery/scaling strategy so the AI's effective surface area stays small.

**Proposed approach.** A Layered Tool Pattern (à la Square MCP): start with a tiny tool surface that expands via discovery. Originally proposed three tools — `get_abilities_by_category`, `get_ability_info`, `use_ability` — backed by a required category taxonomy on ability registration. Later discussion converged on the now-dominant `find_tool` + `call_tool` (semantic search) pattern as the recommended Experiment to scope this to.

**Open decisions / blockers.**
- Whether scaling logic belongs in Core's Abilities API vs. as an MCP-Adapter/AI-plugin implementation detail.
- UX cost of multiple tool calls for simple tasks; balancing layered discovery against native MCP categorization (modelcontextprotocol#1300).
- Whether the experiment exposes generic `find_tool`/`call_tool` or WP-specific `find_ability`/`use_ability`; what metadata semantic discovery needs; which abilities stay always-exposed.

**Dependencies.** Abilities API registry filtering (Trac #64990); MCP Adapter; #40; modelcontextprotocol#1300; external prior art (Square, GitHub remote MCP server).

**Discussion highlights.** JasonTheAdams framed it and argued the limit is model-general, not MCP-specific. justlevine cautioned against letting MCP's current immaturity drive a generic abstraction, recommending MCP limitations be handled inside the MCP Adapter while the registry gets independent discoverability. By the May 2026 contributor call, justlevine reported the ecosystem converging on a single semantic `find_tool`/`call_tool` pattern; gziolo linked research on architecting tools for AI agents at scale. jeffpaul flagged it for an AI-call agenda; a community member shared an external adapter handling 1518 abilities across 42 categories.

### #37 — MCP usage across features and request routing
**Status:** In discussion / Needs decision · **Milestone:** Future Release · **Labels:** — · **Assignee(s):** — · **Updated:** 2026-08-05 · **Comments:** 2 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/37

**Live refresh (2026-11-01).** No open authoritative closing PR for this issue appears in the primary-repository census.

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** Expand and validate the plugin's use of MCP for routing AI requests and discovering provider capabilities, so it demonstrates best practices for integrating both the WP AI Client SDK and the underlying PHP AI Client SDK across features and providers.

**Proposed approach.** Implement MCP-based routing for at least one feature (e.g., Alt Text or Content Summarization); build a reusable adapter layer; demonstrate capability discovery, provider switching, and performance monitoring via MCP; document MCP-vs-direct-SDK guidance in `/docs/mcp-adapters.md`; validate WP AI Client ↔ PHP AI Client interop over MCP.

**Open decisions / blockers.** — (acceptance criteria defined; no discussion, assignee, or recent activity)

**Dependencies.** WP AI Client SDK; PHP AI Client SDK; MCP Adapter; Alt Text / Content Summarization experiments.

**Discussion highlights.** — (no comments; predates much of the later MCP-Adapter/AI_Service direction; last touched Feb 2026.)

### #40 — WordPress Core Abilities
**Status:** In discussion / Needs decision · **Milestone:** Future Release · **Labels:** [Type] Enhancement · **Assignee(s):** gziolo, jorgefilipecosta · **Updated:** 2026-10-15 · **Comments:** 46 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/40

**Live refresh (2026-11-01).** The 1.5.0 release aligned settings/content/users contracts with Core and removed the old read aliases. Collection queries use where/fields/pagination; single-item convenience abilities remain a separate design discussion. No open authoritative closing PR for this issue appears in the primary-repository census.

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** Define the foundational set of abilities bundled with the Abilities API as it lands in Core. The proposed catalog (under the `core` namespace) spans site/settings, users, posts/pages, media, comments, taxonomy, menus, themes, and plugins — safe, broadly useful, and **non-destructive by default**. Deleting content, installing/uninstalling plugins/themes, and theme switching are explicitly out of scope for the initial set.

**Proposed approach.** Curated `namespace/ability-name` abilities mirroring REST/WP-CLI conventions. Strong consensus for **unified CRUD operating on any public post type via a `post_type` input param** (rather than per-type abilities) to stay under provider tool limits. **Core-first** development: abilities proposed against `wordpress-develop` (Get Posts #10665, Get Settings #10747, Get User #10775), with nested-namespace support added so names like `core/post/get` are allowed.

**Open decisions / blockers.**
- Generic CRUD vs. post-type-specific granularity (LLMs confuse "post" the type with "post" the umbrella term).
- Curated per-domain settings abilities vs. a generic `core/get-settings`/`update-settings` pair; resolved toward broad-first with a no-duplication rule.
- Guardrails for destructive/plugin-management actions (elicitation, allowlists, trash/undo) — deferred; hints tracked in abilities-api#62.
- `show_in_abilities` flag design and whether process should require an Experiments-plugin release before Core commit.

**Dependencies.** WordPress Core (wordpress-develop PRs #10665/#10747/#10775/#10848/#10954/#10976); Gutenberg #74234, #70710 (workflows), DataViews/DataForms schemas; MCP Adapter layered tooling (mcp-adapter#48); abilities-api #38/#62/#84/#105/#106; #21.

**Discussion highlights.** swissspidy mapped the CP-vs-MCP tension (granular "Create a new page" for humans, one `create_post` tool for machines) and flagged i18n issues with string concatenation. JasonTheAdams shared TEC/GiveWP MCP findings — single CRUD tools fared poorly, settling on read/create-update/delete. johnbillion sharply questioned shipping `show_in_abilities` into 7.0 beta without API-design review. justlevine and jorgefilipecosta debated core-first vs. Experiments-first process. gziolo initially favored curated settings abilities, then reversed to broad-first after consulting Automattic AI experts, preserving `core/get-site-info` for back-compat.

### #47 — Low-/no-tech educational content
**Status:** In discussion / Needs decision · **Milestone:** Future Release · **Labels:** Good first issue, [Type] Task, Help Wanted · **Assignee(s):** — · **Updated:** 2026-10-21 · **Comments:** 9 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/47

**Live refresh (2026-11-01).** The discussion is active again: jeffpaul suggested a shared document for pre-publication review, and miguelperez-hostinger confirmed access and planned a draft on 21 October. The board still records discussion, with no authoritative closing PR. No open authoritative closing PR for this issue appears in the primary-repository census.

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** Create low-/no-tech educational content for site owners to promote the AI Experiments plugin alongside WP 6.9 — usable in the 6.9 about page/blog post and in WP AI team outreach. Placeholder to be fleshed out with a checklist/sub-issues.

**Proposed approach.** Iterate on content scope, then track via checklist/sub-issues on this placeholder.

**Open decisions / blockers.** karmatosed suggested moving direct tickets to later versions and punting on 6.9 for now.

**Dependencies.** Related issue #48; WP 6.9 release/marketing timing.

**Discussion highlights.** karmatosed volunteered to help, surfaced #48, and recommended deferring concrete tickets past 6.9.

### #90 — Clarify and consolidate Title Generation options in UI and Experiment settings
**Status:** In discussion / Needs decision · **Milestone:** Future Release · **Labels:** [Type] Enhancement, Needs Design Feedback, Help Wanted, [Experiment] Title Generation · **Assignee(s):** — · **Updated:** 2026-10-15 · **Comments:** 2 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/90

**Live refresh (2026-11-01).** A 15 October contributor reply proposes site-wide defaults plus a per-placement editor override and offers implementation. No maintainer decision or authoritative open closing PR is recorded; this remains discussion / Future Release. No open authoritative closing PR for this issue appears in the primary-repository census.

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** Following #10, the Title Generation experiment needs clearer definition of where/how its options are exposed. The current design shows a dropdown on the editor "Generate" button for title modes; options could also live in AI Experiments settings, or both. Keep the UI simple while offering advanced control.

**Proposed approach.** Review the in-editor Title Generation dropdown; explore experiment-level configuration for default mode; align behaviors so editor actions and experiment settings don't conflict. Design reference image attached.

**Open decisions / blockers.**
- In-editor dropdown only, experiment-setting defaults, or both?
- Which modes the dropdown should include (current: "Sentence case", "Title case"; others?).
- Do these modes make sense in non-English languages?
- Should the dropdown override or inherit experiment-level settings?

**Dependencies.** Title Generation experiment; follows #10.

**Discussion highlights.** jeffpaul moved it to Future Release to discuss with folks like karmatosed how best to allow Title Generation customizations (editor vs. settings) before returning it to a numbered milestone.

### #348 — Feature Request: Unified AI Management Layer for WordPress Core
**Status:** In discussion / Needs decision · **Milestone:** Future Release · **Labels:** [Type] Enhancement · **Assignee(s):** — · **Updated:** 2026-04-09 · **Comments:** 2 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/348

**Live refresh (2026-11-01).** No open authoritative closing PR for this issue appears in the primary-repository census.

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** WP 7.0 ships strong AI foundations (AI Client, Abilities API, Connectors UI, MCP Adapter) but lacks a centralized management layer tying together permission control, usage metering, provider routing, and capability discovery. These are solved piecemeal by separate plugins (ai-router, ai-valve, AI Not, disable-ai-toolkit, Enable Abilities for MCP) that don't compose — an admin would need 3–5 plugins for basic permission + routing + metering with no guarantee they interoperate.

**Proposed approach.** A `wp-ai-management` layer between the prompt pipeline and provider execution, hooking the existing `wp_ai_client_prevent_prompt` filter (zero breaking changes), with four subsystems on a shared data model: (1) **structured 4-layer permissions** (master→plugin→feature→capability) with explicit `wp_register_ai_consumer()` plugin identity instead of call-stack inspection; (2) **usage metering/budgets** via a custom `ai_usage_log` table with global/per-plugin/per-role limits + alerts; (3) **capability-aware, admin-configurable provider routing** that configures (not bypasses) `using_model_preference()`; (4) a **machine-readable unified capability registry** with a REST discovery endpoint. Full REST + WP-CLI surface; phased plan (Foundation → Budgets & Routing → Capability Intelligence) targeting 7.1–7.2.

**Open decisions / blockers.**
- Permission default **allow vs. deny** (proposal + commenter favor deny/opt-in).
- Admin UI location: dedicated Settings → AI Management vs. tabs on Connectors.
- Cost-estimation ownership: Core cost table vs. provider plugins supplying pricing.
- Whether routing may *override* a plugin's model preference.
- Custom table vs. options API for high-volume usage logging (retention/auto-purge).

**Dependencies.** AI Client (`wp_ai_client_prevent_prompt`, `using_model_preference`, `ModelMetadata`); Abilities API; MCP Adapter; consolidates #342 (permissions) and #345 (usage safeguards); relates to #149 (observability), Trac #64872/#64873.

**Discussion highlights.** Authored by HILAYTRIVEDI as a fully-architected spec. nikolas4175-godaddy (author of the #342 four-layer model) endorsed **default-deny**, favored Connectors-page tabs, argued Core should expose the cost/usage display interface while provider plugins own pricing, held that admin/user preference must always beat plugin preference, and backed the custom usage table.

### #354 — Unifiied Abilities exposure controls
**Status:** In discussion / Needs decision · **Milestone:** Future Release · **Labels:** [Type] Enhancement · **Assignee(s):** — · **Updated:** 2026-09-30 · **Comments:** 6 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/354

**Live refresh (2026-11-01).** The current discussion recognizes meta.public as general exposure intent, with explicit per-channel overrides and admission rules. gziolo points to McpAbilityExposure::is_public for MCP inheritance. Workspace need not invent an unrelated public flag; the policy issue remains open despite MCP Access shipping. No open authoritative closing PR for this issue appears in the primary-repository census.

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** After building several ability consumers, there's a need for unified control over **which abilities are available where**. Abilities come from plugins of varying quality, and users need to decide (e.g.) "expose these abilities to Claude via MCP, but those to my on-site AI agent." Without a central mechanism, every plugin with a "surface" ships its own version, fragmenting the ecosystem.

**Proposed approach.** Introduce a "Surface" concept: plugins register a consumer surface (`wp_abilities_register_consumer`-style); registering auto-generates a WP-Admin UI to pick which abilities are available on that surface; the abilities API can be queried per surface; every MCP server automatically becomes a surface. Full-catalog access remains available.

**Open decisions / blockers.**
- Exact registration API and how surfaces translate to query args (category/namespace/meta) + ecosystem-scoped hooks.
- Overlap with the broader management layer in #348.

**Dependencies.** Abilities API registry filtering for `wp_get_abilities()` (Trac #64990); MCP Adapter; WooCommerce + WebMCP adapters (already built ad-hoc filtering); related to #348.

**Discussion highlights.** gziolo connected this to Trac #64990, whose "Observed need" section documents the exact fragmentation (MCP adapter, WooCommerce, WebMCP adapter all rolling their own filtering). He argued a registered surface should translate into `$args` + per-surface visibility hooks so `wp_get_abilities()` becomes the single query point.

### #425 — Update placement of Alt Text generation buttons
**Status:** In discussion / Needs decision · **Milestone:** Future Release · **Labels:** [Type] Enhancement, [Status] Blocked, Help Wanted · **Assignee(s):** — · **Updated:** 2026-10-08 · **Comments:** 6 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/425

**Live refresh (2026-11-01).** Still in discussion and blocked; Good first issue was removed. The thread favors explicit button copy and references Core media-modal hooks rather than an icon-only treatment. No open authoritative closing PR for this issue appears in the primary-repository census.

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** Move the Alt Text generation button closer to the Alt Text field. On the Edit Media page and Attachment details view, place it just under the "Alternative Text" textarea and remove the redundant standalone Alt Text metabox.

**Proposed approach.** Reposition the button inline beneath the alt-text field in both surfaces and delete the duplicate control. **Blocker:** core exposes no hook to inject content near the Backbone-rendered textarea, so only JS insertion works. Contributors filed core tickets to add proper hooks: **Trac #65086** and **wordpress-develop PR #11748** (action hooks for the media-modal attachment view); once merged, the button renders cleanly. Open `WordPress/ai` PR **#885** attempts the placement update, but GitHub exposes no closing reference: the refresh can associate it only through `fallback-title`, so it is candidate implementation evidence rather than an authoritative issue correction.

**Open decisions / blockers.**
- **[Status] Blocked**: awaiting Trac #65086 / wordpress-develop#11748.
- Button copy stays explicit (jeffpaul rejected icon-only/tooltip except in the block toolbar).
- Candidate PR #885 is BLOCKED and currently has failing Plugin Check and JavaScript-quality jobs; it needs both relationship clarification and implementation review.

**Dependencies.** WordPress core media templates/hooks (Trac #65086, wordpress-develop#11748); candidate plugin PR #885 (`fallback-title`, not `closing`).

**Discussion highlights.** CacheMeOwside flagged the missing hook; dhruvang21 suggested an AI beaker icon + loading animation; jeffpaul preferred explicit button copy and proposed animating the plugin icon instead; dhruvang21 opened PR #11748. PR #885 arrived on 2026-07-18 without updating the issue thread or declaring a closing relationship.

### #430 — Skills in a WordPress admin context
**Status:** In discussion / Needs decision · **Milestone:** Future Release · **Labels:** — · **Assignee(s):** — · **Updated:** 2026-04-27 · **Comments:** 9 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/430

**Live refresh (2026-11-01).** No open authoritative closing PR for this issue appears in the primary-repository census.

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** Explore how "skills" — modular capabilities passed as context ad-hoc for domain-specific/repetitive workflows — fit into WordPress. Spans how agencies set up reusable skills for clients, how plugins provide skills, and how users create their own. Obvious entry: Command Palette integration (`/audit-accessibility`, `/rewrite-for-experts`).

**Proposed approach.** None finalized. Emerging consensus to split two tiers: plugins/devs define **full agent skills with script execution**; users save **reusable prompts/workflows/context** (possibly skills installable as a plugin type). gziolo is evolving the **Guidelines CPT → skills** (Gutenberg #77230, refactor PR #77643), noting Guidelines already model the split — "Site" guideline always loaded (like `AGENTS.md`), context-specific guidelines loaded on demand (like Skills).

**Open decisions / blockers.**
- What *kind* of skills: reusable prompts/context (doable now) vs. real agent skills bundling scripts (the latter the likely blocker).
- Relationship to Gutenberg "workflows" (#70710); justlevine warns visual workflow-building is far beyond WP scope.
- Whether to keep reusable-prompts and agent-skills under one umbrella or split.
- Site-level user scripts on top of plugin-bundled skills (jeryj found no path).
- Governance: a "skills linter"/standards, conflict detection, per-skill evals.

**Dependencies.** Gutenberg #70710 (workflows), #77230, PR #77643; Guidelines CPT / Content Guidelines experiment; WP AI Client tool calling + abilities; Command Palette; external Claude/Chrome agent-skills.

**Discussion highlights.** justlevine drew the prompts-vs-agent-skills distinction. swissspidy backed splitting the tiers and treating skills as installable plugins, each with an eval. derseitenschneider shared a detailed "Skill Blocks" experiment (CPT-stored prompt + scope, per-block diff review, each skill registered as a WP Ability dispatching through `wp_ai_client_prompt()`, provider-agnostic). gziolo/justlevine confirmed the "*like* AGENTS.md / *like* Skills" analogies are intentional, not claims of identity.

**Movement (2026-08-23): the Guidelines half arrived in the plugin.** gziolo opened draft PR **[#949](https://github.com/WordPress/ai/pull/949)** on 2026-08-18 (board-carded, In progress / Future Release, +4,074/−283 across 36 files), porting Gutenberg's `lib/experimental/knowledge` storage layer and `routes/guidelines` into the AI plugin as a **Knowledge and Guidelines** experiment, with a Settings → Guidelines page. Two things it establishes: site guidelines no longer require also running the Gutenberg plugin with the `gutenberg-guidelines` experiment enabled, and **`includes/Services/Guidelines.php` had quietly stopped injecting guidelines into prompts at all** — a silent regression the port fixes. This is the plugin-side landing of the Guidelines CPT → Skills evolution this dossier tracks upstream as `gutenberg#77230` / PR `#77643`; the agent-skills tier (script execution) is untouched.

### #502 — Define how AI provider plugins are discovered, labeled, and surfaced in Connectors
**Status:** In discussion / Needs decision · **Milestone:** Future Release · **Labels:** [Type] Enhancement · **Assignee(s):** — · **Updated:** 2026-05-05 · **Comments:** 1 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/502

**Live refresh (2026-11-01).** No open authoritative closing PR for this issue appears in the primary-repository census.

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** Define a model for how AI provider plugins are discovered, labeled, and surfaced in the core Connectors screen (WP 7.0). Picking up from #148 (which explored bundling providers), the direction shifted toward individual provider plugins. There's no defined mechanism for discovery, official-vs-third-party differentiation, or surfacing from the WP.org ecosystem. **The strategic parent of #27.**

**Proposed approach.** None finalized — frames three open axes: (1) **discovery model** (hardcoded list vs WP.org Plugins API vs tag-based, e.g. "connector"); (2) **curation/eligibility** + a possible "featured"/"vetted" concept; (3) **official-vs-third-party labeling** to reduce confusion and support burden. Directional signals: individual provider plugins, leverage the WP.org plugins API, prototype in the AI plugin before core adoption.

**Open decisions / blockers.** All three axes undecided.

**Dependencies.** Core Connectors screen (WP 7.0); WordPress.org Plugins API; related to #148/#27.

**Discussion highlights.** richardmorrison reported the same gap: a greyed-out "Not Available" state is unhelpful; suggests at minimum telling users they must install an AI Connector plugin.

### #741 — AI Admin Pages Exhibit Visible Flicker During Initial Render
**Status:** In discussion / Needs decision · **Milestone:** 1.6.0 · **Labels:** [Type] Bug · **Assignee(s):** prasadkarmalkar · **Updated:** 2026-10-29 · **Comments:** 10 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/741

**Live refresh (2026-11-01).** Moved 1.4.0 → 1.6.0 and assigned prasadkarmalkar. The latest research says updating @wordpress/build does not fix the flicker, reproduces it on Connectors without this plugin, and points to @wordpress/boot stage view transitions during cross-page navigation. No authoritative closing PR is recorded. No open authoritative closing PR for this issue appears in the primary-repository census.

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** AI-related admin screens briefly flash to a black/blank state during navigation and initial render. Repro is on AI 1.0.2 in WordPress Playground / Chrome: standard WP admin pages transition normally, but the **AI** and **Connectors** pages show a dark intermediate screen before content renders. Functional behavior still works, but the flash makes the AI screens feel slower and inconsistent with core admin pages.

**Proposed approach.** Root cause hypothesis from the first comment: inline critical styles in the generated AI admin page set `#wpwrap` to `background: var(--wpds-color-fg-content-neutral, #1e1e1e)`. Before the boot module mounts into `.boot-layout-container`, the CSS variable is unavailable, so the fallback paints the whole wrapper dark. Fix likely belongs in the boot/routes source that generates the page, not in the generated output.

**Open decisions / blockers.**
- Confirm whether the fallback/background is the only cause across AI and Connectors pages.
- Identify the source file for the generated admin-page critical styles.
- Check related Gutenberg work before changing AI plugin code; jeffpaul pointed to gutenberg#74572 as the closest quick find but not necessarily the remembered fix.

**Dependencies.** AI admin boot/routes build; WPDS color variables; generated admin page critical styles; related Gutenberg Connectors-screen work.

**Discussion highlights.** Trushiv04 reproduced locally and narrowed the likely cause to the `#wpwrap` critical-style fallback. jeffpaul believes a related Gutenberg fix exists for Connectors and recommends finding/mimicking it for the AI settings page.

### #918 — Feature: AI-generated llms.txt - a curated, LLM-friendly site index served at /llms.txt
**Status:** In discussion / Needs decision · **Milestone:** Future Release · **Labels:** [Type] Enhancement · **Assignee(s):** — · **Updated:** 2026-10-21 · **Comments:** 5 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/918

**Live refresh (2026-11-01).** Moved Triage → In discussion. Markdown plugin conflict policy #1188 is a related open design question; no authoritative open closing PR is present. No open authoritative closing PR for this issue appears in the primary-repository census.

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** LLMs and agents reading a site directly have no concise map of what it is about or which pages matter: raw HTML is noisy and token-expensive, and `sitemap.xml` lists every URL with no priority, summary, or context. [`llms.txt`](https://llmstxt.org/) is an emerging convention — a single Markdown file at `/llms.txt` — that does for models what `robots.txt` and `sitemap.xml` did for crawlers. Producing one on WordPress today means hand-maintaining a file that goes stale on the next edit, or adopting an SEO plugin.

**Proposed approach.** Three phases. **Phase 1 (MVP):** an enable/disable setting on the existing experiment-settings framework, assembly from the site's own data (title/tagline → `# H1` + `>` summary, then `##` sections of `- [Title](url): description` entries for selected post types and taxonomies), and serving at `/llms.txt` — with the dynamic-endpoint-vs-static-file question explicitly left open. **Phase 2:** source selection, manual overrides (edit the intro, pin or exclude entries), and developer filters for the entry list, per-entry description, and rendered output. **Phase 3 — the stated differentiator:** use a configured AI connector to generate the per-entry descriptions and site summary, reusing `core/read-content` to gather content safely plus the existing summarization/classification experiments to prioritize it; optionally a `/llms-full.txt` companion and an `ai/generate-llms-txt` Ability so agents can regenerate it.

**Open decisions / blockers.** The issue is unusually candid about its own risks: dynamic endpoint vs static file (caching/CDN invalidation), regeneration strategy (publish hooks vs cron vs on-demand) and the connector cost it implies, hard caps and the `## Optional` overflow section for large sites, multisite/i18n/privacy handling, and tracking the llmstxt.org spec as it stabilizes. It also flags **prior art** — Yoast and other SEO plugins already ship basic `llms.txt` generation — and proposes detecting an existing file or SEO-plugin implementation and deferring rather than clobbering it.

⚠️ **The unstated question is scope.** Every other item on this board is an Experiment acting on a post, or infrastructure beneath one. This proposes a **site-wide public endpoint** — closer to core or SEO-plugin territory than to the Experiment model. The issue argues the opposite (it is an AI-consumption artifact, the plugin already owns `core/read-content` and the summarization abilities, and it works regardless of SEO stack), and that argument is a reasonable one — but it needs a maintainer decision before implementation, not after.

**Dependencies.** Experiment settings framework; `core/read-content` Ability; summarization/classification experiments; AI connectors; rewrite/`template_redirect` plumbing.

**Discussion highlights.** Filed 2026-08-07 by hbhalodia — the same contributor behind #863 and PR #881. One comment, from jeffpaul the same day: *"@justlevine what's the current state of recommendation on this sort of a file being served from sites?"* — i.e. the first maintainer response is a question about whether the **standard itself** is settled enough to build on, which is the right gate and is still unanswered.

### #971 — RFC: AI governance experiment for role-based usage controls
**Status:** In discussion / Needs decision · **Milestone:** Future Release · **Labels:** — · **Assignee(s):** WouterP0lman · **Updated:** 2026-10-14 · **Comments:** 3 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/971

**Live refresh (2026-11-01).** Moved Triage → In discussion. The latest maintainer request asks for a gap analysis against existing PRs. #732 is now closed, so the former logging prerequisite should not be repeated as still open. No open authoritative closing PR for this issue appears in the primary-repository census.

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** A site administrator running the AI plugin today can connect providers and enable features, but has no first-party answer to four operational questions: **which WordPress roles may use AI**, **how much AI usage is acceptable in a given period**, **which requests, users, or features account for that usage**, and **what should happen when a limit is reached**. The issue is careful to distinguish this from what already exists: Connector Approvals answer whether a *plugin* may use a connector; they do not provide role-based access or usage governance for AI requests.

**Proposed approach.** An **opt-in AI Governance experiment** providing local, site-owned controls — role policies, usage limits, provider settings, alerts, and local audit data. The constraint is stated as a product requirement, not an implementation detail: **no hosted service, no central account, no remote telemetry, no paid plan.**

**Open decisions / blockers.** ⚠️ **The RFC names its own blocker, on another card.** A local proof of concept exists and has been used to validate the administrator workflow — and the author explicitly **declines to propose it**, because its enforcement path hooked `pre_http_request`, "which is too broad for upstream use because it cannot reliably identify the AI client, actor, feature, and model context." The RFC therefore asks that **[#732](https://github.com/WordPress/ai/issues/732)**'s lifecycle-coverage direction be agreed *before* this experiment implements enforcement: "Governance controls must not claim complete usage or enforce limits only for some providers." Unmilestoned, unassigned, no comments yet.

**Dependencies.** **#732** (AI Request Logging misses providers using custom or sidecar transports — Needs review under 1.4.0, PR #757 at `CHANGES_REQUESTED`) is the declared prerequisite. It also overlaps **#736** (per-feature role/user access controls, In progress / 1.4.0, PR #749) on the access-control axis, **#923**/**#961** on the actor-identity axis, and **#348** (Unified AI Management Layer for Core), whose scope explicitly includes "structured permissions + usage metering/budgets".

**Discussion highlights.** Originated in conversations at **WCEU**; the author is explicit that a community member raised the idea first, that several people explored parts of it independently, and that "I do not want to present this as a single-person initiative." Two things make this an unusually strong RFC to have in Triage: it reports a working PoC *and* the architectural reason that PoC is the wrong shape, and it identifies the dependency that has to be settled first rather than proposing to work around it. **What it exposes about the board is the coordination gap:** governance is now being approached from three directions — identity (#923, In discussion / Future Release, implemented uncarded in #961), per-feature access control (#736, In progress / 1.4.0), and usage governance (this, Triage / unmilestoned) — with no shared owner, no shared milestone, and no card that reconciles them.

**What changed on 2026-09-23.** Milestone **— → Future Release**, and the card is now assigned to **WouterP0lman**. Status stays Triage. The three governance threads are no longer three milestones of "none / 1.4.0 / Future": identity (**#923**) is In progress under **1.5.0** with a closing PR, access control (**#736**) is still In progress under 1.4.0, and this RFC is Triage under Future Release. **#732**, the prerequisite, moved to **1.6.0**.

### #994 — Improving onboarding
**Status:** In discussion / Needs decision · **Milestone:** Future Release · **Labels:** Needs Design · **Assignee(s):** karmatosed · **Updated:** 2026-10-18 · **Comments:** 2 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/994

**Live refresh (2026-11-01).** Moved Triage → In discussion, milestoned Future Release and assigned karmatosed; gained Needs Design. It remains a design question, not an implementation commitment. No open authoritative closing PR for this issue appears in the primary-repository census.

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** The plugin's primary user is described here as a non-to-low-technical person with a single site. Feature presentation is considered good enough to improve, not good enough to leave.

**Proposed approach.** Two starting ideas, not a design: a simple onboarding flow (connect an AI, enable AI, turn on a recommended set of features) and a block-editor walkthrough that shows where features are and what they do.

**Open decisions / blockers.** Everything — this is an exploration issue with no milestone, no assignee, and no comments. It sits next to **#47** (low-/no-tech educational content), which has been In discussion since the board's early days.

**Dependencies.** Connectors setup; the experiments screen. No code.

**Discussion highlights.** No comments.

### #1006 — AI Workspace: the failure and replay stories need policies, not patches
**Status:** In discussion / Needs decision · **Milestone:** Future Release · **Labels:** — · **Assignee(s):** — · **Updated:** 2026-09-29 · **Comments:** 1 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1006

**Live refresh (2026-11-01).** Moved Triage → In discussion and into Future Release. Workspace implementation does not settle the failure/replay policy question. No open authoritative closing PR for this issue appears in the primary-repository census.

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** A multi-reviewer pass on PR **#1004** produced fifteen findings. Twelve were mechanical and were fixed on that branch. Three were not, because each is a product policy rather than a patch: what should happen when a turn fails partway through, and what should happen when the same work is submitted twice. The first of the three is concrete: a mid-stream failure silently discards text the user has already read, and the retry pays for those tokens again.

**Proposed approach.** None yet — the issue asks for policies. It names `includes/Experiments/AI_Workspace/Prompt_Model_Cli` as the site of the failure behavior.

**Open decisions / blockers.** The three policies themselves. Unmilestoned, unassigned, no comments. The parent PR #1004 is still open and BLOCKED.

**Dependencies.** #282 / #1004.

**Discussion highlights.** Filed as the residue of review, deliberately separating "fix the code" from "decide the product." No comments.

### #1061 — Formalize an HTML to block conversion tool
**Status:** In discussion / Needs decision · **Milestone:** 1.6.0 · **Labels:** Help Wanted · **Assignee(s):** — · **Updated:** 2026-10-08 · **Comments:** 11 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1061

**Live refresh (2026-11-01).** No open authoritative closing PR for this issue appears in the primary-repository census.

**Problem / goal.** Multiple agent/import tools independently convert HTML into WordPress blocks, risking invalid markup and duplicated conversion logic.

**Proposed approach.** Centralize guidance around registered block transforms and rawHandler, preserve supported design attributes, and validate parse/serialize round trips.

**Open decisions / blockers.** Decide which reusable conversion/validation helpers belong in WordPress packages and which guidance belongs in Agent Skills; conversion and whole-site migration are separate scopes.

**Dependencies.** WordPress/agent-skills#119 is referenced in discussion; @wordpress/blocks and core raw transforms. These references do not change the census or watchlist registries.

**Discussion highlights.** webmyc posted a draft skill with six fixtures; swissspidy favors standalone @wordpress helpers with the skill as an entry point. The board remains in discussion.

### #1236 — Release version 1.5.0
**Status:** In discussion / Needs decision · **Milestone:** 1.5.0 · **Labels:** — · **Assignee(s):** dkotter, jeffpaul · **Updated:** 2026-10-30 · **Comments:** 4 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1236

**Live refresh (2026-11-01).** No open authoritative closing PR for this issue appears in the primary-repository census.

**Problem / goal.** Track the 1.5.0 release checklist, including deferrals, build/testing, publication and follow-up communication.

**Proposed approach.** Publish the release and complete the remaining post-release announcement and handbook tasks.

**Open decisions / blockers.** The release and closed milestone do not imply this checklist is closed; unchecked tasks still exist.

**Dependencies.** Release 1.5.0 and repository milestone 24; release instructions and WP.org deployment.

**Discussion highlights.** jeffpaul confirmed tests/local checks, publication and WP.org deployment on 30 October. The issue remains OPEN and board In discussion / Needs decision; it is the one open item in the closed 1.5.0 milestone.

## In progress (18)

### #188 — Add persona-driven content generation experiments
**Status:** In progress · **Milestone:** 1.6.0 · **Labels:** [Type] Enhancement · **Assignee(s):** — · **Updated:** 2026-10-26 · **Comments:** 0 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/188

**Live refresh (2026-11-01).** Promoted Backlog → In progress and Future Release → 1.6.0; #1156 is the current authoritative implementation link. Current open authoritative closing PRs: [#1156](https://github.com/WordPress/ai/pull/1156) (review — · merge BLOCKED · checks FAILURE).

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** Introduce personas/voices (roles, audiences, brand voices) that influence AI-generated content and are reusable across experiments — giving content teams a consistent voice without re-specifying it each time.

**Proposed approach.** Define and select personas, consistently applied to influence output style/tone, reusable across experiments, extensible by plugins/themes.

**Open decisions / blockers.** **The move reversed.** Six days after going Backlog → In progress, the card went back to **Backlog** — still with no PR, no assignee, and no comment in either direction, and with its `updatedAt` unchanged at 2026-08-16 through both moves. Whatever the promotion recorded, it was not work starting. The design questions #186 raised for tone apply here unchanged — whether personas are a modifier layered over existing experiments or a standalone generation path, and how they compose with tone when both are set.

**Dependencies.** Reusable content-control layer; conceptually adjacent to Tone Adjustment #186 (still Backlog) and Content Generation #297.

**Discussion highlights.** — *(none; the card has never drawn a comment)*

### #238 — Add focus-aware crop suggestions
**Status:** In progress · **Milestone:** Future Release · **Labels:** [Type] Enhancement, Needs Design, Help Wanted, [Experiment] Image Generation · **Assignee(s):** TylerB24890 · **Updated:** 2026-08-18 · **Comments:** 2 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/238

**Live refresh (2026-11-01).** No open authoritative closing PR for this issue appears in the primary-repository census.

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** Users who adjust image crops spend time manually finding the best crop/focal point, especially for featured/responsive images. The Gutenberg focal point selector (gutenberg#75221) creates a natural surface for AI-assisted suggestions.

**Proposed approach.** Add "Suggest focal point" and "Suggest crops" actions tied to the focal point selector in the Gutenberg Media Editor and Media Library Edit screen. Detect primary subject(s), then recommend a focal point + 2–3 crop presets (square/portrait/landscape). Save focal-point metadata; optionally store suggested crops as metadata.

**Open decisions / blockers.**
- No UI yet: blocked on the Focal Point Picker not yet integrated into the Media Editor; currently testable only via the Abilities Explorer.
- Needs Design outstanding.

**Dependencies.** Gutenberg focal point selector (gutenberg#75221); Gutenberg Media Editor; vision-capable model. Related: #325.

**Discussion highlights.** TylerB24890 built the experiment in PR #494 (vision-based suggestions, no UI yet, exercisable through the Abilities Explorer).

### #325 — Integrate media features and experiments with Gutenberg's experimental Media Editor
**Status:** In progress · **Milestone:** Future Release · **Labels:** [Type] Enhancement · **Assignee(s):** TylerB24890 · **Updated:** 2026-05-19 · **Comments:** 9 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/325

**Live refresh (2026-11-01).** No open authoritative closing PR for this issue appears in the primary-repository census.

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** Media AI features currently target the post editor and Media Library. The plugin should also inject its media AI experiments into Gutenberg's experimental Media Editor (gutenberg#72734) when active.

**Proposed approach.** If the Media Editor experiment is active, interject media AI features (initial focus: Alt Text). Because the Media Editor exposes no filters/Slots-Fills, integration goes through DataViews via `registerEntityField()`. A race exists (`registerEntityField()` runs async; last-registered wins; a 1ms timeout workaround is fragile and loses ordering). Final PoC (PR #446) subscribes to the `postType` state change to `attachment`. Two paths: ship the workaround interim, or request Gutenberg add field filters/extension points (preferred long-term).

**Open decisions / blockers.**
- No stable extension API in the Media Editor; Gutenberg says it's too early to add filters/slots until cropping direction settles.
- Everything kept as an Experiment (not a Feature).
- New global targets: `window.__experimentalMediaEditor` and `window.__experimentalMediaEditorModal`.

**Dependencies.** Gutenberg Media Editor (#72734), task tracking (#73771), Modal experiment, clarification PR #77994; DataViews/`registerEntityField`; AI PRs #446 (alt text), #494 (crop).

**Discussion highlights.** andrewserong: too early for stable extension points; don't treat experiments as stable API. ramonjd: extensions should target the image surface/source state, not crop UI; crop stays a native core tool; documented a programmatic crop pipeline for AI-agent integration. jeffpaul confirmed AI-side integrations stay Experiments to drive testing.

### #625 — New Experiment: Social Content Generation for platform-specific social posts
**Status:** In progress · **Milestone:** Future Release · **Labels:** [Type] Enhancement, Needs Design · **Assignee(s):** Malayt04 · **Updated:** 2026-08-21 · **Comments:** 4 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/625

**Live refresh (2026-11-01).** No open authoritative closing PR for this issue appears in the primary-repository census.

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** Publishers manually rewrite content per social platform after publishing (tone, formatting, character limits, hashtags, imagery, alt text) — time-consuming and inconsistent at volume. No workflow yet transforms published content into social-ready promotional copy.

**Proposed approach.** A "Social Content Generation" Experiment analyzes a post's title, excerpt, content, and media to generate tailored copy for **Bluesky, Mastodon, and LinkedIn**, accounting for each platform's expectations, plus hashtags and recommended media. Exposed initially via a post-editor "Generate Social Posts" action (review/edit before use). Future: more networks, multiple variations, scheduling, syndication.

**Open decisions / blockers.**
- Which existing social plugins to target so output flows gracefully into their publishing.
- Additional platforms beyond the initial three.

**Dependencies.** AI provider abstractions; optional image-generation/vision; downstream social plugins (Jetpack Social, Blog2Social).

**Discussion highlights.** Contributor Malayt04 volunteered a concrete design: a collapsible "Social Content" sidebar + post-publish prompt; persist to post meta `_wpai_social_content`; checkbox-based per-network generation (only checked networks, individual regeneration) to save tokens; hooks so third-party social plugins can fetch/inject the copy.

**Movement (2026-08-23): the card that had nothing behind it now has everything except a PR.** On **2026-08-21** Malayt04 posted a full end-to-end implementation of the experiment on the issue — with a screencast — explicitly *"before raising PR"*. What is described is well past the original scope: per-platform tailoring for **Twitter/X, Bluesky, Mastodon, and LinkedIn** with bulk "Generate All" and per-platform regenerate; **thread mode** splitting long content into sequenced posts for the microblogging platforms; Mastodon **content warnings**; grapheme-aware character counting via `Segmenter` for Bluesky's limit; featured-image preview with a one-click "Apply Alt Text to Media Library" sync; an extensible `wpai_before_social_publish` action hook for Jetpack Social and custom queues; and persistent post meta (`_wpai_social_content`, `_wpai_social_analytics`) plus a publish-history analytics summary. **This is now the largest unreviewed design on the board**, and both of the issue's listed open decisions — which social plugins to target, and which platforms beyond the initial three — have been answered unilaterally by the implementation rather than by a maintainer. It arrives into a queue where nothing has an approving review; the shape of the ask (a maintainer look before the PR exists) is the right instinct against that backdrop.

### #736 — Expose role/user access controls per feature/experiment
**Status:** In progress · **Milestone:** 1.6.0 · **Labels:** [Type] Enhancement · **Assignee(s):** — · **Updated:** 2026-10-29 · **Comments:** 9 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/736

**Live refresh (2026-11-01).** Moved 1.4.0 → 1.6.0; #749 remains the authoritative implementation. Governance #971 remains open even though the former logging gap #732 is closed. Current open authoritative closing PRs: [#749](https://github.com/WordPress/ai/pull/749) (review CHANGES_REQUESTED · merge DIRTY · checks SUCCESS).

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** Site owners with many editors have no way to limit AI features to specific roles or users — there are no AI-related capabilities exposed in the role-editor screens. Originates from a wordpress.org support request ("limit-use-to-certain-roles"). Goal: let admins fine-tune which roles/users can access each feature/experiment.

**Proposed approach.** Mirror the existing per-experiment provider/model selection in the top-right ellipses menu: add a **role-and-user multi-select** there so admins can scope each feature/experiment to chosen roles or specific users, defaulting to the set of roles the plugin already supports (possibly hard-coded as the default).

**Open decisions / blockers.**
- How to show unsaved changes and confirmation: dkotter wants a Save button and snackbar notice similar to individual Feature settings.
- Role selector UI: multi-select works, but checkboxes may be clearer when admins do not know exact role names.
- Default role set remains TBD.

**Dependencies.** Per-experiment settings UI (the provider/model ellipses menu); WP roles/capabilities. Governance-cluster sibling to the unified management layer (#348) and per-surface exposure controls (#354) — at feature/experiment granularity.

**Discussion highlights.** Infinite-Null shared an initial implementation and demo with per-feature role/user controls in AI settings, open as **PR #749** (+893/−106, 18 files). dkotter said the direction looked correct and requested save-state UX, snackbar feedback, and possibly checkboxes for roles. PR #749 picked up CHANGES_REQUESTED and the card was re-milestoned 1.3.0 → Future Release (2026-07-31), then back into the **1.4.0** lane — the requested UX work is what keeps it from shipping. **Movement (2026-08-23):** #749's checks went **FAILURE → SUCCESS** (it is now +2,134/−206 across 29 files), so the branch is green and BLOCKED, with CHANGES_REQUESTED still standing. One of only two readiness improvements in the whole `WordPress/ai` census this window.

### #844 — New Experiment: Semantic search in wp admin
**Status:** In progress · **Milestone:** Future Release · **Labels:** [Type] Enhancement · **Assignee(s):** priyanshuhaldar007 · **Updated:** 2026-08-05 · **Comments:** 1 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/844

**Live refresh (2026-11-01).** Current open authoritative closing PRs: [#891](https://github.com/WordPress/ai/pull/891) (review CHANGES_REQUESTED · merge DIRTY · checks FAILURE).

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** The built-in wp-admin posts search matches exact words, so recalling "that post about pricing changes" when the post was titled "Updates to our plans" returns nothing — a small daily friction that compounds on sites with hundreds of posts. The in-progress native vector search (#683) solves this for **front-end visitors**, but site managers hit the same wall inside wp-admin.

**Proposed approach.** A new admin-side semantic-search experiment reusing the embeddings/index built for #683, applied to the posts list in wp-admin. Implementation is now in flight as **PR #891** ("Feat: Add semantic search experiment to AI plugin", priyanshuhaldar007) — +1,757 lines across 9 files, an authoritative `closing` reference.

**Open decisions / blockers.**
- The issue was filed as **blocked on #683** (native vector search) landing first, since #683 was to provide the embedding pipeline. **PR #891 opened anyway, ahead of #683**, which is still a draft with a DIRTY branch. Review should establish whether #891 carries its own embedding path or is expected to rebase onto #683's — otherwise the two experiments risk shipping duplicate indexing machinery.
- PR #891 is BLOCKED with failing checks.
- Off-board PR **#892** (PHP AI Client embeddings vendored behind an `SDK_Overlay`) is the third moving part in this area and has no board card at all.

**Dependencies.** #683 (native vector search experiment) and its embedding store; the wp-admin posts list table; the embedding support brought over in #892 — **which is currently not loaded**.

**Discussion highlights.** Filed by jeffpaul as the admin-side counterpart to #683. **Movement (2026-08-26):** uncarded PR **[#976](https://github.com/WordPress/ai/pull/976)** now offers a shared, model-scoped storage layer that #891, #943, and #683 could all sit on, which reframes the two-competing-PRs question as a migration rather than a choice. **Movement (2026-08-23):** the duplicate-machinery risk this dossier flagged is now the explicit premise of a tracking issue. **#962** ("Tracking: Implement Embedding Support", jeffpaul, assigned dkotter) says #683, #891, and #943 "should be divided into smaller, independently reviewable PRs rather than combining foundational architecture and user-facing features into large feature PRs," and lists this experiment as a *consumer* of a shared foundation rather than an owner of one. #943 (ColinM-sys) — which carries #891's work plus fixes and tests — was carded this window under 1.4.0, so the same experiment now has two board-visible PRs. Neither can work until `php-ai-client#274` lands and `generate_embeddings()` is migrated off the `usingProvider()`/`usingModelPreference()` methods that PR removes.

### #875 — New Experiment: Suggest internal links within post content
**Status:** In progress · **Milestone:** 1.6.0 · **Labels:** [Type] Enhancement, Help Wanted · **Assignee(s):** Infinite-Null · **Updated:** 2026-09-17 · **Comments:** 4 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/875

**Live refresh (2026-11-01).** Current open authoritative closing PRs: [#887](https://github.com/WordPress/ai/pull/887) (review CHANGES_REQUESTED · merge BLOCKED · checks SUCCESS).

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** Authors miss useful internal links because they cannot manually recall all related site content, weakening navigation, engagement, and SEO.

**Proposed approach.** Suggest up to five review-only in-content links, using the post's own anchor text and existing posts/pages. Support a pre-publish flow plus an on-demand Notes-style flow; never auto-insert links. Implementation is now in flight as **PR #887** ("Experiment: Add Internal link suggestions", Infinite-Null) — +2,050 lines across 15 files, an authoritative `closing` reference.

**Open decisions / blockers.** The product questions that kept this In discussion are **still not closed**: whether to reuse Editorial Notes/Updates plumbing or build a separate experiment; whether a site index is required; how to handle paragraph-level Notes on WP 6.9–7.0 vs inline Notes on 7.1+; and whether to show rationale for each suggestion. PR #887 carries **CHANGES_REQUESTED** and regressed further this window: merge state **DIRTY → BLOCKED** *and* checks **SUCCESS → FAILURE**, so every readiness axis on it is now red.

**Dependencies.** Content discovery/indexing, Editorial Notes/Updates patterns, inline Notes availability, AI Client.

**Discussion highlights.** Filed board-new on 2026-07-17 with no comments; two comments and the implementation PR arrived the following window. **Milestone churn is the defining feature of this card:** 1.4.0 → Future Release (2026-07-31) → 1.3.0 → **1.4.0**, three reversals, while PR #887 never cleared review. The milestone held still this window and the PR got worse — BLOCKED with failing checks on top of CHANGES_REQUESTED. The scheduling has moved four times; the work has moved backwards.

**What changed on 2026-09-23.** Milestone **1.4.0 → 1.6.0**. Status stays In progress. PR **#887** is still `CHANGES_REQUESTED` with failing checks.

### #923 — Introduce agent users to give AI agents an auditable identity
**Status:** In progress · **Milestone:** 1.6.0 · **Labels:** [Type] Enhancement · **Assignee(s):** gziolo · **Updated:** 2026-10-28 · **Comments:** 27 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/923

**Live refresh (2026-11-01).** Moved 1.5.0 → 1.6.0. The current authoritative implementation is #1068; prior #961 references in the dated narrative do not describe the present open implementation. Current open authoritative closing PRs: [#1068](https://github.com/WordPress/ai/pull/1068) (review — · merge DIRTY · checks FAILURE).

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** AI agents currently interact with WordPress only by borrowing a human identity — an application password over MCP, Abilities REST, or WP-CLI `--user` — so every `permission_callback` answers what a *user* may do, never what an *agent* may do, and nothing distinguishes agents from humans in `post_author`, activity logs, or `wp_ability_invoked`. A site owner cannot answer what an agent changed yesterday, or revoke an agent's access without touching a human account. Filed 2026-08-10 off the August core-AI chat's trust-ladder discussion and the February MCP workaround doc.

**Proposed approach.** Extend the user concept rather than invent a parallel identity system: a deliberately provisioned, marked account with **no interactive login** (application passwords or similar), excluded by default from user listings and author dropdowns, whose existing role is the capability ceiling. The current model stays valid; external/autonomous agents get accounts that can be granted, audited, and revoked independently of any human. Builds on shipped primitives: `permission_callback` enforcement, `wp_get_abilities()` filtering, and `wp_ability_invoked` as the audit hook. Explicitly out of scope: credential expiry/OAuth, trust tiers, and approval workflows.

**Open decisions / blockers.** JasonTheAdams' refinement list: authentication (are application passwords sufficient?), keeping user queries backwards-compatible, structuring agent-on-behalf-of-user acting, taking the **min of agent and user capabilities**, flag-vs-polymorphic user type, and whether distinct Agent roles are needed. chubes4 counterproposes a generic `actor` primitive (identity separate from the user account, multiple humans authorized per identity).

**Dependencies.** #354 (unified exposure controls) and #736 (per-feature role/user controls) as the governance siblings; upstream `WordPress/mcp-adapter#176`/`#228` approval/audit workflows; Application Passwords scoping.

**Discussion highlights.** jeffpaul ties it to the RTC direction in #324 (an agent user making content updates inside a conversation). webmyc contributes the strongest evidence: 1,276 production sites, where **50.2% of 241,614 tool calls over 90 days carry no usable agent identifier** — and a shipped lesson that agents must resolve to a real user (capabilities collapse and `wp_kses_post` strips content under `wp_set_current_user(0)`), plus that min-of-caps enforcement drifts when the exposed list and the enforced list live in two places.

**Movement (2026-08-23): five substantive replies, and then a prototype.** gziolo answered all three lines of feedback on 2026-08-17. To **webmyc**: the content-stripping case is WordPress behaving as designed — without `unfiltered_html`, content passes through `wp_kses_post()`, and that bound is the point; an agent account does not remove it. webmyc replied on 2026-08-18 with re-pulled numbers and the case that defeats the obvious fix: their write layer already extends `wp_kses_allowed_html('post')` with `script`, `style`, `iframe`, `svg`, `data-*`, and inline `style`, and it *still* dropped `<ss-admin>` — a web component belonging to a third-party plugin on a customer's site, which no allow-list can enumerate in advance. To **chubes4**: the `actor` primitive is "a compelling generalization" but a different dimension, layerable later; this issue is deliberately narrow — reuse the user primitive so attribution flows for free through `post_author`, logs, and everywhere else it already flows. To **JasonTheAdams**: the refinement list is "effectively the design checklist", with one correction to the mental model — **an assistant in the editor sidebar should not involve an agent account at all**, because it is a tool in the hands of the logged-in user, running on that user's session and capabilities. Agent accounts are for external and autonomous clients.

**⚠️ And then it got code the board cannot see.** gziolo opened PR **[#961](https://github.com/WordPress/ai/pull/961)** on 2026-08-20 — "Feat[Experiment]: Add Agent Users, dedicated accounts for AI agents", +2,439 across 11 files, labelled `[Type] Proof of Concept` — implementing exactly the approach above: a site owner creates dedicated user accounts for external agents such as MCP clients and scheduled jobs; an agent account is a normal user with a marker, so roles, capabilities, and `post_author` all keep working. The PR states it is **a draft for direction feedback**, and that **the audit-and-attribution half of this issue follows separately** once the identity approach is validated. gziolo linked it from this issue on 2026-08-21 — *"I prototyped the basic flows in #961: creating an agent account, giving it an Application Password, and seeing it on the Users screen… Feedback on the direction is very welcome, here or on the PR"* — with screenshots and a Playground link. But the PR **references** #923 without a `closing` link and has no board card, so it is a standing strict-audit failure — **one of four as of 2026-08-26**, and now **+3,318 across the same 11 files** after further work. The link exists in the conversation and not in the metadata, which is exactly the gap the classifier is built to catch. So the board's most substantive governance discussion sits In discussion under Future Release while its implementation is in the repository, unmilestoned and untracked. The refinement questions above — authentication, query back-compat, min-of-caps, flag vs polymorphic type, distinct Agent roles — are unanswered on the issue and unresolved by the PR.

**What changed on 2026-09-23.** The card moved **In discussion → In progress** and **Future Release → 1.5.0**. **#961 now declares an authoritative `closing` reference to this issue** — it is no longer an unexplained PR. The PR is +3,224/−0 across 13 files, still BLOCKED, still failing checks, still without an approving review. Docs PR **#1010** (webmyc, Needs review / 1.5.0) adds integrator guidance to the Agent Users README and is itself a board card; its merge state is **UNSTABLE** and its checks fail.

### #957 — C2PA Monitor: Pre-fill CAI Verify tool with publicly reachable attachment URL (?source=)
**Status:** In progress · **Milestone:** 1.6.0 · **Labels:** Help Wanted · **Assignee(s):** adity982 · **Updated:** 2026-10-28 · **Comments:** 2 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/957

**Live refresh (2026-11-01).** Moved Triage → In progress and into 1.6.0, assigned adity982; #1162 is authoritative. The proposed opt-in public URL filter preserves a bare-link fallback rather than guessing public reachability. Current open authoritative closing PRs: [#1162](https://github.com/WordPress/ai/pull/1162) (review — · merge BLOCKED · checks SUCCESS).

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** The link to `verify.contentauthenticity.org` carries no `?source=` pre-fill, because the CAI Verify tool fetches the image **server-side** from the URL it is given — and local, Playground, staging, and auth-gated sites are unreachable from the public internet. The issue documents this as a deliberate deferral rather than an oversight.

**Proposed approach.** Candidates include a filter-gated opt-in (`wpai_*` filter for site owners who know their URLs are public), and other heuristics — all of which the issue itself argues against.

**Open decisions / blockers.** **No reliable test for "publicly reachable" exists.** `wp_remote_head()` only proves the host can fetch itself, not that CAI's fetcher can; hostname exclusion lists (`localhost`, `*.test`, `*.local`, RFC1918, Playground URLs) still miss auth-gated staging sites and would reproduce the broken-link problem the feature is meant to avoid. This is the rare card that documents *why it should not be built yet*.

**Dependencies.** PR #459; the CAI Verify tool's server-side fetch behavior. **#954** (in-browser verification) would make this issue moot by removing the round trip entirely.

**Discussion highlights.** — *(no comments)*

### #1003 — Let the AI Workspace's tool surface come from the Abilities API
**Status:** In progress · **Milestone:** Future Release · **Labels:** — · **Assignee(s):** whyisjake · **Updated:** 2026-10-14 · **Comments:** 1 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1003

**Live refresh (2026-11-01).** Still In progress / Future Release, assigned whyisjake. Explicit ability admission and shared exposure intent remain the design context; #1014 is no longer an open authoritative closing PR in the census, so older implementation-readiness text is historical. No open authoritative closing PR for this issue appears in the primary-repository census.

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** The AI Workspace (#282, PR #1004) ships with a hand-maintained allowlist of two abilities, `ai/search-content` and `ai/propose-drafts`. Every other ability on the site, including anything a third party registers, is invisible to the assistant. That makes the workspace a chat feature. The plugin's thesis is that the Abilities API is the extension point and the workspace is its first conversational consumer.

**Proposed approach.** PR **[#1014](https://github.com/WordPress/ai/pull/1014)** (whyisjake, authoritative `Closes #1003`) lets the workspace admit tools by declaration instead of by allowlist. It is BLOCKED with failing checks and no review decision.

**Open decisions / blockers.** Which abilities are safe to admit by default, and how that interacts with exposure controls (**#354**) and per-feature access (**#736**). The parent workspace PR #1004 is itself unmerged.

**Dependencies.** #282 / #1004; the Abilities API; #354.

**Discussion highlights.** The issue uses #282's own examples — "help me configure my site navigation" cannot see a nav-menu ability — as the case for not hard-coding the tool list. One comment. Assigned to whyisjake, who also opened #1004 and #1014.

### #1063 — Add a `core/terms-query` ability (taxonomies, categories, tags)
**Status:** In progress · **Milestone:** 1.6.0 · **Labels:** [Type] Enhancement · **Assignee(s):** jorgefilipecosta, muneeb-ashraf · **Updated:** 2026-10-29 · **Comments:** 6 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1063

**Live refresh (2026-11-01).** Current open authoritative closing PRs: [#1084](https://github.com/WordPress/ai/pull/1084) (review — · merge DIRTY · checks SUCCESS); [#1099](https://github.com/WordPress/ai/pull/1099) (draft · review — · merge BLOCKED · checks SUCCESS).

**Problem / goal.** Agents cannot reliably discover categories, tags and taxonomy terms through the ability layer.

**Proposed approach.** Provide core/terms-query with taxonomy/query filters, pagination and REST-equivalent permissions.

**Open decisions / blockers.** Two open PRs (#1084 and #1099) both authoritatively close this issue; coordinate implementations rather than counting them as two features.

**Dependencies.** #40; taxonomy exposure in schemas; REST terms permissions.

**Discussion highlights.** gziolo standardized collection-query naming and noted that schema enums can describe available taxonomies without a separate taxonomy-list ability. Both implementation candidates remain open.

### #1064 — Add a `core/comments-query` ability
**Status:** In progress · **Milestone:** 1.6.0 · **Labels:** [Type] Enhancement · **Assignee(s):** jorgefilipecosta · **Updated:** 2026-10-29 · **Comments:** 2 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1064

**Live refresh (2026-11-01).** No open authoritative closing PR for this issue appears in the primary-repository census.

**Problem / goal.** Suggest Reply, Workspace and MCP clients need a shared permission-checked way to read comments or threads.

**Proposed approach.** Add core/comments-query with ID/list modes, thread and status filters, pagination, and moderator-only fields.

**Open decisions / blockers.** Keep approved-comment and private-field access aligned with REST. Migrating Suggest Reply is a follow-up, not implied by adding the ability.

**Dependencies.** #40; WP_REST_Comments_Controller; separately carded PR #1100.

**Discussion highlights.** The issue is assigned jorgefilipecosta. A contributor reports single-comment lookup in #1100, but that PR has no authoritative closing reference in the census; its direct board card supplies its coverage.

### #1136 — New Experiment: AI-generated Topic Pages with a narrative overview and content timeline
**Status:** In progress · **Milestone:** 1.6.0 · **Labels:** [Type] Enhancement, Help Wanted · **Assignee(s):** — · **Updated:** 2026-10-20 · **Comments:** 2 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1136

**Live refresh (2026-11-01).** No open authoritative closing PR for this issue appears in the primary-repository census.

**Problem / goal.** Chronological archives do not explain how a topic developed or connect a site’s reporting into an overview.

**Proposed approach.** Generate a topic summary, cited narrative overview and timeline, with editorial review and theme-facing blocks.

**Open decisions / blockers.** Settle publication/update behavior, minimum coverage threshold and citation quality before treating the demo as accepted implementation.

**Dependencies.** Taxonomy-term topics, post retrieval and generation; editorial block presentation.

**Discussion highlights.** A contributor posted a working demo with category/tag editing and three frontend blocks. The board is In progress, but the census has no authoritative open closing PR.

### #1203 — New Experiment: Natural-language admin navigation in the command palette
**Status:** In progress · **Milestone:** 1.6.0 · **Labels:** [Type] Enhancement · **Assignee(s):** — · **Updated:** 2026-10-28 · **Comments:** 1 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1203

**Live refresh (2026-11-01).** Current open authoritative closing PRs: [#1250](https://github.com/WordPress/ai/pull/1250) (draft · review — · merge BLOCKED · checks FAILURE).

**Problem / goal.** The command palette finds labels/keywords, but users often describe an administrative goal in natural language.

**Proposed approach.** Add an AI fallback that chooses up to three already-registered commands and runs their existing callbacks.

**Open decisions / blockers.** Keep selection bounded to real commands; settle the Admin Experiments presentation and interaction behavior.

**Dependencies.** Command palette registrations/keywords; Gutenberg #84834 and Core Trac #66322 are referenced in the proposal.

**Discussion highlights.** A maintainer asked for an Admin Experiment named Command Palette AI Search. The issue is In progress and #1250 authoritatively closes it.

### #1220 — Meta Description: generated value not saved when Rank Math is active
**Status:** In progress · **Milestone:** 1.6.0 · **Labels:** [Type] Bug · **Assignee(s):** — · **Updated:** 2026-10-28 · **Comments:** 0 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1220

**Live refresh (2026-11-01).** Current open authoritative closing PRs: [#1223](https://github.com/WordPress/ai/pull/1223) (review CHANGES_REQUESTED · merge BLOCKED · checks FAILURE).

**Problem / goal.** Generated Meta Descriptions appear in the editor but disappear after saving when Rank Math is active because its meta key is not REST-exposed.

**Proposed approach.** Register the Rank Math description meta key for REST access, or supply a compatible adapter.

**Open decisions / blockers.** Verify persistence on the supported Rank Math path and keep the fix scoped to active-plugin integration.

**Dependencies.** Rank Math rank_math_description, editPost meta and REST registration.

**Discussion highlights.** The issue has no comments; #1223 supplies an authoritative closing reference. It remains In progress in 1.6.0.

### #1221 — Editorial Notes: Fails to create Notes when a block has multiple Note threads
**Status:** In progress · **Milestone:** 1.6.0 · **Labels:** [Type] Bug · **Assignee(s):** yogeshbhutkar · **Updated:** 2026-10-28 · **Comments:** 0 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1221

**Live refresh (2026-11-01).** Current open authoritative closing PRs: [#1222](https://github.com/WordPress/ai/pull/1222) (draft · review CHANGES_REQUESTED · merge BLOCKED · checks FAILURE).

**Problem / goal.** Core Notes now stores noteId as an array for multiple threads; Editorial Notes passes that array as a parent ID and gets rest_invalid_param.

**Proposed approach.** Handle multiple note IDs and create/reply to the intended thread using the current Core Notes contract.

**Open decisions / blockers.** Test blocks with existing threads and generated suggestions, including the reported Invalid parameter(s): parent path.

**Dependencies.** Gutenberg #75147; block metadata.noteId and Editorial Notes.

**Discussion highlights.** No issue comments yet. #1222 authoritatively closes the issue; the board remains In progress in 1.6.0.

### #1240 — Only register the plugin's copies of `core/settings-get`, `core/users-query` and `core/content-query` when WordPress core does not provide them
**Status:** In progress · **Milestone:** 1.6.0 · **Labels:** [Type] Enhancement, Help Wanted, Security hardening · **Assignee(s):** — · **Updated:** 2026-10-29 · **Comments:** 0 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1240

**Live refresh (2026-11-01).** Current open authoritative closing PRs: [#1251](https://github.com/WordPress/ai/pull/1251) (review — · merge BLOCKED · checks FAILURE).

**Problem / goal.** The plugin unconditionally replaces native Core copies of settings-get, users-query and content-query, potentially shadowing newer Core fixes/contracts.

**Proposed approach.** Stand down when Core already registers the ability while preserving plugin copies on older WordPress versions.

**Open decisions / blockers.** Choose ability-existence vs version checks and whether an explicit development override is needed; test both Core and fallback paths.

**Dependencies.** #1206–#1208; wp_abilities_api_init and native Core ability registrations.

**Discussion highlights.** The issue has no comments; #1251 authoritatively closes it. It remains In progress under 1.6.0.

### #1241 — `core/content-query` author visibility counts published posts in post types that are not publicly viewable
**Status:** In progress · **Milestone:** 1.6.0 · **Labels:** [Type] Bug · **Assignee(s):** — · **Updated:** 2026-10-30 · **Comments:** 5 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1241

**Live refresh (2026-11-01).** No open authoritative closing PR for this issue appears in the primary-repository census.

**Problem / goal.** content-query and users-query disagree on public-author visibility when an abilities-exposed post type is not publicly viewable.

**Proposed approach.** Restrict the author count to viewable post types, land the fix in Core first, then sync the mirrored class into the plugin.

**Open decisions / blockers.** The corrected report limits incremental disclosure to slug/existence confirmation; it does not claim that readable-post author fields leak private names.

**Dependencies.** Core Trac #66268, wordpress-develop#15181 and Core changeset 65045; mirrored Content ability.

**Discussion highlights.** gziolo confirmed the fix was committed to Core on 30 October and can now be brought here. The plugin issue remains open in 1.6.0, with no authoritative open closing PR in this census.

## Backlog (5)

### #142 — Frontend chat agent powered by site content
**Status:** Backlog · **Milestone:** Future Release · **Labels:** [Type] Enhancement, Needs Design · **Assignee(s):** — · **Updated:** 2026-08-05 · **Comments:** 3 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/142

**Live refresh (2026-11-01).** No open authoritative closing PR for this issue appears in the primary-repository census.

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** Optional experiment exposing a public-facing "chat with my site" UI that answers visitor questions using the site's own published content (plus owner-supplied references) via RAG on the existing WP AI Client stack. Targets site visitors; doubles as a reference pattern for Abilities API + WP AI Client serving public UX.

**Proposed approach.** Floating chat bubble (likely a block for Site Editor placement). Owners choose indexed content. Pipeline: chunk posts/pages, embed passages, store in DB; incremental reindex on post changes. A reusable retrieval Ability returns top-k chunks with metadata (title, excerpt, permalink). Chat endpoint assembles question + retrieved passages, routes each turn through WP AI Client; responses cite/link back to source content.

**Open decisions / blockers.**
- Embeddings as JSON vs dedicated vector column?
- Streaming required for v1 or single-shot acceptable?
- Expose a "developer mode" to override the default prompt?
- v1: index only public content (avoid permission complexity); ship one UI pattern (bubble); analytics minimal/deferred.

**Dependencies.** WP AI Client; Abilities API; local embeddings table. Out of scope v1: admin-only assistants, multi-channel messaging, advanced bot workflows.

**Discussion highlights.** —

### #186 — Add tone adjustment controls for AI-generated content
**Status:** Backlog · **Milestone:** Future Release · **Labels:** [Type] Enhancement · **Assignee(s):** — · **Updated:** 2026-03-10 · **Comments:** 4 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/186

**Live refresh (2026-11-01).** No open authoritative closing PR for this issue appears in the primary-repository census.

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** Add tone/style controls (casual, formal, technical) to AI-generated/rewritten editor content, letting users guide voice without manual prompt editing. Built on existing Abilities + prompt infra.

**Proposed approach.** Define supported tone options + UI selection; ensure tone consistently influences output; work across relevant editor experiments; stay extensible. Contributor proposal: a `tones.js` config, a `ToneSelector` component in a `PluginDocumentSettingPanel` sidebar, an "Apply to" scope selector (selection / paragraph / whole post), and inline accept-or-discard review.

**Open decisions / blockers.**
- Is tone a **modifier** for existing experiments (Title, Excerpt, Alt Text, Summary) or a **standalone** body-content rewrite (which needs new rewrite functionality)?
- Which subset of text-generation experiments to target.
- Whether tone modes make sense cross-language.

**Dependencies.** Existing Abilities + prompt infra; relates to Content Generation #297 (Change Tone) and Personas #188.

**Discussion highlights.** itsgajendraSingh volunteered + shared wireframes. jeffpaul requested wireframes/userflows before implementation and pinged karmatosed on whether tone should target each text option or a subset.

### #297 — New experiment: Content Generation
**Status:** Backlog · **Milestone:** Future Release · **Labels:** [Type] Enhancement, Needs Design · **Assignee(s):** karmatosed · **Updated:** 2026-10-14 · **Comments:** 3 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/297

**Live refresh (2026-11-01).** October discussion reports promising block generation but recurring timeouts when context grows, explicitly linking async proposal #1132. jeffpaul invited an experiment PR; no authoritative open closing PR is present. No open authoritative closing PR for this issue appears in the primary-repository census.

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** Cure "blank page syndrome" by letting users generate full post content or expand ideas natively in the Block Editor as a **co-authoring** experience — reducing time-to-publish.

**Proposed approach.** Three entry points: an empty-state "Generate Draft" button, a top-toolbar "Sparkle" AI Assistant icon (popover/command bar), and a `/ai` slash command. The Command Bar has a multi-line input, a Context Pill (Post Title / Selected Block), Generate/Cancel, and preset chips (Write Intro, Outline, Conclusion). A "Rewriter" adds an "AI Edit" button to the inline selection toolbar with Quick Actions (Shorten, Expand, Fix Grammar, Change Tone) + custom prompts. Context (title + existing content up to token limit) goes via the AI Client. Output is Markdown/HTML parsed into native Block Objects; streaming uses a "ghost typing" effect with Stop. Review: floating Keep/Try Again/Discard; rewrites show a purple "diff" state with Accept/Reject.

**Open decisions / blockers.**
- Toolbar icon choice (Sparkle tentative).
- Whether native WP markup is feasible vs. a Markdown/HTML intermediary.
- Just-in-time auth: trigger Connectors if available, else error to Settings → Connectors.

**Dependencies.** AI Client (text-gen); Gutenberg block parsing/toolbar; Connectors; relates to Content Resizing + Tone Adjustment (#186).

**Discussion highlights.** Product definition by linawiezkowiak, lwoodmansee, rachaelcortellessa; technical review by dkotter. jeffpaul tentatively assigned karmatosed for mockups.

---

### #1132 — Implement Asynchronous & Batch Processing for AI Requests
**Status:** Backlog · **Milestone:** Future Release · **Labels:** [Type] Enhancement · **Assignee(s):** — · **Updated:** 2026-10-28 · **Comments:** 2 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1132

**Live refresh (2026-11-01).** No open authoritative closing PR for this issue appears in the primary-repository census.

**Problem / goal.** Synchronous provider calls occupy PHP workers and can time out, particularly as experiments process more context.

**Proposed approach.** Move long operations to background jobs, use provider batch/async APIs where available, and return progress through polling or webhooks.

**Open decisions / blockers.** Choose the queue, retries, status contract and division between client libraries and the plugin. This is a proposal, not evidence that a general async runtime shipped.

**Dependencies.** #1219; PHP/WP AI Client capabilities; background job scheduling.

**Discussion highlights.** jeffpaul asks whether PHP/WP client updates are needed. The issue is Backlog / Future Release, with no authoritative open closing PR.

### #1219 — Proposal: Context Caching and Asynchronous Job Dispatching for AI Operations
**Status:** Backlog · **Milestone:** Future Release · **Labels:** — · **Assignee(s):** — · **Updated:** 2026-10-28 · **Comments:** 1 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1219

**Live refresh (2026-11-01).** No open authoritative closing PR for this issue appears in the primary-repository census.

**Problem / goal.** Repeated context and synchronous generation can waste inference work and occupy constrained PHP worker pools.

**Proposed approach.** Propose deterministic provider/model/payload cache keys plus an async dispatcher and job-status API.

**Open decisions / blockers.** Cache eligibility, invalidation, privacy, TTLs, queue ownership and progress contracts still require agreement. The reporter’s benchmark claims are not independently verified here.

**Dependencies.** #1132; object caching and background scheduling.

**Discussion highlights.** A maintainer cross-linked #1132. This remains Backlog / Future Release without an authoritative open closing PR.

## To do (11)

### #32 — Add AI Playground interface (prompt testing & debug tools)
**Status:** To do · **Milestone:** Future Release · **Labels:** — · **Assignee(s):** — · **Updated:** 2026-05-04 · **Comments:** 3 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/32

**Live refresh (2026-11-01).** No open authoritative closing PR for this issue appears in the primary-repository census.

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** An optional "AI Playground" admin screen for advanced users to test prompts, inspect responses, and tweak model settings (temperature, max tokens), with debug info (raw response, token count, latency). Disabled by default.

**Proposed approach.** A module under `/features/ai-playground/` with prompt input/response UI, model config controls, response/debug inspection, block-editor-matching responsive UI, and developer hooks. Persisted advanced settings; debug info only when enabled.

**Open decisions / blockers.**
- Reuse Felix Arntz's existing AI Services Playground (several thousand LOC to port + review) vs. build from scratch.
- Requires new plumbing: a general-purpose REST endpoint for prompting + a REST endpoint to list models.
- Which subset of AI Services Playground features to port.

**Dependencies.** WP AI Client (general prompt + list-models REST endpoints, which felixarntz offered to implement); felixarntz's ai-services plugin as reference.

**Discussion highlights.** felixarntz noted the high complexity and offered to contribute his implementation; recommended stakeholders install AI Services (Tools → AI Playground) and report which features to port. JasonTheAdams confirmed that's the goal; felixarntz said building from scratch has no real upside.

### #190 — Add site-wide AI-powered content insights
**Status:** To do · **Milestone:** Future Release · **Labels:** [Type] Enhancement · **Assignee(s):** yogeshbhutkar · **Updated:** 2026-06-30 · **Comments:** 2 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/190

**Live refresh (2026-11-01).** No open authoritative closing PR for this issue appears in the primary-repository census.

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** Explore AI insights analyzing content across the whole site — themes, gaps, trends, opportunities. Distinct from editor-level assistance; for site owners/editors planning strategy. Experimental; avoids automated changes.

**Proposed approach.** Early concept: introduce insight verticals based on post metadata, trading some precision for lower context size. First iteration may stay synchronous, persist the latest run, and start with a smaller subset of insight verticals before expanding.

**Open decisions / blockers.**
- Which insight verticals make the v1 cut (current mockup may include too many).
- How much metadata/context is enough to produce useful insights without excessive cost.
- Admin presentation details and performance/cost approach still need documentation.

**Dependencies.** WP AI Client; multi-post/content-type querying. Overlaps the "Strategic Content Planning"/"Site Querying" use cases of #282; could share its RAG-lite retrieval.

**Discussion highlights.** yogeshbhutkar shared a high-fidelity mockup and proposed metadata-driven insight verticals. dkotter liked the concept and design direction, while noting usefulness needs validation and v1 should probably trim the number of insight types.

### #324 — Evolve Refine from Notes into collaborative and agentic editorial workflows
**Status:** To do · **Milestone:** 1.6.0 · **Labels:** [Type] Enhancement · **Assignee(s):** zeus2611 · **Updated:** 2026-10-29 · **Comments:** 7 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/324

**Live refresh (2026-11-01).** Moved In discussion → To do and 1.4.0 → 1.6.0; assigned zeus2611. The census has no authoritative open closing PR. No open authoritative closing PR for this issue appears in the primary-repository census.

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** Today Review Notes and Refine from Notes are separate manual steps, limiting a cohesive, collaborative, automated editorial workflow. Following #289, explore iterations balancing automation with user control and transparency.

**Proposed approach.** Four exploratory threads (may split): (1) **Real-Time Collaboration with a "WordPress AI" user** — refinements appear as live, attributable edits like any collaborator (real user or RTC virtual user); (2) **unified "Review & Refine" agentic flow** — AI generates Notes → user reviews/accepts → AI applies in one pass; (3) integration with **Chat Workspace (#282)** surfacing named agent actions ("Review my draft", "Refine my draft") from both Post Editor and Chat; (4) note-resolution + revision traceability — a "WordPress AI" confirming comment + link to a visual revision/diff per update (may need an auto-save per Note).

**Open decisions / blockers.**
- Whether "WordPress AI" must be a real user or RTC supports a virtual user.
- Whether to interject review points mid-process.
- Auto-save-per-Note requirement for diffs.

**Dependencies.** Gutenberg RTC (must stabilize post-WP 7.0; full inclusion targeted WP 7.1); Chat Workspace #282; follow-up to #289.

**Discussion highlights.** jeffpaul moved it out a couple releases to let Gutenberg RTC stabilize, avoiding pinning a specific Gutenberg version until WP 7.1 ships RTC.

### #954 — C2PA Monitor: In-browser cryptographic verification via @contentauth/sdk
**Status:** To do · **Milestone:** 1.6.0 · **Labels:** Help Wanted · **Assignee(s):** — · **Updated:** 2026-10-28 · **Comments:** 5 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/954

**Live refresh (2026-11-01).** Moved Triage → To do and into 1.6.0. Maintainer discussion requires hashing the original image bytes, favors official c2pa-web/WASM for browser display, and separates browser results from trusted server storage. No open authoritative closing PR for this issue appears in the primary-repository census.

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** The current implementation links out to the CAI Verify tool, which requires the user to download the original image and drag it in — heavy friction, and impossible on auth-gated or private sites whose attachment URLs the Verify tool's fetcher cannot reach.

**Proposed approach.** Integrate the C2PA JavaScript SDK (`@contentauth/sdk`, targeting the stable browser-capable WASM bundle at 1.4.0) to verify credentials in the browser directly from the Media Library, the attachment details panel, or Edit Media — loading the WASM bundle only when the user explicitly asks to verify, then fetching the raw JUMBF manifest locally.

**Open decisions / blockers.** Bundle weight and load strategy (explicit user action is the stated mitigation); which surfaces get the control.

**Dependencies.** PR #459; `@contentauth/sdk` 1.4.0; the manifest bytes #953 would decode server-side, which this would verify client-side.

**Discussion highlights.** — *(no comments)*

### #956 — C2PA Monitor: Preserve C2PA manifests through WordPress GD/Imagick subsize pipeline
**Status:** To do · **Milestone:** 1.6.0 · **Labels:** Help Wanted · **Assignee(s):** — · **Updated:** 2026-10-28 · **Comments:** 2 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/956

**Live refresh (2026-11-01).** Moved Triage → To do and into 1.6.0. Later maintainer research rejects copying/preserving the original manifest onto resized bytes; fresh signing depends on WordPress becoming a signer. See #1058. No open authoritative closing PR for this issue appears in the primary-repository census.

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** WordPress generates intermediate image sizes through GD and Imagick. **Both pipelines strip all APP markers — including APP11/JUMBF — when re-encoding JPEG, and strip auxiliary chunks from PNG and WebP.** Every generated thumbnail, medium, and large therefore carries no C2PA manifest, so any consumer that reaches an image through a subsize (crop tools, CDNs, social embeds) sees unsigned content even when the original is signed.

**Proposed approach.** Two candidates: post-process each generated subsize by copying the raw JUMBF bytes from the sidecar back into the sub-image on `wp_generate_attachment_metadata`, or hook into the GD/Imagick editors so the markers survive re-encoding in the first place.

**Open decisions / blockers.** Whether re-embedding a manifest into a derived, re-encoded image is even valid under C2PA — a manifest asserts provenance for specific bytes, and the subsize bytes are different bytes. The issue does not settle this, and it is the question that decides whether either approach is legitimate.

**Dependencies.** `WP_Image_Editor_GD` / `WP_Image_Editor_Imagick`; `wp_generate_attachment_metadata`; PR #459's sidecar storage.

**Discussion highlights.** — *(no comments)*

### #962 — Tracking: Implement Embedding Support
**Status:** To do · **Milestone:** 1.6.0 · **Labels:** [Type] Overview · **Assignee(s):** dkotter · **Updated:** 2026-10-28 · **Comments:** 3 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/962

**Live refresh (2026-11-01).** Moved In discussion → To do and into 1.6.0. The checklist now records shipped substrate work; jeffpaul says the release should focus on experiments that build on embeddings. #943 is closed unmerged, so older implementation references are historical. No open authoritative closing PR for this issue appears in the primary-repository census.

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** Give the plugin a single tracked plan for embedding support, after the first attempt shipped as one large feature PR (#892) and was switched off four days later by #946. The issue states the corrective directly: existing work (**#683**, **#891**, **#943**) "should be divided into smaller, independently reviewable PRs rather than combining foundational architecture and user-facing features into large feature PRs."

**Proposed approach.** Seven ordered steps: (1) add embedding support from the PHP AI Client via [`php-ai-client#274`](https://github.com/WordPress/php-ai-client/pull/274); (2) storage and CRUD for embeddings; (3) background synchronization and large-scale processing; (4) low-level similarity and calculation utilities; (5) build features — semantic search (**#844**), frontend chat (**#142**) — on the shared foundation; (6) document the architecture and developer APIs; (7) complete the remaining embedding work.

**Open decisions / blockers.** **Step one's blocker was approved this window.** dkotter said the work #946 removed gets re-enabled "once those changes are approved" upstream; `php-ai-client#274` went **APPROVED / CLEAN on 2026-08-25 22:23 UTC** and is awaiting merge. Beyond that, the ownership question the two competing semantic-search PRs raise (**#891** vs **#943**) is not resolved by this issue; it is deferred by decomposing both — and **#976** now reframes it as "which callers migrate onto the shared storage layer" rather than "which branch wins".

**Dependencies.** `php-ai-client#274` (hard blocker on step 1); `generate_embeddings()` in `includes/helpers.php`; #892's vendored `SDK_Overlay`, currently not loaded; #683 / #891 / #943; downstream #844 and #142.

**Discussion highlights.** **The most substantive upstream verification this document has recorded from a contributor.** ColinM-sys tested `php-ai-client#274` end to end against a local Ollama on 2026-08-22: unit suite green on PHP 7.4–8.5, 36/36 live cases passing, and the no-model auto-selection that #274 removes reproduced on `trunk`. The finding that matters for step 1: **#274 removes `usingProvider()` and `usingModelPreference()` from `EmbeddingBuilder` in favour of a required `usingProviderModel()`** — and `generate_embeddings()` calls both removed methods while the #891/#943 semantic-search callers pass `model_preference`. Re-enabling embeddings is therefore a **caller migration, not a revert of #946**.

---

**What changed this window — the plan started executing, and the plan's own card did not record it.** Two of the seven checklist items arrived as PRs:

- **[#975](https://github.com/WordPress/ai/pull/975)** (dkotter, 2026-08-25 20:52, +1,144/−292 across 19 files, repo milestone 1.4.0, `[Status] Blocked`) — **step 1**. Pulls #274's changes into the vendored `Vendor` directory, rewrites `generate_embeddings()` for the required-model API, loads `SDK_Overlay` again (undoing #946), and re-adds a temporary `wp ai embeddings generate` WP-CLI command to be removed before merge. The body is candid about its own status: *"While the upstream PR hasn't been merged yet, I think it's close so this PR gets us started."*
- **[#976](https://github.com/WordPress/ai/pull/976)** (ColinM-sys, 2026-08-26 04:50, +2,027/−1 across 11 files) — **step 2**, and the storage layer this dossier recorded as volunteered. It is `Embedding_Store` as described and more: a portable `wpai_embeddings` table created via `dbDelta` on first write, an `Embedding_Repository` (upsert, chunk-ordered reads, content-hash staleness check, bounded newest-first IDs, keyset-paginated iteration, scoped deletes), and a `Vector_Codec` packing little-endian float32 **in MariaDB's `VECTOR` byte layout** so #683's `MariaDB_Index_*` backend could implement the same interface against the same bytes. The unique key is `(object_type, object_id, provider, model, chunk_index)` and every read is scoped to provider + model, so a model switch is an explicit `delete_for_model()` re-index rather than silent corruption. 51 tests, 93.2% patch coverage, clean lint and phpstan. **It is explicitly not blocked on #274 and could be reviewed today.**

**⚠️ Neither PR is carded, neither uses a closing keyword, and this issue's own checklist still shows seven unchecked boxes with no PR links** — despite the issue instructing that "links to the relevant issues and PRs should be added to the checklist above as the work is defined." The card reads In progress; the card's body reads as though nothing has started. Both PRs are `unexplained` in the coverage audit for exactly that reason.

**What changed on 2026-09-23.** The gate and the first two steps are no longer in flight — they merged. [`php-ai-client#274`](https://github.com/WordPress/php-ai-client/pull/274) merged **2026-08-31 16:44 UTC**. **#975** merged the same day at **20:18** (dkotter), re-enabling the vendored embedding path against the required-model API. **#976** merged **2026-09-02** (ColinM-sys), the storage and CRUD layer. **#993** (dkotter, merged 2026-09-14, +1,616/−36) added embedding similarity calculations, also uncarded. The card itself moved **In progress → In discussion / Needs decision** and stayed on 1.4.0. Two later checklist items were filed as their own issues with **empty bodies**: **#1036** (background synchronization, Triage, unmilestoned) and **#1037** (architecture and API docs, In progress, unmilestoned, closing PR **#1042**). Background sync of *post* embeddings is a separate carded PR, **#1041**, under **1.5.0**. `php-ai-client#242` was de-carded. `php-ai-client` **1.5.0** (2026-09-16) ships #274.

### #1058 — C2PA: new Content Credentials for generated sub-sizes
**Status:** To do · **Milestone:** 1.6.0 · **Labels:** Help Wanted · **Assignee(s):** Maurice1969DB · **Updated:** 2026-10-28 · **Comments:** 5 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1058

**Live refresh (2026-11-01).** No open authoritative closing PR for this issue appears in the primary-repository census.

**Problem / goal.** Generated image sizes lose Content Credentials even when the original retains its manifest; copying the original manifest cannot validate against resized bytes.

**Proposed approach.** Verify the original server-side, then sign fresh manifests for each derivative with the original as a parent ingredient.

**Open decisions / blockers.** Signing identity/key ownership and trusted server verification remain prerequisites. The proposed PHP verifier requires PHP 8.3 and is new; maintainer discussion does not treat copying manifests as a valid fallback.

**Dependencies.** #956, #954, #1071; WordPress image processing; Core Trac #65952.

**Discussion highlights.** lnispel explains that WordPress becoming a signer is the prerequisite; until then the original remains canonical. Browser verification does not supply a server-trusted result.

### #1071 — Add media content verification actions
**Status:** To do · **Milestone:** 1.6.0 · **Labels:** [Type] Enhancement, Help Wanted · **Assignee(s):** Maurice1969DB · **Updated:** 2026-10-28 · **Comments:** 4 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1071

**Live refresh (2026-11-01).** No open authoritative closing PR for this issue appears in the primary-repository census.

**Problem / goal.** Content Verification needs manual entry points for existing attachments, not only upload-time detection.

**Proposed approach.** Add supported-media bulk actions, individual Verify content actions and WP-CLI verification using a shared processing/result path.

**Open decisions / blockers.** Settle the supported verifier and trust anchors, re-verification/force behavior and large-library processing. The assignee explicitly says implementation is waiting on the verifier decision.

**Dependencies.** #459, #954 and #1058; browser vs server verification boundaries.

**Discussion highlights.** Maurice1969DB offers cross-checking against c2patool and notes c2pa-web remote-manifest/trust defaults. Assignment should not be read as work already in progress; the board says To do.

### #1079 — Rename Abilities prefix to either `core-experimental/*` or `ai/*` for future compatibility
**Status:** To do · **Milestone:** 1.6.0 · **Labels:** [Type] Enhancement · **Assignee(s):** jorgefilipecosta · **Updated:** 2026-10-29 · **Comments:** 1 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1079

**Live refresh (2026-11-01).** No open authoritative closing PR for this issue appears in the primary-repository census.

**Problem / goal.** Experimental core/* ability contracts can collide with later native Core APIs and leave no clean migration path.

**Proposed approach.** Consider core-experimental/* or ai/* names so a future Core implementation can be wrapped or deprecated safely.

**Open decisions / blockers.** A maintainer says the issue may become obsolete if development moves into a shared package and Core-first workflow. A final namespace change is not recorded.

**Dependencies.** #40; Core ability promotion; shared package/Core-first development direction.

**Discussion highlights.** The board retains this as To do in 1.6.0, assigned jorgefilipecosta. The latest comment questions whether the proposed rename remains necessary.

### #1174 — Editorial Notes: Notes can be attached to stale block client IDs when the editor changes mid-request
**Status:** To do · **Milestone:** 1.6.0 · **Labels:** [Type] Bug · **Assignee(s):** yogeshbhutkar · **Updated:** 2026-10-28 · **Comments:** 2 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1174

**Live refresh (2026-11-01).** No open authoritative closing PR for this issue appears in the primary-repository census.

**Problem / goal.** Editorial Notes can attach results to stale client IDs if a block is deleted or Show template rebuilds the block tree while generation is running.

**Proposed approach.** Re-use the shared helper from #1137 and re-resolve/check block identity before creating the note.

**Open decisions / blockers.** Cover both template toggling and deletion; do not create a note on a nonexistent block.

**Dependencies.** Shared helper #1137; editor block lifecycle and Editorial Notes request handling.

**Discussion highlights.** yogeshbhutkar offered to take the fix once #1137 merged; a maintainer then confirmed it had merged. The issue remains To do, with no authoritative open closing PR.

### #1188 — Markdown Feeds: detect and warn when another plugin already serves Markdown to agents
**Status:** To do · **Milestone:** 1.6.0 · **Labels:** — · **Assignee(s):** dhrupo · **Updated:** 2026-10-28 · **Comments:** 2 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1188

**Live refresh (2026-11-01).** No open authoritative closing PR for this issue appears in the primary-repository census.

**Problem / goal.** Other Markdown-serving plugins can answer the same requests and print duplicate alternate links, making output and cache behavior ambiguous.

**Proposed approach.** Detect active overlapping plugins, name them in the experiment description, and document conflicts; separately decide a shared detect-and-defer policy.

**Open decisions / blockers.** The first proposal warns without changing output. Warn vs defer remains open across Markdown Feeds, llms.txt and Meta Description.

**Dependencies.** #1166 and #918; Markdown request negotiation and plugin detection.

**Discussion highlights.** Discussion references PR #1238 for the warn-only part. Its census relationship is fallback-branch, so it is not recorded as an authoritative closing PR. The board still says To do.

## Triage (1)

### #1017 — New Experiment: AI-assisted custom block creation
**Status:** Triage · **Milestone:** Future Release · **Labels:** [Type] Enhancement · **Assignee(s):** — · **Updated:** 2026-10-16 · **Comments:** 4 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1017

**Live refresh (2026-11-01).** Still the only Triage issue. zeus2611 offered to port the exploration after adapting it to the AI Client, settings and WordPress standards; georgestephanis confirmed a repository invite on 16 October. Four comments are now recorded; no authoritative open closing PR is present. No open authoritative closing PR for this issue appears in the primary-repository census.

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** Explore an experiment that creates custom WordPress blocks from a natural-language prompt, informed by Automattic's former Telex project. The user describes what they want; the configured provider decides whether the result should be a pattern, a block style, a block variation, or a custom block, and generates something usable.

**Proposed approach.** Start from [georgestephanis/ai-block-creator](https://github.com/georgestephanis/ai-block-creator), which the issue names as a working exploration, and bring the idea into the plugin as an experiment.

**Open decisions / blockers.** Which of the four output kinds is in scope for a first version, and where the UI lives. Future Release, Triage, one comment.

**Dependencies.** The configured AI provider; block registration APIs. Adjacent to **#951** (AI block labels), which is the much smaller List View labeling idea from the same person.

**Discussion highlights.** One comment. Filed as an enhancement, not a specification.

## Needs review (6)

### #189 — Explore an admin Site Agent for executing WordPress actions
**Status:** Needs review · **Milestone:** 1.6.0 · **Labels:** [Type] Enhancement · **Assignee(s):** Vrishabhsk · **Updated:** 2026-10-23 · **Comments:** 4 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/189

**Live refresh (2026-11-01).** Promoted Backlog → Needs review and Future Release → 1.6.0; assigned Vrishabhsk, with #1214 as the authoritative implementation link. Current open authoritative closing PRs: [#1214](https://github.com/WordPress/ai/pull/1214) (review — · merge DIRTY · checks FAILURE).

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** Explore a conversational Site Agent letting administrators perform WordPress actions through natural-language prompts — creating posts, installing plugins, updating settings, exporting content. Targets admins who want to operate by intent rather than navigating UI.

**Proposed approach.** Map natural-language prompts to explicit, verifiable WordPress actions, designed with strong security, permissions, and auditability from the start; may gate behind filters/flags. Acceptance: prompts map to explicit verifiable actions; all actions respect roles/capabilities; execution is transparent and auditable; opt-in and disabled by default.

**Open decisions / blockers.**
- Whether to gate behind filters/flags.
- No design or technical mechanism specified yet (high-level exploration).

**Dependencies.** WP capabilities/roles; an action-execution + audit layer. Related to the AI Workspace (#282) middleware/tools model and prompt extensibility (#192).

**Discussion highlights.** —

### #282 — Chat experiment: Integration outside the editor and outside single-task AI use
**Status:** Needs review · **Milestone:** 1.6.0 · **Labels:** [Type] Enhancement, Needs Design · **Assignee(s):** whyisjake · **Updated:** 2026-10-28 · **Comments:** 1 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/282

**Live refresh (2026-11-01).** Moved In progress → Needs review and Future Release → 1.6.0; ownership is now whyisjake. #1004 remains the authoritative closing PR. Workspace follow-up PRs without links are independently audited. Current open authoritative closing PRs: [#1004](https://github.com/WordPress/ai/pull/1004) (review — · merge DIRTY · checks SUCCESS).

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** A global, conversational "AI Workspace" screen in wp-admin (styled after the Site Editor) for multi-step, context-aware interactions beyond single-field helpers — content planning, gap analysis, multi-post generation, site querying, code snippets. Bridges discrete editorial tasks and broader site management.

**Proposed approach.** Full-screen React app under "AI Experiments"; a Block Editor toolbar "Open in Workspace" hands off current post context. Central chat feed; context-scope selector — "Site Context" (RAG) vs "General Knowledge" (base model). Actionable artifacts ("Create Draft Post", "Copy Code"); data results render via **DataViews** for click-through editing. **Security middleware**: model never touches the DB directly; a PHP layer enforces `current_user_can()` per tool — denials returned to the AI. **RAG-lite** two-step retrieval with hard limits: Search Tool returns ≤20 titles/excerpts; AI reads full bodies of ≤5 posts; large audits rejected gracefully. Needs a strong-reasoning, function-calling model. Co-pilot tone: asks clarifying questions; **never executes destructive actions** — lists items for manual deletion.

**Open decisions / blockers.**
- Show a modal confirmation summary before bulk `wp_insert_post` calls? (Recommendation: Yes.)
- Context token limits / graceful failure for huge libraries.
- Mobile degradation (likely non-MVP).

**Dependencies.** WP AI Client; DataViews/DataForms; function-calling model; PHP middleware/capabilities. Overlaps Site Agent (#189) and insights (#190).

**Discussion highlights.** jeffpaul tentatively assigned karmatosed for mockups. Product definition by linawiezkowiak, lwoodmansee, rachaelcortellessa; technical review by dkotter.

**What changed on 2026-09-23.** The card moved **Backlog → In progress**. The implementation is PR **[#1004](https://github.com/WordPress/ai/pull/1004)** (whyisjake, opened 2026-09-04, authoritative `Closes #282`, **+25,745/−33 across 91 files**). It adds an `ai-workspace` experiment (Tools → AI Workspace, `manage_options`): a turn endpoint whose tool loop calls `execute_ability()` once per invocation so every call, including a denial, produces one log row; two read abilities (`ai/search-content` returns titles and excerpts, `ai/read-content-bodies` returns full bodies for at most five posts named by ID), both filtered at execute time against the requesting user's own capabilities; propose-then-confirm draft creation with **no write ability registered**; streaming via the SDK overlay with an Anthropic SSE mapper and a non-streaming fallback; a block-editor handoff that seeds the workspace with the current post's identity and not its body; and a retrieval trace of what was searched, returned, and withheld. It is BLOCKED with failing checks and no approving review. Follow-ups already exist: **#1003** (let the tool surface come from the Abilities API instead of a two-ability allowlist; PR #1014) and **#1006** (failure and replay policies, Triage).

### #338 — New Experiments: Analytics-aware content and amplification recommendations
**Status:** Needs review · **Milestone:** 1.6.0 · **Labels:** [Type] Enhancement, Needs Design, Help Wanted · **Assignee(s):** zeus2611 · **Updated:** 2026-10-28 · **Comments:** 7 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/338

**Live refresh (2026-11-01).** Still Needs review, moved 1.5.0 → 1.6.0; #929 remains open and authoritatively linked. Current open authoritative closing PRs: [#929](https://github.com/WordPress/ai/pull/929) (review CHANGES_REQUESTED · merge BLOCKED · checks FAILURE).

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** Extend the plugin upstream (what to write before opening the editor) and downstream (acting on post-publish signals) by integrating analytics plugins to surface two editorial recommendations driven by real search-traffic data.

**Proposed approach.** A `Stats_Provider` adapter connects installed analytics plugins (Jetpack Stats, MonsterInsights, Matomo, Site Kit, Burst/Koko). **Experiment 1 — Content Gap Suggestions:** read on-site search queries, filter zero/low-engagement results, send anonymized query patterns to AI for post title + outline recommendations, surfaced in a "Content Opportunities" dashboard widget. **Experiment 2 — Traffic Surge Amplification:** detect posts spiking (e.g., 2× rolling 7-day average in 24h), draft platform-appropriate social copy. All output requires human review; prefer sending derived patterns, not raw stats.

**Open decisions / blockers.**
- Split into two sub-issues (Gap carries the shared adapter/anonymization layer; Amplification builds on it).
- v1 provider scope: **Jetpack-first** agreed.
- Surface: dashboard widget agreed for Gap.
- WP Search Log fallback **dropped** for v1 (DB write per search) — require an analytics plugin instead.

**Dependencies.** Installed analytics plugins; AI Client; (potential) social-share plugins.

**Discussion highlights.** zeus2611 volunteered, proposed the two-sub-issue split + anonymization layer; jeffpaul answered the design questions (Jetpack-first, dashboard widget, skip search-log fallback).

**⚠️ Status-move caveat (2026-08-10).** Moved In discussion → In progress **with no implementing PR and no new comments** — the last activity on the issue is still 2026-07-09. The design questions above are answered, so the move is defensible as "assigned and agreed," but nothing distinguishes it from #625, which moved the same day on the same basis. **Update (2026-08-14):** draft PR **#929** ("Content Gap Suggestions: shared `Stats_Provider` layer + dashboard widget (1/2 for #338)", zeus2611) opened — the first code on this card. **Update (2026-08-23):** #929 **came out of draft at 14:48 UTC** — +2,907 lines across 27 files, checks green, merge state DIRTY → BLOCKED — with zeus2611 asking jeffpaul directly for review. The caveat above is answered on the code side: this card now has an implementation waiting, and what it lacks is a reviewer. The *issue* is still untouched since 2026-07-09.

**What changed on 2026-09-23.** The card moved **In progress → Needs review** and **Future Release → 1.5.0**. PR **#929** is still the implementation, still without an approving review, and its checks went **SUCCESS → FAILURE**.

### #953 — C2PA Monitor: JUMBF box reader and CBOR decoder for c2pa.decoded
**Status:** Needs review · **Milestone:** 1.6.0 · **Labels:** — · **Assignee(s):** i-am-chitti · **Updated:** 2026-10-28 · **Comments:** 3 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/953

**Live refresh (2026-11-01).** Moved Triage → Needs review and into 1.6.0, assigned i-am-chitti. Maintainer guidance requires fail-open decode-only handling; decoded claims are not cryptographically verified. #1178 is authoritative. Current open authoritative closing PRs: [#1178](https://github.com/WordPress/ai/pull/1178) (review — · merge BLOCKED · checks SUCCESS).

*Prior narrative through 2026-09-23; current metadata and refresh notes above supersede older status, ownership and readiness statements.*

**Problem / goal.** The C2PA Monitor experiment (PR **#459**, closing **#421**) captures the raw JUMBF manifest-store bytes and their SHA-256, but never decodes them. The `c2pa.decoded` field in the `_wpai_monitor_record` postmeta is reserved and **always null**, so nothing downstream — display, filtering, Linked Data publishing — has any claim data to work with.

**Proposed approach.** Three parts: a **JUMBF box reader** that walks the nested superbox tree box-by-box via `LBox`/`TBox` to enumerate claim boxes; a **CBOR decoder** for the claim JSON-LD inside the `c2pa.claim` box; and population of `c2pa.decoded` with at minimum the claim generator, `digitalSourceType`, and action history.

**Open decisions / blockers.** Milestone. The issue explicitly requests 1.4.0; the card was added to the board unmilestoned, as were all five C2PA follow-ups.

**Dependencies.** PR #459 / issue #421 (neither merged); the `_wpai_monitor_record` postmeta shape; a CBOR implementation in PHP.

**Discussion highlights.** — *(no comments)*

### #1062 — Add a `core/media-query` ability (read-only Media Library coverage)
**Status:** Needs review · **Milestone:** 1.6.0 · **Labels:** [Type] Enhancement · **Assignee(s):** jorgefilipecosta · **Updated:** 2026-10-29 · **Comments:** 5 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1062

**Live refresh (2026-11-01).** Current open authoritative closing PRs: [#1098](https://github.com/WordPress/ai/pull/1098) (draft · review — · merge BLOCKED · checks SUCCESS).

**Problem / goal.** Agents lack a permission-checked way to search the Media Library and retrieve attachment metadata through an ability.

**Proposed approach.** Provide core/media-query with filtered listing or ID lookup, pagination and attachment metadata, using REST media-controller permission parity.

**Open decisions / blockers.** Align the implementation with the agreed collection-query contract; validate private-parent and unattached-media access and show_in_rest metadata.

**Dependencies.** #40; WP_REST_Attachments_Controller; Abilities Explorer and MCP exposure.

**Discussion highlights.** The issue is Needs review and assigned jorgefilipecosta. Earlier contributor comments use core/read-media terminology; the current issue and closing PR use core/media-query.

### #1231 — Markdown Feeds: `?output_format[]=markdown` triggers an "Array to string conversion" warning
**Status:** Needs review · **Milestone:** 1.6.0 · **Labels:** — · **Assignee(s):** maheshbohara · **Updated:** 2026-10-28 · **Comments:** 1 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1231

**Live refresh (2026-11-01).** Current open authoritative closing PRs: [#1232](https://github.com/WordPress/ai/pull/1232) (review — · merge BLOCKED · checks SUCCESS).

**Problem / goal.** An unauthenticated request with an array-valued output_format triggers an Array to string conversion warning in Markdown Feeds.

**Proposed approach.** Check that output_format is a string before sanitizing/comparing it; ignore other types and serve ordinary HTML.

**Open decisions / blockers.** A maintainer asks whether the malformed input has a real-world trigger; the defensive fix remains under review.

**Dependencies.** Markdown_Feeds::is_markdown_requested and front-end query parsing.

**Discussion highlights.** The issue is Needs review, assigned maheshbohara; #1232 authoritatively closes it. The issue describes warning/log disclosure when debug display is enabled.

## Recently board-Done (since the 2026-06-15 snapshot)

**82 retained dossiers** = 62 from earlier windows + 9 moved from active sections + 11 newly carded closed issues. This is a historical set, not the count of currently carded Done issues (20). De-carded historical entries remain here for their resolutions. Board Done and repository closure are recorded separately.

### #27 — Display additional AI provider plugins on Connectors page (alongside default Anthropic, Google, and OpenAI ones)
**Status:** Done · **Milestone:** 1.5.0 · **Labels:** [Type] Enhancement, Help Wanted · **Assignee(s):** jeffpaul · **Updated:** 2026-10-21 · **Comments:** 26 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/27

**Resolution / live refresh (2026-11-01).** Board **Done**; repository **CLOSED / COMPLETED**, closed 2026-10-21. Moved out of the active dossier section. Published release notes independently describe shipped capabilities; the former design discussion below is historical.

**Problem / goal.** Enable developers, agencies, and hosts to pre-configure AI providers that are auto-recognized, supporting "progressive provider selection" (use existing configured providers; only prompt for configuration when none applies) and reducing manual setup. Evolved toward surfacing additional provider plugins on the Connectors page beyond the default Anthropic/Google/OpenAI.

**Proposed approach.** Configuration via constants, filters, or config files for pre-configured providers; modular per-feature detection; hide the provider-selection UI when a valid pre-configured provider exists. justlevine recommends provider settings live in wp-ai-client and settings-layer logic in AI Experiments, deeming config files overkill. Later direction (jeffpaul): display select **vetted** provider plugins on Connectors, gated by a requirements checklist.

**Open decisions / blockers.**
- Where logic lives: AI Experiments plugin vs. WP AI Client.
- Whether AI Experiments becomes a dependency plugin giving advanced users one settings screen.
- How the plugin "knows" the population of provider plugins.
- Inclusion criteria/checklist for which provider plugins to list.

**Dependencies.** wp-ai-client; encapsulated feature architecture; WP.org plugins API; related to #148/#502. Punted from v0.2.0 originally.

**Discussion highlights.** jeffpaul listed 10 existing WP.org AI provider plugins (Alibaba Cloud, Azure AI Foundry, Grok, Hugging Face, llama.cpp, Mistral, mittwald, **Ollama**, **OpenRouter**, Open WebUI) and proposed eligibility rules (supports ≥1 plugin feature; offers a free/open-source model; new WP-org-hosted providers auto-qualify). phil-sola requested **OpenRouter** (one key, many models). jeffpaul asked to add the checklist decision to an upcoming AI call.

**What changed on 2026-08-23.** The card moved **In discussion / Needs decision → To do** — a commitment, after ten months and 15 comments, that additional provider plugins *will* be surfaced. It arrived with **no PR and no assignee**, and the open decisions above are unchanged, so the move records intent to build rather than a settled design. Three further comments have narrowed the shape since 2026-08-06: dan2k3k4 (maintainer of `AI Provider for amazee.ai`) argued against a curated Featured-Connectors list in favour of a tagged WP.org listing plus marketing pages; jeffpaul replied that the Connectors page already uses a filtered search and proposed **a dedicated tag restricted to confirmed AI connector plugins** so the filter is precise; milindmore22 asked that `AI Provider for LM Studio` be included if a curated list wins. The discovery-mechanism axis (**hardcoded vs WP.org Plugins API vs tag**) is therefore still the live question, now with a concrete third option.

**What changed on 2026-09-23.** The card moved **back**, To do → **In discussion / Needs decision**, still under 1.4.0. The 2026-08-23 promotion recorded an intent to build; four weeks later the board put the question back in discussion. There is still no PR and no assignee.

### #448 — Add WebMCP experiment
**Status:** Done · **Milestone:** 1.5.0 · **Labels:** [Type] Enhancement · **Assignee(s):** jorgefilipecosta · **Updated:** 2026-10-29 · **Comments:** 11 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/448

**Resolution / live refresh (2026-11-01).** Board **Done**; repository **CLOSED / COMPLETED**, closed 2026-10-29. Moved out of the active dossier section. Published release notes independently describe shipped capabilities; the former design discussion below is historical.

**Problem / goal.** Integrate WebMCP as an experiment. WebMCP lets a browser's built-in agent call page-registered tools, with the browser mediating between site and agent (no JSON-RPC). Two WP audiences: logged-in wp-admin users and front-end visitors. Initially explored in PR #224.

**Proposed approach.** Likely lean on a third-party JS polyfill (`@mcp-b/webmcp-polyfill`) to experiment cross-browser, since the Abilities API's name + description + JSON-Schema + implementation shape maps cleanly onto both WebMCP's `ModelContextTool` and MCP tools. Experiment status lets the team retire it easily.

**Open decisions / blockers.**
- ⚠️ Spec is volatile: a **Draft Community Group Report** (W3C Web ML CG), not Standards Track; API churned heavily (`provideContext`/`clearContext` removed Mar 5; `unregisterTool` → AbortSignal-based Mar 27); declarative HTML/CSS surface entirely TODO.
- Discovery, multi-agent negotiation, and headless are explicit non-goals.
- Polyfill can't replicate native browser-agent mediation (trust model, permission UIs) and lacks `callTool`/listing.
- Browser support thin: Chrome early DevTrial (M146+, **not** intent-to-ship); Edge "stay tuned"; Firefox/Safari "No signal."

**Dependencies.** Abilities API (tool source feeding both MCP and WebMCP); webmachinelearning/webmcp spec; `@mcp-b/*` polyfill; PR #224.

**Discussion highlights.** swissspidy recommended the GoogleChromeLabs webmcp-tools demos and underscored the two WP audiences. justlevine supported outsourcing polyfill maintenance under Experiment status (easy to retire) but warned both MCP and WebMCP are explorative and moving in different directions — cautioning against diverting resources from more practical features.

**What changed on 2026-09-23.** Assigned to **jorgefilipecosta**. The exploratory PR **#224** was **removed from the board** but is still open as a draft, and it now carries an authoritative `closing` reference to this issue, so it classifies as `linked-board-issue` rather than unexplained. Merge state DIRTY, checks green.

### #732 — AI Request Logging only captures providers that use the SDK HTTP transporter; sidecar/custom-transport providers are invisible
**Status:** Done · **Milestone:** 1.5.0 · **Labels:** Help Wanted · **Assignee(s):** — · **Updated:** 2026-10-22 · **Comments:** 3 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/732

**Resolution / live refresh (2026-11-01).** Board **Done**; repository **CLOSED / COMPLETED**, closed 2026-10-22. Moved out of the active dossier section. Published release notes independently describe shipped capabilities; the former design discussion below is historical.

**Problem / goal.** The AI Request Logging experiment taps requests by decorating the SDK's HTTP transporter, so a request is logged **iff** it flows through `HttpTransporter::send()`. Any provider that performs its own HTTP is therefore never logged, despite being a first-class provider reachable via `wp_ai_client_prompt()` and listed in Connectors — the Request Log silently under-reports.

**Root cause.** `Logging_Integration::wrap_transporter()` swaps in a `Logging_Http_Transporter` decorator, and logging lives entirely inside that decorator's `send()`. Provider attribution compounds the gap: `Log_Data_Extractor::detect_provider()` infers the provider from the request **host**, so a provider talking to `127.0.0.1` couldn't be attributed even if its request were seen.

**Proposed approach.** Add a provider-agnostic fallback alongside the transporter decorator — also listen to the core generation events, which fire for every provider regardless of transport: `wp_ai_client_before_generate_result` / `wp_ai_client_after_generate_result` (bridged from the SDK's `BeforeGenerateResultEvent` / `AfterGenerateResultEvent`). A flag reset in the before-event and set by `Logging_Http_Transporter::send()` prevents double-logging.

**Open decisions / blockers.** **Known limitation:** the SDK's after-event fires on **success only**, so failed custom-transport generations stay a separate gap needing an SDK-level error event. Implementing PR **#757** ("capture generations that bypass the SDK HTTP transporter") sits at `CHANGES_REQUESTED` with failing checks, untouched since 2026-08-11.

**Dependencies.** AI Request Logging experiment (`Logging_Integration`, `Logging_Http_Transporter`, `Log_Data_Extractor`, `AI_Request_Log_Manager`); WP AI Client generation events. Prior art: #680; composes with (does not duplicate) #906, which shipped this window.

**Discussion highlights.** — (Filed by henryperkins with a code-level root cause, motivated by a third-party `codex` provider brokered through a localhost sidecar and absent from the log.)

**⚠️ This card acquired strategic weight this window without acquiring any attention.** Board-new governance RFC **[#971](https://github.com/WordPress/ai/issues/971)** names it as a **prerequisite**: an AI-usage governance experiment "needs complete, provider-neutral request lifecycle data," and "governance controls must not claim complete usage or enforce limits only for some providers," so #971 asks that the lifecycle-coverage direction here be agreed *before* enforcement is built. The RFC's author reports that their own local proof of concept failed for exactly this reason — its `pre_http_request` enforcement point could not identify the client, actor, feature, or model. **A logging blind spot is now a governance blocker**, and its implementing PR has been at `CHANGES_REQUESTED` for a fortnight.

---

**What changed on 2026-09-23.** The card moved **Needs review → In progress** and **1.4.0 → 1.6.0**. PR **#757** is still the implementation and still `CHANGES_REQUESTED` with failing checks. It remains the prerequisite named by governance RFC **#971**, which itself moved from unmilestoned Triage onto **Future Release** and is now assigned to WouterP0lman.

### #979 — Increase the types of blocks Content Translation supports
**Status:** Done · **Milestone:** 1.5.0 · **Labels:** [Type] Enhancement · **Assignee(s):** — · **Updated:** 2026-10-22 · **Comments:** 1 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/979

**Resolution / live refresh (2026-11-01).** Board **Done**; repository **CLOSED / COMPLETED**, closed 2026-10-22. Moved out of the active dossier section. Published release notes independently describe shipped capabilities; the former design discussion below is historical.

**Problem / goal.** Content Translation, shipped in #747, translates heading and paragraph blocks and optionally the post title. Other experiments already walk a wider set of text-bearing core blocks. The issue asks to extend translation to as many of those as practical.

**Proposed approach.** Reuse the block-walking already present in Editorial Notes rather than inventing a second traversal. Implementing PR **[#1009](https://github.com/WordPress/ai/pull/1009)** (dugyen, authoritative `Closes #979`) adds list-item, verse, preformatted, and pullquote blocks. It is not a draft, checks are green, there is no review decision, and merge state is BLOCKED.

**Open decisions / blockers.** How far "as many core blocks as we can" goes past the four in #1009, and whether per-block translation (draft PR **#1027**, Future Release) is the same programme or a second one.

**Dependencies.** The Content Translation experiment (#747); Editorial Notes' block traversal; #980/#981, both closed this window (guidelines integration and a larger default language list).

**Discussion highlights.** Filed as an enhancement against the shipped experiment. One comment. The PR is linked with a closing reference, so the work is visible to the board through this card even though #1009 itself is not a PR card.

### #951 — New Experiment: Generate AI block labels in List View
**Status:** Done · **Milestone:** 1.5.0 · **Labels:** [Type] Enhancement · **Assignee(s):** — · **Updated:** 2026-10-21 · **Comments:** 8 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/951

**Resolution / live refresh (2026-11-01).** Board **Done**; repository **CLOSED / COMPLETED**, closed 2026-10-21. Moved out of the active dossier section. Published release notes independently describe shipped capabilities; the former design discussion below is historical.

**Problem / goal.** A page built from twenty nested `core/group` blocks is unreadable in List View, because every entry says "Group". Generate a descriptive label per top-level container block by summarizing its contents, and store it in the block's existing `metadata.name` property so List View picks it up with no new storage.

**Proposed approach.** An AI experiment adding a "Generate block labels" action for the current post or page: send each eligible block's content to the summarization path, write the result to `metadata.name`.

**Open decisions / blockers.** **Where the trigger lives** — dkotter wants the generate button *inside the List View panel* if WordPress exposes an extension point there, and if not, wants clicking it from the sidebar to open List View automatically so the effect is visible. **Scope of eligible blocks** — yogeshbhutkar built a prototype and argues for going beyond top-level containers to nested structures, which is where the readability problem actually bites. Neither is settled.

**Dependencies.** Block `metadata.name` (already a core serialization slot); the summarization ability/experiment; List View extension points in `@wordpress/editor`.

**Discussion highlights.** Filed by jeffpaul from a georgestephanis Slack post, quoted in the issue body: *"It feels too trivial to do a standalone plugin for, but would be useful in the core suite."* georgestephanis then commented that he raised it in Slack rather than filing precisely because he was unsure it was worth an issue — a useful marker of how this backlog acquires items. Two contributors engaged within three days, one with running code, which is faster uptake than most Backlog cards get.

### #1012 — Move the Key Encryption experiment onto the new Secrets API feature plugin
**Status:** Done · **Milestone:** 1.5.0 · **Labels:** Help Wanted · **Assignee(s):** whyisjake · **Updated:** 2026-10-27 · **Comments:** 2 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1012

**Resolution / live refresh (2026-11-01).** Board **Done**; repository **CLOSED / COMPLETED**, closed 2026-10-27. Moved out of the active dossier section. Published release notes independently describe shipped capabilities; the former design discussion below is historical.

**Problem / goal.** The Key Encryption experiment vendors a subset of `ericmann/displace-secrets-manager` at commit `49c6aca`. That repository is now **archived and deprecated**, replaced by [`ericmann/secrets-api`](https://github.com/ericmann/secrets-api), the feature plugin proposed for a Secrets API in WordPress 7.2, including the pluggable platform providers the Core proposal was missing.

**Proposed approach.** Pull the new library into the plugin so the Core merge proposal has a real consumer, and tag a release once it lands. The filer volunteered to take the PR. Came out of an AI team call.

**Open decisions / blockers.** Whether the experiment tracks the feature plugin verbatim or keeps a fork, and what a "release" means here given the plugin itself has not cut 1.4.0. Unmilestoned.

**Dependencies.** `includes/Vendor/Secrets/`; the Secrets API feature plugin; the Key Encryption experiment.

**Discussion highlights.** One comment. The vendored commit is named, so the drift is checkable.

### #1036 — Add background synchronization and large-scale processing
**Status:** Done · **Milestone:** 1.5.0 · **Labels:** — · **Assignee(s):** dkotter · **Updated:** 2026-10-27 · **Comments:** 1 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1036

**Resolution / live refresh (2026-11-01).** Board **Done**; repository **CLOSED / COMPLETED**, closed 2026-10-27. Moved out of the active dossier section. Published release notes independently describe shipped capabilities; the former design discussion below is historical.

**Problem / goal.** This is checklist item three of tracking issue **#962** — background synchronization and large-scale processing for embeddings — filed as its own card. **The issue body is empty.**

**Proposed approach.** Not specified on the issue. The nearest code is PR **#1041** (theaminulai, "Add background synchronization for post embeddings"), which is a **separate board PR card** under **1.5.0** and does **not** declare a closing reference to this issue. #1041 is BLOCKED with failing checks.

**Open decisions / blockers.** Everything, including whether #1041 is this issue's implementation. Unmilestoned, unassigned, no body, no comments. As written, the card cannot be triaged from its own text.

**Dependencies.** #962; merged #976 (storage); #1041.

**Discussion highlights.** None. An empty issue promoted out of a checklist is a tracking regression relative to #962, which at least stated the seven steps.

### #660 — UX: Ambiguous error message in editor when a provider is blocked by Connector Approvals
**Status:** Done · **Milestone:** 1.5.0 · **Labels:** [Type] Enhancement · **Assignee(s):** SohamPatel46 · **Updated:** 2026-10-22 · **Comments:** 1 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/660

**Resolution / live refresh (2026-11-01).** Board **Done**; repository **CLOSED / COMPLETED**, closed 2026-10-22. Moved out of the active dossier section. Published release notes independently describe shipped capabilities; the former design discussion below is historical.

**Problem / goal.** When an AI request (e.g., title generation) is blocked by Connector Approvals, the editor error ("Please ensure you have a connected provider that supports text generation") wrongly implies invalid keys / failed connection / unsupported model — when the provider is connected but awaiting administrator authorization.

**Proposed approach.** Make the error context-aware: state the connector is pending authorization and link to the approval page (`/wp-admin/tools.php?page=connector-approvals`). Suggested copy provided; before/after screenshots included.

**Open decisions / blockers.** —

**Dependencies.** Connector Approvals feature; WP 7.0/Gutenberg editor; reproduced with AI Provider for Google.

**Discussion highlights.** —

**What changed on 2026-09-23.** Milestone **1.4.0 → 1.6.0**. Status stays Needs review. PR **#759** is still `CHANGES_REQUESTED` with failing checks.

### #933 — Connector validity check assumes text generation, so speech-only and image-only connectors report as invalid
**Status:** Done · **Milestone:** 1.5.0 · **Labels:** Help Wanted · **Assignee(s):** whyisjake · **Updated:** 2026-10-22 · **Comments:** 0 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/933

**Resolution / live refresh (2026-11-01).** Board **Done**; repository **CLOSED / COMPLETED**, closed 2026-10-22. Moved out of the active dossier section. Published release notes independently describe shipped capabilities; the former design discussion below is historical.

**Problem / goal.** `has_valid_ai_credentials()` decides connector validity by asking a single question — *can it generate text?* — so a site whose only connector is speech- or image-only is told its connectors "may be invalid," when they are correctly configured and working. The UI already distinguishes "no connectors" from "configured but not valid," and a non-text connector lands in the wrong branch: the verdict and the wording mismatch.

**Proposed approach.** Three directions offered, not prescriptive: (1) keep the text gate but reword the notice to name the missing capability; (2) split *valid* (authenticates and registers any capability) from *sufficient for a feature* (decided per feature, the way image generation already is via PRs #679/#748); (3) report per-capability status on the settings screen. **Implementation in flight:** PR **#935** "Fix: make connector validity capability-aware instead of text-only" (whyisjake, authoritative `Closes #933`).

**Open decisions / blockers.** Which of the three directions ships; the reporter volunteered a PR if maintainers pick.

**Dependencies.** `includes/helpers.php` `has_valid_ai_credentials()`; the AI Client SDK capability model (TTS, speech, image, video, embeddings); prior art PRs #679/#748.

**Discussion highlights.** Filed with a complete reproduction against WP 7.0.4 + AI 1.2.0 + an ElevenLabs non-text connector, and a precise pointer to the `is_supported_for_text_generation()` gate. The report also names the widening exposure: non-text connector plugins are just starting to appear.

---

**What changed on 2026-08-23, and what has not changed since.** The card moved **In progress → Needs review** behind PR **#935** (+1,298/−30 across 12 files). As of this snapshot #935 still has **green checks and no requested changes**, and is still **BLOCKED with no approving review** — now review-ready and unapproved for a week, making it the cleanest example in the census of a fix stalled in the queue rather than in the code. It is one of four Needs-review issues, all under 1.4.0, and the only one whose PR is not also failing checks.

**What changed on 2026-09-23.** Milestone **1.4.0 → Future Release**. Status stays Needs review. PR **#935** still has green checks and no approving review, and is still BLOCKED — review-ready since 2026-08-19, now more than a month.

### #1117 — Key Encryption: network deactivation restores keys on the current site only, and uninstall then deletes the other sites' API keys
**Status:** Done · **Milestone:** 1.5.0 · **Labels:** — · **Assignee(s):** maheshbohara · **Updated:** 2026-10-28 · **Comments:** 0 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1117

**Problem / goal.** Network deactivation restored encrypted connector keys on only the current site; uninstall could then destroy keys left on other sites. The issue tracks restoring each site before deletion.

**Resolution / retained context.** Newly captured board-Done issue, repository **CLOSED / COMPLETED**, closed **2026-10-28**. It is retained as a closed reference, outside the 60 active dossiers. See the linked issue for the detailed fix and the release notes for distribution.

### #1138 — Content Translation: Results are silently dropped when "Show template" is toggled mid-translation
**Status:** Done · **Milestone:** 1.5.0 · **Labels:** [Type] Bug · **Assignee(s):** — · **Updated:** 2026-10-28 · **Comments:** 0 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1138

**Problem / goal.** Toggling Show template rebuilt block client IDs during translation, so later results targeted nonexistent blocks and were silently lost.

**Resolution / retained context.** Newly captured board-Done issue, repository **CLOSED / COMPLETED**, closed **2026-10-14**. It is retained as a closed reference, outside the 60 active dossiers. See the linked issue for the detailed fix and the release notes for distribution.

### #1153 — Condense AI Status widget content
**Status:** Done · **Milestone:** 1.5.0 · **Labels:** [Type] Enhancement, Help Wanted · **Assignee(s):** — · **Updated:** 2026-10-21 · **Comments:** 0 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1153

**Problem / goal.** The dashboard AI Status widget grew too tall. The proposal lists small enabled sets and summarizes larger enabled/disabled totals.

**Resolution / retained context.** Newly captured board-Done issue, repository **CLOSED / COMPLETED**, closed **2026-10-21**. It is retained as a closed reference, outside the 60 active dossiers. See the linked issue for the detailed fix and the release notes for distribution.

### #1160 — Settings Get: a comma-separated `fields` filter is ignored when the ability is executed directly
**Status:** Done · **Milestone:** 1.5.0 · **Labels:** — · **Assignee(s):** maheshbohara · **Updated:** 2026-10-29 · **Comments:** 1 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1160

**Problem / goal.** Direct execution accepted comma-separated fields through validation but ignored them in the settings implementation. A maintainer explicitly records the fix in #1206, the Core-aligned settings rewrite.

**Resolution / retained context.** Newly captured board-Done issue, repository **CLOSED / COMPLETED**, closed **2026-10-29**. It is retained as a closed reference, outside the 60 active dossiers. See the linked issue for the detailed fix and the release notes for distribution.

### #1166 — Make the experimental status of the plugin and its experiments visible in wp-admin, and describe automatic behavior accurately
**Status:** Done · **Milestone:** 1.5.0 · **Labels:** Good first issue, Help Wanted · **Assignee(s):** jeffpaul · **Updated:** 2026-10-27 · **Comments:** 2 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1166

**Problem / goal.** Experiment maturity and automatic behavior were not visible where users enabled features. Discussion preferred integrated settings/onboarding copy over a permanent notice; release 1.5.0 credits #1190 for the lifecycle and data/request explanations.

**Resolution / retained context.** Newly captured board-Done issue, repository **CLOSED / COMPLETED**, closed **2026-10-27**. It is retained as a closed reference, outside the 60 active dossiers. See the linked issue for the detailed fix and the release notes for distribution.

### #1191 — Comment AI features send more than intended: gated post context in Suggest Reply, non-comment types in Comment Moderation, plus uninstall and registration leftovers
**Status:** Done · **Milestone:** 1.5.0 · **Labels:** — · **Assignee(s):** jeffpaul · **Updated:** 2026-10-29 · **Comments:** 0 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1191

**Problem / goal.** Comment features could send unintended private-post context or non-comment types, alongside uninstall/registration leftovers. This closed issue groups the concrete audit findings; closure does not imply that the broader log privacy PR #1180 has merged.

**Resolution / retained context.** Newly captured board-Done issue, repository **CLOSED / COMPLETED**, closed **2026-10-29**. It is retained as a closed reference, outside the 60 active dossiers. See the linked issue for the detailed fix and the release notes for distribution.

### #1209 — Markdown Feeds: Omit Author meta line when post has no author
**Status:** Done · **Milestone:** — · **Labels:** [Type] Bug · **Assignee(s):** — · **Updated:** 2026-10-21 · **Comments:** 0 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1209

**Problem / goal.** Markdown output emitted an empty Author metadata line for authorless posts. The desired fix omits that line when no display name exists.

**Resolution / retained context.** Newly captured board-Done issue, repository **CLOSED / COMPLETED**, closed **2026-10-21**. It is retained as a closed reference, outside the 60 active dossiers. See the linked issue for the detailed fix and the release notes for distribution.

### #1215 — Revision Change Summary: multi-line blocks like tables and quotes are collapsed into a single diff line
**Status:** Done · **Milestone:** 1.5.0 · **Labels:** [Type] Bug · **Assignee(s):** Pranjal1423 · **Updated:** 2026-10-26 · **Comments:** 0 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1215

**Problem / goal.** Named multi-line blocks bypassed paragraph splitting, collapsing tables, quotes and preformatted text into one diff line for revision summaries.

**Resolution / retained context.** Newly captured board-Done issue, repository **CLOSED / COMPLETED**, closed **2026-10-26**. It is retained as a closed reference, outside the 60 active dossiers. See the linked issue for the detailed fix and the release notes for distribution.

### #1227 — Markdown Feeds: The "Serve Markdown via the Accept header" setting can't be saved
**Status:** Done · **Milestone:** 1.5.0 · **Labels:** — · **Assignee(s):** maheshbohara · **Updated:** 2026-10-27 · **Comments:** 0 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1227

**Problem / goal.** The Accept-header toggle was rendered but its option was never registered for REST settings saves. Direct update_option tests had missed the persistence failure.

**Resolution / retained context.** Newly captured board-Done issue, repository **CLOSED / COMPLETED**, closed **2026-10-27**. It is retained as a closed reference, outside the 60 active dossiers. See the linked issue for the detailed fix and the release notes for distribution.

### #1228 — Guidelines: The prompt sends "site&#039;s" to the model instead of "site's"
**Status:** Done · **Milestone:** 1.5.0 · **Labels:** — · **Assignee(s):** maheshbohara · **Updated:** 2026-10-27 · **Comments:** 0 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1228

**Problem / goal.** An HTML-escaped apostrophe was sent literally in plain-text guideline prompts in both the common ability and image-generation paths.

**Resolution / retained context.** Newly captured board-Done issue, repository **CLOSED / COMPLETED**, closed **2026-10-27**. It is retained as a closed reference, outside the 60 active dossiers. See the linked issue for the detailed fix and the release notes for distribution.

### #1233 — Image Prompt Generation: Permission error for a post says "generate excerpts"
**Status:** Done · **Milestone:** 1.5.0 · **Labels:** — · **Assignee(s):** maheshbohara · **Updated:** 2026-10-28 · **Comments:** 0 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1233

**Problem / goal.** The post-specific Image Prompt Generation permission error incorrectly referred to excerpts; the requested fix uses the image-prompt wording.

**Resolution / retained context.** Newly captured board-Done issue, repository **CLOSED / COMPLETED**, closed **2026-10-28**. It is retained as a closed reference, outside the 60 active dossiers. See the linked issue for the detailed fix and the release notes for distribution.

### #262 — Provider-Level Model Bucketing for Model Selection
**Status:** Closed upstream · **not board-Done** · **Milestone:** 0.9.0 on the issue; the card had been Future Release · **De-carded 2026-09-03**
**Link:** https://github.com/WordPress/ai/issues/262

**How it left.** jeffpaul closed it `COMPLETED` on 2026-09-03: the general feature had landed in 0.9.0 via #486, and the follow-up (the Developer Tools icon) was split to **#995**, which itself closed via merged PR **#1001**. The board card was removed while its status was still In discussion — it was never moved to Done. The dossier is retained because the issue is closed, not because the board recorded a decision.

### #514 — Add comment value / relevance to Comment Moderation experiment
**Status:** Closed upstream · **not board-Done** · **Milestone:** the card was 1.4.0 / Needs review · **De-carded when PR #681 merged 2026-09-03**
**Link:** https://github.com/WordPress/ai/issues/514

**How it left.** PR **#681** (priyanshuhaldar007) merged 2026-09-03 22:18 UTC under milestone 1.4.0 and the issue closed `COMPLETED` the same minute. The board **removed** the card from Needs review instead of moving it to Done. The feature shipped; the lane did not record it.

### #791 — Add loading animation/custom cursor for Type Ahead
**Status:** Done *(moved from In discussion 2026-09-18)* · **Milestone:** 1.4.0 *(was Future Release)* · **Closed:** 2026-09-18 `COMPLETED`
**Link:** https://github.com/WordPress/ai/issues/791

**How it closed.** PR **#1029** (prasadkarmalkar, "Add loading indicator for type-ahead suggestions") merged 2026-09-18 20:35 UTC. This is one of the three cards the diff records as newly Done. A related uncarded fix, **#1008** (yogeshbhutkar), merged 2026-09-11 and keeps ghost text from overlapping the next block.

### #980 — Integrate Guidelines/Knowledge into the Content Translation experiment
**Status:** Done *(arrived already Done)* · **Milestone:** 1.4.0 · **Closed:** 2026-09-11 `COMPLETED`
**Link:** https://github.com/WordPress/ai/issues/980

**How it closed.** PR **#987** (wprashed) merged 2026-09-11 18:27 UTC. Content Translation now declares guidelines support, so a site-wide or block-level glossary can be passed into the translation request the way other experiments already do. Good first issue; closed with no discussion thread.

### #981 — Look to increase the number of languages supported by default for Content Translation
**Status:** Done *(arrived already Done)* · **Milestone:** 1.4.0 · **Closed:** 2026-09-22 `COMPLETED`
**Link:** https://github.com/WordPress/ai/issues/981

**How it closed.** PR **#986** (wprashed, "Content Translation: Expand default supported target languages") merged 2026-09-22 15:02 UTC. The issue had left open whether the hardcoded list plus the `wpai_content_translation_languages` filter was enough; the merged PR expanded the default list.

### #1021 — Add unit test coverage for Admin\Deactivation routine
**Status:** Done *(arrived already Done)* · **Milestone:** 1.4.0 · **Closed:** 2026-09-14 `COMPLETED`
**Link:** https://github.com/WordPress/ai/issues/1021

**How it closed.** PR **#1022** (noruzzamans) merged 2026-09-14. The activation routine already had integration coverage; deactivation did not, including the path that reverses key encryption when that experiment is on. One of several test-coverage cards noruzzamans opened and landed under 1.4.0 this window.

### #1024 — Add Suggest Reply support to the Edit Comment screen
**Status:** Done on the board · **closed `NOT_PLANNED`** · **Milestone:** — · **Closed:** 2026-09-17
**Link:** https://github.com/WordPress/ai/issues/1024

**How it closed.** The issue was closed **`NOT_PLANNED`** on 2026-09-17 14:25 UTC, the same minute PR **#1028** (Infinite-Null) was **closed unmerged**. The board card arrived **Done**. This is another Done-as-receipt, and it records a decline: Suggest Reply on the Edit Comment screen was not shipped.

### #1030 — Integrate Alt Text Generation with WP 7.1 decorative image support
**Status:** Done *(arrived already Done)* · **Milestone:** 1.4.0 · **Closed:** 2026-09-18 `COMPLETED`
**Link:** https://github.com/WordPress/ai/issues/1030

**How it closed.** WordPress 7.1 adds "Mark as decorative" on the Image block (clears alt text, sets `role="none"`, disables captions and links). PR **#1031** (yogeshbhutkar) merged 2026-09-18 so Alt Text Generation does not produce alt text for images the user has already marked decorative, and can connect the ability's existing `is_decorative` result to that core setting. Related to #44 and #557.

### #1034 — Accordion toggles in the Connectors > AI plugin page miss a focus style
**Status:** Done *(arrived already Done)* · **Milestone:** 1.4.0 · **Closed:** 2026-09-22 `COMPLETED` · **Assignee:** hbhalodia
**Link:** https://github.com/WordPress/ai/issues/1034

**How it closed.** Focus was missing when tabbing to the accordion, traced to a stale `@wordpress/dataviews` / UI package (upstream Gutenberg #82986, fix in Gutenberg #77468). PR **#1035** (hbhalodia) merged 2026-09-22. Five comments. The fix is a dependency bump (`@wordpress/dataviews`, and `@wordpress/data` for the typecheck), which sits beside the still-open #789/#832 question of which bundled versions the plugin should be on.

### #233 — Refactor experiments to leverage AI_Service layer
**Status:** Done · **Milestone:** 1.3.0 · **Labels:** [Type] Enhancement, Help Wanted, [Experiment] ×6 · **Assignee(s):** — · **Updated:** 2026-08-11 · **Comments:** 1 · *(board-Done / closed 2026-08-11 as `COMPLETED` by merged PR #905; **de-carded 2026-08-26**)*
**Link:** https://github.com/WordPress/ai/issues/233

**How it closed.** The card whose premise reversed in July — filed as "adopt the `AI_Service` layer everywhere," answered as "remove it" after PR #898 closed unmerged — closed against merged **PR #905**, which **deprecates** the class and `get_ai_service()` rather than deleting them (dkotter: both are public surface). The two-window "board actively contradicted by its own implementation" case ends here: tracking fixed, wording no longer matters, the card is Done. The stale-title footnote that headed this dossier is retired with it.

### #307 — Add AGENTS.md to streamline contributor onboarding
**Status:** Done · **Milestone:** — *(cleared)* · **Labels:** — · **Assignee(s):** gziolo · **Updated:** 2026-08-10 · **Comments:** 6 · *(board-Done / closed 2026-08-10 as `NOT_PLANNED`; **de-carded 2026-08-26**)*
**Link:** https://github.com/WordPress/ai/issues/307

**How it closed.** Declined rather than shipped. The April debate (justlevine against committing a public `AGENTS.md` to WordPress.org properties, in favor of an `AGENTS.md.example`; gziolo's concrete onboarding evidence; jeffpaul's docs-first prerequisite) ended with the proposal closed `NOT_PLANNED` on 2026-08-10, its milestone cleared. Retained context: onboarding remains the pain it described — docs-first cleanup (#225/#308) is the surviving path.

### #690 — Plugin does not clean up database table and options on uninstall
**Status:** Done · **Milestone:** 1.3.0 · **Labels:** [Type] Enhancement · **Assignee(s):** hbhalodia · **Updated:** 2026-08-11 · **Comments:** 1 · *(board-Done / closed 2026-08-11 as `COMPLETED` by merged PR #692; **de-carded 2026-08-26**)*
**Link:** https://github.com/WordPress/ai/issues/690

**How it closed.** PR **#692** merged: `uninstall.php` drops `wp_wpai_request_logs` and removes all `wpai_*` options behind an opt-in "Remove all data on uninstall" checkbox — resolving the privacy/guidelines gap named in the dossier. **Follow-up:** the deliberate decision *not* to clean up post, comment, and term meta left `Uninstall.php`'s `delete_meta()` docblock describing behavior the function does not have — filed as **#968** and fixed by PR #969 on 2026-08-24.

### #968 — Function Doc: `delete_meta` function doc comment does not do what it says
**Status:** Done · **Milestone:** 1.4.0 · **Labels:** [Type] Bug · **Assignee(s):** hbhalodia · **Updated:** 2026-08-24 · **Comments:** 0 · *(**board-new and board-Done in the same window** — filed 2026-08-24 07:11, closed 14:06 as `COMPLETED` by uncarded PR #969)*
**Link:** https://github.com/WordPress/ai/issues/968

**Problem / goal.** When the uninstall cleanup work for **#690** landed, the team decided **not** to remove post, comment, or term meta added by the plugin — only user meta. `Uninstall.php`'s `delete_meta()` was left with a docblock still describing the abandoned behavior, claiming to delete all post/comment/term meta while the function only deletes the user's. A documentation defect on a destructive-sounding uninstall path, which is exactly where a misleading docblock is worst.

**How it closed.** PR **[#969](https://github.com/WordPress/ai/pull/969)** (hbhalodia, **+6/−4 in one file**) corrected the comment. Filed at 07:11, PR opened at 07:18, merged by dkotter at 14:06 with an approving review, issue closed the same minute.

⚠️ **This card is a receipt, not a plan.** It reached Project #240 already in Done under milestone 1.4.0, so the board never held it as open work — and **its closing PR has no card at all**. It is the third window running in which a board-Done issue's closing PR is invisible to the board (#940/#947, then #968/#969), and the cleanest miniature of the pattern: the tracker records the *statement of a problem* and never the *change that fixed it*.

### #863 — New Experiment: Abilities toggle
**Status:** Done · **Milestone:** 1.3.0 · **Labels:** [Type] Enhancement, Help Wanted · **Assignee(s):** hbhalodia · **Updated:** 2026-08-12 · **Comments:** 11 · *(board-Done / closed 2026-08-12 as `COMPLETED` by merged PR #881)*
**Link:** https://github.com/WordPress/ai/issues/863

**How it closed.** PR **#881** merged, giving standalone abilities deliberate enablement controls in the Abilities Explorer. The plugin-side half of ability governance shipped; the open design questions the dossier carried (group vs per-ability toggle, what stays visible while disabled) were answered in implementation, and the upstream half had already landed via `mcp-adapter#254`.

### #866 — Bug Inconsistency: Standardize post meta key naming with the `wpai_` prefix
**Status:** Done · **Milestone:** 1.3.0 · **Labels:** [Type] Bug · **Assignee(s):** hbhalodia · **Updated:** 2026-08-12 · **Comments:** 2 · *(board-Done / closed 2026-08-12 as `COMPLETED` by merged PR #867)*
**Link:** https://github.com/WordPress/ai/issues/866

**How it closed.** PR **#867** merged with the migration: `ai_generated` / `ai_generated_summary` / `ai_note` renamed to `wpai_*` across PHP, editor JS, tests, and uninstall behavior — the orphaned-data risk the dossier flagged was resolved by shipping the migration in the same PR.

### #876 — New Experiment: Suggest permalink slugs
**Status:** Done · **Milestone:** 1.3.0 · **Labels:** [Type] Enhancement, Help Wanted · **Assignee(s):** milindmore22 · **Updated:** 2026-08-11 · **Comments:** 2 · *(board-Done / closed 2026-08-11 as `COMPLETED` by merged PR #897; **de-carded 2026-08-26**)*
**Link:** https://github.com/WordPress/ai/issues/876

**How it closed.** PR **#897** merged, ending the 1.4.0 → Future Release → 1.3.0 milestone round trip with delivery. The dossier's caution — the PR's own "Prototype" framing — resolved in the good direction: the prototype became the shipped experiment. Its sibling #875 (internal links) stays open in 1.4.0, still carrying the same open product question.

### #906 — Request Logging: no public API to record the reserved `mcp_tool` and `ability` log types
**Status:** Done · **Milestone:** 1.3.0 · **Labels:** [Type] Enhancement · **Assignee(s):** azizulhasan · **Updated:** 2026-08-13 · **Comments:** 1 · *(board-Done / closed 2026-08-13 as `COMPLETED` by merged PR #914)*
**Link:** https://github.com/WordPress/ai/issues/906

**How it closed.** PR **#914** merged: namespaced `WordPress\AI\log_ai_request()`, `Logging_Integration::get_log_manager()`, `AI_Request_Log_Manager::get_types()` as the single source of truth, and a `wpai_ai_request_logged` action. The flagged behavior change shipped as described — `log()` now refuses unknown types via `_doing_it_wrong()`. This was the cleanest issue → card → PR → authoritative-link chain on the board, and it delivered.

### #193 — Add developer-only log panel for inspecting AI provider responses
**Status:** Done · **Milestone:** 1.0.0 *(was Future Release)* · **Labels:** [Type] Enhancement · **Assignee(s):** — · **Updated:** 2026-08-05 · **Comments:** 3 · *(board-Done / closed 2026-08-05 as `COMPLETED` — already delivered by PR #437)*
**Link:** https://github.com/WordPress/ai/issues/193

**Problem / goal.** Developers debugging AI features had no way to inspect raw request/response payloads. Proposed a developer-only log panel for deep inspection, building on the AI Request Logs feature but oriented to low-level debugging rather than usage tracking. Acceptance: raw data viewable by authorized users; clearly marked developer-only; sensitive data handled responsibly; logging toggleable.

**How it closed.** Not by new work. The closing comment reads *"I concur, marking this closed by #437"* — the capability had been in the product since the 1.0.0 era, and the card was re-milestoned **Future Release → 1.0.0** on the way out so it files against the release that actually shipped it. It had been sitting in Backlog the entire time.

⚠️ **Read this as backlog cleanup, not delivery.** It is one of only two cards that moved into Done in the 2026-08-10 window, and neither represents work completed in that window. A velocity metric taken off board-Done transitions will count this as an item delivered on 2026-08-05.

### #869 — window.aiProviderData is only attached to the block-editor iframe snapshot, never to the top window, causing "requires an AI Connector" false positives
**Status:** Done · **Milestone:** — · **Labels:** [Type] Bug · **Assignee(s):** — · **Updated:** 2026-08-05 · **Comments:** 5 · *(board-Done / closed 2026-08-05 as **`NOT_PLANNED`** — not reproducible)*
**Link:** https://github.com/WordPress/ai/issues/869

**Problem / goal.** In one WordPress 7.0.1 setup, `window.aiProviderData` appeared only inside the block-editor iframe snapshot and not the top window, producing false "requires an AI Connector" errors even with valid credentials. The reporter's diagnosis was specific: `Asset_Loader::add_global_data()` queues data in a static array and attaches it — via `wp_add_inline_script( ..., 'before' )` — only to the **first** plugin script that `Asset_Loader::enqueue_script()` processes in that request, then clears the queue. On a post-edit screen, that first script turned out to be the iframe-bound one.

**How it closed.** *"Closing as this is not reproducible, but @jannefleischer once you're back from vacation (enjoy!) please let us know if you're still seeing issues here."* A maintainer had observed the reverse behavior on `develop`, and the reporter was away and could not retest.

⚠️ **Not disproved, only unreproduced.** The `Asset_Loader` mechanism described above was never shown to be wrong; third-party-plugin interference remains the leading hypothesis for why it manifested in one environment. This document flagged for three consecutive windows that #869 needed a clean-environment reproduction — it was retired for exactly that reason rather than fixed. Treat it as dormant: a reproduction reopens it.

### #187 — Support multilingual rewriting and translation via AI
**Status:** Done · **Milestone:** 1.3.0 · **Labels:** [Type] Enhancement · **Assignee(s):** yogeshbhutkar · **Updated:** 2026-07-28 · **Comments:** 4 · *(board-Done / closed 2026-07-28 via merged PR #747)*
**Link:** https://github.com/WordPress/ai/issues/187

**Problem / goal.** Explore AI-powered translation and multilingual rewriting for post content — translating between languages or rewriting to a specific language variant.

**Approach as shipped.** Landed as an experiment coexisting with WordPress i18n practices, aligned with Gutenberg's Multilingual phase 4. The implementation direction moved during review from block-level translation to **full-article translation** with batch processing similar to Editorial Notes, with explicit user-controlled language selection, clear separation from core i18n tooling, and opt-in non-destructive behavior.

**Resolution.** **PR [#747](https://github.com/WordPress/ai/pull/747) ("Feat[Experiment]: Add AI-Powered Content Translation", yogeshbhutkar) merged 2026-07-28**, closing this issue via an authoritative `closing` reference. It is the v1.3.0 lane's first experiment to land since the six issues that closed in the previous window.

**Dependencies.** WordPress i18n practices/tooling; Gutenberg Multilingual phase 4.

**Discussion highlights.** yogeshbhutkar shared a working PoC. dkotter questioned the block-level use case and suggested starting with full-article translation or folding block translation into Content Resizing. yogeshbhutkar refactored toward full-article, batch-style processing, opened PR #747, and carried it through review to merge.

### #900 — [Spam, closed] "Why Red Hat OpenShift AI Is Becoming Essential for Enterprise AI"
**Status:** Done · **Milestone:** — · **Labels:** — · **Assignee(s):** — · **Updated:** 2026-07-28 · **Comments:** 1 · *(opened, carded, closed, and marked Done on 2026-07-28)*
**Link:** https://github.com/WordPress/ai/issues/900

**Problem / goal.** None — promotional content for a third-party Red Hat OpenShift AI training webinar, with registration links and hashtags. No connection to the WordPress AI plugin.

**Resolution.** Closed the same day it was opened and moved to Done on the board. Recorded here only so that "two cards added in the 2026-08-14 window" is not misread as two units of intake: **#906 is the sole substantive addition**. This is the second spam card in three windows (see #848), so a recurring pattern rather than a one-off.

### #145 — Rename experiment register() method to better reflect initialization
**Status:** Done · **Milestone:** — *(was 1.1.0)* · **Labels:** [Type] Enhancement · **Assignee(s):** juanmaguitar · **Updated:** 2026-06-30 · **Comments:** 4 · *(board-Done / closed 2026-06-30)*
**Link:** https://github.com/WordPress/ai/issues/145

**Problem / goal.** The experiment lifecycle conflated registration (adding to `Experiment_Registry`) with initialization/launch (running logic once enabled); naming the launch method `register()` blurred the two and made `Experiment_Loader` harder to read.

**Resolution / retained context.** Agreed direction was to rename the boot method `register()` → `init()` (keeping "register" for registry insertion only). The first implementation PR #159 closed without merge on 2026-06-17; the issue itself closed board-Done on 2026-06-30 (milestone dropped from 1.1.0).

### #197 — Disable features until valid AI credentials are entered
**Status:** Done · **Milestone:** — *(was on the 1.1.0/1.2.0 hardening lane; cleared on close)* · **Labels:** [Type] Enhancement, Good first issue, Help Wanted · **Assignee(s):** — · **Updated:** 2026-07-01 · **Comments:** 5 · *(board-Done / closed 2026-07-01)*
**Link:** https://github.com/WordPress/ai/issues/197

**Problem / goal.** Users could enable Experiments without valid credentials — the title-generation button then appeared in the editor but Regenerate errored. Goal: gate AI-dependent features on credential validation while leaving non-AI Experiments (e.g. Abilities Explorer) always available.

**Resolution / retained context.** Moved **board-Done on 2026-07-01** with its milestone cleared. Its tracked off-board PR **#799** ("Gate provider-backed features until valid credentials exist") was **closed unmerged** the same day (both ~15:08–15:09 UTC, ~15 h *after* the 1.1.0 release cut at 00:07 UTC), so #197 resolved **without shipping in the 1.1.0 payload** — closed as done via other means / de-scoped rather than by a merged PR. Direction had settled on a per-Experiment "setup required" state (exposing `hasCredentials` / `hasValidCredentials` / `credentialsPageURL`) over a hard global gate.

### #390 — Generate Review Notes and Generate Summary options present even with no post content
**Status:** Done · **Milestone:** 1.1.0 · **Labels:** [Type] Enhancement · **Assignee(s):** coderGtm · **Updated:** 2026-06-17 · **Comments:** 16 · *(board-Done 2026-06-17)*
**Link:** https://github.com/WordPress/ai/issues/390

**Problem / goal.** On a new/empty post, AI actions ("Generate Summary", "Generate Review Notes") appeared despite no content. Reclassified from bug to enhancement: integrations should fail gracefully and only become usable once meaningful content exists.

**Resolution / retained context.** The agreed direction was to keep the UI visible but disable AI actions until a content threshold is met, with helper text and a filterable threshold. The issue moved board-Done on 2026-06-17.

### #391 — Regenerate option is being shown even though there's no content yet
**Status:** Done · **Milestone:** 1.1.0 · **Labels:** [Type] Enhancement · **Assignee(s):** — · **Updated:** 2026-06-17 · **Comments:** 4 · *(board-Done 2026-06-17)*
**Link:** https://github.com/WordPress/ai/issues/391

**Problem / goal.** The "Regenerate" option for Title generation was visible on a brand-new post before content existed.

**Resolution / retained context.** Closely coupled to #390: gate the Regenerate control on sufficient post content rather than title focus alone. The issue moved board-Done on 2026-06-17.

### #508 — New Experiment: "Suggest Reply" for Comments and Activity widget
**Status:** Done · **Milestone:** 1.2.0 · **Labels:** [Type] Enhancement · **Assignee(s):** dkotter · **Updated:** 2026-07-10 · **Comments:** 4 · *(board-Done / closed 2026-07-10 via PR #724; moved Backlog → In progress → Needs review → Done)*
**Link:** https://github.com/WordPress/ai/issues/508

**Problem / goal.** #155 removed the "Reply with AI" action from the Comments screen over UX/placement concerns, yet moderators/editors still benefit from assisted replies aligned with Guidelines and post context. A new Experiment adds a "Suggest reply" capability on the Comments screen (row action) and the Activity dashboard widget — a reviewable suggestion generated from the comment + associated post + Guidelines (human review/insert/edit; **not** auto-reply).

**Resolution / retained context.** Merged as **PR #724** (Infinite-Null) on 2026-07-10 and closed board-Done under **1.2.0** — the 1.2.0 lane's first genuinely new *experiment* (vs. hardening). The shipped flow opens the modal first for a pre-generation Tone selector + a Guidelines field, then Generate (per dkotter's review); supersedes the removed #155 action.

### #571 — Content Classification: Make character count locale-aware
**Status:** Done · **Milestone:** 1.1.0 · **Labels:** [Type] Bug · **Assignee(s):** — · **Updated:** 2026-06-17 · **Comments:** 0 · *(board-Done 2026-06-17)*
**Link:** https://github.com/WordPress/ai/issues/571

**Problem / goal.** Content Classification required >150 words to enable, but CJK languages do not use spaces between words, leaving "Suggest Categories" disabled for Japanese/Chinese content.

**Resolution / retained context.** Direction was to adopt locale-aware word/character counting, mirroring Gutenberg's `post-time-to-read` pattern. Closed alongside sibling #578.

### #578 — Content Resizing: "shorten" does not detect the character length of Japanese text
**Status:** Done · **Milestone:** 1.1.0 · **Labels:** [Type] Bug · **Assignee(s):** — · **Updated:** 2026-06-17 · **Comments:** 0 · *(board-Done 2026-06-17)*
**Link:** https://github.com/WordPress/ai/issues/578

**Problem / goal.** The "shorten" Content Resizing action required a paragraph >5 words, which misfired for Japanese/CJK content with no spaces.

**Resolution / retained context.** Same locale-aware word/character-count fix as #571. The issue moved board-Done on 2026-06-17.

### #632 — Be able to deactivate a connector and not lose settings
**Status:** Done · **Milestone:** Future Release · **Labels:** [Type] Enhancement · **Assignee(s):** — · **Updated:** 2026-06-23 · **Comments:** 1 · *(board-Done / closed 2026-06-23)*
**Link:** https://github.com/WordPress/ai/issues/632

**Problem / goal.** A user wanted to test different AI providers but could not deactivate a connection without deleting its API key (no copy to re-enter); they needed to disable a connector while retaining its saved settings.

**Resolution / retained context.** Resolved as a per-connector activate/deactivate toggle that retains stored configuration; the issue moved board-Done and closed on 2026-06-23 (implementation tracked in PR #661). Earlier discussion debated whether the behavior belongs in the AI plugin vs. Core Connectors (jeffpaul floated moving it to Core Trac).

### #678 — Editorial Updates cannot match existing Notes after editor reload
**Status:** Done · **Milestone:** 1.0.2 · **Labels:** [Type] Bug · **Assignee(s):** — · **Updated:** 2026-06-17 · **Comments:** 0 · *(board-Done 2026-06-17)*
**Link:** https://github.com/WordPress/ai/issues/678

**Problem / goal.** Pending Editorial Notes still offered "Apply Editorial Updates" after editor reload, but the action failed with "No blocks found matching the existing Notes" because block-matching metadata did not survive reload.

**Resolution / retained context.** Closed on the board after the prior snapshot. Although its milestone is 1.0.2, it closed after the 1.0.2 release timestamp, so treat it as board-Done rather than newly released unless the release artifact is re-cut.

### #699 — AI Request Logs: "Copy Log ID" gives no feedback when copied
**Status:** Done · **Milestone:** 1.0.2 · **Labels:** [Type] Bug · **Assignee(s):** hbhalodia · **Updated:** 2026-06-15 · **Comments:** 3 · *(shipped in 1.0.2, 2026-06-16; closed via PR #700)*
**Link:** https://github.com/WordPress/ai/issues/699

**Problem / goal.** In the Request Logs detail modal (`LogDetailModal.tsx`), "Copy Log ID" copies the ID but gives no visual/accessible feedback — the label doesn't change and nothing is announced. By contrast `MetaDescriptionModal` swaps its label to "Copied!" and announces via assistive tech.

**Proposed approach.** Mirror the MetaDescription pattern: track transient `hasCopied`, swap label to "Copied!", announce via `@wordpress/a11y` `speak()`, reset after a timeout. Refactor into a shared hook `src/hooks/use-copy-to-clipboard-feedback.ts` consumed by both modals to remove duplicated boilerplate.

**Open decisions / blockers.**
- Snackbar vs. inline "Copied!" label: a `Snackbar` notice would be more Gutenberg-consistent but won't work on the Request Logs page (not an editor context, not subscribed to notices). Recommendation: proceed with the PR's **inline** approach.
- Snackbar a11y caveat noted (Gutenberg #16549, #77816).

**Dependencies.** `@wordpress/a11y`, `@wordpress/compose`, `@wordpress/element`; related PR #696. Files: LogDetailModal.tsx, MetaDescriptionModal.tsx, new shared hook.

**Discussion highlights.** Drafted/implemented with Claude Code; Snackbar idea explored then set aside due to the non-editor context limitation.

### #701 — UI: Inconsistent button sizing
**Status:** Done · **Milestone:** 1.1.0 · **Labels:** [Type] Bug · **Assignee(s):** — · **Updated:** 2026-06-17 · **Comments:** 0 · *(board-Done 2026-06-17)*
**Link:** https://github.com/WordPress/ai/issues/701

**Problem / goal.** Buttons rendered at inconsistent heights and some did not take full available width. Root cause: missing opt-in to the `__next40pxDefaultSize` prop on several component usages.

**Resolution / retained context.** Direction was to add `__next40pxDefaultSize` to lagging usages and possibly enforce via `components-no-missing-40px-size-prop`. The issue moved board-Done on 2026-06-17.

### #721 — DataViews strings in the Request Log settings panel are not translated
**Status:** Done · **Milestone:** 1.1.0 · **Labels:** [Type] Bug · **Assignee(s):** — · **Updated:** 2026-06-17 · **Comments:** 0 · *(board-Done 2026-06-17)*
**Link:** https://github.com/WordPress/ai/issues/721

**Problem / goal.** DataViews strings on the Request Log settings panel stayed English even when the site language was Japanese, despite translations existing on translate.wordpress.org.

**Resolution / retained context.** Expected fix: ensure Request Log DataViews settings strings load from the correct plugin/core JavaScript translation context. The issue moved board-Done on 2026-06-17.

### #750 — Disable guest comments from Comment Moderation AI analysis
**Status:** Done · **Milestone:** 1.1.0 · **Labels:** [Type] Enhancement · **Assignee(s):** Intenzi · **Updated:** 2026-06-22 · **Comments:** 0 · *(board-Done / closed 2026-06-22; milestoned 1.1.0)*
**Link:** https://github.com/WordPress/ai/issues/750

**Problem / goal.** The Comment Moderation experiment ran AI sentiment/toxicity analysis on every comment, including anonymous/guest ones — letting comment spam drive API-token exhaustion (a "Denial of Wallet" risk), with no way to auto-analyze only logged-in users. Follow-up to PR #516 discussion.

**Resolution / retained context.** Resolved by adding a Comment Moderation toggle controlling whether guest/anonymous comments are auto-analyzed (default on to preserve behavior); implemented in **PR #751** (@Intenzi) and moved board-Done on 2026-06-22 under milestone 1.1.0.

### #752 — AI Request Logs: "Last 30 Days" summary uses a calendar month, not 30 days
**Status:** Done · **Milestone:** — · **Labels:** — · **Assignee(s):** — · **Updated:** 2026-06-22 · **Comments:** 0 · *(board-Done / closed 2026-06-22; unmilestoned)*
**Link:** https://github.com/WordPress/ai/issues/752

**Problem / goal.** On the AI Request Logs screen the "Last 30 Days" dropdown drove the summary cards (server-side calendar month, 28–31 days) and the logs table (browser-computed fixed 30 days) with different windows, so their counts could disagree.

**Resolution / retained context.** Resolved by making the summary endpoint use a fixed 30-day window for `period=month`, matching the table; implemented in **PR #753** (@i-anubhav-anand) and moved board-Done on 2026-06-22. Sits alongside the earlier-closed Request-Log fixes #666/#667/#670.

### #767 — AI feature buttons remain disabled for sufficient non-space-delimited content in word-based locales
**Status:** Done · **Milestone:** 1.1.0 *(re-milestoned 1.2.0 → 1.1.0)* · **Labels:** [Type] Bug · **Assignee(s):** — · **Updated:** 2026-06-30 · **Comments:** 0 · *(board-Done / closed 2026-06-30)*
**Link:** https://github.com/WordPress/ai/issues/767

**Problem / goal.** The locale-aware content-length gate from PR #581 keyed off the WP/user locale rather than the post content's own script, so an English-locale author writing Japanese/Chinese/Korean/Thai content saw AI feature buttons stay disabled despite plenty of meaningful content.

**Resolution / retained context.** Settled on gating by the content's own script (character-based) rather than the UI locale. The issue moved board-Done and closed on 2026-06-30, re-milestoned into the 1.1.0 release; sits alongside the earlier CJK fixes #571 / #578.

### #771 — Suggested Tags/Categories pill is removed irrespective of failure (Content Classification)
**Status:** Done · **Milestone:** 1.1.0 *(was unmilestoned)* · **Labels:** [Type] Bug · **Assignee(s):** — · **Updated:** 2026-06-30 · **Comments:** 0 · *(board-Done / closed 2026-06-30 via PR #772)*
**Link:** https://github.com/WordPress/ai/issues/771

**Problem / goal.** The Content Classification experiment removed a suggested Tag/Category pill on click and never restored it if the add request failed (network/nonce/backend error), silently discarding a usable AI suggestion.

**Resolution / retained context.** Resolved by restoring the suggestion pill to its original position on failure; implemented in **PR #772** and moved board-Done on 2026-06-30 under milestone 1.1.0. Adjacent to relevance work #452.

### #793 — New Developer Tool: Customize experiments
**Status:** Done · **Milestone:** 1.2.0 · **Labels:** [Type] Enhancement · **Assignee(s):** — · **Updated:** 2026-07-10 · **Comments:** 0 · *(board-Done / closed 2026-07-10 via PR #842; moved To do → In progress → Done)*
**Link:** https://github.com/WordPress/ai/issues/793

**Problem / goal.** Enabling some experiments immediately surfaced advanced settings (e.g. Content Classification's taxonomy strategy / maximum suggestions), adding cognitive load for the non-technical site owners the plugin targets. Added a **"Customize experiments"** toggle under the Developer Tools (⋮) menu — disabled by default — keeping advanced per-experiment settings hidden until opted in.

**Resolution / retained context.** Merged as **PR #842** ("Add Advanced Settings toggle to Developer Tools menu", which also re-surfaces the Type Ahead settings from #151) and closed board-Done under **1.2.0** on 2026-07-10.

### #805 — Release version 1.1.0
**Status:** Done · **Milestone:** 1.1.0 · **Labels:** — · **Assignee(s):** dkotter, jeffpaul · **Updated:** 2026-07-01 · **Comments:** 0 · *(board-Done / closed 2026-07-01 — release cut)*
**Link:** https://github.com/WordPress/ai/issues/805

**Problem / goal.** The release-tracking checklist for **v1.1.0**: pre-release PR review/merge-or-punt decisions plus the standard steps (cut `release/1.1.0` from `develop`, bump `WPAI_VERSION` in `ai.php` + `readme.txt`, update `@since`/changelogs/CREDITS/`.gitattributes`).

**Resolution / retained context.** **v1.1.0 shipped 2026-07-01** (17th release) and the tracker closed board-Done. The last gating PR — #560 (Connector key encryption) — merged 2026-06-30; #739 (`core/read-content`) and #798/#799 (global-toggle / credential gating) were punted off the release. Filed and driven by dkotter + jeffpaul; the release beat its original 2026-07-30 target by roughly four weeks.

### #809 — Enhancement/Fix: Content Summarization block found inside nested blocks
**Status:** Done · **Milestone:** — · **Labels:** — · **Assignee(s):** Intenzi · **Updated:** 2026-07-10 · **Comments:** 0 · *(board-Done / closed 2026-07-10 via PR #810; unmilestoned)*
**Link:** https://github.com/WordPress/ai/issues/809

**Problem / goal.** The Content Summarization "Regenerate Summary" flow only scanned **top-level** blocks for the existing `ai-generated-summary` group, so a summary moved inside a nested Group/Column wasn't found and a **second** summary block was inserted instead of updating the existing one.

**Resolution / retained context.** Fixed by recursing into `innerBlocks` when detecting the existing summary group; merged as **PR #810** (Intenzi, *Closes #809*) and closed board-Done on 2026-07-10. Remained **unmilestoned** through close.

### #815 — Connector Approvals doesn't immediately flag need to grant AI plugin access to a provider
**Status:** Done · **Milestone:** 1.2.0 · **Labels:** [Type] Bug, Help Wanted · **Assignee(s):** — · **Updated:** 2026-07-10 · **Comments:** 0 · *(board-Done / closed 2026-07-10 via PR #830; moved To do → In progress → Done)*
**Link:** https://github.com/WordPress/ai/issues/815

**Problem / goal.** When Connector Approvals was first enabled, **no admin notice** told the user they must approve the AI plugin's access to a connected provider — the gap only surfaced later as a "no available connector" error when using an AI feature (a WPORG support report; lightly related to #660).

**Resolution / retained context.** Surfaced the "grant the AI plugin access to your provider(s)" notice immediately on enabling Connector Approvals; merged as **PR #830** ("Fix/815 grant ai plugin access") and closed board-Done under **1.2.0** on 2026-07-10.

### #816 — Type-Ahead experiment loads wp-editor on the front end, intermittently breaking WooCommerce block checkout
**Status:** Done · **Milestone:** 1.2.0 · **Labels:** — · **Assignee(s):** — · **Updated:** 2026-07-09 · **Comments:** 0 · *(board-Done / closed 2026-07-09; moved Triage → In progress → Done)*
**Link:** https://github.com/WordPress/ai/issues/816

**Problem / goal.** The **Type Ahead** experiment (shipped v1.1.0) registered its assets on `enqueue_block_assets`, which also fires on the **front end**, pulling the full block-editor stack (incl. the `core/editor` store) onto public pages. WooCommerce's Store API cart resolver checks `!! select( 'core/editor' )` to detect the editor, so the publicly-registered store **intermittently corrupted block-based checkout** (reproduced on the sample Beanie/Cap cart) — a post-1.1.0 regression.

**Resolution / retained context.** Curtailed the front-end asset registration so `core/editor` is no longer registered publicly; closed board-Done under **1.2.0** on 2026-07-09 (off-board fix PR #820). The highest-severity item of the 1.2.0 opening batch.

### #818 — Missing alt text on feature card image in AI Home stage
**Status:** Done · **Milestone:** 1.2.0 · **Labels:** [Type] Bug · **Assignee(s):** — · **Updated:** 2026-07-09 · **Comments:** 0 · *(board-Done / closed 2026-07-09; was unmilestoned, closed under 1.2.0)*
**Link:** https://github.com/WordPress/ai/issues/818

**Problem / goal.** The feature-card image in `routes/ai-home/stage.tsx` rendered with an empty `alt`, failing **WCAG 1.1.1 (Non-text Content)** for screen-reader users.

**Resolution / retained context.** Populated `alt` with a descriptive value derived from the feature; closed board-Done under 1.2.0 on 2026-07-09 (off-board fix PR #819), part of the a11y/E2E hardening wave.

### #833 — Title Generation: uncaught TypeError (MutationObserver.observe called with null)
**Status:** Done · **Milestone:** 1.2.0 · **Labels:** — · **Assignee(s):** — · **Updated:** 2026-07-09 · **Comments:** 0 · *(board-new 2026-07-05; board-Done / closed 2026-07-09)*
**Link:** https://github.com/WordPress/ai/issues/833

**Problem / goal.** With Title Generation enabled, opening the block editor threw `TypeError: Failed to execute 'observe' on 'MutationObserver': parameter 1 is not of type 'Node'` — a race in `TitleToolbarWrapper.tsx` where `setupObserver()` fired on a fixed 500 ms timer before the editor-canvas iframe body was ready.

**Resolution / retained context.** Guard the observer against a null target / wait for the canvas body; closed board-Done under 1.2.0 on 2026-07-09. Filed by soydiloreto with the stack trace and source lines.

### #839 — Type Ahead: Suggestion restarts immediately after Escape dismissal
**Status:** Done · **Milestone:** 1.2.0 · **Labels:** [Type] Bug · **Assignee(s):** — · **Updated:** 2026-07-07 · **Comments:** 0 · *(board-new + board-Done / closed 2026-07-07)*
**Link:** https://github.com/WordPress/ai/issues/839

**Problem / goal.** Pressing Escape to dismiss a Type Ahead ghost-text suggestion, with the caret at the end of the block, immediately restarted the caret-driven suggestion flow and fired another network request — dismissal should not trigger a fresh request until the user shows renewed writing intent.

**Resolution / retained context.** Suppressed re-request on Escape until new input; closed board-Done under 1.2.0 on 2026-07-07. Filed by yogeshbhutkar.

### #846 — Type Ahead: Ghost text placement and empty-block placeholder overlap
**Status:** Done · **Milestone:** 1.2.0 · **Labels:** [Type] Bug · **Assignee(s):** — · **Updated:** 2026-07-09 · **Comments:** 0 · *(board-new + board-Done / closed 2026-07-09)*
**Link:** https://github.com/WordPress/ai/issues/846

**Problem / goal.** Two related Type Ahead empty-paragraph bugs: ghost text could anchor **above the title/first block** when a response was in-flight on the first line (the overlay should fall back to the editable-container bounds when the caret rect is outside the block container), and the block **placeholder and ghost text could overlap**.

**Resolution / retained context.** Corrected the overlay anchoring / placeholder handling; closed board-Done under 1.2.0 on 2026-07-09. Filed by yogeshbhutkar with screen recordings.

### #848 — [Spam, closed] "How AI-Powered Cloud Services in India Are Transforming Modern Enterprises"
**Status:** Done *(closed as "completed")* · **Milestone:** — · **Labels:** — · **Assignee(s):** — · **Updated:** 2026-07-10 · **Comments:** 0 · *(board-Done / closed 2026-07-10)*
**Link:** https://github.com/WordPress/ai/issues/848

**Problem / goal.** Not a roadmap item — **SEO / link spam** (promotional copy linking `prodevans.com`, filed by throwaway account `keywordcoded-glitch`). It landed in Triage 2026-07-09 and inflated the open-issue count.

**Resolution / retained context.** **Closed 2026-07-10** (state reason "completed"), so it now shows as a board-Done card rather than being removed from Project #240 — no longer inflating the Triage bucket or the open-issue count. Retained here only so the board↔doc counts reconcile.

### #614 — Add support for bulk summary generation
**Status:** Done · **Milestone:** 1.2.0 · **Labels:** [Type] Enhancement · **Assignee(s):** prasadkarmalkar · **Updated:** 2026-07-13 · **Comments:** 6
**Link:** https://github.com/WordPress/ai/issues/614

**Problem / goal.** Content Summarization is only reachable from the post-editor panel, making it tedious to summarize many existing posts (each requires opening the editor). Goal: summarize multiple posts at once.

**Proposed approach.** Add a "generate summary" action to the Bulk Actions dropdown on `/wp-admin/edit.php`, saving the summary to post content and post meta. prasadkarmalkar built a POC (screencast) and planned a draft PR; existing summaries are regenerated/replaced. jeffpaul suggested pairing the bulk option with a **WP-CLI command** and noted other experiments may warrant similar bulk+CLI support.

**Open decisions / blockers.**
- Concern (coderGtm): AI "slop" risk and ballooning costs at scale; but valuable as a standardized bulk-AI pattern.
- Regeneration policy: POC regenerates every post (including ones with existing summaries) rather than skipping.

**Dependencies.** — (plugin doubles as a reference implementation; standardized bulk-AI approach seen as valuable.)

**Discussion highlights.** Bulk + CLI pairing favored; regenerate-all confirmed by prasadkarmalkar. justin-jiajia later nudged the draft PR toward review-readiness.

### #778 — E2E: Prefer user-facing attributes
**Status:** Done · **Milestone:** 1.2.0 · **Labels:** — · **Assignee(s):** — · **Updated:** 2026-07-14 · **Comments:** 3
**Link:** https://github.com/WordPress/ai/issues/778

**Problem / goal.** Some Playwright E2E tests locate elements via CSS classes / DOM structure, which can break under design or refactoring changes even when the user experience is unchanged. Playwright recommends user-facing locators (`getByRole`, etc.) that reflect how users and assistive technology actually interact with the UI.

**Proposed approach.** A tracker issue: replace brittle class/structure-based locators with role-based, user-facing locators across the E2E suite where it makes sense (e.g. `page.getByRole( 'tab', { name: 'Post' } )`), with related PRs linked from the issue body as each spec is migrated (Content Summarization, Excerpt Generation, Content Classification, …).

**Open decisions / blockers.** Per-spec scope and which locators have a genuine user-facing equivalent; coordinating the several contributors each taking an individual spec.

**Dependencies.** The Playwright E2E suite; mirrors the approach already used in specs #762 / #773.

**Discussion highlights.** Contributors are self-assigning individual experiment specs (Infinite-Null on Excerpt Generation; hasanmehmood on Content Classification, following the #762/#773 pattern); yogeshbhutkar is coordinating reviews.

### #853 — Generate_Image Ability uses a hardcoded timeout value
**Status:** Done · **Milestone:** 1.2.0 · **Labels:** — · **Assignee(s):** — · **Updated:** 2026-07-14 · **Comments:** 0
**Link:** https://github.com/WordPress/ai/issues/853

**Problem / goal.** The Image Generation ability issues its provider request with a fixed, hardcoded timeout rather than a configurable/filterable value. Slow image models (or constrained hosts) can exceed the hardcoded window and fail even when the generation would otherwise have succeeded, with no supported way to raise the limit.

**Proposed approach.** None finalized (Triage). Likely expose the timeout as a filterable value and/or align it with the provider / AI-Client request-timeout configuration so site owners on slower models can extend it.

**Open decisions / blockers.** Not yet triaged to a milestone; exact configuration surface (constant vs. filter vs. per-provider) undecided.

**Dependencies.** The Image Generation experiment/ability; provider request-timeout handling in the WP AI Client / provider plugins.

**Discussion highlights.** — (board-new; no comments yet.)

### #864 — Release version 1.2.0
**Status:** Done · **Milestone:** 1.2.0 · **Labels:** — · **Assignee(s):** dkotter, jeffpaul · **Updated:** 2026-07-14 · **Comments:** 4
**Link:** https://github.com/WordPress/ai/issues/864

**Problem / goal.** Track and execute the v1.2.0 release.

**Outcome.** The release branch/checklist completed, plugin checks and tests passed, local testing passed, the GitHub release was published on 2026-07-14, and the build was deployed to WordPress.org.

**Open decisions / blockers.** The Make/AI announcement checkbox remained open in the issue at snapshot time; release delivery itself is complete.

**Dependencies.** Release instructions, CI, Plugin Check, WordPress.org deployment.

**Discussion highlights.** Maintainers recorded the passing checks, release URL, and deployment confirmation.

### #865 — Type-ahead experiment loads the whole block editor (~1.5MB JS) on every frontend page
**Status:** Done · **Milestone:** — · **Labels:** [Type] Bug · **Assignee(s):** — · **Updated:** 2026-07-14 · **Comments:** 1
**Link:** https://github.com/WordPress/ai/issues/865

**Problem / goal.** Type Ahead loaded roughly 1.5 MB of block-editor JavaScript on every front-end page, including logged-out visits.

**Outcome.** Closed as already fixed by #816 / PR #820; the fix gates the editor-only assets away from public pages and shipped in v1.2.0.

**Open decisions / blockers.** None for this duplicate report.

**Dependencies.** Type Ahead asset registration; #816; PR #820.

**Discussion highlights.** A maintainer pointed the reporter to the existing fix and requested verification against `develop`.

### #870 — Adjust order of Admin Experiments
**Status:** Done · **Milestone:** 1.3.0 · **Labels:** [Type] Enhancement, Good first issue, Help Wanted · **Assignee(s):** — · **Updated:** 2026-07-16 · **Comments:** 0
**Link:** https://github.com/WordPress/ai/issues/870

**Problem / goal.** Related admin experiments were separated in the settings order.

**Outcome.** Reordered Key Encryption next to Connector Approvals and Suggest Reply next to Comment Moderation; closed board-Done under 1.3.0.

**Open decisions / blockers.** A broader alphabetical ordering for Editor Experiments may still be considered.

**Dependencies.** Admin experiment ordering.

**Discussion highlights.** No comments.

### #872 — Improve keyboard focus management for content classification suggestions
**Status:** Done · **Milestone:** 1.3.0 · **Labels:** [Type] Bug · **Assignee(s):** — · **Updated:** 2026-07-16 · **Comments:** 0
**Link:** https://github.com/WordPress/ai/issues/872

**Problem / goal.** Content Classification lost keyboard focus whenever generation controls or accepted/dismissed suggestions were removed from the DOM.

**Outcome.** Closed board-Done under 1.3.0 after focus-management work.

**Open decisions / blockers.** None recorded.

**Dependencies.** Content Classification suggestion UI and keyboard focus behavior.

**Discussion highlights.** No comments.

### #191 — Add import/export support for AI settings and provider configuration
**Status:** Done · **Milestone:** 1.3.0 · **Labels:** [Type] Enhancement · **Assignee(s):** coderGtm · **Updated:** 2026-07-24 · **Comments:** 7 · *(board-Done / closed 2026-07-24)*
**Link:** https://github.com/WordPress/ai/issues/191

**Problem / goal.** Provide import/export of AI settings and provider configuration for portability across environments — valuable for agencies, hosts, and multisite. Security and credential handling had to be resolved first.

**Resolution / retained context.** Closed by **PR #734** ("feat: add settings import/export functionality", coderGtm), merged 2026-07-24 under 1.3.0. The shipped spec is the one the thread converged on: export only **non-sensitive** configuration (no API keys), letting secrets resolve from env vars/host/settings so the export is a plain JSON file reusable across dev/staging/prod; import behind a confirm-before-apply dialog rather than a full preview screen; non-sensitive details surfaced through WordPress Site Health. The issue sat In progress for roughly six weeks — the credential-handling debate, not the implementation, was the long pole.

**Dependencies.** WordPress Site Health; WP-managed API key storage (keys are managed by WP/AI Client, not the plugin).

**Discussion highlights.** coderGtm (assignee) argued against bundling keys (security + per-env replacement friction); dkotter agreed, endorsed Site Health integration, and preferred a simple confirm dialog over a preview.

### #192 — Add extension points for custom prompt templates
**Status:** Done · **Milestone:** 1.3.0 *(was Future Release)* · **Labels:** [Type] Enhancement · **Assignee(s):** the-hercules · **Updated:** 2026-07-20 · **Comments:** 1 · *(board-Done / closed 2026-07-20)*
**Link:** https://github.com/WordPress/ai/issues/192

**Problem / goal.** Introduce extension points letting developers define, override, or extend the prompt templates used by experiments — customization without forking. Target: developers.

**Resolution / retained context.** Closed by **PR #770** ("Prompt template extension points", the-hercules), merged 2026-07-20. The card was **pulled from Future Release into 1.3.0 as it closed**, which is the tell that the maintainers treated the merged hook API as release-worthy rather than backlog cleanup. Acceptance was met: templates are extendable/overridable via hooks, scoped and predictable, working across multiple experiments.

**Dependencies.** AI experiment prompt-assembly layer. Enables/complements customization in agentic experiments (#189, #282, #142 "developer mode").

**Discussion highlights.** Minimal thread — the hook/filter API was defined in the PR rather than debated in the issue.

### #452 — Content Classification: Improve relevance of taxonomy suggestions
**Status:** Done · **Milestone:** 1.3.0 · **Labels:** [Type] Enhancement, Help Wanted · **Assignee(s):** saarnilauri · **Updated:** 2026-07-21 · **Comments:** 1 · *(board-Done / closed 2026-07-21)*
**Link:** https://github.com/WordPress/ai/issues/452

**Problem / goal.** Category/tag suggestions from the Content Classification experiment were frequently irrelevant. Surfaced via Miriam Schwab (Elementor) feedback; dkotter framed it as expected early feedback on one of the newest experiments, and the issue doubled as a running feedback collector.

**Resolution / retained context.** Closed by **PR #633** ("Content Classification: improve relevance of taxonomy suggestions", saarnilauri), merged 2026-07-21 under 1.3.0. The volunteer who reported the candidate fix carried it through to merge. Because the issue was also serving as a feedback collector, further relevance complaints will need a fresh issue.

**Dependencies.** —

**Discussion highlights.** Feedback from Elementor's Miriam Schwab; dkotter framed it as early, expected feedback; saarnilauri offered and landed the fix.

### #507 — Iterate on Editorial Updates end flow to Visual Revisions
**Status:** Done · **Milestone:** 1.3.0 · **Labels:** [Type] Enhancement, Help Wanted · **Assignee(s):** zeus2611 · **Updated:** 2026-07-24 · **Comments:** 4 · *(board-Done / closed 2026-07-24)*
**Link:** https://github.com/WordPress/ai/issues/507

**Problem / goal.** At the end of the "Refine from Notes"/Editorial Updates flow, a toast linked to the **legacy** revisions screen. Since the plugin requires WP 7.0, it should instead point to the new **Visual Revisions** screen.

**Resolution / retained context.** Closed by **PR #861** ("Link Editorial Updates success notice to visual revisions", zeus2611), merged 2026-07-24 under 1.3.0. The shipped approach is the one agreed in-thread: keep the existing revision lookup and `getRevisionReviewAction()` shape, then branch the toast — dispatch `editorStore.setCurrentRevisionId(lastRevisionId)` when `disableVisualRevisions` is false, otherwise fall back to `revision.php?revision=...`. **Retained risk:** the visual path depends on a private-but-stable WP 7.0 editor-store action rather than a public URL, so a core change to that action would silently break this flow.

**Dependencies.** WP 7.0 core Visual Revisions; Editorial Updates revision lookup in `useEditorialUpdates.ts`; editor store `setCurrentRevisionId`.

**Discussion highlights.** zeus2611 originally waited for WP 7 to finalize. kiranmagic7 mapped the current source path, and zeus2611 agreed to use `setCurrentRevisionId(lastRevisionId)` behind the `disableVisualRevisions: false` gate instead of waiting for a public URL.

### #874 — Meta Description: Issue with Yoast plugin for Meta Description experiment
**Status:** Done · **Milestone:** 1.3.0 *(was no milestone)* · **Labels:** [Type] Bug · **Assignee(s):** hbhalodia · **Updated:** 2026-07-20 · **Comments:** 5 · *(board-Done / closed 2026-07-20)*
**Link:** https://github.com/WordPress/ai/issues/874

**Problem / goal.** The Meta Description experiment conflicted with Yoast SEO: updates worked for posts but not pages/CPTs, and could stop working for posts when Yoast AI was disabled.

**Resolution / retained context.** Closed by **PR #886** ("Fix: Meta Description: Issue with Yoast plugin for Meta Description experiment", hbhalodia), merged 2026-07-20 — four days after filing, and milestoned into 1.3.0 on the way out. The investigation is the durable part: the Yoast meta-description box binds to Yoast's own `yoast-seo/editor` store, **not** `core/editor` post meta, and only Yoast's AI feature mounts a bridge copying `core/editor` meta across — which is why `editPost({ meta })` appeared to work only while Yoast AI was on. Separately, `_yoast_wpseo_*` meta is REST-exposed for the **`post`** post type only; for pages and CPTs it is registered with a sanitize callback and no REST, so `editPost` never round-trips and the value is dropped on save. Both layers share the same `post`-only design decision. The reporter also filed the detail upstream as `Yoast/wordpress-seo#23458`.

**Dependencies.** Yoast SEO editor store and metabox save path; WordPress REST meta; upstream Yoast issue #23458.

**Discussion highlights.** Five comments carry an unusually complete root-cause write-up (two-store architecture, the AI-only sync bridge, the post-type REST limitation) before any code was proposed. Note the contrast with sibling bug #869, which is still in Triage for want of a clean reproduction — #874 closed fast precisely because the reporter did the diagnosis.

### #883 — Abilities Explorer: provider filter dropdown doesn't include custom providers
**Status:** Done · **Milestone:** — · **Labels:** [Type] Enhancement · **Assignee(s):** — · **Updated:** 2026-07-24 · **Comments:** 1 · *(board-Done / closed 2026-07-24)*
**Link:** https://github.com/WordPress/ai/issues/883

**Problem / goal.** The Abilities Explorer already recognized an ability's custom `meta['provider']` label in its Provider column and `?provider=` query handling, but the visible filter was hard-coded to Core/Plugin/Theme, so users could not select a custom provider. The overview statistics had a related defect: custom provider labels could make plugin abilities disappear from every origin card even though the Total stayed correct.

**Resolution / retained context.** Closed by **PR #884** ("Abilities Explorer: support custom providers in the filter dropdown and statistics", azizulhasan), merged 2026-07-24. The design separates **provider label** from **origin**: `meta['provider']` remains the display/filter value while prefix-derived Core/Plugin/Theme origin drives the fixed three overview cards — so filter options grow with the ecosystem but the stat cards stay at three. Implemented with `get_unique_providers()`, `detect_origin()`, a normalized `origin` field, and integration tests. The issue lived its whole life unmilestoned and closed that way, six days after being filed.

**Dependencies.** `Ability_Table::extra_tablenav()` and statistics; `Ability_Handler::detect_provider()` / `get_provider_label()`; the dynamic-category-filter pattern from #344/#355.

**Discussion highlights.** azizulhasan expanded the initial filter-only proposal after finding that the same hard-coded provider buckets caused statistics drift — the scope grew because the root cause was shared. The author reported a live test with 112 abilities, 82 of them under a custom provider.

---

### #924 — Release version 1.3.0
**Status:** Done · **Milestone:** 1.3.0 · **Labels:** — · **Assignee(s):** dkotter, jeffpaul · **Updated:** 2026-08-22 · **Comments:** 6 · *(board-Done / closed 2026-08-18 20:19 UTC — **v1.3.0 shipped**)*
**Link:** https://github.com/WordPress/ai/issues/924

**How it closed.** **The release was cut on 2026-08-18, one day after its 2026-08-17 target and 35 days after v1.2.0** — the longest gap since the 0.1.1 → 0.2.0 alpha stretch against a roughly two-week cadence. jeffpaul ran the whole post-release checklist in under three hours: release PR **#958** merged 20:19 UTC (the card closed with it), plugin check and tests green 20:56, local testing 21:00, the [GitHub release](https://github.com/WordPress/ai/releases/tag/1.3.0) 21:04, WordPress.org deployment 21:11, and the [make.wordpress.org announcement](https://make.wordpress.org/ai/2026/08/18/whats-new-in-ai-1-3-0/) at 22:32. The repository milestone closed at **71 items** at 21:05, and milestone **1.5.0 was created empty at 19:46** the same evening.

**How the lane emptied.** Not entirely by delivery. The last unchecked pre-release item — "Review and merge/punt #459" (C2PA Monitor) — was resolved by **punting**: issue **#421** moved **1.3.0 → 1.4.0**, and its PR #459 remains open. So the milestone reads 19/19 Done because the one substantive item left was deferred, and its PR passed checks for the first time in the same window it was descoped.

**⚠️ What shipped that the board cannot see.** Four PRs that landed *in* this release were never carded: **#947** (settings timeout — it also closed board issue #940), **#950** (content sanitization), **#952** (an IPv4-in-IPv6 check for PHP < 8.3), and **#958**, the release PR itself (62 files). The board's only record that v1.3.0 happened is this card's status flipping to Done.

**⚠️ And the embedding entry shipped anyway.** PR #946 — which disabled #892's `SDK_Overlay` on 2026-08-17 — asked that #892's changelog line be excluded from the release. The published notes **keep it and credit both PRs**: *"Brought the embedding code over from the PHP AI Client and load that conditionally so those using the AI plugin can start to take advantage of embedding generation (#892, #946)."* In `develop` the overlay does not load and `generate_embeddings()` returns `WP_Error`. Tracking issue **#962**, filed two days later, is the board's acknowledgement.

**Discussion highlights.** A contributor (miyanialkesh7) flagged a "1.2.0" typo in the issue body a week before the target; the target date itself held and slipped by one day. The remaining five comments are jeffpaul's checklist confirmations.

### #940 — Introduce new custom endpoint for settings save and bypass core `/wp/v2/settings` endpoint for saving AI options
**Status:** Done · **Milestone:** 1.4.0 *(set on closure)* · **Labels:** [Type] Bug · **Assignee(s):** — · **Updated:** 2026-08-19 · **Comments:** 2 · *(board-Done / closed 2026-08-19 by merged PR #947)*
**Link:** https://github.com/WordPress/ai/issues/940

**How it closed — and what it closed against.** **The remedy that shipped is not the one the title asks for.** The issue proposed a plugin-owned settings endpoint to bypass core's `/wp/v2/settings`, whose credential revalidation wipes a stored API key whenever provider validation transiently fails (dkotter: the OpenAI models endpoint times out against Core's default 5s and takes his key with it). It closed on 2026-08-19 against **uncarded PR [#947](https://github.com/WordPress/ai/pull/947)** (hbhalodia, authoritative `Closes #940`), which **raises the default HTTP timeout for `wp/v2/settings` PUT and POST** instead. dkotter had named the timeout bump as the quicker of the two options; the board records the closure, gave the card milestone 1.4.0 on the way out, and holds no representation of the PR, the change, or the fact that the bypass endpoint was not built.

**What remains true.** The core defect is mitigated, not routed around: `core.trac#65867` / `wordpress-develop#13031` are still the upstream fix, and a slow-enough provider will still trip the revalidation path. If it recurs, the endpoint proposal is unimplemented and the card is closed.

**Discussion highlights.** Filed by hbhalodia (cc jeffpaul/dkotter), who also wrote the PR that closed it; dkotter's reply doubles as the reproduction report and as the preference for the shipped approach.

## Removed from Project #240 (reference)

**18 references:** the 16 former active plugin issues removed this window, plus retained #84 and php-ai-client#242. These entries are excluded from all active counts. A removal records board membership, not a Done transition.

### #643 — "AI" plugin 1.0.1 – Connectors and AI settings pages load blank (JavaScript error) on WordPress 7.0
**Status:** Removed from Project #240 · **Milestone:** — · **Labels:** — · **Assignee(s):** — · **Updated:** 2026-10-14 · **Comments:** 4 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/643

**Live refresh (2026-11-01).** Card removed; previous board status **In discussion / Needs decision**. Repository **CLOSED / NOT_PLANNED**, closed **2026-10-14**. This was not observed as a board-Done transition. The earlier narrative below is retained as dated context; its former open/blocked/readiness statements no longer describe current issue state.

**Problem / goal.** On WP 7.0 the plugin's config pages render completely blank — Settings → Connectors (`options-connectors.php`) and Settings → AI (`options-general.php?page=ai-wp-admin`). The React container `#options-connectors-wp-admin-app` stays empty; the UI never mounts, so no provider/API key can be entered. (WP 7.0, AI 1.0.1, AI Provider for Anthropic 1.0.3.)

**JS error specifics.** Two errors per load: (1) `Error: You tried to opt-in to unstable APIs as module "@wordpress/route"...` — from `private-apis.min.js` and `script-modules/route/index.min.js`; (2) `TypeError: Cannot read properties of undefined (reading 'privateApis')` — from `block-library.min.js`. Later diagnosis points to an environment/core-level cause: "AI Services" (felixarntz, 0.7.4) also loads blank (plus `Minified React error #130`), and the native block editor (`post-new.php`) is blank too with `jQuery.Deferred exception: Cannot read properties of undefined (reading 'getEditedPostAttribute')` — i.e. `wp.data` never initializes. Suggests shared `@wordpress/*` script-module deps in `wp-includes/js/dist/` are inconsistent (incomplete/corrupted WP 7.0 update or a plugin/theme dequeuing core scripts).

**Proposed approach.** None specified yet. Reporter's next step was reinstalling/repairing core via "Reinstall version 7.0"; maintainer follow-up asks whether the issue should move to Core Trac.

**Open decisions / blockers.**
- Whether this is a plugin bug or a broken-core-JS environment issue — evidence (block editor + multiple independent React admin UIs all blank) points to the latter.
- Conflict test done: deactivating Easy MCP AI, Extendify, Site Assistant didn't change the symptom.

**Dependencies.** Core `@wordpress/*` script modules (`@wordpress/route` private-APIs opt-in, block-library, react-dom, wp.data); WP 7.0 core integrity.

**Discussion highlights.** Two self-follow-ups by the reporter (polipsicomorfico) progressively reframe it from a plugin bug to a core/environment JS-dependency problem; jeffpaul asked for further triage and suggested Core Trac may be the right home.

### #203 — Add extensibility hook for custom Ability Table columns
**Status:** Removed from Project #240 · **Milestone:** 1.5.0 · **Labels:** [Type] Enhancement, Help Wanted, [Experiment] Abilities Explorer · **Assignee(s):** jeffpaul · **Updated:** 2026-10-15 · **Comments:** 1 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/203

**Live refresh (2026-11-01).** Card removed; previous board status **In progress**. Repository **CLOSED / COMPLETED**, closed **2026-10-15**. This was not observed as a board-Done transition. The earlier narrative below is retained as dated context; its former open/blocked/readiness statements no longer describe current issue state.

**Problem / goal.** Third-party plugins can't add custom columns to the Abilities Explorer table without forking core files. Concretely, WordCamp Kolhapur 2026 wants to show which abilities support MCP directly in the table.

**Proposed approach.** Add an `ai_abilities_explorer_table_class` filter so a custom `$table_class` (extending `Ability_Table`) can be swapped in; and expose `meta` at the top level of `Ability_Handler::format_single_ability()` (not just inside `raw_data`) so columns like an MCP-support indicator can read `meta['mcp']['public']`. Optional per-column action hooks. Full example subclass provided.

**Open decisions / blockers.**
- Whether to solve via a PHP filter now or wait for the planned TypeScript + DataViews/DataForms rewrite of the Explorer, where extensibility could come from DataViews itself.

**Dependencies.** `Ability_Table.php`, `Ability_Handler.php`, the admin page; future DataViews/DataForms migration.

**Discussion highlights.** jeffpaul said the next Abilities Explorer iteration focuses on TypeScript + DataViews/DataForms and suggested folding this extensibility into that work — effectively deferring the standalone filter.

### #421 — WordPress should detect C2PA manifests on upload
**Status:** Removed from Project #240 · **Milestone:** 1.5.0 · **Labels:** [Type] Enhancement, Help Wanted · **Assignee(s):** — · **Updated:** 2026-10-08 · **Comments:** 5 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/421

**Live refresh (2026-11-01).** Card removed; previous board status **In progress**. Repository **CLOSED / COMPLETED**, closed **2026-10-08**. This was not observed as a board-Done transition. The earlier narrative below is retained as dated context; its former open/blocked/readiness statements no longer describe current issue state.

**Problem / goal.** WP extracts EXIF/IPTC/partial XMP at upload via `wp_read_image_metadata()` but doesn't detect **C2PA Content Credentials**. C2PA manifests now ship from AI generators (DALL-E 3, Firefly, Gemini, Copilot), cameras (Pixel, Galaxy S25, Leica, Sony, Nikon), and providers (Cloudflare Images), carrying machine-readable provenance. WP's GD/Imagick pipeline destroys manifests during subsize generation, so the only read window is at upload, before processing.

**Proposed approach.** A read-only experiment via `Abstract_Feature`, toggleable. At upload it hooks the attachment pipeline, reads the original via `wp_get_original_image_path()`, and captures a structured postmeta record (`_wpai_monitor_record`): curated EXIF/IPTC/XMP; C2PA presence (JPEG APP11, PNG `caBX`, WebP RIFF `C2PA`); and a C2PA claim summary (claim generator, digital source type, action history) decoded from the JUMBF manifest store. Introduces shared **JUMBF box-reading + CBOR-decoding** utilities (none exist today), reusable by other C2PA experiments (ref #294).

**Open decisions / blockers.**
- Constraints: read-only; fail-open (upload always succeeds); no external deps/HTTP; <500ms median on <15MB images.
- Out of scope: signing/verification, preserving manifests through processing, display UI.
- Display UI / `cr` overlay deferred (requires passing C2PA conformance first).
- Board PR **#459** ("Add C2PA Monitor experiment", lnispel) carries CHANGES_REQUESTED from dkotter: set `capability` to `none`, move the README under `docs/experiments`, reset `@since`, translate error strings, and reconsider sidecar security (an `.htaccess` guard only protects Apache).

**Dependencies.** WP attachment pipeline; new JUMBF + CBOR utilities; reference implementations in #294.

**Discussion highlights.** jeffpaul wants a fast-follow adding display UI with the `cr` overlay. lukenispel: reading/storing/displaying is straightforward, but the CR icon needs a conformant validator/generator first; offered to draft the display work, gated on conformance. **Relationship correction (2026-07-27):** PR #459 is now confirmed as this issue's **authoritative `closing` PR** via GitHub's `closingIssuesReferences`, not merely a conceptual sibling as earlier docs recorded — which is why the card moved To do → In progress. The signing PRs #294/#302 remain closed unmerged, so read-only detection is the whole live C2PA path. **Movement (2026-08-14):** **PR card #459 was removed from the board** while the PR stays open and still `closing`-linked here, and its checks went FAILURE — this issue is now the only board representation of the C2PA read path, and it is one of the two cards standing between 1.3.0 and its release. **Movement (2026-08-17):** #459 regressed again — merge state **DIRTY → BLOCKED**, so it was CHANGES_REQUESTED + BLOCKED + FAILURE on the day #924 was targeting. **Movement (2026-08-23): descoped, and green.** The release's last unchecked item — "Review and merge/punt #459" — was resolved by **punt**: this issue moved **1.3.0 → 1.4.0** and v1.3.0 shipped without it on 2026-08-18. In the same window #459's checks went **FAILURE → SUCCESS** for the first time in weeks, so the PR arrived green as the issue left the release. It remains BLOCKED with CHANGES_REQUESTED, and still has no board PR card.

**⚠️ Five follow-up issues now sit behind an unmerged experiment.** lnispel filed **#953–#957** on 2026-08-18 (all Triage, all unmilestoned): decode the `c2pa.decoded` field this dossier's postmeta record reserves and never fills (#953); verify in-browser via `@contentauth/sdk` instead of the CAI Verify round trip (#954); add a Media Library grid indicator, **blocked because the CR trustmark is a certification mark restricted to C2PA conforming products and WordPress is not one** (#955); preserve manifests through the GD/Imagick subsize pipeline this dossier names as the reason upload is the only read window (#956); and pre-fill CAI Verify with a reachable URL, deferred for want of a reliable reachability test (#957). The C2PA read path now has **six open cards and no merged code**.

### #600 — Remove `Enable AI` header toggle, allow feature/experiment toggles (and group toggles) to control plugin functionality
**Status:** Removed from Project #240 · **Milestone:** 1.4.0 · **Labels:** [Type] Bug, Good first issue, Help Wanted · **Assignee(s):** — · **Updated:** 2026-09-29 · **Comments:** 11 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/600

**Live refresh (2026-11-01).** Card removed; previous board status **In progress**. Repository **CLOSED / COMPLETED**, closed **2026-09-29**. This was not observed as a board-Done transition. The earlier narrative below is retained as dated context; its former open/blocked/readiness statements no longer describe current issue state.

**Problem / goal.** The header `Enable AI` toggle is binary and misrepresents partial configuration: when only some sub-features are enabled it still renders fully ON, indistinguishable from all-enabled. **Retitled on 2026-07-17** from a bug report ("header toggle doesn't reflect aggregate state") into a product decision: **remove** the global toggle and let feature/experiment toggles (and group toggles) control plugin functionality.

**Proposed approach.** **A** — tri-state header toggle (Off / Partial / On); **B (now the stated direction)** — drop the global header toggle and give each section its own master tri-state toggle, pairing with Enable all / Disable all.

**Open decisions / blockers.**
- gziolo: toggle is confusing ("why install AI to disable AI?") — reflect "AI enabled" state or rename to "Disable AI".
- dkotter: distinguish disabling AI features while non-AI features (Abilities Explorer, Request Logging, Connector Approval) stay on.

**Dependencies.** **PR [#798](https://github.com/WordPress/ai/pull/798)** ("Clarify global AI toggle as a master switch") was its closing PR and is now **closed unmerged**; the retitle supersedes the toggle-as-master-switch approach. The card moved In discussion → To do with a Help Wanted label.

**Discussion highlights.** dkotter explains the toggle is a quick exit path (disliked results, rate/usage thresholds) but concedes manual disable or plugin deactivation is comparable effort. The retitle turns the design question into a scoped, help-wanted task.

---

**What changed on 2026-09-23.** The card moved **To do → In progress**. Implementing PR **[#985](https://github.com/WordPress/ai/pull/985)** (wprashed, authoritative `Closes #600`) is open, not a draft, **CHANGES_REQUESTED**, checks green, merge BLOCKED. The issue also gained a `Good first issue` label alongside the existing Bug and Help Wanted labels.

### #689 — Add a user-facing control for automatic log cleanup
**Status:** Removed from Project #240 · **Milestone:** 1.5.0 · **Labels:** [Type] Enhancement · **Assignee(s):** jeffpaul · **Updated:** 2026-10-14 · **Comments:** 7 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/689

**Live refresh (2026-11-01).** Card removed; previous board status **In progress**. Repository **CLOSED / COMPLETED**, closed **2026-10-14**. This was not observed as a board-Done transition. The earlier narrative below is retained as dated context; its former open/blocked/readiness statements no longer describe current issue state.

**Problem / goal.** There's no admin-UI way to configure automatic log cleanup for AI Request Logs; the only mechanism is a manually-added PHP filter. Today users can only keep everything forever or hit "Purge" and lose all logs at once.

**Proposed approach.** The original idea was an automatic retention-period setting (7 / 30 / 90 days, or forever). Discussion has shifted toward a **manual, user-initiated** cleanup control: replace "Purge All Logs" with a dropdown for Older than 30 / 90 / 365 days / All logs plus a Delete button and confirmation flow. No cron, no persistent retention policy.

**Open decisions / blockers.**
- Needs review of the manual cleanup UX/API in PR #735.
- Automatic retention remains disfavored for now: long-term logs are useful for month/year usage comparison, and the product direction avoids surfacing developer-style controls by default.

**Dependencies.** AI Request Logs feature; prior Request Logging PR (source of removed retention code).

**Discussion highlights.** Core tension: product simplicity / hide-developer-controls vs. discoverability. The compromise converged on a manual "delete older than" action; i-anubhav-anand picked it up and opened PR #735.

**What changed on 2026-09-23.** Implementing PR **#735 was closed unmerged on 2026-09-03**. The issue is still In progress under Future Release, and it no longer has an open PR.

### #845 — New Experiment: Markdown feeds (powered by `html-to-md`)
**Status:** Removed from Project #240 · **Milestone:** 1.4.0 · **Labels:** [Type] Enhancement, Help Wanted · **Assignee(s):** dkotter · **Updated:** 2026-09-29 · **Comments:** 0 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/845

**Live refresh (2026-11-01).** Card removed; previous board status **In progress**. Repository **CLOSED / COMPLETED**, closed **2026-09-29**. This was not observed as a board-Done transition. The earlier narrative below is retained as dated context; its former open/blocked/readiness statements no longer describe current issue state.

**Problem / goal.** Markdown output makes content easier for AI tools, agents, search/indexing workflows, static exports, and plaintext-preferring readers to consume. A prior implementation (#194) explored the surface — Markdown feed output, singular Markdown views, autodiscovery links, `Accept: text/markdown` support, settings toggles, filters, and tests — but maintained its own converter.

**Proposed approach.** A new **Markdown Feeds** experiment exposing content as Markdown, using [`dmsnell/html-to-md`](https://github.com/dmsnell/html-to-md) as the conversion layer rather than a bespoke converter, revisiting the #194 direction. Implementation now in flight as off-board **PR #855** ("Markdown feeds experiment", @dkotter, *Closes #845*).

**Open decisions / blockers.** Which parts of the #194 surface (feeds vs. singular views vs. `Accept`-header negotiation) make the first cut; reliance on the external `html-to-md` library.

**Dependencies.** `dmsnell/html-to-md`; prior art in #194; WP feed / REST plumbing.

**Discussion highlights.** Filed by jeffpaul; Help Wanted. dkotter picked it up and opened PR #855, moving it Backlog → In progress.

### #1032 — AI Request Logs: HTTP error responses (4xx/5xx) are recorded as "success"
**Status:** Removed from Project #240 · **Milestone:** 1.4.0 · **Labels:** [Type] Bug · **Assignee(s):** — · **Updated:** 2026-09-29 · **Comments:** 0 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1032

**Live refresh (2026-11-01).** Card removed; previous board status **In progress**. Repository **CLOSED / COMPLETED**, closed **2026-09-29**. This was not observed as a board-Done transition. The earlier narrative below is retained as dated context; its former open/blocked/readiness statements no longer describe current issue state.

**Problem / goal.** `Logging_Http_Transporter::send()` starts `$status` at `'success'` and changes it only in the `catch (Throwable $e)` branch. A provider that answers **503** or **429** with an HTTP response is therefore stored as a green success row. Neither the status code nor the provider's error message is kept. The log looks healthy while a feature is failing on every call. The code is unchanged between 1.3.0 and trunk.

**Proposed approach.** PR **[#1040](https://github.com/WordPress/ai/pull/1040)** (theaminulai, authoritative `Closes #1032`) records HTTP error responses as failures. Checks are green, there is no review decision, and merge state is BLOCKED.

**Open decisions / blockers.** Whether a 4xx from the provider and a transport exception should share one log status or stay distinct, and whether the status code and body are retained.

**Dependencies.** `includes/Logging/Logging_Http_Transporter.php`. Related to **#732**, which is the separate problem of requests that never pass through this transporter at all — fixing #1032 does not fix #732.

**Discussion highlights.** Filed with the failing function quoted and the 1.3.0-vs-trunk observation. No comments.

### #1037 — Document the architecture and developer-facing APIs for Embeddings support
**Status:** Removed from Project #240 · **Milestone:** 1.4.0 · **Labels:** Help Wanted · **Assignee(s):** — · **Updated:** 2026-10-05 · **Comments:** 2 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1037

**Live refresh (2026-11-01).** Card removed; previous board status **In progress**. Repository **CLOSED / COMPLETED**, closed **2026-10-05**. This was not observed as a board-Done transition. The earlier narrative below is retained as dated context; its former open/blocked/readiness statements no longer describe current issue state.

**Problem / goal.** This is checklist item seven of tracking issue **#962** — architecture and developer-facing API documentation for embeddings — filed as its own card. **The issue body is empty.**

**Proposed approach.** PR **[#1042](https://github.com/WordPress/ai/pull/1042)** (theaminulai, authoritative `Closes #1037`, "Document the plugin's architecture and developer-facing API surface") is the implementation. Checks are green, there is no review decision, and merge state is BLOCKED. The PR title is broader than embeddings alone.

**Open decisions / blockers.** The card does not say what "done" is. #962 is now In discussion, and the storage layer it asked for (#976) has already merged, so this doc is being written against code that landed rather than against a plan.

**Dependencies.** #962; merged #975 and #976; open PR #1041 (background sync, 1.5.0).

**Discussion highlights.** No comments and no body. The tracking value of the card is the closing link from #1042; the issue text itself does not add any.

### #1052 — Editorial Notes: Only reviews template blocks instead of post content when "Show template" is enabled
**Status:** Removed from Project #240 · **Milestone:** 1.4.0 · **Labels:** [Type] Bug · **Assignee(s):** — · **Updated:** 2026-10-05 · **Comments:** 1 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1052

**Live refresh (2026-11-01).** Card removed; previous board status **In progress**. Repository **CLOSED / COMPLETED**, closed **2026-09-28**. This was not observed as a board-Done transition. The earlier narrative below is retained as dated context; its former open/blocked/readiness statements no longer describe current issue state.

**Problem / goal.** With "Show template" off, Editorial Notes reviews the post's own blocks (a 13-block post is reported as 14, including the wrapper). With "Show template" on, it reviews only the template wrapper blocks (the same post is reported as 4) and skips the post content.

**Proposed approach.** PR **[#1053](https://github.com/WordPress/ai/pull/1053)** (Infinite-Null, authoritative `Closes #1052`) fixes block selection when Show Template is active. Checks are green. dkotter (or the reviewer of record) has left **`CHANGES_REQUESTED`**. Merge state is BLOCKED. Repo milestone is 1.4.0 even though the board card says Future Release.

**Open decisions / blockers.** The requested changes. The same Show-template bug exists for Content Summarization as **#1054** / PR #1055, which *is* milestoned 1.4.0 on the board — the two cards describe one editor-canvas bug in two experiments and were not given the same milestone.

**Dependencies.** The Editorial Notes experiment; the block editor's template view. Sister bug #1054.

**Discussion highlights.** Filed with a concrete count (13 content blocks vs 4 template blocks). One comment.

### #1054 — Content Summarization: Summary is not generated when Show template is enabled
**Status:** Removed from Project #240 · **Milestone:** 1.4.0 · **Labels:** [Type] Bug · **Assignee(s):** yogeshbhutkar · **Updated:** 2026-10-05 · **Comments:** 0 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1054

**Live refresh (2026-11-01).** Card removed; previous board status **In progress**. Repository **CLOSED / COMPLETED**, closed **2026-10-05**. This was not observed as a board-Done transition. The earlier narrative below is retained as dated context; its former open/blocked/readiness statements no longer describe current issue state.

**Problem / goal.** Generate Summary should still summarize the current post and insert or update the summary block at the top of the post content, inside the Content block, when Show template is on. Instead the action runs against the template canvas and the post is left without a summary block.

**Proposed approach.** PR **[#1055](https://github.com/WordPress/ai/pull/1055)** (yogeshbhutkar, authoritative `Closes #1054`) inserts the summary into the post content when Show template is enabled. Checks are green, **`CHANGES_REQUESTED`**, merge BLOCKED. This is the latest-touched card on the board (2026-09-22 16:42 UTC).

**Open decisions / blockers.** The requested changes. See **#1052** for the same canvas bug in Editorial Notes, carded under Future Release rather than 1.4.0.

**Dependencies.** The Content Summarization experiment; the block editor template view.

**Discussion highlights.** Filed with a three-step reproduction. No comments.

### #339 — AI 0.6 + WP7RC1 + Gutenberg 22.7.1 : can't keep connection alive within the AI plugin
**Status:** Removed from Project #240 · **Milestone:** — · **Labels:** [Type] Bug · **Assignee(s):** — · **Updated:** 2026-10-14 · **Comments:** 7 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/339

**Live refresh (2026-11-01).** Card removed; previous board status **To do**. Repository **CLOSED / NOT_PLANNED**, closed **2026-10-14**. This was not observed as a board-Done transition. The earlier narrative below is retained as dated context; its former open/blocked/readiness statements no longer describe current issue state.

**Problem / goal.** Despite a green-checked API key, the plugin shows a red error. Generating an image surfaces a `text_generation` error (`No models found that support text_generation`) even though the action is image generation — reporter questions whether the message is even correct. (WP7 RC1, AI 0.6, Gutenberg 22.7.1, PHP 8.3.23.)

**Proposed approach.** None specified yet (triage).

**Open decisions / blockers.**
- Root cause likely in the AI **Provider** plugin (e.g. AI Provider for Google), not this plugin — dkotter notes the `No models found...` check comes from the AI Client; the provider may need updating for the latest Gemini models.
- Reproduction inconsistent (sethrubenstein hit it locally with Google 1.0.3 + Anthropic 1.0.2, but not on a remote server; deactivating Gutenberg had no effect).
- Needs re-test on current versions (AI 0.9.0+, WP 7.0 RC2/RC3, Gutenberg 23.1.0).

**Dependencies.** AI Client (owns the model check); AI Provider plugins (Google ≥1.0.3, Anthropic ≥1.0.2); Gutenberg; WP 7.0; possibly Gemini model support.

**Discussion highlights.** Mismatched-error symptom (image action → text_generation error); possibly environment-specific. dkotter cc'd felixarntz; awaiting confirmation it still reproduces.

### #890 — Add mobile right sidebar display component
**Status:** Removed from Project #240 · **Milestone:** — · **Labels:** — · **Assignee(s):** — · **Updated:** 2026-10-14 · **Comments:** 2 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/890

**Live refresh (2026-11-01).** Card removed; previous board status **Triage**. Repository **CLOSED / NOT_PLANNED**, closed **2026-10-14**. This was not observed as a board-Done transition. The earlier narrative below is retained as dated context; its former open/blocked/readiness statements no longer describe current issue state.

**Problem / goal.** Filed by aabhishekchuobey-ops on 2026-07-23: mobile users lack a functional, responsive right-sidebar surface for the plugin's AI features, so there is no mobile-optimized way to reach the information and navigation the desktop sidebar provides.

**Proposed approach.** A mobile-responsive right-sidebar component that adapts layout by viewport (mobile-first), renders as a collapsible/expandable panel to preserve screen space, retains desktop functionality, and optimizes for touch interaction.

**Open decisions / blockers.** Everything, and the blocking question has been asked. The issue arrived with no labels, milestone, or assignee, and it does not identify which specific AI surface it targets (AI Home, Connectors, the editor sidebar, the Abilities Explorer, or all of them). It also does not distinguish plugin-owned UI from Gutenberg-owned editor chrome, which determines whether this is even actionable in `WordPress/ai` rather than upstream. Needs triage before it can be scoped.

**Dependencies.** Undetermined — likely the plugin's admin UI shell and, depending on scope, Gutenberg's editor sidebar behavior on small viewports.

**Discussion highlights.** One, and it is unanswered. **jeffpaul replied on 2026-08-05** asking the reporter to clarify which right sidebar is meant — and noting that if it is the post-editor sidebar, *"that's first an upstream issue in Gutenberg to have a more mobile-friendly experience that the AI plugin could then integrate with"*, requesting a screenshot or fuller description. No response in eighteen days. That reply is the whole triage: the card cannot be scoped until the reporter answers, and if the answer is "the editor sidebar" it may not be this plugin's issue at all. *(Correction: earlier revisions of this dossier recorded zero comments; the maintainer reply has been present since 2026-08-05.)*

---

### #955 — C2PA Monitor: Media Library grid view indicator
**Status:** Removed from Project #240 · **Milestone:** 1.5.0 · **Labels:** — · **Assignee(s):** i-am-chitti · **Updated:** 2026-10-14 · **Comments:** 3 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/955

**Live refresh (2026-11-01).** Card removed; previous board status **Triage**. Repository **CLOSED / COMPLETED**, closed **2026-10-14**. This was not observed as a board-Done transition. The earlier narrative below is retained as dated context; its former open/blocked/readiness statements no longer describe current issue state.

**Problem / goal.** Content Credentials status appears only in the Media Library **list** view (a custom column) and on the attachment detail / Edit Media screens. The **grid** view — the default — has no indicator at all for attachments where `c2pa.present === true`.

**⚠️ Blocked by a certification mark, not by engineering.** The original proposal was to use the CR icon. lnispel corrected the scope on 2026-08-21: **the Content Credentials trustmark is a certification mark administered under the C2PA Conformance Program, and its use is restricted to products on the conforming-products list. Neither WordPress nor this plugin is on that list.** This is a mark-usage constraint the project cannot decide its way around — a gate rather than a permanent bar, since joining the conforming-products list would unblock it.

**Proposed approach.** A visual indicator on grid-view thumbnails for attachments with detected C2PA data — using something other than the CR pin until conformance is resolved.

**Open decisions / blockers.** What the non-trustmark indicator should be, given the intended one is unusable; whether pursuing C2PA conformance is in scope for WordPress at all.

**Dependencies.** PR #459; the C2PA Conformance Program; Media Library grid-view attachment templates.

**Discussion highlights.** One comment, and it is the substantive one: the scope correction above. Filing it as a comment on the card rather than a separate issue is why this dossier can record the constraint at all.

### #1016 — Move the Abilities Explorer to DataViews
**Status:** Removed from Project #240 · **Milestone:** 1.5.0 · **Labels:** Help Wanted · **Assignee(s):** jeffpaul · **Updated:** 2026-10-15 · **Comments:** 3 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1016

**Live refresh (2026-11-01).** Card removed; previous board status **Triage**. Repository **CLOSED / COMPLETED**, closed **2026-10-15**. This was not observed as a board-Done transition. The earlier narrative below is retained as dated context; its former open/blocked/readiness statements no longer describe current issue state.

**Problem / goal.** The Abilities Explorer is the last admin screen in the plugin still built on `WP_List_Table`, vanilla JS, and `admin-ajax`. Request Logs, the AI Workspace results table, and the Media Editor work have moved to DataViews. `@wordpress/dataviews` is already a dependency (the issue cites `14.1.0`). `Abilities_Explorer.php:58` already carries `@todo: evaluate standardization after triaging existing comments.`

**Proposed approach.** Rebuild the explorer on DataViews. The issue argues the old stack has already shaped two recent changes to this screen, which is the reason to move now rather than later.

**Open decisions / blockers.** Scope of the rebuild, and whether it waits on the bundled-package alignment tracked by #789/#832. Unmilestoned. Assigned to jorgefilipecosta. No comments.

**Dependencies.** `@wordpress/dataviews`; #789/#832 (the open question of which DataViews version the plugin vendors).

**Discussion highlights.** No comments. The `@todo` in the PHP file is the issue's evidence that the team already expected this.

### #1048 — Settings::register() calls register_initial_settings() on admin form saves; options.php then saves admin_email as NULL and every Settings › General save shows "not a valid email address"
**Status:** Removed from Project #240 · **Milestone:** 1.4.0 · **Labels:** Help Wanted · **Assignee(s):** — · **Updated:** 2026-10-05 · **Comments:** 0 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/1048

**Live refresh (2026-11-01).** Card removed; previous board status **Triage**. Repository **CLOSED / COMPLETED**, closed **2026-10-05**. This was not observed as a board-Done transition. The earlier narrative below is retained as dated context; its former open/blocked/readiness statements no longer describe current issue state.

**Problem / goal.** Since 1.2.0 (#856), `Settings::register()` runs on `wp_abilities_api_init` and calls `register_initial_settings()` whenever `rest_api_init` has not fired. An ordinary admin form POST is exactly that case, so Core's nine general settings are pushed into `$new_allowed_options['general']` during the request that saves Settings › General. `wp-admin/options.php` then calls `update_option( $option, $_POST[ $option ] ?? null )` for each. Eight of the nine are in the form; `admin_email` is not (the form posts `new_admin_email`). Core runs `update_option( 'admin_email', null )`, `sanitize_option()` rejects the empty value, and every Settings › General save shows "not a valid email address."

**Proposed approach.** None specified yet. The defect is that ability registration of settings is happening on the same request as an unrelated options form save.

**Open decisions / blockers.** Whether the fix is to stop calling `register_initial_settings()` outside `rest_api_init`, or to keep `admin_email` out of the allowed set on admin POSTs. Unmilestoned, no PR, no comments. This is a **Core settings save broken by the plugin**, not an AI-screen bug.

**Dependencies.** #856 (the 1.2.0 change that introduced the registration path); `Settings::register()`; Core `options.php`.

**Discussion highlights.** Filed with the call chain and the `new_admin_email` vs `admin_email` distinction. No comments.

### #970 — Meta Description: SEO plugin detection cache never expires and skips the "no plugin" case
**Status:** Removed from Project #240 · **Milestone:** 1.4.0 · **Labels:** [Type] Bug · **Assignee(s):** hbhalodia · **Updated:** 2026-09-28 · **Comments:** 1 · **Repo:** `WordPress/ai`
**Link:** https://github.com/WordPress/ai/issues/970

**Live refresh (2026-11-01).** Card removed; previous board status **Needs review**. Repository **CLOSED / COMPLETED**, closed **2026-09-28**. This was not observed as a board-Done transition. The earlier narrative below is retained as dated context; its former open/blocked/readiness statements no longer describe current issue state.

**Problem / goal.** `SEO_Integration::detect_active_plugin()` picks which meta key the Meta Description experiment reads and writes by detecting the active SEO plugin, and caches the answer in the `wpai_active_seo_plugin` transient. Two defects in one function:

1. **The positive result is stored with no expiry** and is cleared only on `deactivated_plugin` — a hook registered **only while the Meta Description experiment is enabled**. Disable the experiment, change SEO plugins, re-enable: detection still returns the old slug, forever. The cache cannot self-heal, and meta descriptions are then read and written under the wrong meta key.
2. **The "no SEO plugin active" result is never cached at all**, so a site without one runs a full `is_plugin_active()` scan on every call — including the front-end `output_meta_description()` path.

**Proposed approach.** PR **[#973](https://github.com/WordPress/ai/pull/973)** (hbhalodia, +167/−15 across 4 files, authoritative `Closes #970`): give the transient a one-day expiry, and **register the `activated_plugin`/`deactivated_plugin` invalidation hooks outside the experiment gate** so the cache invalidates whether or not the experiment is enabled.

**Open decisions / blockers.** dkotter left **`CHANGES_REQUESTED`** on 2026-08-25 14:43, eight hours after the PR opened. The substantive question the issue leaves open is whether a TTL is the right remedy at all, given that the reported failure mode is a *missing invalidation path* rather than staleness over time — the PR does both, so the TTL is belt-and-braces.

**Dependencies.** `includes/Abilities/Meta_Description/SEO_Integration.php` (lines 78–96); `includes/Experiments/Meta_Description/Meta_Description.php` (lines 60 and 165, the `deactivated_plugin` registration and `delete_transient` call). No `activated_plugin` handling exists today.

**Discussion highlights.** Filed with the failing code inline, exact file/line references, a four-step reproduction, and both impacts separated (correctness: wrong meta key; performance: unbounded front-end plugin scans). The single comment is the author asking dkotter for the assignment — *"Could you please assign it to me. I would raise the PR soon for this"* — posted 28 seconds after filing. The PR arrived the next morning. **This is the fastest issue → card → PR path the board has recorded**, and the counter-example to every tracking complaint in this document: filed, carded, assigned, implemented, and reviewed inside 32 hours, with the issue, the card, and the PR all correctly linked.

**What changed on 2026-09-23.** The card moved **In progress → Needs review**. PR **#973** went **`CHANGES_REQUESTED` → APPROVED**, and its checks went **SUCCESS → FAILURE**, so the approval landed on a red build. Merge state is BLOCKED.

### `php-ai-client#242` — Implement embedding generation contracts and client APIs
**Board status:** Removed from Project #240 in the 2026-09-23 refresh · **Upstream issue state:** Closed 2026-07-15 · **Was:** In progress / 1.4.0
**Link:** https://github.com/WordPress/php-ai-client/issues/242

The closed-upstream straggler is gone from the board. The contracts it described shipped in php-ai-client 1.4.0; the revision that mattered, **#274** (require an explicit model for embeddings), merged **2026-08-31** and shipped in php-ai-client **1.5.0** (2026-09-16). That was the earlier embedding context. **As of 2026-11-01, #962 is To do / 1.6.0; #1036 is Done, #1037 removed and closed, and #1041 closed unmerged.**

### #84 — Create abilities for CRUD operations that work with all post types
**Board status:** Removed from Project #240 as of the 2026-06-19 refresh · **Upstream issue state:** Open · **Milestone:** Later · **Labels:** — · **Assignee(s):** jorgefilipecosta · **Updated:** 2025-10-30 · **Comments:** 0 · **Repo:** `WordPress/abilities-api`
**Link:** https://github.com/WordPress/abilities-api/issues/84

**Problem / goal.** Sub-issue of WordPress/ai#40, scoped to the `abilities-api` repo. Define/register CRUD abilities that apply uniformly across all post types (built-in and custom), so tools/plugins/UIs can perform those operations consistently rather than via piecemeal capabilities.

**Proposed approach.** A base CRUD schema, parameterized per post type, respecting existing REST permission callbacks. Server-side uses `get_post()`/`get_posts()`/`wp_update_post()`/`wp_delete_post()`. The **client may override `execute_callback`** to use `@wordpress/core-data` + entities (`getEntityRecords`, `editEntityRecord`) — preserving optimistic updates, undo/redo, and the editor save workflow instead of always hitting the server.

**Open decisions / blockers.**
- Generic CRUD vs. post-type-specific granularity (create-book vs create-page).
- Exact server vs. client implementation split and when each applies.

**Dependencies.** Parent WordPress/ai#40; `@wordpress/core-data`/entities; WP REST permission callbacks.

**Discussion highlights.** No comments; design points copied from the #40 thread by gziolo as a dedicated implementation-tracking sub-issue. It still appears on a separate "WordPress Abilities API: planning" project item, but no longer on the WordPress AI Roadmap board (#240).

---

## Maintenance

To refresh this dossier, re-run the data pull in [`wordpress-ai-roadmap.md` §10](./wordpress-ai-roadmap.md#10-how-to-refresh-this-document), then for any issue whose `updatedAt` changed, re-read it:

```bash
# Replace 1236 with the WordPress/ai issue number to inspect.
gh issue view 1236 --repo WordPress/ai --json number,title,body,state,labels,milestone,assignees,createdAt,updatedAt,url,comments
```

(#84 is a historical removed-board reference from archived `WordPress/abilities-api`; php-ai-client#242 is also retained as a historical board reference.)

The full `WordPress/php-ai-client`, `WordPress/mcp-adapter` and archived `WordPress/abilities-api` censuses keep their issue backlogs at census level. Open PR, issue and release activity appears in [`wordpress-ai-cross-repo-dependencies.md`](./wordpress-ai-cross-repo-dependencies.md) and in full through `./wp-ai-roadmap-refresh.sh census`. Provider cards are summarized in the board and delivery views; no provider repository was added to the full-census registry.

**Changelog**

| Date | Change |
|---|---|
| 2026-11-01 | **Full board/dossier refresh.** Active board issue cards **65 → 60** = **58 plugin issues + 2 provider issues**; issue coverage **58/58**. Added **19 new open plugin dossiers**; moved **9** to retained board-Done and **16** to removed references; added **11** newly carded closed dossiers, yielding **82 retained Done / 18 removed references**. Deep active dossiers cover the **58 plugin issues**; provider cards remain summarized in the board/delivery views. Updated current metadata, 14 issue-status moves and authoritative closing implementations; old narrative is explicitly dated. #1238 → #1188 remains fallback-branch only. Plugin **1.5.0** shipped; release issue #1236 remains open; C2PA verification/signing blockers and Core #1241 sync captured. Full strict audit exits **2** for eight unexplained PRs, not missing issues. Four repository censuses and 16 required dependencies validate. Syntax, eight offline suites and live dependency smoke pass; 14 normal-mode snapshots saved. Second pass corrected dossier scope and the issue-read command; fresh data exactly matches those snapshots. |
| 2026-09-23 | Live Project #240 refresh vs the 2026-08-26 baseline — **a month of delivery, and the first dossier reshuffle since 1.3.0 shipped.** Non-Done issue cards **56 → 65**: In discussion **17 → 16**, In progress **14 → 20**, Backlog **7 → 6**, To do **5 → 3**, Triage **9 → 16**, Needs review **4** (membership changed). **Section moves:** #27 To do → In discussion (the August commitment reversed; still no PR); #962 In progress → In discussion after #975/#976 merged; #923 In discussion → In progress and Future Release → **1.5.0**, with **#961 now a `closing` link** (+3,224/13 files, still unapproved); #282 Backlog → In progress behind **#1004** (the AI Workspace, +25,745/−33 across 91 files, `Closes #282`); #600 To do → In progress (PR #985, `CHANGES_REQUESTED`); #732 Needs review → In progress and **1.4.0 → 1.6.0**; #338 In progress → Needs review and Future Release → **1.5.0** (PR #929 checks SUCCESS → FAILURE); #970 In progress → Needs review (PR #973 `CHANGES_REQUESTED` → **APPROVED**, checks SUCCESS → FAILURE). **Milestone-only:** #875 and #660 **1.4.0 → 1.6.0**; #933 **1.4.0 → Future Release** (PR #935 still green and unapproved since 2026-08-19); #23 **1.2.0 → 1.3.0**; #971 unmilestoned → Future Release, assigned WouterP0lman; #448 assigned jorgefilipecosta, and de-carded draft PR #224 still closes it. **Left the open set:** #791 Done via #1029; #514 shipped via merged #681 and was **de-carded from Needs review without a Done status**; #262 closed `COMPLETED` as already delivered in 0.9.0 via #486 (follow-up #995/#1001) and de-carded the same way. **`php-ai-client#242` de-carded** — the closed-upstream straggler is gone; #274 merged 2026-08-31 and shipped in php-ai-client 1.5.0. **Thirteen new open dossiers:** #979 (more translation blocks, PR #1009, 1.5.0), #1003 (workspace tools from the Abilities API, PR #1014), #1032 (HTTP 4xx/5xx logged as success, PR #1040, 1.4.0), #1037 (embeddings docs — **empty body**, PR #1042), #1052/#1054 (Show template skips post content in Editorial Notes and Summarization; #1054 is the latest board touch, 2026-09-22 16:42 UTC), #994 (onboarding), #1006 (workspace failure/replay policies), #1012 (Key Encryption onto `ericmann/secrets-api` after the vendored repo was archived), #1016 (Abilities Explorer → DataViews, assigned jorgefilipecosta), #1036 (background sync — **empty body**, and PR #1041 does not close it), #1048 (Settings › General save writes `admin_email` as NULL), #1017 (AI custom-block creation, from the Telex line). **Recently board-Done also gained** #980 (guidelines in translation, #987), #981 (default languages, #986), #1021 (deactivation tests, #1022), #1030 (decorative images, #1031), #1034 (accordion focus, #1035), and **#1024 — closed `NOT_PLANNED` while the board says Done**, with #1028 closed unmerged. **#689's PR #735 was closed unmerged.** Board issue coverage **64 of 64**. |
| 2026-08-26 | Live Project #240 refresh — **not one dossier changed section, and the window's real work happened off the board.** Non-Done issue cards **54 → 56**: In progress **13 → 14**, Triage **8 → 9**; In discussion **17**, Backlog **7**, To do **5**, Needs review **4** all unchanged. **`status_changed` and `milestone_changed` are both empty** — every existing dossier sits exactly where it did on 2026-08-23. **Two new dossiers:** **#970** (Meta Description SEO-detection cache — In progress / 1.4.0; the `wpai_active_seo_plugin` transient has no expiry and is invalidated only by a hook registered while the experiment is enabled, and the "no SEO plugin" result is never cached, so sites without one rescan every plugin on every front-end call; PR **#973** landed the next morning and drew `CHANGES_REQUESTED` from dkotter within eight hours — **the fastest issue → card → PR → review path the board has recorded**), and **#971** (Triage, unmilestoned — WouterP0lman's WCEU-originated **AI governance RFC** for local role policies, usage limits, alerts and audit data, which reports a working PoC *and* declines to propose it because its `pre_http_request` enforcement point cannot identify client, actor, feature or model, and which **names #732 as a prerequisite**). **One dossier moved to Recently board-Done: #968**, filed 07:11 and closed 14:06 on 2026-08-24 by its author's own uncarded six-line PR **#969** — it arrived on the board **already Done**, so the card is a receipt rather than a plan, and its closing PR has no card at all (the third consecutive window with a board-Done issue whose closing PR is invisible). **⚠️ Four retained dossiers were de-carded — #233, #690, #876 (all closed 2026-08-11, all milestone 1.3.0, all delivered) and #307 (`NOT_PLANNED`)** — the first cleanup pass to remove cards from a release already counted complete, so the 1.3.0 board lane now reads **16** where it read 19 on release night, against a repository milestone closed at 71. **This section is now a more complete record of what v1.3.0 delivered than Project #240 is.** Substantive dossier updates: **#962** — its first two checklist items arrived as **uncarded** PRs **#975** (re-vendor from `php-ai-client#274`, re-enable `SDK_Overlay`, temporary WP-CLI test command) and **#976** (the portable `wpai_embeddings` storage/CRUD layer ColinM-sys volunteered for, with `(object_type, object_id, provider, model, chunk_index)` as its unique key and a `Vector_Codec` matching MariaDB's `VECTOR` byte layout so #683's backend could implement the same interface; 51 tests, 93% patch coverage, **not blocked on #274**), while the issue's own checklist still shows seven unchecked boxes with no PR links; **`php-ai-client#242`** and **#844** — the gate **`php-ai-client#274` is now APPROVED (JasonTheAdams, 2026-08-25 22:23 UTC) and CLEAN**, still unmerged, re-validated by ColinM-sys on the approved head (1,191 tests / 4,322 assertions on PHP 8.5, 36/36 live Ollama cases); **#732** — now a **governance blocker**, named as a prerequisite by #971, with its PR #757 still at `CHANGES_REQUESTED`; **#933** — #935 review-ready and unapproved for a second week; **#690** — noted the docblock follow-up that became #968; **#923** — its uncarded PR #961 grew +2,439 → **+3,318**. Board issue coverage **54 of 54**, fifth window at 100%. |
| 2026-08-23 | Live Project #240 refresh — **the release window, and the largest dossier churn since 2026-08-14.** Non-Done issue cards **48 → 54**: In discussion **19 → 17**, In progress **14 → 13**, Backlog **5 → 7**, To do **4 → 5**, **Triage 3 → 8**, Needs review **3 → 4**. **v1.3.0 shipped 2026-08-18 21:04 UTC**, so **#924** moves to *Recently board-Done* with the full checklist recorded — and with the two things the board does not show: the lane closed 19/19 only because **#421 was punted 1.3.0 → 1.4.0**, and four PRs that shipped *in* the release (#947, #950, #952, and release PR **#958** itself) were never carded. **#940** also moves to Done — closed against **uncarded PR #947, a `wp/v2/settings` timeout increase rather than the custom bypass endpoint the issue specified**, with milestone 1.4.0 set on the way out; the dossier now records the mismatch. Section moves without closure: **#27** In discussion → **To do** (ten months, 15 comments, still no PR or assignee; three new comments narrowed discovery to hardcoded-list vs WP.org API vs **a dedicated connector-only tag**), **#933** In progress → **Needs review** (PR #935 green checks, no requested changes, still BLOCKED and unapproved), and **#188** In progress → **Backlog**, reversing last window's unexplained promotion with no PR, assignee, or comment either way. **Seven new dossiers:** **#962** (embedding-support tracking, `[Type] Overview`, assigned dkotter — seven ordered steps, step one blocked on `php-ai-client#274`, plus ColinM-sys's end-to-end Ollama verification showing #274 removes `usingProvider()`/`usingModelPreference()` and so makes re-enabling embeddings a caller migration rather than a revert of #946); **`php-ai-client#242`**, its closed-upstream origin, carded **In progress** despite closing 2026-07-15 — the board's second closed-state straggler after PR #484 and the first non-board-open issue in this file; **#951** (AI block labels in List View, from a georgestephanis Slack wish-list item, already with a yogeshbhutkar prototype and a dkotter placement question); and the five unmilestoned C2PA Monitor follow-ups **#953–#957**, filed by lnispel within two minutes on 2026-08-18 — JUMBF/CBOR decoding for the always-null `c2pa.decoded`, `@contentauth/sdk` in-browser verification, a grid indicator **blocked because the Content Credentials trustmark is a certification mark restricted to C2PA conforming products**, GD/Imagick subsize manifest stripping, and a CAI Verify pre-fill deferred for want of any reliable reachability test. Substantive dossier updates: **#923** now records **uncarded PR #961** (gziolo's Agent Users PoC, +2,439/11 files, implementing the identity half and deferring audit/attribution) — the window's only strict-audit failure; **#421** records the punt and its PR #459 going **FAILURE → SUCCESS** in the same window it was descoped, plus the five follow-ups behind it; **#430** records **PR #949**, gziolo's port of Gutenberg's `lib/experimental/knowledge` + `routes/guidelines`, which also fixes a silently broken `Guidelines` service; **#844** records #962's decomposition and #943's carding; **#736** records PR #749's checks going green; **#875** records PR #887 regressing to **BLOCKED + FAILURE**; **#238** picked up a `Help Wanted` label. Recently board-Done grows **50 → 52** and gains a fifth "Done ≠ delivered" case (#940). **#923** also gained five substantive replies (comments 5 → 10): gziolo answered webmyc, chubes4, and JasonTheAdams on 2026-08-17 — establishing that an editor-sidebar assistant should *not* use an agent account (it is a tool in the logged-in user's hands), that chubes4's `actor` primitive is layerable later rather than folded in, and that `wp_kses_post()` bounding is by design — after which webmyc showed on 2026-08-18 that extending the allow-list still cannot cover a third-party plugin's `<ss-admin>` web component; gziolo then linked the #961 prototype from the issue on 2026-08-21. **#625** gained a full end-to-end implementation demo (2026-08-21, comments 3 → 4) covering four platforms, thread mode, Mastodon content warnings, grapheme-aware counting, alt-text sync, and a `wpai_before_social_publish` hook — posted deliberately *before* raising a PR. **Two corrections to earlier revisions of this file:** **#890** was recorded as having zero comments; jeffpaul in fact replied on **2026-08-05** asking which sidebar is meant and noting it may be an upstream Gutenberg concern first — still unanswered, and it is the whole triage. **#625**'s "no activity since 2026-07-16" caveat is retired by the 2026-08-21 demo. De-carded this window: closed issues **#193** (carded 2026-08-14, removed 2026-08-23) and **#869**. **Closing pull at 17:04 UTC:** one dossier touched. **#338** records PR **#929** leaving draft at 14:48 UTC (+2,907 lines across 27 files, checks green, merge DIRTY → BLOCKED, zeus2611 asking jeffpaul for review), which answers the code half of that card's 2026-08-10 status-move caveat — though the *issue* is still untouched since 2026-07-09. No section move, no count change, and no other dossier affected. |
| 2026-08-17 | Live Project #240 refresh — **one dossier moved and nothing else did.** Open issues hold at **48** with a single status change: **#188** (persona-driven content generation) **Backlog → In progress**, so In progress **13 → 14** and Backlog **6 → 5**; In discussion **19**, Needs review **3**, To do **4**, Triage **3** unchanged. Its dossier moved sections and gained a status-move caveat: the card has **no PR, no assignee, and zero comments**, so the move records intent, not implementation — the same pattern #338 and #625 showed on 2026-08-10 (#338 has since acquired draft PR #929; #625 still has nothing). No dossier was opened, closed, retitled, or re-milestoned, and none of the 50 retained board-Done dossiers changed. Board totals flat at **279**; Done **214**; non-Done PR cards **17**. `WordPress/ai` open issues hold at **47** (+ #23 on `ai-provider-for-google`), all **47 of 47 carded** on Project #240. Release context for the two 1.3.0 dossiers: **#924** carries the latest activity of any `WordPress/ai` card (2026-08-17 17:28 UTC) and is dated for **today**, but **1.2.0 is still the latest tagged release** and **#421**/PR #459 — the one substantive item left on its pre-release list — regressed to merge BLOCKED with failing checks. Three repository PRs opened with no board card (#943, #945, #946); the dossier set is unaffected, and they are recorded in the roadmap and planned-work files — though **#946** deserves noting here because it **merged uncarded at 18:54 UTC**, 87 minutes after opening and on the strength of the only approving review any open `WordPress/ai` PR has drawn in nine windows, and what it does is switch off the embedding overlay that board-Done **#892** added. #924's dossier records the release-day consequence. **One metadata touch outside the dossier moves:** the board's most recent activity in the window is **#23** at **18:20:53 UTC**, where jeffpaul re-milestoned the card during an `ai-provider-for-google` milestone renumbering (old 1.2.0 renamed 1.1.1; new 1.2.0 created 18:20:00 UTC; #23 moved onto it). The milestone *string* is unchanged, so the diff is empty and the dossier's target reads the same — but it now names a different milestone object, and that dossier records the caveat. |
| 2026-08-14 | Live Project #240 refresh — the 1.3.0 delivery wave. Open issues **51 → 48**: In discussion **18 → 19**, In progress **18 → 13**, Needs review **3** (membership changed), Backlog **6**, To do **3 → 4**, Triage **3** (milestones changed). **Moved 7 dossiers to Recently board-Done** (43 → **50** retained), six closed by merged PRs — **#233** (`AI_Service` deprecation, PR #905), **#690** (uninstall cleanup, #692), **#863** (abilities toggle, #881), **#866** (`wpai_` meta prefix, #867), **#876** (permalink slugs, #897), **#906** (reserved log-type API, #914) — plus **#307 closed `NOT_PLANNED`** (the AGENTS.md proposal declined). **Dossiered 4 board-new issues:** **#923** (agent users — the auditable-identity governance discussion, with production evidence that 50.2% of webmyc's 241,614 tool calls carry no usable agent identifier), **#940** (custom settings endpoint vs `/wp/v2/settings`; dkotter reproduces the key-wiping bug), **#924** (1.3.0 release tracker, target 2026-08-17, only #459 left on the pre-release list), and **#933** (connector validity is capability-aware, not text-only; PR #935). **Relocated:** **#514** and **#732** In progress → Needs review; **#600** In discussion → To do, retitled "Remove `Enable AI` header toggle…" with a Help Wanted label. **Re-milestoned:** #660/#736/#845/#875 → 1.4.0, #890/#918 → Future Release. #187 (translation) de-carded Done from the board and noted in the retention header. | 
| 2026-08-01 | Live Project #240 refresh. **Open issues hold at 52** while the status mix shifted by one: In progress **16 → 17**, Needs review **2 → 1**, and In discussion **20**, Backlog **7**, To do **4**, Triage **3** unchanged. **Moved 2 dossiers to Recently board-Done** (39 → **41** retained): **#187** (multilingual rewriting/translation) closed 2026-07-28 by **merged PR #747** — the v1.3.0 lane's first experiment to land since the six that closed last window, and the reason Needs review fell to 1; and **#900**, promotional webinar spam opened, carded, closed, and marked Done all on 2026-07-28, recorded only so "two cards added" is not misread as two units of intake (second spam card in three windows, after #848). **Dossiered 1 board-new issue: #906** (Request Logging has no public API for the reserved `mcp_tool`/`ability` log types) — filed 2026-07-29 with an exact root cause (the REST enum and TS client advertise three types; the only writer hardcodes `ai_client`; every manager accessor is `private`), agreed to by dkotter the same day, and implemented by **PR #914** on 2026-08-01 with a proper `Closes #906`. Its dossier flags one behavior change: `log()` now refuses unknown types via `_doing_it_wrong()`, so existing callers passing custom types would lose rows. **3 dossiers re-milestoned out of dated lanes into Future Release**, all still In progress: **#736** (1.3.0 → Future Release; PR #749 picked up CHANGES_REQUESTED), **#875** and **#876** (1.4.0 → Future Release; PRs #887/#897 both picked up CHANGES_REQUESTED). Last window's note on #875/#876 — that their move to In progress reflected code appearing rather than decisions closing — is now confirmed by the re-milestoning, and both dossiers say so. **#233 rewritten: its premise reversed.** Adoption PR #898 closed unmerged 2026-07-27, and off-board PR **#905** now *deletes* the `AI_Service` layer as dead code, answering jeffpaul's April question in the opposite direction from the card's title. Because #905 declares no `closing` reference, the board still shows "Refactor experiments to leverage AI_Service layer / In progress"; the dossier now leads with a stale-title warning. Board totals **274 → 269**; Done **207 → 203**; non-Done PR cards **15 → 14**. **7 already-Done cards de-carded** (#614/#778/#853/#864/#865/#870/#872) — all previously dossiered here and all retained, with the Recently board-Done heading updated and a new caveat that board-Done ≠ merged (PR #621 was closed unmerged yet marked Done). `WordPress/ai` open issues hold at 51 (+ #23 on `ai-provider-for-google`). |
| 2026-07-27 | Live Project #240 refresh — the largest dossier reshuffle since the 1.2.0 transition. Open issues **57 → 52**: In discussion **22 → 20**, In progress **15 → 16**, Backlog **8 → 7**, To do **6 → 4**, Needs review **3 → 2**, Triage **3** (membership changed). **Moved 6 dossiers to Recently board-Done** (33 → **39** retained), all closed by merged PRs: **#191** (settings import/export, PR #734, 2026-07-24 — the credential-handling debate, not the code, was the six-week long pole), **#192** (prompt-template extension points, PR #770, 2026-07-20 — pulled Future Release → 1.3.0 *as* it closed), **#452** (taxonomy relevance, PR #633, 2026-07-21), **#507** (Editorial Updates → Visual Revisions, PR #861, 2026-07-24 — retains a dependency on a private WP 7.0 editor-store action), **#874** (Yoast meta-description interop, PR #886, 2026-07-20, milestoned — → 1.3.0 on close; the dossier keeps the full two-store/REST-subtype root cause and upstream `Yoast/wordpress-seo#23458`), and **#883** (Abilities Explorer custom providers + statistics, PR #884, 2026-07-24). **5 dossiers relocated into In progress** as authoritative closing PRs opened against them: **#233** (To do → In progress, PR #898), **#421** (To do → In progress; **relationship correction** — PR #459 is confirmed as its `closing` PR, not the conceptual sibling earlier docs described), **#844** (Backlog → In progress, PR #891 — opened *ahead of* its stated #683 blocker, flagged as a duplicate-indexing risk), **#875** and **#876** (both In discussion → In progress, PRs #887/#897; their product questions remain open, so the moves reflect code starting, not decisions closing). **Dossiered 1 board-new Triage issue:** **#890** (mobile right-sidebar component — no labels, milestone, assignee, comments, or target surface; needs triage before scoping). Board totals **283 → 274**; Done **209 → 207**; non-Done PR cards **17 → 15**. **10 already-Done cards de-carded** from Project #240 (#508/#793/#809/#815/#816/#818/#833/#839/#846 + spam #848) — all previously dossiered here and all retained, with a note added to the Recently board-Done heading explaining that retained ≠ still carded. `WordPress/ai` open issues 56 → 51 (+ #23 on `ai-provider-for-google`). |
| 2026-07-20 | Live Project #240 recheck: dossier membership and board counts unchanged — **57 open issues** (In discussion 22, In progress 15, Backlog 8, To do 6, Triage 3, Needs review 3), Done 209, non-Done PR cards 17. No status, milestone, or membership moves since 2026-07-18. Bumped #876's Updated cell to 2026-07-20 (a non-status thread edit; still In discussion / 1.4.0, 0 comments); #883's implementing-PR note (#884) remains current. Cross-repo note: board PR #858 (`core/read-nav-menus`) moved merge DIRTY → BLOCKED, tracked in the planned-work file. |
| 2026-07-18 | Same-day live Project #240 refresh. Open issues **56 → 57** and In progress **14 → 15** with new unmilestoned dossier **#883** (Abilities Explorer custom-provider filtering/statistics), authoritatively implemented by PR #884. Board totals **282 → 283**; Done stays 209; non-Done PR cards stay 17. Re-read #425 and recorded PR #885 only as `fallback-title` candidate evidence because it has no GitHub closing reference. |
| 2026-07-18 | Rechecked Project #240: dossier membership and board counts are unchanged. Clarified that the new full `WordPress/php-ai-client` and `WordPress/mcp-adapter` tracking is PR/release census-only; their issue backlogs are not imported into this board-scoped dossier. |
| 2026-07-17 | Authoritative PR-mapping pass (GitHub closing references now drive the refresh tooling): recorded open PR **#798** as the closing PR on the **#600** dossier and noted that its previously tabulated #617 link was parser noise. No other dossier's PR relationships changed (#187↔#747 was already recorded). |
| 2026-07-17 | Live Project #240 refresh. Open issues **53 → 56**: In discussion **19 → 22**, In progress **17 → 14**, Backlog 8, To do 6, Triage **2 → 3**, Needs review **1 → 3**. Moved #600 to In discussion; #507/#660 to Needs review; #614/#778/#853 to Recently board-Done. Added six open dossiers (#863/#866/#869/#874/#875/#876) and four board-new Done dossiers (#864/#865/#870/#872), taking retained Done references **26 → 33**. v1.2.0 shipped; active milestones reorganized around 1.3.0/1.4.0. Board **279 → 282**, Done **206 → 209**, non-Done PR cards **20 → 17**. |
| 2026-06-15 | Initial dossier — full deep-read of all 58 open issues (body + comments) across 6 thematic agent passes. |
| 2026-06-16 | Status patch (no re-read). Fixed #84 Updated-date typo (2026-10-30 → 2025-10-30). Regrouped per board moves: #191, #508, #689 → In progress; #699 → Recently shipped (1.0.2). |
| 2026-06-16 | Dossiered the 2 board-new issues from live reads: **#732** (Triage — AI Request Log misses non-SDK-transport providers) and **#736** (Backlog — per-feature role/user access controls). Counts: Triage 2→3, Backlog 10→11. Now covers all **59** open issues + #699 (shipped). |
| 2026-06-18 | Metadata/status refresh from the live project board. Open issues now **53**: In discussion 17, In progress 14, Backlog 11, To do 6, Triage 4, Needs review 1. Moved #390, #391, #571, #578, #678, #701, and #721 to **Recently board-Done**; added new Triage dossier #741; refreshed substantive discussion notes for #187, #190, #197, #507, #508, #614, #689, and #736. |
| 2026-06-19 | Live Project #240 metadata refresh. Current board open issues now **52**: In discussion 20, In progress 12, Backlog 12, To do 6, Triage 1, Needs review 1. Regrouped #632/#643/#741 → In discussion, #732 → Backlog, updated #689's Future Release milestone, and moved abilities-api #84 to a removed-board reference. |
| 2026-06-19 | Fresh live recheck: open-issue dossier counts unchanged at **52** current board-open issues: In discussion 20, In progress 12, Backlog 12, To do 6, Triage 1, Needs review 1. |
| 2026-06-19 | Added the cross-repo dependency watchlist as the upstream home for Gutenberg and abilities-api items referenced by issue dossiers, including abilities-api #84. |
| 2026-06-20 | Live Project #240 refresh. Open issues **52 → 54**: In discussion 20, In progress **16**, Backlog **10**, To do 6, Triage 1, Needs review 1. Promoted #187 (multilingual) and #736 (role/user access controls) from Backlog → In progress; added dossiers for two board-new **unmilestoned** In-progress bug fixes — #750 (disable AI moderation of guest comments, PR #751) and #752 (Request-Log "Last 30 Days" window mismatch, PR #753). Three closed Request-Log bug issues #666/#667/#670 (milestone 1.0.2) were **de-carded** from the board (closed 2026-06-05; never dossiered as open). Done total now **180**. |
| 2026-06-25 | Live Project #240 refresh. Open issues **54 → 53**: In discussion 20, In progress **17**, Backlog **8**, To do 6, Triage 1, Needs review 1. Promoted #192 (custom prompt-template hooks, PR #770) and #732 (non-SDK-transport logging, draft PR #757) from Backlog → In progress; retagged #741 (admin-page flicker) to milestone 1.1.0; added dossiers for two board-new **unmilestoned** bugs — #767 (locale-aware content gate disables AI buttons for CJK content; In discussion) and #771 (Content Classification suggestion pill lost on add-failure; In progress, draft PR #772). Moved #632 (deactivate-connector), #750 (guest-comment moderation), and #752 (Request-Log 30-day window) to **Recently board-Done** (11 retained). Done total now **183**. |
| 2026-06-26 | Live Project #240 refresh. Open issues hold at **53**: In discussion / Needs decision **20 → 19**, To do **6 → 7** (In progress 17, Backlog 8, Triage 1, Needs review 1 unchanged). **#767** (locale-aware content gate) moved **In discussion → To do** and was milestoned **1.2.0** — its dossier relocated accordingly. PR **#151** (Type Ahead experiment) merged board-Done off the 1.1.0 lane (a PR card, not dossiered here), and board-Done bug **#697** (excerpt focus loss; closed 2026-06-11) was de-carded from Project #240. Board totals **250 → 249**; Done holds at **183**; non-Done PR cards **14 → 13**. |
| 2026-06-30 | Live Project #240 refresh. Open issues **53 → 54**: Needs review **1 → 2** (In discussion 19, In progress 17, Backlog 8, To do 7, Triage 1 unchanged). Status moves: **#187** and **#508** In progress → **Needs review** (draft PR #747 / PR #724); **#197** To do → In progress (draft PR #799); **#690** Needs review → In progress. Dossiered **4 board-new open issues** — #778 (E2E user-facing locators), #791 (Type Ahead loading cursor), #793 ("Customize experiments" Developer Tool), #805 (Release 1.1.0 tracker, target 2026-07-30). Moved **#145**, **#767**, **#771** to **Recently board-Done** (11 → **14** retained) as they closed board-Done on 2026-06-30. Large **1.1.0 → 1.2.0 re-milestone wave**: #191, #203, #452, #514, #600, #614, #690, #732, #736 (In progress) + #187/#508 (Needs review) + #507 (To do) + #741 (In discussion) all moved to 1.2.0; **#27** moved 1.1.0 → Future. Already-Done **#699/#704/#718** (1.0.2) were de-carded from Project #240 (#699 kept here as a shipped reference). Board totals **249 → 269**; Done **183 → 195**; non-Done PR cards **13 → 20**. |
| 2026-07-03 | Live Project #240 refresh. Open issues **55 → 56**: In progress **17 → 19**, Triage **2 → 1** (In discussion 19, Backlog 7, To do 8, Needs review 2 unchanged). **#816** (Type-Ahead front-end `wp-editor`/WooCommerce regression) moved **Triage → In progress** (fix PR #820) — dossier relocated accordingly. **Dossiered 1 board-new open issue:** #818 (missing alt text on the AI Home feature-card `<img>`; In progress, unmilestoned, PR #819). **7 already-Done issues de-carded from the board** (#390/#391/#571/#578/#678 from 1.1.0, #589/#727 from 1.0.2) — the five previously dossiered here are retained for reference. Board totals **271 → 265**; Done **196 → 189**; non-Done PR cards hold at **20**. `WordPress/ai` open issues 54 → 55 (+ #23 on `ai-provider-for-google`). |
| 2026-07-02 | Live Project #240 refresh. Open issues **54 → 55**: Backlog **8 → 7**, To do **7 → 8**, Triage **1 → 2** (In discussion 19, In progress 17, Needs review 2 unchanged). **v1.1.0 shipped 2026-07-01** — moved **#197** (credentials gate; closed board-Done with off-board PR #799 closed **unmerged**, so not in the 1.1.0 payload) and **#805** (release tracker) to **Recently board-Done** (14 → **16** retained). Dossiered **3 board-new open issues** — #809 (Content-Summary nested-block detection, In progress, off-board PR #810), #815 (Connector-Approvals access-notice gap, To do / 1.2.0), #816 (Type-Ahead front-end `wp-editor` load breaks WooCommerce block checkout, Triage — post-1.1.0 regression). **#190** moved Backlog → To do. Board totals **269 → 271**; Done **195 → 196**; non-Done PR cards hold at **20**. `WordPress/ai` open issues 53 → 54 (+ #23 on `ai-provider-for-google`). |
| 2026-07-09 | Live Project #240 refresh. Open issues **56 → 57**: Backlog **7 → 9**, To do **8 → 6**, Triage **1 → 2** (In discussion 19, In progress 19, Needs review 2 unchanged). **v1.2.0 opened its first board-Done batch:** moved **#816** (Type-Ahead front-end/WooCommerce regression) and **#818** (AI-Home alt-text a11y) from In progress → **Recently board-Done**, and added three board-new-and-closed bug dossiers there — **#833** (Title-Generation MutationObserver crash), **#839** (Type-Ahead Escape-restart), **#846** (Type-Ahead ghost-text overlap) — so retained board-Done **16 → 21**. **#793** ("Customize experiments") and **#815** (Connector-Approvals notice) moved To do → **In progress**. **Dossiered 2 board-new Backlog experiments:** #844 (semantic search in wp-admin, blocked on #683) and #845 (Markdown feeds via `html-to-md`). **Flagged spam:** #848 (Triage) — SEO/link spam pending board removal. **5 already-Done issues de-carded** from Project #240: #750/#755/#763/#768 (1.1.0) + #752 (no-milestone) — #750/#752 remain retained. Board totals **265 → 277**; Done **189 → 200**; non-Done PR cards hold at **20**. `WordPress/ai` open issues 55 → 56 (+ #23 on `ai-provider-for-google`). |
| 2026-07-12 | Live Project #240 refresh. Open issues **57 → 53**: In progress **19 → 17**, Backlog **9 → 8**, Needs review **2 → 1** (In discussion 19, To do 6, Triage 2 unchanged). **Moved 4 open issues to Recently board-Done** — **#508** "Suggest Reply" experiment (Needs review → Done, PR #724), **#793** Customize-experiments tool (In progress → Done, PR #842), **#815** Connector-Approvals notice (In progress → Done, PR #830), and **#809** nested-block fix (In progress → Done, PR #810) — plus the closed **spam #848** (Triage → Done, "completed"); retained board-Done **21 → 26**. **#845** (Markdown feeds) moved **Backlog → In progress** (implementing PR #855). **Dossiered 1 board-new Triage bug:** #853 (Generate_Image hardcoded timeout, no milestone). Board totals **277 → 279**; Done **200 → 206**; non-Done PR cards hold at **20**. `WordPress/ai` open issues 56 → 52 (+ #23 on `ai-provider-for-google`). |
