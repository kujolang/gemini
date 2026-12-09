# Stream aggregation performance

The Gemini driver processes usage and prompt feedback when the event carries those fields. Ordinary text deltas skip those lookups. The driver still reads all candidate parts and retains blocked status, usage, tool calls and the complete native event list.

Five paired samples in alternating order decoded 4,001 synthetic response events on Kujo 1.10.0 and Intel macOS. Against baseline f3c18aec14cd985743049f823e9dec7f7b2502da, the median fell from 960.54 ms to 765.63 ms, a 20.3% reduction. All ten normalized results had identical SHA-256 hashes. Candidate timing included one slower sample. No provider calls were made.

The offline release gate passed both the native and provider-driver suites.
