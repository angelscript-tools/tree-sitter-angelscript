---
name: release
description: Use when preparing a versioned release of tree-sitter-angelscript and updating the commit pin in angelscript-lsp.
---

# Release

## Current state

- This repository has no automated release workflow yet. At the existing annotated `v1.0.0` tag on `c3b4798`, `tree-sitter.json` and `Cargo.toml` recorded `0.3.0` and `package.json` recorded `0.1.0`; the working tree aligns `tree-sitter.json`, `Cargo.toml`, and `package.json` to `1.0.1`.

## Proposed release flow

1. Align the release version `X.Y.Z` in `tree-sitter.json` (`metadata.version`), `Cargo.toml`, and `package.json`.
2. Regenerate and test so generated artifacts match `grammar.js`:
   ```sh
   npx tree-sitter generate
   npx tree-sitter test
   ```
3. Have the user commit the changes and create/push tag `vX.Y.Z` once the manifests match.
4. Update the grammar pin in `angelscript-lsp`:
   - In `server/cmake/TreeSitter.cmake`, update `GIT_TAG` to the 40-character commit SHA of `vX.Y.Z` with a trailing `# vX.Y.Z` comment on the `GIT_TAG` line (for example, `GIT_TAG <40-char-sha> # vX.Y.Z`), and document what the bump changes in the comment block above it.
   - Remove the `"tree_sitter_angelscript"` exception entry from `server/scripts/dependency-pins.json` once the stable `vX.Y.Z` tag exists on the remote.
   - Verify the pin and tag resolution:
     ```sh
     python server/scripts/check-dependency-pins.py
     ```
   - Reconfigure `angelscript-lsp` **without** `ANGELLSP_TREE_SITTER_ANGELSCRIPT_SOURCE` (so `FetchContent` populates `server/build/_deps/tree_sitter_angelscript-src`), run the strict grammar checks, and build and run `angel_lsp_tests` (`server/tests/parser/GrammarNamesTest.cpp`, suite `parser/GrammarNames`, as in `.github/workflows/ci.yml`):
     ```sh
     cmake -B server/build -S server -G Ninja -DCMAKE_BUILD_TYPE=Release -DANGELLSP_BUILD_ORACLE=ON
     (cd server && python scripts/check-grammar-names.py --strict && python scripts/check-grammar-pin.py --strict)
     cmake --build server/build --config Release --target angelscript_oracle angel_lsp_tests
     ctest --test-dir server/build -C Release --output-on-failure --extra-verbose
     ```

## Expected result

- `tree-sitter.json`, `Cargo.toml`, and `package.json` match the `vX.Y.Z` tag.
- `angelscript-lsp` passes `check-dependency-pins.py`, `check-grammar-names.py --strict`, `check-grammar-pin.py --strict`, and `angel_lsp_tests` (`parser/GrammarNames`).

## Rules

- Never include personal paths, emails, or usernames in any file.
- Only the user commits, tags, or pushes.
