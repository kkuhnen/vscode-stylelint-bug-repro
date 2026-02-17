# vscode-stylelint v2.0.0 `importFrom` path resolution bug

Minimal reproduction for a path resolution bug in vscode-stylelint v2.0.0.

## Bug

The `importFrom` path in `csstools/value-no-unknown-custom-properties` is resolved relative to where stylelint is installed (`packages/react/`) instead of the workspace root, causing the path to be doubled.

This worked correctly in v1.6.0 and the CLI resolves the path correctly. Only the VS Code extension exhibits this behavior.

## Reproduction steps

1. Clone this repo
2. Run `pnpm install`
3. Open in VS Code/Cursor with vscode-stylelint v2.0.0 installed
4. Open `packages/react/src/example.css`
5. Observe the error in the Stylelint output:
   ```
   Error [ERR_MODULE_NOT_FOUND]: Cannot find module '.../packages/react/packages/react/dist/theme/cssVariables.js'
   ```

## Workaround

Downgrade vscode-stylelint to v1.6.0.
