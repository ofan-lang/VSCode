# Contributing to Ofan for VS Code

Thanks for your interest. This repository holds the VS Code extension only; the
language itself lives in [ofan-lang/Ofan](https://github.com/ofan-lang/Ofan).

## Before you start

- `feat:`, `fix:`, `refactor:` and `test:` changes start from an issue. Describe
  the change there and wait for the maintainer to confirm the scope.
- `docs:` and `chore:` changes can go straight to a pull request.

## Setup

```sh
npm ci
npm run build-grammar
npm test
```

Node 22 or later is required.

## Making a change

1. Branch from `main`: `feat/short-name`, `fix/short-name`, `docs/short-name`.
2. Edit `syntaxes/ofan.tmLanguage.yaml`, never the generated JSON. Run
   `npm run build-grammar` and commit both files.
3. Add or update a test in `tests/` for every scope you add or change. Test
   files use the `vscode-tmgrammar-test` format.
4. Run `npm run lint` and `npm test`.
5. Open a pull request that links the issue with `Closes #N`.

The full rules for branches, commits, reviews, labels and releases are in
[docs/GITHUB_POLICY.md](docs/GITHUB_POLICY.md).

## Commit messages

[Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`,
`docs:`, `chore:`, `refactor:`, `test:`, `ci:`.

## Review

Anyone may review a pull request. The maintainer approves and merges. Pull
requests are merged with a merge commit.

## Grammar rules

- _The Ofan Reference_ is the source of truth for tokens. Cite the section a
  change follows in the pull request.
- Prefer standard TextMate scope names so that every color theme works.
- A grammar never guesses meaning it cannot see in the text: no type inference,
  no cross-line state beyond block comments and raw strings.

## Code of conduct

See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
