# Ofan for Visual Studio Code

Syntax highlighting for the [Ofan](https://github.com/ofan-lang/Ofan)
programming language.

## Features

- Highlighting for `.ofan` files: comments and doc comments, attributes,
  keywords, primitive and user types, function names, operators (including the
  wrapping `+%` and saturating `+|` families), numbers, strings, raw strings,
  characters and format literals with their holes.
- Line comments toggle with `#`.
- Bracket matching, auto-closing pairs and basic indentation.

Language server features (diagnostics, completion, go to definition) are not
part of this extension yet. See [docs/ROADMAP.md](docs/ROADMAP.md).

## Install from source

```sh
npm ci
npm run build-grammar
npx @vscode/vsce package --no-dependencies
code --install-extension ofan-*.vsix
```

## Development

The grammar source is `syntaxes/ofan.tmLanguage.yaml`. The JSON file next to it
is generated: never edit it by hand.

```sh
npm run build-grammar   # YAML -> JSON
npm test                # grammar tests in tests/*.ofan
npm run lint            # formatting check
```

Press `F5` in VS Code to open an Extension Development Host with the extension
loaded.

The grammar follows _The Ofan Reference_, Part 1 (lexical structure). When the
two disagree, the reference wins and the grammar has a bug.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Apache License 2.0. See [LICENSE](LICENSE).
