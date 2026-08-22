# github-actions-temlate

A Tic-Tac-Toe game used as a hands-on template for learning and demoing GitHub Actions workflows (originally based on GitHub's own Actions training template).

## What's here

- A simple browser Tic-Tac-Toe game (`src/game.js`, `index.html`) built with Webpack + Babel
- `.github/workflows/approval-workflow.yaml` — a "team approval" workflow that runs on pull request reviews
- `automation.md` — a checklist of CI/CD features to add as practice: branch protections, required review approvals, an approvals status check, a matrix build, saved build artifacts, and a dedicated test job

## Development

```bash
npm install
npm run dev     # webpack dev server with live rebuild
npm run build   # production build
npm test        # lint (standard) + jest tests
```

## Purpose

A playground for practicing GitHub Actions concepts (required reviews, matrix builds, artifacts, dedicated test jobs) against a small, low-stakes codebase.

## License

MIT — see [`LICENSE`](LICENSE).
