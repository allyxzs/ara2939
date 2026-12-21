# Contributing to ARA 2939 — Home Guardian · Routine

Thank you for helping improve this local-first, trilingual (EN/PT/ES) home & everyday agent. Contributions of any size are welcome: a clearer safety check, a translation fix, a new guardian scenario, or a bug report with exact steps to reproduce.

## Ground rules

- **Local-first, always.** The agent must keep working as a static page with no account, no server, and no tracking. Do not add network calls, analytics, or remote fonts/scripts without discussion first.
- **Trilingual parity.** Every user-facing string, checklist item, and documentation section must exist in English, Portuguese (pt-BR), and Spanish (es) in the same change. If you cannot translate, mark the missing language clearly in your pull request so a reviewer can complete it before merging.
- **Real, specific content.** Prefer concrete safety details — alarm types, check cadences, kit contents, shut-off locations in general terms — over generic advice. Never include real alarm codes, key locations, or addresses.
- **Privacy by default.** Never commit personal data, emergency contacts, or exported user data. Use invented examples in issues, tests, and scenarios.

## Development setup

There is no build step. Open `index.html` in a browser, or serve the folder with any static file server, and edit the file directly.

## Running the tests

The repository ships a dependency-free Node test suite:

```sh
node tests/run.mjs
```

It checks that the required files exist, that `index.html` carries the trilingual markers and local-storage behaviour, and that the documentation keeps EN/PT/ES parity. The same command runs in CI on every push and pull request (`.github/workflows/ci.yml`, Node 20). Please run it locally before opening a pull request and paste the output if it fails.

## Making a change

1. Fork the repository and create a branch from `main`.
2. Make one focused change per pull request; update `docs/guide.md` and `examples/scenarios.md` when behaviour or routines change.
3. Keep all three languages in parity (see above) and add a line to `CHANGELOG.md` under an Unreleased heading.
4. Run `node tests/run.mjs` and confirm it passes.
5. Open the pull request describing what changed, why, and how you verified it in each language.

## Reporting problems

Open an issue with your browser and version, the language selected, the exact steps you took, and what you expected versus what happened. Screenshots are helpful; remove any personal notes before attaching them.

## Code style

Keep `index.html` self-contained, use semantic HTML, prefer small readable functions over clever one-liners, and avoid adding dependencies. Documentation is Markdown with one sentence per line where practical, which keeps translation diffs easy to review.
