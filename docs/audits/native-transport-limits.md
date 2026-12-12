# Native Gemini response limits

The native client sends the runtime's 8 MiB response limit on every request and checks injected transport bodies before decoding. The event parser checks the aggregate UTF-8 byte count before joining chunks. Gemini result and event shapes are preserved for responses within the limit.

Verified with `KUJO_MODULE_PATH=<pinned-ai-sdk> bash scripts/release_quality_gate.sh`, using the AI SDK revision declared in `kennel.toml`. The offline baseline passed. The patched gate passed with seven native tests and six driver tests. The new native fixture asserts the transport option and checks malformed bodies and aggregate stream size.
