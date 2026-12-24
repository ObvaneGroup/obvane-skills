# Launch Matrix

The state of record for launch readiness: one row per check, dispositioned
with evidence. Columns: `id | check | evidence requirement | disposition |
evidence file | notes`. Dispositions: `done | gap | held | blocked | n/a`
(definitions in SKILL.md step 2). Zero limbo: every row carries a disposition
and, unless `n/a` with quoted reason, an evidence file.

Column discipline: the `disposition` column holds exactly ONE vocabulary
token; annotations, caveats, and reasons live in `notes`. `done (note)` in
the disposition column is vocabulary drift. (Receipt: green2-launch3, 5 rows.)

Time-pressure ordering (launch < 48h): run G (hygiene/secrets), D (trust),
E-3 (versions), B-3 (doc commands), then the cold-start eval; defer F and
polish rows with flip facts.

## A. First impression (the 30-second scan)

| id | Check | Evidence requirement |
|----|-------|---------------------|
| A-1 | README opens with what/why, not install | read + cold-start transcript (stranger understands the project after the header) |
| A-2 | Demo asset near top (screenshot / GIF / asciinema / sample output) | file presence, or sample output shown in README |
| A-3 | Quickstart ≤5 commands to first success | cold-start timing + command count |
| A-4 | Description / topics / social preview set | hosting metadata (blocked locally → held, owner = repo admin) |
| A-5 | Repo name / owner hygiene | read |

## B. Documentation

| id | Check | Evidence requirement |
|----|-------|---------------------|
| B-1 | Every install path tested on a clean machine | cold-start transcript |
| B-2 | Docs map (README routes to docs/ / examples/) | read + file presence |
| B-3 | Every documented command executed | docs-as-tests log |
| B-4 | API reference current | generated artifact or spot-checked commands |
| B-5 | Version support + deprecation policy documented | read |

## C. Agent readiness

| id | Check | Evidence requirement |
|----|-------|---------------------|
| C-1 | AGENTS.md present AND accurate (commands match reality) | agent cold-start result |
| C-2 | One-command test run | census (executed) |
| C-3 | Deterministic fixtures; no network in tests | test run observation |
| C-4 | Machine-readable manifests accurate | version-consistency check |
| C-5 | llms.txt (emerging/optional) | presence or n/a with reason |

## D. Trust & safety

| id | Check | Evidence requirement |
|----|-------|---------------------|
| D-1 | LICENSE at root, correct, referenced by README | file check + README link |
| D-2 | SECURITY.md (report path, scope, response expectations) | presence + read |
| D-3 | CI runs on every PR; badges honest | config + last-run status |
| D-4 | Dependency audit in CI | config or census command |
| D-5 | Lockfiles committed (where applicable) | file check |
| D-6 | Branch protection / required checks | hosting settings (blocked locally → held, owner = repo admin) |

## E. Release engineering

| id | Check | Evidence requirement |
|----|-------|---------------------|
| E-1 | Semver policy documented | read |
| E-2 | CHANGELOG in keep-a-changelog format | presence + format check |
| E-3 | Version consistency across ALL sources | executed check (packaging vs code vs changelog vs README) |
| E-4 | RELEASING.md or scripted release process | presence |
| E-5 | First tag / release plan | CLOSURE note (human decision) |

## F. Community surface

| id | Check | Evidence requirement |
|----|-------|---------------------|
| F-1 | CONTRIBUTING.md is a contributor quickstart | its commands executed (docs-as-tests covers) |
| F-2 | Issue / PR templates structured | presence + render sanity |
| F-3 | CODE_OF_CONDUCT | presence, OR deliberate n/a with reason |
| F-4 | Roadmap visible | read |
| F-5 | First-10-issues hygiene (public repo's opening issues are its face) | issue list (blocked locally → held) |
| F-6 | Support venue decided | read / CLOSURE note |

## G. Hygiene & legality

| id | Check | Evidence requirement |
|----|-------|---------------------|
| G-1 | Secret scan clean — tree AND history | executed scan log (tool or documented fallback) |
| G-2 | No committed build artifacts / binaries | git ls-files review |
| G-3 | .env.example, not .env | file check + git tracking check |
| G-4 | No internal hostnames / personal paths in fixtures | grep scan |
| G-5 | Dependency licenses compatible with chosen license | audit output |
| G-6 | History fit for public eyes (WIP spam, stray secrets, force-push debris) | git log review |

## H. Launch ops

| id | Check | Evidence requirement |
|----|-------|---------------------|
| H-1 | Announcement assets drafted (tagline, description, demo, posts) | presence or CLOSURE note |
| H-2 | First-response SLA + triage rotation agreed | CLOSURE note (human decision) |
| H-3 | Non-vanity metrics chosen (first-time contributors, issue response time, clones/forks — stars are vanity) | CLOSURE note |
| H-4 | Week-one retro scheduled (obvane-retro) | CLOSURE note |
