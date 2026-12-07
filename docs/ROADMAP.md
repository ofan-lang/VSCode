# Roadmap

The extension grows in small steps. Each milestone ships on its own.

| Milestone | Scope                                                                                | Status                                 |
| --------- | ------------------------------------------------------------------------------------ | -------------------------------------- |
| M0        | Repository, CI, grammar build and test pipeline                                      | Done                                   |
| M1        | Highlighting for the full lexical structure of the language                          | Done                                   |
| M2        | Snippets for common items (`fn main`, `struct`, `enum`, `match`, `impl`)             | Planned                                |
| M3        | Semantic details the grammar can see: generic parameters, region tags, `needs` lists | Planned                                |
| M4        | Marketplace publishing                                                               | When the language has a public release |
| M5        | Language server client (`ofan check` diagnostics, completion, hover)                 | After the compiler front end is ready  |

The language server itself lives in the compiler repository; this extension will
only start it and connect to it.
