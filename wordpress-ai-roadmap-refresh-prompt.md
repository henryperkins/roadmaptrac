# WordPress AI Roadmap Refresh Prompt

```text
In the roadmaptrac repo (this checkout), review wp-ai-roadmap-refresh.sh and refresh the WordPress AI roadmap docs from live GitHub data.

Update:
- wordpress-ai-roadmap.md
- wordpress-ai-planned-work.md
- wordpress-ai-open-issues.md
- wordpress-ai-cross-repo-dependencies.md
- wp-ai-roadmap-refresh.sh, only if the refresh script has drift or a bug
- wp-ai-roadmap-repositories.json, only when full-repository census membership changes (this registry is the source of truth for additional repositories; do not hard-code additions/removals in shell)
- wp-ai-roadmap-dependencies.json, only when dependency watchlist membership changes (this JSON registry is the watchlist source of truth; do not edit shell code to add/remove a dependency)

Fetch GitHub Project #240, the full PR/issue/release census for WordPress/ai and each additional repository in wp-ai-roadmap-repositories.json, and every item in wp-ai-roadmap-dependencies.json. Use the same UTC-stamped capture for the roadmap, delivery plan, issue dossiers, repository radar, and any requested PDF. Date the edition by its Chicago calendar date and include the UTC capture time. Compare with the preceding snapshot and hand-write a changelog entry in each affected document. If the data and documents already agree, keep the existing baseline.

Project #240 coverage applies to the primary plugin. Include provider issues that appear on the board in the roadmap and plan with their owning repository. Upstream repositories have census records, counts and diffs. The upstream watchlist can overlap the census, so report its totals separately. GitHub archived WordPress/abilities-api on February 5, 2026 after the API moved into Core and Gutenberg. Check isArchived and archivedAt in GitHub repository metadata. WordPress/abilities is a separate Composer package. The JSON registries determine which repositories and items receive coverage.

If the radar includes a supplemental inventory of provider or shared-package issues outside the board, record its repository scope and observation time. Compare those repositories’ open issue IDs with the full board by repository and number. Refresh the inventory for the new date or retain its original date as history. Keep its totals separate from the registered censuses and watchlist.

Compare the board with open plugin PRs using all five coverage classifications (direct-board-pr, linked-board-issue, routine, linked-off-board-issue, unexplained). Read each release tracker alongside its repository milestone and report outstanding decisions, linked implementations and readiness. A PR can reach a milestone through an issue card.

PR-to-issue mappings come from GitHub closingIssuesReferences (source "closing") first; fallback title/body/branch parsing and legacy bare numbers are lower-precedence and labeled with their source. Treat only "closing" links as authoritative when correcting dossiers.

Modes and exit codes:
- Normal runs are warning-only: exit 0 with validation problems reported in .validation and on stderr.
- ./wp-ai-roadmap-refresh.sh census --strict validates PR and issue pagination/schema completeness for every tracked repository.
- ./wp-ai-roadmap-refresh.sh --strict --json is the read-only audit: exit 2 (after emitting complete JSON) when any validation error exists, e.g. a substantive WordPress/ai PR with no board representation, an open WordPress/ai issue with no board card, an incomplete tracked-repository census, or an unreachable required dependency. Exit 1 means an operational failure prevented the report.
- An issue census can fail on its own without taking the PR/release census with it: that repository reports issues_available:false plus one issue-census-unavailable error, keeps its PR data, and skips only its issue snapshot so the prior baseline survives.
- A strict failure suppresses --save and --update-changelog ("persistence skipped"); persist snapshots with a normal-mode --save run.

Verify issue coverage by repository and number against the edition's captured data:
- Join each open WordPress/ai issue to its board card. Name every uncarded issue and any open issue on a Done card, with a link and its observed state. If the census was unavailable, report which comparison could not be made.
- Compare every non-Done issue card from every repository with the actual issue rows in the roadmap appendix and delivery plan. Compare the plugin subset with the headings in the current dossier sections. Check status, milestone and GitHub state. An archived dossier, changelog mention, PR reference or matching issue number from another repository does not count as a current entry.
- Name missing, extra and duplicate IDs for each document. Report closed issues retained on active board cards separately from open issues. Update the affected rows and dossiers, then repeat the comparison. Equal totals alone cannot detect substituted issues.
- When a PDF is requested, link the dated edition under output/pdf/ from the roadmap and generate it from those same documents. Verify its active-card register and plugin issue notes by ID, and verify any attached source files match the final Markdown. Keep earlier dated editions available.

Before finishing, verify the following:
- board title and short description (snapshots store only the item array, so a project-level rename is invisible to the diff and must be checked by hand)
- total board items
- Done/non-Done counts
- open plugin issue count and non-Done issue-card counts by repository
- non-Done PR card count
- active and next milestone counts
- WordPress/ai open PR gap and the five classification counts
- per-repository open PR and issue totals and latest stable releases for the primary plugin and all repositories in the registry
- dependency watchlist membership and state split against the IDs and item count in the current registry, with any required UNKNOWN item named
- bash -n wp-ai-roadmap-refresh.sh
- deterministic tests: tests/wp-ai-roadmap-refresh-dependencies-fixtures.sh, -prs.sh, -gap.sh, -strict.sh, -repositories.sh, -crlf.sh, -mergestate.sh, and -issues.sh (offline; mock gh)
- live smoke test: tests/wp-ai-roadmap-refresh-dependencies.sh (uses dependencies --strict --json)
```
