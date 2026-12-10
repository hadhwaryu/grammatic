# Grammatic

Grammatic is an independent, local-first writing assistant derived from [TextWarden](https://github.com/PhilipSchmid/textwarden). Retain upstream Apache-2.0 licensing, copyright notices, history and applicable third-party notices. Mark modified upstream files. No affiliation with upstream is implied.

## Architecture decisions

- Retain Harper, LanguageTool, Accessibility, text replacement and existing browser integrations.
- Target macOS 14+ for grammar; support local rewriting on macOS 15 without Apple Foundation Models. Preserve availability guards for macOS 26.
- Introduce an asynchronous provider interface for explicit rewrite requests; initially use Ollama on loopback only. No automatic cloud fallback, redirects, raw text logging or background LLM processing. Treat model output as untrusted text, not commands.
- Preserve source identity and selection; discard stale results and require explicit acceptance before replacement. Exclude sensitive fields and disabled applications.
- Keep model selection configurable. Benchmark Qwen3 4B/8B and Gemma3 4B/12B on synthetic text before choosing a default. Measure warm/cold latency, meaning preservation, factual preservation and grammar accuracy; do not claim unmeasured results.

## Delivery sequence

1. Capture upstream build/test baseline and inspect source extension points and dependency licenses.
2. Separate app name, bundle identifiers, preferences, signing, browser native messaging identities and update feeds before installing alongside TextWarden. Disable upstream release publishing and automatic updates for fork builds until independent infrastructure is configured.
3. Implement provider abstraction, loopback client, cancellation, timeouts, bounded response parsing and mock transport tests.
4. Connect explicit rewrite commands, preview and acceptance to existing UI. Add grammar-only, professional, concise and natural writing modes.
5. Add local writing profiles and synthetic evaluation corpus; no personal writing samples in the public repository.
6. Run security, license, regression and desktop compatibility checks before release.

## Validation gates

Follow AGENTS.md and BUILD.md. Run make test, make ci-check and the upstream CPU regression gate for runtime changes. Exercise Gmail, Slack, Notes and browser editors on a dedicated Mac. Do not run make run until application identity is separated: upstream installation can overwrite TextWarden. Do not publish releases before checking signing, notarization, update isolation and attribution.

The connected GitHub interface does not guarantee signed/DCO commits; use a properly configured local Git environment for upstream-compliant commits. Native build and runtime results are not yet verified.
