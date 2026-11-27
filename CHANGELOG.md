# Changelog

## [0.2.0] — 2026-11-27

### Changed

- The vendor SDK (`openai>=1.50`) is now an optional extra: `pip install 'mnemos-bridge-openai[openai]'`. The bridge no longer installs the SDK's dependency stack by default.


## 0.1.0

- Initial release of `mnemos-bridge-openai`.
- Added `MnemosOpenAIAdapter` for exposing MNEMOS MCP tools as OpenAI Chat Completions function tools.
- Added offline tests for schema translation and tool-call dispatch.
- Added a skipped live integration test for the OpenAI tool loop.
