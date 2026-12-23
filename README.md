# Kujo Gemini Provider

[![Version](https://img.shields.io/badge/version-0.2.0-black)](https://github.com/kujolang/gemini/releases/tag/v0.2.0)
[![License](https://img.shields.io/badge/license-MIT-lightgrey)](LICENSE)
[![built with Kujo](https://img.shields.io/badge/built%20with-Kujo-white.svg)](https://github.com/kujolang/kujo)

Native Google Gemini Developer API support for Kujo, with normalized AI SDK integration.

## Install

Verified offline with Kujo 1.11.0 and Kennel 1.2.1. The package pins AI SDK commit f3126dded28102f40d0ddecd50a559105c66f905. This commit is newer than AI SDK v1.2.0. The driver tests require the pinned SDK and fail with v1.2.0.

The current branch requires Kujo 1.6.0 or newer.

```bash
kujo run /path/to/kennel/kennel.kujo \
  -- add github:kujolang/gemini@v0.2.0 \
  --alias gemini
kujo run /path/to/kennel/kennel.kujo -- install
export GEMINI_API_KEY=your-key
```

## 30-second quick start

```kujo
from gemini import create_client, client_generate_content

client := create_client({})
messages := [
    {
        "role": "user",
        "parts": [{"text": "Hello from Kujo!"}]
    }
]

result := client_generate_content(
    client,
    "gemini-3.5-flash-lite",
    messages,
    {}
)

print(result["data"]["candidates"][0]["content"]["parts"][0]["text"])
```

## Native API

The native client preserves Gemini contents, parts, candidates, safety metadata,
streaming events, tools, structured output, multimodal input, and usage.
`client_stream_generate_content` returns parsed SSE frames in `result["events"]`.
Pass a bare model ID or its `models/` resource name.

## AI SDK integration

`gemini_provider({"model": "gemini-3.5-flash-lite"})` provides normalized chat, streaming, tools, structured output, vision, and embeddings semantics where supported by the selected model. The SDK maps system messages, Gemini parts, tools and transcripts to the native
request. For thought-signature fidelity in multi-turn Gemini calls, keep the
returned native parts or use the signature returned with a normalized tool call.

## Authentication and security

Set `GEMINI_API_KEY`. The native client also checks `GOOGLE_API_KEY`. Both
client paths use the `x-goog-api-key` header and disable redirects. The SDK
stream decoder preserves native candidate metadata and requires a terminal
candidate or a prompt block before returning normalized success.

## Testing and documentation

```bash
bash scripts/release_quality_gate.sh
bash scripts/verify_installed_package.sh
```

The default gate is deterministic and offline. See [docs/](docs/) for implementation and Contract v1 evidence.
