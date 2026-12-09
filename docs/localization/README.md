# Persian locale integration candidate

Related upstream proposal: https://github.com/AprilNEA/OpenLogi/discussions/2793

This review-only patch targets upstream a222d2b0e8069ae501a6eac9bc4fb8ff058c298c. The catalog has received a full first translation pass: 1,034 keys, 996 changed values and 38 invariant values. Key order and interpolation placeholders were checked against English. The application is not modified in this draft branch.

## Before submission

Confirm Persian onboarding with maintainers and confirm Crowdin language ID `fa` before enabling sync. Refresh upstream and reconcile any changed source strings. From a clean checkout at the pinned upstream commit, copy the candidate patch outside the checkout and run:

```sh
git apply --check /path/to/fa-integration.patch
git apply /path/to/fa-integration.patch
cargo test -p openlogi-core locale
cargo test -p openlogi-ui locale
cargo test -p openlogi-desktop i18n
```

Run the applicable local gate in .agents/rules/ci.md before any Rust-bearing push. Git apply, Rust compilation, and runtime checks have not been executed for this candidate.

## RTL acceptance checklist

- Verify Settings language selection, persistence, system fa-IR and fa_IR resolution.
- Verify Arabic-script shaping, ZWNJ, font fallback, mixed Persian/Latin text, numbers and interpolated device names.
- Verify text alignment, reading order, logical navigation, truncation and editable fields in GPUI. Preserve physical device left/right controls and diagrams.
- Verify tray, overlay and agent surfaces, and check gpui-component built-in widget fallback.
- Capture screenshots on supported platforms, documenting limitations. RTL support is not implemented or claimed by this patch.

## Static verification results (2026-12-09)

- Applied all seven unified-diff hunks in memory against the exact upstream file contents, validating old/new line offsets, counts and context: PASS (four target files).
- Compared the resulting Persian catalog with the working draft, ignoring its header comment: PASS.
- Checked 1,034 unique, nonempty message values, exact source-key order, and interpolation-placeholder multisets: PASS (996 changed, 38 invariant values).
- Checked the resulting supported-locale registry against the catalog parity test: PASS (25 registered locales including English and Persian).
- Checked the proposed Crowdin export and file mapping entries: PASS (configuration only; not a live synchronization test).
- Scanned translated values for Arabic kaf/yeh variants and directional override/isolate characters: none found. ZWNJ remains intentional.

These checks used a separate in-memory validator, not `git apply` or Cargo. The execution environment had no Rust toolchain and could not resolve github.com from the shell. Rust compilation, the official test suite, live Crowdin integration and platform rendering remain unverified.

## GPUI rendering investigation

The pinned upstream Cargo.toml uses `gpui-pre = 0.3.10`, matching `gpui-pre-platform = 0.3.10` and gpui-kit v0.8.1. OpenLogi's desktop, overlay and agent share the locale catalog; test all three. Reports in the upstream Zed project indicate possible bidirectional and Persian shaping limitations (not proof that the pinned OpenLogi build has the same behavior):

- https://github.com/zed-industries/zed/issues/49667
- https://github.com/zed-industries/zed/issues/31102
- https://github.com/zed-industries/zed/discussions/55764

Do not reverse Persian strings or convert the catalog to presentation-form characters: preserve logical Unicode text for selection, search, interpolation and translation maintenance. Determine whether the exact GPUI backend handles shaping and bidi before deciding whether an upstream framework change is required. Layout mirroring and text shaping are separate concerns.

### Focused visual smoke cases

| Surface | Example | Expected result |
| --- | --- | --- |
| Language selector | فارسی | Joined letters, correct direction, selectable entry |
| Device name | دستگاه MX Master 4 متصل است | Persian reads RTL; model stays LTR |
| Text editing | تنظیمات صفحه‌کلید | ZWNJ respected; caret, selection and deletion work |
| Interpolation | باتری: 75٪ | Value and percentage symbol remain associated |
| Settings | نرخ گزارش‌دهی: 125 Hz | Correct ordering of technical value and unit |
| Error message | حذف MX Keys S ناموفق بود | No broken joining or reordered model name |
| Physical layout | کلیک چپ / کلیک راست | Labels correspond to actual physical controls |
| Tray and overlay | Caps Lock روشن | Mixed-script rendering remains readable |

Use the existing mock agent and component gallery for repeatable UI review; see docs/DEVELOPMENT.md and crates/openlogi-desktop/AGENTS.md. Do not claim hardware validation from a mock run.
