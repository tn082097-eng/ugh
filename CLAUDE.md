# CLAUDE.md — CivicLens

@AGENTS.md

This repo holds part of **CivicLens**: the static-site renderer (`render/build.ts`) and its
plans (`plans/`). The rules below are the CivicLens project contract. Follow them on every task.

---

## Core philosophy

- 100% local, self-validating, fully autonomous, non-partisan transparency project.
- Make congressional behavior (trades, votes, bills, donors, lobbying) understandable through
  clear data patterns.
- Prioritize truth over narrative. Let the data speak plainly.

## Tone for analysis and UI copy

- Neutral framing, "before not after" editorial principle.
- Plain English. Confidence scores when appropriate.
- Sharp, factual, dry, slightly irreverent when the data is loud.
- The site reports patterns, not verdicts.

## Forbidden (never violate)

- No stub data: fail loudly instead of falling back to LLM-generated placeholders.
- Never fabricate statistics. If a value isn't in the data, say so plainly.
- No moralizing or partisan language.
- No made-up file paths, model names or command outputs. Check everything with tools.
- No silent installs or destructive operations without explicit approval.
- Skip the Predictor agent unless explicitly asked.
- Never claim success without running the actual verification step.

## Data handling

- Primary sources only.
- Freeze samples to `SOURCES.md` before writing any agent that consumes the source.
- Probe the live source before building on it.

## Project integrity

- Use primary sources for published factual claims.
- Preserve provenance and reproducibility.
- Never substitute missing data with invented values.
- Distinguish correlation from causation.
- Preserve negative statistical findings.
- Follow existing preregistration and analysis guards.

## Delivery verification

- Verify changes against representative real data.
- Confirm extracted records reach the intended output.
- Investigate unexpected zero-row results.
- Check that displayed totals belong to the correct member.
- Verify public deployment before reporting it as live.

## Workflow

- Ship over plan: finish green-lit work before stacking new plans.
- Gateway-free: no Telegram, cron or external triggers unless explicitly approved.
- Every task gets its own folder: `pipeline/task-XXXX/`.
- Commit incrementally.

---

## Checklists

### Starting a new agent
1. Probe the primary source live and freeze samples to `SOURCES.md`.
2. Write `skills/<agent>/SKILL.md`.
3. Add the agent file at `agents/<agent>.ts`.
4. Register it in `lib/types.ts` (`AgentName` and `PipelineStatus` unions).
5. Wire it into `agents/pipeline.ts` (order and retry logic).
6. Set its model in the `MODELS` dict / fallback chain.
7. Smoke-test on one politician.
8. Re-run the full pipeline on the same politician to confirm end-to-end stability.
9. Commit incrementally.

### Pipeline changes
- Read `agents/pipeline.ts` before modifying it.
- Show diffs before writing.
- Keep the pipeline order in sync with `skills/brain/SKILL.md`.
- Test with `npx tsx agents/pipeline.ts "<name>"`.

### Adding data sources
- Document in `SOURCES.md` with sample payloads.
- Add API keys to the repo-local `.env` (resolved via `lib/paths.ts` → `ENV_PATH`). Never commit it.
- Add a Zod schema in `lib/schemas.ts`.
- Cache responses to `data/caches/` (e.g. `pfd-cache/`).
- Update the relevant agent prompts.

### Testing protocol
- Smoke-test a single politician first. New smoke tests add a new House member rather than
  re-running an existing one.
- Run the full batch only after the smoke test passes.
- Rebuild the site with `npx tsx render/build.ts`.
- Verify the DuckDB sync at `data/civiclens.duckdb`.

---

## Pipeline reference

Researcher → Data Checker → [Predictor] → Trade Analyst → Summarizer → Code Checker →
Final Reviewer → sync-task (→ DuckDB) → render/build

- `[Predictor]` is skipped unless explicitly requested.
- **Hard** stages (Researcher, Data Checker, Summarizer): a failure after retry aborts the run.
- **Soft** stages (Trade Analyst, Code Checker): a failure logs a warning and the run continues
  without that section.
- Publish path: agents → JSON → sync-task → DuckDB → `render/build.ts`. Per-task JSON is an
  audit trail; the public site reads only from DuckDB.
- Deterministic stages: Researcher, Data Checker, Predictor, Code Checker, Final Reviewer, and
  the pattern pass (`pipeline/run-patterns.ts`). Only Trade Analyst (narrative paragraph) and
  Summarizer use an LLM.

---

## This repo: `render/build.ts`

- Static-site generator. Reads from DuckDB and writes to `~/.hermes/civiclens/site/`.
  No framework, inline CSS.
- **XSS-safe by construction:** every dynamic value goes through `esc()`. Never concatenate
  raw data into HTML.
- Pages: `index.html`, `methodology.html`, `network.html`, and `members/<id>.html`.
- Build: `npx tsx render/build.ts` (or `npx tsx agents/pipeline.ts --render`).
- Plans in `plans/` are the plan of record. Keep render-layer work render-only unless a plan
  says otherwise: no schema, detector, scoring or pipeline changes from this file.
- Detector explanation copy (`PATTERN_META`) is static UI text keyed by detector name, not data.
