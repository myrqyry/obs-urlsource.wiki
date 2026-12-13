# Troubleshooting

- No data: inspect the request builder result, request method, response format and selected mappings.
- Old value: inspect snapshot age, validity, generation and source activity. Opt-out invalidates the shared snapshot.
- Refresh denied: check the opt-in, active/background state and GET/file eligibility; POST and WebSocket requests are not admitted.
- Missing image: verify the source image, size limits and response success. No extra network service or authentication boundary is provided by the local source-action interface.

When reporting a problem, include version, platform, OBS/browser version if relevant, the feature used, and reproducible steps. Redact account identifiers, tokens, private file paths and signed URLs from logs.

[Report an issue](https://github.com/myrqyry/obs-urlsource/issues)

---

Documented against [public source 4e07547](https://github.com/myrqyry/obs-urlsource/tree/4e0754718de06b444b906a19be5788dd8ed71bb8) (checked 2026-12-12). For current build requirements, consult the [repository README](https://github.com/myrqyry/obs-urlsource/blob/master/README.md).
