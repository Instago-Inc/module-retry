## v1.0.1 - Retry scaffolding stabilized
Stabilizes the retry module scaffold by shipping the example helper with consistent logging, keeping retry, module, and logging signals front and center.

### Added
- Exported the `example` helper that logs its invocations through `log@latest`, giving the retry module a deterministic starting point.
