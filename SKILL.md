---
name: voiceforge-elevenlabs
description: Build, integrate, test, document, and GitHub-export professional ElevenLabs text-to-speech applications. Use for AI voice generators, TTS web apps, voice-overs, multilingual audio, playback/export, long-text or streaming speech, API fixes, and secure deployment.
---

# VoiceForge AI

Build real ElevenLabs text-to-speech applications with a polished UI, secure server-side API access, downloadable audio, documentation, and a GitHub-ready repository.

## First: verify the live specification

Before coding, read the current official sources. Do not rely on remembered model IDs, limits, pricing, tiers, or parameter support.

- Capabilities: https://elevenlabs.io/docs/overview/capabilities/text-to-speech
- Models: https://elevenlabs.io/docs/overview/models.md
- Create speech: https://elevenlabs.io/docs/api-reference/text-to-speech/convert.md
- Stream speech: https://elevenlabs.io/docs/api-reference/text-to-speech/stream.md
- List voices: https://elevenlabs.io/docs/api-reference/voices/search.md
- Documentation index: https://elevenlabs.io/docs/llms.txt

Use the bundled references as implementation guidance, but prefer the live documentation when it differs. Never invent endpoints, model IDs, parameters, capabilities, or account access.

## Architecture decision

Choose the simplest secure design:

1. **Static frontend + server proxy**: preferred for a polished React/Vite/Tailwind app. The browser calls your backend; the backend calls ElevenLabs.
2. **Framework full-stack**: use server routes when the project already uses Next.js, Remix, Astro, or similar.
3. **CLI or library**: omit the UI when the request is only for generation or integration.

The ElevenLabs API key must exist only in server-side environment variables. Never put it in Vite `VITE_*` variables, browser JavaScript, source maps, local storage, or logs.

## Implementation workflow

1. Inspect the workspace and existing conventions. Reuse the current stack when practical; otherwise use React, TypeScript, Vite, Tailwind CSS, Node.js, and Lucide icons.
2. Write a short implementation plan covering UI, server routes, validation, and tests.
3. Build a real server endpoint that:
   - reads `ELEVENLABS_API_KEY` from the environment;
   - validates `voiceId`, `text`, model, format, language, and voice settings;
   - calls the official API with `xi-api-key`;
   - returns audio bytes with the correct content type and useful error details.
4. Build the UI with:
   - text input and character count;
   - voice picker populated from the API;
   - model picker populated from `/v1/models` where possible, filtered by `can_do_text_to_speech`;
   - only settings and formats that are documented and valid for the selected model;
   - loading, cancellation, retry, empty, error, and success states;
   - real audio playback and a downloadable file;
   - accessibility labels, keyboard focus, responsive layout, and clear status text.
5. Implement long-text handling:
   - never silently truncate;
   - segment by paragraphs and sentence boundaries below the selected model's verified limit;
   - preserve order and report segment progress;
   - use `previous_text` and `next_text` for natural continuity when supported;
   - keep all generated segments available for playback/download.
6. Implement streaming only when latency or incremental input matters. Use the streaming endpoint or WebSocket details from the reference; otherwise use the regular endpoint for reliability.
7. Handle API failures explicitly: missing key, invalid voice, validation errors, rate limits, quota exhaustion, network failure, timeout, unsupported language/model combination, and cancellation.
8. Test the real integration when credentials are available. Never replace real audio with mock bytes and claim success. If credentials are unavailable, state clearly what remains unverified and provide a credential-dependent smoke test.

## Security rules

- Include `.env.example` with placeholders only.
- Add `.env`, `.env.*`, build output, dependencies, logs, and generated audio to `.gitignore` while keeping `.env.example` tracked.
- Keep server-side API calls on the server. Do not expose a proxy that accepts arbitrary URLs or arbitrary headers.
- Validate and cap text length, voice ID, model ID, format, and numeric settings.
- Do not log request headers, keys, full prompts, or audio bytes.
- Review the final tree for secrets before any commit or push.
- Do not claim a GitHub push succeeded unless the remote and commit are verified.

## Documentation and GitHub export

Create beginner-friendly project documentation:

- `README.md`
- `INSTALLATION.md`
- `API_DOCUMENTATION.md`
- `DEVELOPMENT.md`
- `.env.example`
- `LICENSE` only when the user explicitly selects a license

Initialize Git, review changes, create meaningful commits, and prepare a clean repository. Include the complete `.claude/skills/voiceforge-elevenlabs/` folder so the skill is reusable. Use the bundled GitHub export reference and templates. If GitHub authentication or authorization is unavailable, provide exact manual publish commands instead of pretending the push occurred.

## Validation before delivery

Run the skill's validation script from the project root:

```bash
bash .claude/skills/voiceforge-elevenlabs/scripts/validate-project.sh .
```

Also run the project's real build and tests. Confirm the skill folder contains valid frontmatter and all required files. Report what was verified, what required credentials, and anything still outstanding.

## Bundled references

- `references/elevenlabs-tts.md` — endpoint behavior, streaming, long text, errors
- `references/api-reference.md` — verified request fields, voice settings, formats, responses
- `references/voice-models.md` — current model IDs, positioning, limits, selection guidance
- `references/github-export.md` — secure repository export and publication workflow
