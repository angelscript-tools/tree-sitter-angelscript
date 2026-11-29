# tree-sitter-angelscript

Tree-sitter grammar and C external scanner for AngelScript (`.as`), pinned by commit in `angelscript-lsp`.

## Layout

- `grammar.js`, `grammar.ebnf`: grammar definition and EBNF specification.
- `src/scanner.c`: hand-written C external scanner (template disambiguation, EOL recovery).
- `src/parser.c`, `src/grammar.json`, `src/node-types.json`, `src/tree_sitter/`: generated parser artifacts (do not hand-edit).
- `queries/`: `highlights.scm`, `locals.scm`, `tags.scm`.
- `test/corpus/`: unit test corpus suites.
- `tree-sitter.json`, `package.json`, `Cargo.toml`, `src/lib.rs`, `build.rs`.

## Build and test

```sh
npx tree-sitter generate
npx tree-sitter test
npm run build
npm test
```

## Rules

- Follow `.editorconfig`; never hand-edit generated files in `src/` (regenerate with `tree-sitter generate`).
- After any grammar change, re-run `angelscript-lsp`'s `check-grammar-pin.py`, `check-grammar-names.py`, and `GrammarNamesTest` (`server/tests/parser/GrammarNamesTest.cpp`, suite `parser/GrammarNames`).
- Never include personal paths, emails, or usernames in any file.
- Only the user commits, pushes, or tags.

## Skills

- [regenerate-grammar](.agents/skills/regenerate-grammar/SKILL.md): regenerate parser artifacts, run corpus tests, and verify LSP compatibility.
- [release](.agents/skills/release/SKILL.md): align `tree-sitter.json`, propose `vX.Y.Z` tagging, and bump the LSP pin.
