# feat:helper — registry stub

This repository is a vibevm registry stub that redirects consumers to
the canonical home of `feat:helper`:

> https://github.com/olegchir/vibevm-m1-smoke-feat-helper

> M1.16 redirect smoke; delegated to olegchir; safe to delete

Operators reach this package via `vibe install feat:helper` through the
org's `[[registry]]` configuration; vibevm follows the
`vibe-redirect.toml` marker transparently. The actual package content
(`vibe-package.toml`, spec files, etc.) lives at the target URL above.

See [PROP-002 §2.4.2](https://example.invalid/spec) for the redirect
protocol and [`docs/registry-redirect.md`](https://example.invalid/docs)
for the operator reference.
