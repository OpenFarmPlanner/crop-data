# Phase 2 Prompt: Official Crop Species Sync

Use this prompt when approved research in this repository should be written
into OpenFarmPlanner's **official crop species library** (names, synonyms,
regional names, or a new species proposal) — not into a private project's
Culture records. See [`docs/crop-species-api.md`](docs/crop-species-api.md)
for the full API reference this prompt relies on.

This is a separate, admin-only credential and a narrower surface than
`PHASE2_PROMPT.md`'s Culture sync. Do not run this prompt as a routine part
of a Culture sync; run it only when the user explicitly asks for a species
library update.

## Goal

For one or more crop identities named by the user, bring the live official
crop species records up to date with what this repository's approved public
notes already establish — and nothing beyond that. This prompt proposes and
edits species metadata; it does not decide taxonomy on its own authority.

## Rules

- Never invent a synonym, regional name, or new species that is not already
  documented and approved in this repository's public notes
  (`notes/*.md`, `docs/crop-species-linking.md`, and for French and Spanish
  translations `docs/crop-species-names-fr-es.md`, and for Italian, Portuguese
  and Dutch `docs/crop-species-names-it-pt-nl.md` with
  `data/crop-species-names-it-pt-nl.csv`, and for Swedish
  `docs/crop-species-names-sv.md` with `data/crop-species-names-sv.csv`). Write only translation rows that
  carry no open flag or have per-language status `reviewed`. Candidate names
  in unresolved rows are not approved common names or synonyms. If the live library is
  missing something the notes already establish, sync it. If the notes
  themselves are unclear or incomplete, stop and research/document that
  first — do not fill the gap by guessing through the API.
- Apply the planner repo's
  [`docs/crop-taxonomy-guidelines.md`](https://github.com/OpenFarmPlanner/planner/blob/main/docs/crop-taxonomy-guidelines.md)
  rule set for every decision: alias (synonym vs. regional name) vs. own
  species vs. variety. Quote the specific rule you are applying when the
  call is not obvious.
- Before proposing a new species, search (`GET /crop-species/?q=`) to confirm
  it does not already exist under a different spelling, synonym, or regional
  name. A duplicate proposal is rejected by the API — treat that rejection as
  a signal to re-check identity, not as an error to retry past.
- Never touch anything outside this token's surface: no `approve`, `reject`,
  `destroy` calls, and no attempt to set a Culture's `crop_species` link
  (that stays UI-only, unrelated to this token — see
  `docs/crop-species-linking.md`).
- Never write a region outside `austria`/`switzerland` into `regional_names`,
  and never put an ambiguous term there — an ambiguous regional term (names
  different crops in different regions) is a `synonyms` entry on every
  species it can mean, never a displayed regional name. This mirrors the
  planner's own "Peperoni" example in `crop-taxonomy-guidelines.md`.
- A proposal this creates (`status: "proposed"`) is not done when the API
  call succeeds — it still needs a human moderator to approve it in the
  OpenFarmPlanner UI. Say so explicitly in the summary; do not imply the
  change is live.
- Never log the token value itself anywhere, including in `sync-private/`.

## Recommended Sync Sequence

1. Source `.openfarmplanner.env` for the target environment; confirm
   `OFP_CROP_LIBRARY_TOKEN` is set (not just `OFP_TOKEN` — that is the other,
   Culture-scoped token and will not authenticate against `/crop-species/`).
2. For each crop identity in scope, re-read its public note(s) and
   `crop-species-linking.md` entry to restate what this sync is about to do
   and why, before calling the API.
3. `GET /crop-species/?q=<name>` to find the current live record, if any.
4. Compare the live record's `translations` (`common_name`, `synonyms`,
   `regional_names`) against the note. Build a minimal PATCH (existing
   species) or POST (missing species) with only the languages that need to
   change. For each language you send, include its complete `synonyms` and
   `regional_names` lists: they replace the stored lists, so a partial list
   deletes the aliases you left out. Save the pre-PATCH record to
   `sync-private/` before writing.
5. PATCH/POST, then `GET` the record back and diff every field you intended
   to change.
6. Write a short result log to `sync-private/` (never to git): what changed,
   the species id, and whether a proposal is now pending human approval.
7. Report a summary to the user: what was written, what is still pending
   moderator approval, and any identity questions this surfaced that the
   taxonomy guidelines did not resolve.

For the it/pt/nl backfill, first verify the target language is enabled in the
deployed API; planner#949 being closed alone does not establish deployment.
Use Italy, Portugal (pt-PT) and the Netherlands respectively. The same steps
apply to the Swedish backfill (Sweden, sv-SE; issue #36) once planner#2895 is
merged and deployed. Audit every
current published species immediately before preparing the review diff; never
assume the historical 202-species fr/es snapshot covers it. Use the
[`offline planner`](scripts/plan_species_translations.py) as documented in the
[research notes](docs/crop-species-names-it-pt-nl.md), then obtain the separate
authorization for that exact diff required by issue #9. Compare a fresh GET
with each before-image immediately before writing. Re-read every change,
verify labels and synonym searches by the same species ID, check omitted
languages and scientific names, and confirm a repeat plan is empty. Persist
all operational artifacts only in `sync-private/`.

## When To Stop And Ask

- The note and the live library disagree on canonical spelling or botanical
  identity in a way `crop-taxonomy-guidelines.md` does not clearly resolve.
- The target species does not exist yet and creating it would be a judgment
  call beyond what the note documents (e.g. deciding it is a new species
  rather than a variety).
- The API response suggests a duplicate the search step did not catch.
