# CLAUDE.md

## Commits and pull requests

- No AI attribution anywhere: no `Co-Authored-By` lines for Claude or any agent, no session links,
  no "Generated with" footers, in commit messages, PR titles or descriptions, or code comments.
- Commit messages: a short summary line, then a few plain sentences if needed.

## Site

- Content lives in `src/data/profile.ts`; don't hard-code text in the page.
- Follow `DESIGN.md` for the look. Text only: no images on the page, light mode, theme toggle, contact section, gradients,
  cards, or pills.
- Never publish a phone number, in the page or in `public/resume.pdf`.
- Run `npm run build` before committing; it type-checks and fails on errors.
