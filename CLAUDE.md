# CLAUDE.md

## Commits and pull requests

- No AI attribution anywhere: no `Co-Authored-By` lines for Claude or any agent, no session links,
  no "Generated with" footers, in commit messages, PR titles or descriptions, or code comments.
- Commit messages: a short summary line, then a few plain sentences if needed.

## Site

- Content lives in `src/data/profile.ts`; don't hard-code text in the page.
- Keep the existing look: dark burgundy with gray text, Archivo throughout, dates in the left column, underlined text links.
  No light mode or theme toggle, contact section, cards, pills, or filled buttons.
- Never publish a phone number, in the page or in `public/resume.pdf`.
- Run `npm run build` before committing; it type-checks and fails on errors.
