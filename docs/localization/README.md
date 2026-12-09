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
