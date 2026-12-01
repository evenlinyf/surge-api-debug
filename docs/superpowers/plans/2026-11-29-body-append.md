# Append to Existing Body Arrays and Strings

**Goal:** Add `action=append` using existing Module parameters and count/reset behavior.

- Arrays receive the parsed value as exactly one final item, including when that
  value is itself an array. Strings accept string values and concatenate literally.
- Support request/response JSON bodies, explicit root `path=$`, existing indexed
  elements and the existing single-filter paths. Require a nonempty path.
- Missing fields and unsupported target/value types are skipped without creating
  fields, coercing values, consuming quota or delaying the request.
- Header, URL and status targets are not append targets. Preserve existing actions,
  including `set` rejecting out-of-range indexes.
- A filtered append counts/delays once per request and uses existing scoped resets.

## Work

- [x] Add failing behavior tests for arrays, strings, roots, filters, invalid inputs and quota/reset semantics.
- [x] Implement append helpers and integrate with existing Body dispatch.
- [x] Update Module choices, README and HTML examples; mark the feature as unpublished.
- [x] Run full tests, coverage, native configuration and native runtime checks.

Eight of nine append regressions failed against the baseline; the guard-only case
already passed because append was previously unsupported. All nine pass after
implementation. The full suite passes 132 tests with zero skips, including native
configuration syntax validation. V8 range coverage is 534/554 (96.4%), with all 62
functions covered. Surge's own engine passed 15 additional checks covering real
persistent storage, arrays/strings, filtered type dispatch, quota/delay and scoped
reset. These checks used isolated `.invalid` URLs and restored all test state.

No live module was enabled or replaced; native evaluation is separate from
verification through the user's actual captured API traffic.

## Release preparation — 2026-12-01

The user requested committing, updating the version, tagging and pushing directly.
The release target is v1.1.0 because append adds a backward-compatible action.
Module/JS and the live-source test version are paired, and installation links and
examples now target 1.1.0. Fixed validator fixtures remain independent of the
release version. The release checks pass 132 tests with zero skips and 96.4% V8
range coverage. GitHub Actions will publish and verify the tagged Module/JS pair.
