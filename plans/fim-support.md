# FIM (Fill-in-the-Middle) Support — Implementation Plan

## Overview

Add a **Fill-in-the-Middle (FIM)** completion mode to Inscribe. Unlike the current prompt-based mode where the user crafts a custom prompt with template variables, FIM mode sends the raw text **before** the cursor as a prefix and the text **after** the cursor as a suffix directly to the model. The model then generates what belongs in between.

This is particularly useful with code-focused models (e.g., `codestral`, `deepseek-coder`, `qwen2.5-coder`) that are specifically trained for FIM tasks, producing higher-quality inline completions.

## Provider FIM Support Matrix

| Provider | Native FIM | API Mechanism | Notes |
|---|---|---|---|
| **Ollama** | ✅ Yes | `ollama.generate()` with `suffix` param | Works with FIM-trained models |
| **OpenAI Compatible** | ✅ Yes | `client.completions.create()` with `suffix` param | Depends on the server supporting `/v1/completions` |
| **OpenAI** | ⚠️ Limited | `client.completions.create()` with `suffix` | Only `gpt-3.5-turbo-instruct` supports it |
| **Gemini** | ❌ No | N/A | Will fall back to prompt-based simulation |
| **Grok** | ❌ No | N/A | Will fall back to prompt-based simulation |

## Architecture

### Current Flow (Prompt Mode)

```
Editor cursor position
       │
       ▼
preparePrompt() ─── builds prompt from template + variables
       │
       ▼
provider.generate(editor, prompt, options) ─── sends prompt to API
       │
       ▼
Streaming suggestion rendered inline
```

### New Flow (FIM Mode)

```
Editor cursor position
       │
       ▼
Extract prefix (text before cursor) and suffix (text after cursor)
       │
       ├── provider.generateFIM() exists? ── YES ──▶ Native FIM API call
       │                                                    │
       │                                                    ▼
       │                                           Streaming suggestion
       │
       └── NO ──▶ Simulated FIM via provider.generate() with crafted prompt
                         │
                         ▼
                  Streaming suggestion
```

```mermaid
flowchart TD
    A[CompletionService.fetchCompletion] --> B{completionMode?}
    B -->|prompt| C[preparePrompt with template]
    B -->|fim| D[Extract prefix + suffix from editor]
    C --> E[provider.generate - editor, prompt, options]
    D --> F{provider.generateFIM exists?}
    F -->|yes| G[provider.generateFIM - editor, prefix, suffix, options]
    F -->|no| H[Build FIM simulation prompt]
    H --> I[provider.generate - editor, prompt, options]
    G --> J[Yield suggestion chunks]
    E --> J
    I --> J
```

## Detailed Changes

### 1. Types — Add `CompletionMode` and FIM types

**File:** [`src/settings/settings.ts`](src/settings/settings.ts)

```typescript
export type CompletionMode = 'prompt' | 'fim';

export interface ProfileOptions {
    model: string;
    userPrompt: string;
    systemPrompt: string;
    temperature: number;
    completionMode: CompletionMode;  // NEW — defaults to 'prompt'
}
```

Update [`DEFAULT_SETTINGS`](src/settings/settings.ts:68) to include `completionMode: 'prompt'` in the default profile's `completionOptions`.

### 2. Provider Interface — Add optional `generateFIM` method

**File:** [`src/providers/provider.ts`](src/providers/provider.ts)

```typescript
export interface Provider {
    settings: any;
    generate: (editor: Editor, prompt: string, options: ProfileOptions) => AsyncGenerator<string>;
    abort: () => Promise<void>;
    fetchModels(): Promise<string[]> | string[];
    connectionTest(): Promise<boolean>;

    // NEW — Optional FIM generation. Providers that natively support FIM should implement this.
    generateFIM?: (editor: Editor, prefix: string, suffix: string, options: ProfileOptions) => AsyncGenerator<string>;
}
```

### 3. Ollama Provider — Implement native FIM

**File:** [`src/providers/ollama/provider.ts`](src/providers/ollama/provider.ts)

Add `generateFIM()` method that uses the `suffix` parameter:

```typescript
async *generateFIM(editor: Editor, prefix: string, suffix: string, options: ProfileOptions): AsyncGenerator<string> {
    this.aborted = false;

    const completionIterator = await this.client.generate({
        model: options.model,
        prompt: prefix,
        suffix: suffix,
        stream: true,
        options: {
            temperature: options.temperature,
        }
    });

    const initialPosition = editor.getCursor();
    let completion = "";
    for await (let response of completionIterator) {
        if (this.aborted) return;
        if (this.cursorMoved(editor, initialPosition)) {
            this.abort();
            return;
        }
        completion += response.response;
        yield completion;
    }
}
```

This is the primary use case — Ollama with FIM-capable models like `codestral`, `deepseek-coder-v2`, `qwen2.5-coder`.

### 4. OpenAI Compatible Provider — Implement native FIM

**File:** [`src/providers/openai-compat/provider.ts`](src/providers/openai-compat/provider.ts)

Add `generateFIM()` using the legacy completions endpoint:

```typescript
async *generateFIM(editor: Editor, prefix: string, suffix: string, options: ProfileOptions): AsyncGenerator<string> {
    this.aborted = false;
    const abortcontroller = new AbortController();
    this.abortcontroller = abortcontroller;

    const initialPosition = editor.getCursor();
    const stream = await this.client.completions.create({
        model: options.model,
        prompt: prefix,
        suffix: suffix,
        temperature: options.temperature,
        stream: true,
        ...this.settings.extraParams,
    }, { signal: abortcontroller.signal });

    let completion = "";
    for await (const chunk of stream) {
        if (this.aborted) return;
        if (this.cursorMoved(editor, initialPosition)) {
            this.abort();
            return;
        }
        const content = chunk.choices[0]?.text || "";
        completion += content;
        yield completion;
    }
}
```

Note: Uses `client.completions.create()` (legacy endpoint) instead of `client.chat.completions.create()`. The response uses `chunk.choices[0]?.text` instead of `chunk.choices[0]?.delta?.content`.

### 5. OpenAI Provider — Implement native FIM (limited)

**File:** [`src/providers/openai/provider.ts`](src/providers/openai/provider.ts)

Same pattern as OpenAI Compatible, but note that only `gpt-3.5-turbo-instruct` supports the suffix parameter. Add a note/warning in the settings UI.

### 6. Gemini and Grok — No native FIM

These providers will **not** implement `generateFIM()`. When FIM mode is selected with these providers, the system will fall back to a simulated approach (see step 7).

### 7. Completion Service — Route between prompt and FIM modes

**File:** [`src/completions/service.ts`](src/completions/service.ts)

Modify [`fetchCompletion()`](src/completions/service.ts:30) to check the `completionMode`:

```typescript
async *fetchCompletion(): AsyncGenerator<Suggestion> {
    this.notifyCompletionStatus(false);
    if (!this.completionEnabled()) return;

    const activeEditor = this.app.workspace.activeEditor;
    if (!activeEditor?.editor) return;
    if (!this.shouldGenerate(activeEditor.editor)) return;

    const profile = this.profileService.getActiveProfile();
    const provider = this.providerFactory.getProvider(profile.provider);
    const options = profile.completionOptions;

    await provider.abort();

    this.notifyCompletionStatus(true);

    if (options.completionMode === 'fim') {
        yield* this.completeFIM(activeEditor.editor, provider, options);
    } else {
        const prompt = preparePrompt(activeEditor.editor, options.userPrompt);
        yield* this.complete(activeEditor.editor, provider, prompt, options);
    }

    this.notifyCompletionStatus(false);
}
```

Add a new `completeFIM()` method:

```typescript
private async *completeFIM(editor: Editor, provider: Provider, options: ProfileOptions): AsyncGenerator<Suggestion> {
    const cursor = editor.getCursor();
    const prefix = editor.getRange({ line: 0, ch: 0 }, cursor);
    const suffix = editor.getRange(cursor, { line: editor.lastLine(), ch: editor.getLine(editor.lastLine()).length });

    if (provider.generateFIM) {
        // Native FIM support
        for await (let text of provider.generateFIM(editor, prefix, suffix, options)) {
            text = text.trim();
            yield { text };
        }
    } else {
        // Simulated FIM — craft a prompt that includes the suffix
        const prompt = `Complete the text that goes between the following prefix and suffix. Output ONLY the completion, nothing else.\n\n--- PREFIX ---\n${prefix}\n--- SUFFIX ---\n${suffix}\n--- COMPLETION ---\n`;
        for await (let text of provider.generate(editor, prompt, options)) {
            text = text.trim();
            yield { text };
        }
    }
}
```

### 8. Settings Tab — Add completion mode toggle

**File:** [`src/settings/tab.ts`](src/settings/tab.ts)

In the profile settings section, add a dropdown to toggle between `prompt` and `fim` modes:

- When **prompt** mode is selected: show the existing user prompt template field
- When **fim** mode is selected: hide the user prompt field (FIM doesn't use custom prompts — the prefix/suffix are sent directly)
- Show an informational notice about which providers support native FIM vs. simulated

### 9. Context Window Budget (Optional Enhancement)

For both modes, add a configurable **context budget** to truncate excessively long prefix/suffix text. This prevents sending the entire document when only the surrounding context is relevant.

Add to `ProfileOptions`:
```typescript
contextBudget?: number;  // max characters for prefix + suffix, default: unlimited
```

When set, truncate prefix from the start and suffix from the end, preferring sentence/paragraph boundaries.

## Files to Modify

| File | Change |
|---|---|
| [`src/providers/provider.ts`](src/providers/provider.ts) | Add optional `generateFIM` method to `Provider` interface |
| [`src/settings/settings.ts`](src/settings/settings.ts) | Add `CompletionMode` type, `completionMode` to `ProfileOptions`, update defaults |
| [`src/completions/service.ts`](src/completions/service.ts) | Add FIM routing in `fetchCompletion()`, add `completeFIM()` method |
| [`src/providers/ollama/provider.ts`](src/providers/ollama/provider.ts) | Implement `generateFIM()` with `suffix` param |
| [`src/providers/openai-compat/provider.ts`](src/providers/openai-compat/provider.ts) | Implement `generateFIM()` using completions endpoint |
| [`src/providers/openai/provider.ts`](src/providers/openai/provider.ts) | Implement `generateFIM()` using completions endpoint |
| [`src/providers/gemini/provider.ts`](src/providers/gemini/provider.ts) | No changes — falls back to simulation |
| [`src/providers/grok/provider.ts`](src/providers/grok/provider.ts) | No changes — falls back to simulation |
| [`src/settings/tab.ts`](src/settings/tab.ts) | Add completion mode dropdown, conditionally show/hide prompt fields |

## Implementation Order

1. Add `CompletionMode` type and `completionMode` field to settings/defaults
2. Add `generateFIM?` to `Provider` interface
3. Implement `generateFIM()` in Ollama provider (primary use case)
4. Implement `generateFIM()` in OpenAI Compatible provider
5. Implement `generateFIM()` in OpenAI provider
6. Add `completeFIM()` and routing logic in `CompletionService`
7. Update settings tab UI with mode toggle
8. Test with Ollama + a FIM-capable model (e.g., `codestral`, `qwen2.5-coder`)

## Open Questions

1. **Should FIM mode have its own system prompt?** FIM APIs typically don't use system prompts (the prefix/suffix are the context). We could either ignore the system prompt in FIM mode or allow a configurable one.
2. **Should the simulated FIM prompt be customizable?** For providers without native FIM, the fallback prompt is hardcoded. We could make it configurable.
3. **Context budget:** Should we implement the context window truncation as part of this feature or as a separate follow-up?
