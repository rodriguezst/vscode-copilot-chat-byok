# Building the Copilot Chat Extension (Offline/BYOK Fork)

## Prerequisites

- Node.js (v20+)
- npm

## Build Steps

### 1. Install dependencies

```bash
npm install
```

### 2. Build the extension

```bash
node .esbuild.ts --sourcemaps
```

This runs esbuild which:
- Bundles all source into `dist/` (except externalized packages like `@github/copilot`)
- Strips `dependencies`, `devDependencies`, and `files` from `package.json`
- Adds `Set BYOK API Key` command to `package.json`
- Copies `@github/copilot/sdk` into `dist/node_modules/` (needed at runtime for Copilot CLI)
- Copies `@github/copilot/sdk/prebuilds/` (native `pty.node`, `keytar.node` binaries for all platforms)
- Copies `external_ingest_utils_bg.wasm` into `dist/`
- Copies `o200k_base.tiktoken` and `cl100k_base.tiktoken` into `dist/`
- Moves source maps to `dist-sourcemaps/`

### 3. Package the VSIX

```bash
npx vsce package --allow-star-activation --skip-license --no-dependencies --allow-package-all-secrets
```

- `--no-dependencies`: Skips npm dependency resolution (deps are bundled or copied to `dist/node_modules/`)
- `--allow-star-activation`: Allows `*` in activation events
- `--skip-license`: Skips license file validation
- `--allow-package-all-secrets`: Allows packaging with secret patterns in code

Output: `copilot-chat-<version>.vsix`

### 4. Install the VSIX

In VS Code / VSCodium:
```
code --install-extension copilot-chat-0.44.0.vsix
```

Or via the Extensions panel: "..." menu → "Install from VSIX..."

## Clean rebuild

```bash
rm -rf dist dist-sourcemaps copilot-chat-*.vsix
git checkout -- package.json
node .esbuild.ts --sourcemaps
npx vsce package --allow-star-activation --skip-license --no-dependencies --allow-package-all-secrets
```

## Key files modified for offline/BYOK support

| File | Change |
|------|--------|
| `.esbuild.ts` | `copyCopilotCliSdk()`, `copyRuntimeWasmFiles()`, removes `files` from package.json, adds BYOK command |
| `.vscodeignore` | `!dist/node_modules/**`, `!dist/*.wasm`, `!dist/*.tiktoken` include copied runtime files |
| `src/extension/byok/common/byokProvider.ts` | `isBYOKEnabled()` accepts `copilotToken: undefined`; `isUserSelectable: true` on BYOK models |
| `src/extension/byok/vscode-node/byokContribution.ts` | Removed `copilotToken &&` guard, added `Set BYOK API Key` command |
| `src/extension/byok/vscode-node/customOAIProvider.ts` | `configureDefaultGroupWithApiKeyOnly` override doesn't delete key; `createOpenAIEndPoint` reads from secret storage; `getAllModels` stores apiKey on models |
| `src/extension/byok/vscode-node/abstractLanguageModelChatProvider.ts` | Debug logging for API key flow |
| `src/extension/conversation/vscode-node/conversationFeature.ts` | 10s offline activation timer, `activated` setter also sets `enabled=true` |
| `src/extension/prompt/vscode-node/endpointProviderImpl.ts` | Routes to BYOK models when `isNoAuth` |
| `src/platform/authentication/vscode-node/copilotTokenManager.ts` | Always tries `devDeviceId` when no GitHub session |
| `src/extension/authentication/vscode-node/authentication.contribution.ts` | 10s timeout for `waitForChatEnabled()` |
| `src/extension/conversation/vscode-node/languageModelAccess.ts` | Don't clear models for no-auth |
| `src/extension/extension/vscode-node/contributions.ts` | `BYOKContrib` moved to `vscodeNodeContributions` |
| `src/extension/review/node/doReview.ts` | Handles `undefined` copilotToken |
| `src/extension/prompt/vscode-node/settingsEditorSearchServiceImpl.ts` | Try/catch on `getCopilotToken()` |

## Configuring BYOK models

### 1. Create the model configuration file

Create `~/.vscode-oss/chatLanguageModels.json` (or `~/.vscode/chatLanguageModels.json` for VS Code):

```json
{
  "models": [
    {
      "vendor": "customoai",
      "apiKey": "your-api-key-here",
      "models": [
        {
          "name": "GLM-5.1",
          "id": "glm",
          "url": "https://your-endpoint/v1",
          "toolCalling": true,
          "vision": false,
          "thinking": true,
          "maxInputTokens": 202752,
          "maxOutputTokens": 65536
        }
      ]
    }
  ]
}
```

**Important**: VS Code strips `apiKey` from the configuration before passing it to the provider for security. The `apiKey` field in this file is used by official VS Code with its secret management (`${input:chat.lm.secret.*}`), but VSCodium does not support this.

### 2. Store the API key using the command

Since VS Code strips the API key, you must store it via the extension's secret storage:

1. Open Command Palette (`Cmd+Shift+P` / `Ctrl+Shift+P`)
2. Search for **"Set BYOK API Key"**
3. Select the provider (e.g., **CustomOAI**)
4. Enter your API key
5. The key is stored securely in VS Code's secret storage under `copilot-byok-<Provider>-api-key`

No window reload is needed — the key is read fresh from storage on each request.

### Model configuration fields

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Display name in model picker |
| `id` | Yes | Unique identifier |
| `url` | Yes | OpenAI-compatible API base URL |
| `toolCalling` | No | Whether the model supports tool/function calling |
| `vision` | No | Whether the model supports image input |
| `thinking` | No | Whether the model supports extended thinking |
| `maxInputTokens` | No | Maximum input context tokens |
| `maxOutputTokens` | No | Maximum output tokens |

## Troubleshooting

### Extension fails to activate
- Ensure `dist/external_ingest_utils_bg.wasm` exists in the VSIX
- Ensure `dist/o200k_base.tiktoken` and `dist/cl100k_base.tiktoken` exist in the VSIX

### Models not appearing in picker
- Verify `BYOKContrib` providers are registered (look for "Registering provider: customoai" in logs)
- Verify `lm.selectChatModels({vendor:'customoai'})` returns models
- Ensure `isUserSelectable: true` is set on BYOK models

### 401 errors when sending messages
- Run "Set BYOK API Key" command and verify the provider name matches exactly (case-sensitive: `CustomOAI`)
- The `chatLanguageModels.json` `apiKey` field is NOT used by VSCodium — use the command instead

### PermissiveAuthRequiredError in logs
- These are harmless — they come from cloud session features (GitHub-hosted agents) that require GitHub auth
- They are caught and handled gracefully

### pty.node / node-pty errors
- Ensure `dist/node_modules/@github/copilot/sdk/prebuilds/` exists with all platform subdirectories
- The SDK includes prebuilds for darwin-arm64, darwin-x64, linux-arm64, linux-x64, win32-arm64, win32-x64

## VSIX contents

The resulting VSIX (~22 MB) includes:
- `dist/extension.js` — bundled extension code
- `dist/*.js` — worker files (tfidf, tiktokenizer, diff, etc.)
- `dist/external_ingest_utils_bg.wasm` — WASM for ingest utils
- `dist/o200k_base.tiktoken`, `dist/cl100k_base.tiktoken` — tokenizer data
- `dist/node_modules/@github/copilot/sdk/` — Copilot CLI SDK (ESM, loaded dynamically)
- `dist/node_modules/@github/copilot/sdk/prebuilds/` — native binaries for all platforms
- `node_modules/@vscode/copilot-typescript-server-plugin/` — TS server plugin

## Architecture notes

### Why `--no-dependencies`?
The build strips `dependencies` from `package.json` (to avoid revealing dev process). With deps declared, `vsce` would try to validate all `node_modules` against them and fail on extraneous packages. `--no-dependencies` skips this. Runtime dependencies are either bundled by esbuild or explicitly copied to `dist/node_modules/`.

### Why copy `@github/copilot/sdk` to `dist/node_modules/`?
`@github/copilot` is marked `external` in esbuild (too large to bundle, has native binaries). At runtime, `import('@github/copilot/sdk')` resolves from `node_modules/` relative to the importing file. Since `extension.js` is in `dist/`, the SDK must be at `dist/node_modules/@github/copilot/sdk/`.

### Why is the API key stored separately?
VS Code's `chatLanguageModels.json` support strips `apiKey` from the configuration passed to providers. The official extension uses `${input:chat.lm.secret.<id>}` which VS Code resolves internally via secret storage. VSCodium doesn't implement this resolution, so the extension reads the key directly from its own secret storage via the `IBYOKStorageService`.

### Why is `BYOKContrib` in `vscodeNodeContributions`?
Originally `BYOKContrib` was in `vscodeNodeChatContributions` which is only instantiated when `ConversationFeature.activated = true` (requires auth). Moving it to `vscodeNodeContributions` ensures providers register immediately at extension activation, before any auth is available.
