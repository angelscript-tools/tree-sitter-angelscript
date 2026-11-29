---
name: regenerate-grammar
description: Use when modifying grammar.js or src/scanner.c, regenerating parser files, and verifying tree-sitter-angelscript tests and LSP compatibility.
---

# Regenerate Grammar

## Steps

1. Edit `grammar.js`, `src/scanner.c`, `queries/*.scm`, or `test/corpus/*.txt` (never hand-edit generated `src/parser.c`, `src/grammar.json`, `src/node-types.json`, or `src/tree_sitter/`).
2. Regenerate the C parser and grammar metadata from `grammar.js`:
   ```sh
   npx tree-sitter generate
   ```
   To also compile the parser binding (`package.json`): `npm run build` (`tree-sitter generate && tree-sitter build`).
3. Run the corpus test suite:
   ```sh
   npx tree-sitter test
   ```
   Or `npm test`.
4. Verify downstream compatibility in `angelscript-lsp`:
   - **Local grammar checkout (`ANGELLSP_TREE_SITTER_ANGELSCRIPT_SOURCE`):**
     Configuring `angelscript-lsp` with `-DANGELLSP_TREE_SITTER_ANGELSCRIPT_SOURCE=/abs/path/to/tree-sitter-angelscript` compiles the local source directly (`server/cmake/TreeSitter.cmake`) and does not populate `server/build/_deps/tree_sitter_angelscript-src`. Because `server/scripts/check-grammar-pin.py` and `server/scripts/check-grammar-names.py` read the fetched checkout under `build*/_deps/tree_sitter_angelscript-src`, both scripts can exit 0 in default mode on a fresh local-override build without checking the local grammar.
     To test the local grammar at runtime, build `angel_lsp_tests` and run `server/tests/parser/GrammarNamesTest.cpp` (doctest suite `parser/GrammarNames`):
     ```sh
     cmake -B server/build -S server -G Ninja -DCMAKE_BUILD_TYPE=Release \
       -DANGELLSP_TREE_SITTER_ANGELSCRIPT_SOURCE=/abs/path/to/tree-sitter-angelscript
     cmake --build server/build --config Release --target angelscript_oracle angel_lsp_tests
     ctest --test-dir server/build -C Release --output-on-failure --extra-verbose
     ```
     To run `check-grammar-names.py` against a local grammar before bumping the pin, either copy the regenerated `src/node-types.json` and `src/grammar.json` into an existing `server/build/_deps/tree_sitter_angelscript-src/src/` checkout or use the non-override flow below after updating `GIT_TAG`.
   - **Fetched grammar verification (after bumping `GIT_TAG` in `server/cmake/TreeSitter.cmake`, matching `.github/workflows/ci.yml`):**
     Reconfigure **without** `ANGELLSP_TREE_SITTER_ANGELSCRIPT_SOURCE` so `FetchContent` populates `server/build/_deps/tree_sitter_angelscript-src`, then run the strict checks and test target:
     ```sh
     cmake -B server/build -S server -G Ninja -DCMAKE_BUILD_TYPE=Release -DANGELLSP_BUILD_ORACLE=ON
     (cd server && python scripts/check-grammar-names.py --strict && python scripts/check-grammar-pin.py --strict)
     cmake --build server/build --config Release --target angelscript_oracle angel_lsp_tests
     ctest --test-dir server/build -C Release --output-on-failure --extra-verbose
     ```

## Expected result

- `npx tree-sitter generate` refreshes `src/parser.c`, `src/grammar.json`, `src/node-types.json`, and `src/tree_sitter/`.
- `npx tree-sitter test` passes all corpus suites.
- `angel_lsp_tests` (`server/tests/parser/GrammarNamesTest.cpp`, suite `parser/GrammarNames`) and strict `check-grammar-names.py` / `check-grammar-pin.py` pass.

## Rules

- Keep generated files consistent with `grammar.js` and untouched by manual formatting.
- Only the user commits, pushes, or tags.
