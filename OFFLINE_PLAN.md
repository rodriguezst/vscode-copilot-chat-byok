# Plan: Enable Fully Offline Use Without GitHub Login

**Issue:** https://github.com/microsoft/vscode/issues/246551

## Problem Summary

The extension has 6 gating points that collectively enforce GitHub login before any functionality works. Even though BYOK (Bring Your Own Key) and local model support (Ollama) are already implemented, they are locked behind GitHub authentication.

## Key Finding: Existing Infrastructure

The codebase already has much of the plumbing for no-auth usage:
- `chat.allowAnonymousAccess` config flag in VS Code (`copilotTokenManager.ts:73`)
- `devDeviceId` auth path that mints a Copilot token from a device ID (`copilotTokenManager.ts:90-99`)
- `isNoAuthUser` flag on `CopilotToken` (sku = `no_auth_limited_copilot`) used in 22+ places
- `CopilotTokenManagerFromDeviceId` class (`copilotTokenManager.ts:481`)
- `ScenarioAutomationEndpointProviderImpl` that routes no-auth users to BYOK models (`scenarioAutomationEndpointProviderImpl.ts`)

The problem is that this no-auth path is only activated when VS Code sets `chat.allowAnonymousAccess`, which doesn't happen by default.

## The 6 Gating Points & Required Changes

### Gate 1: Copilot Token Acquisition
**File:** `src/platform/authentication/vscode-node/copilotTokenManager.ts:73-99`

**Current behavior:** `_auth()` checks `getNonExtensionConfig('chat.allowAnonymousAccess')`. If no GitHub session exists AND this flag is false, returns `{ kind: 'failure', reason: 'GitHubLoginFailed' }`.

**Change needed:** When no GitHub session is available, instead of failing, attempt the `devDeviceId` auth path by default (not just when `chat.allowAnonymousAccess` is true).

### Gate 2: ConversationFeature Enablement
**File:** `src/extension/conversation/vscode-node/conversationFeature.ts:343-348`

**Current behavior:** `chatEnabled = copilotToken !== undefined`. Without a copilot token, chat is completely disabled.

**Change needed:** Allow `enabled = true` when `isNoAuthUser` is true OR when there are BYOK models registered, even without a copilot token.

### Gate 3: BYOK Provider Registration
**Files:**
- `src/extension/byok/vscode-node/byokContribution.ts:48-49`
- `src/extension/byok/common/byokProvider.ts:157-165`

**Current behavior:** BYOK providers are only registered when `copilotToken` exists AND `isBYOKEnabled()` returns true. `isBYOKEnabled` requires `copilotToken.isInternal || copilotToken.isIndividual`.

**Change needed:** Allow BYOK registration when there is no copilot token at all (offline mode) or when `isNoAuthUser` is true.

### Gate 4: AuthContrib waitForChatEnabled
**File:** `src/extension/authentication/vscode-node/authentication.contribution.ts:52-66`

**Current behavior:** `waitForChatEnabled()` blocks until `copilotToken !== undefined`.

**Change needed:** Make this non-blocking for offline/no-auth mode.

### Gate 5: LanguageModelAccess _getToken
**File:** `src/extension/conversation/vscode-node/languageModelAccess.ts:438-447`

**Current behavior:** `_getToken()` calls `getCopilotToken()` which throws if no GitHub session exists.

**Change needed:** For no-auth/offline mode, `_getToken()` should not throw. Allow BYOK models to work independently.

### Gate 6: EndpointProvider for No-Auth
**Files:**
- `src/extension/prompt/vscode-node/endpointProviderImpl.ts`
- `src/extension/prompt/vscode-node/scenarioAutomationEndpointProviderImpl.ts`

**Current behavior:** `ProductionEndpointProvider` always tries to resolve Copilot-hosted models via CAPI. Only `ScenarioAutomationEndpointProviderImpl` knows how to route no-auth users to BYOK models.

**Change needed:** Merge the no-auth routing logic into `ProductionEndpointProvider`.

## Implementation Order

1. **Phase 1 - BYOK Registration without Auth** (Gate 3)
2. **Phase 2 - ConversationFeature Loosening** (Gate 2)
3. **Phase 3 - EndpointProvider Routing** (Gate 6)
4. **Phase 4 - Token Acquisition Fallback** (Gate 1)
5. **Phase 5 - AuthContrib Non-blocking** (Gate 4)
6. **Phase 6 - LanguageModelAccess Graceful** (Gate 5)
7. **Phase 7 - Polish**: Handle all `isNoAuthUser` / no-token edge cases

## Additional Changes Needed

### Graceful Feature Degradation
Files that check `copilotToken` and need to handle undefined:
- `src/extension/prompt/vscode-node/settingsEditorSearchServiceImpl.ts:75`
- `src/extension/review/node/doReview.ts:141`
- `src/extension/renameSuggestions/node/renameSuggestionsProvider.ts:73`
- `src/platform/workspaceChunkSearch/node/workspaceChunkSearchService.ts:119`
- `src/platform/embeddings/common/remoteEmbeddingsComputer.ts:70`
- `src/platform/inlineEdits/node/inlineEditsModelService.ts:327`

### Model Metadata Fetcher
- Cache model metadata locally
- Don't fail when network is unreachable
- Allow the system to work with only BYOK models

### User Experience
- Show helpful message when no GitHub login and no BYOK models configured
- Model picker should show only BYOK models when in no-auth mode
- Quota-related UI should be suppressed for no-auth users

## Estimated Files Changed: ~15-20
