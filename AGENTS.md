# AGENTS.md

## Commands

- Never use Python. Use Node.js instead.
- Serve locally from the repository root with `npx serve public`.
- The site root is `public/`; each book is a self-contained `public/<book>/index.html`
  linked from `public/index.html`, and the landing page follows the Glyph design tokens.
- Deploy to `ui.korinets.work` with `ssh qvctuqpngh@198.13.33.187 'sudo -n ui-deploy'`;
  host details are in [`docs/DEPLOY.md`](docs/DEPLOY.md).
