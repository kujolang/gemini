# gemini repository hardening

## Native transport result verification

Reviewed this boundary on `main` at `c26c5c30c9df382e0bf3661219a74f3fb96f7ba0`. When a native transport returned a plain dictionary, Kujo did not enter the named fallback arm of the Result match. The public method returned no usable failure envelope and the fixture failed when it tried to read the result. The request boundary now checks for a Result before matching and uses its established failure shape.

The added test failed with an invalid index operation before the change. The offline release gate passed 12 tests afterward on Kujo 1.10.0 with the SDK source at the manifest pin. `git diff --check` passed. No live calls or performance measurements were needed for this error-path correction.
