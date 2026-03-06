# Repository Guidelines

## Project Structure & Module Organization
This repository is a manuscript workspace for a bodybuilding nutrition book.

- Root documents:
  - `bodybuilding-ernaehrung-outline.md`: master outline, chapter scope, page budget.
  - `bodybuilding-ernaehrung-kapitel-01.md`: drafted chapter content.
- Add future chapters at root using the same pattern: `bodybuilding-ernaehrung-kapitel-XX.md` (e.g., `...-kapitel-02.md`).
- Keep planning artifacts (if needed) in clearly named files like `notes-*.md` to avoid mixing with final manuscript chapters.

## Build, Test, and Development Commands
There is no build pipeline for this repository. Use lightweight content checks:

- `rg --files`  
  Lists all tracked files quickly.
- `Get-Content .\bodybuilding-ernaehrung-kapitel-01.md`  
  Reads chapter content for review.
- `Get-Content .\*.md | Select-String -Pattern '^#|^##'`  
  Verifies heading structure consistency.

If you introduce tooling (formatter/linter), document exact commands in this file.

## Coding Style & Naming Conventions
Treat Markdown as production content.

- Use clear German prose, concise paragraphs, and actionable wording.
- Prefer ASCII spellings in filenames (`ae`, `oe`, `ue`, `ss`) for portability.
- Heading hierarchy must be consistent: one `#` title, then logical `##`/`###`.
- Keep lists flat and readable; avoid deep nesting.
- File naming:
  - Outline: `bodybuilding-ernaehrung-outline.md`
  - Chapters: `bodybuilding-ernaehrung-kapitel-XX.md`

## Testing Guidelines
Quality checks are editorial rather than automated.

- Validate factual consistency against the outline.
- Check each chapter for the required flow: context -> principles -> practice -> common errors -> summary.
- Run a quick language pass for clarity, repetition, and terminology consistency.

## Commit & Pull Request Guidelines
- Use imperative commit messages, e.g.:
  - `docs: add chapter 2 draft`
  - `docs: refine macro timing section`
- Keep commits scoped to one logical change (one chapter or one review pass).
- PRs should include:
  - What changed
  - Why it changed
  - Files affected
  - Any open editorial questions

## Agent-Specific Instructions
- Do not rewrite existing chapter intent without updating the outline.
- Preserve page-budget intent and chapter scope boundaries.
- Prefer incremental edits over large rewrites unless explicitly requested.
