# UI scale defaults to 60% on Linux

RGate's chrome layout was sized for desktop macOS, and GPUI offers no built-in
application zoom: `gpui-component` derives widget sizes from `theme.font_size`
(via the window `rem_size`) while RGate's own dimensions are hardcoded `px`
values. On Linux the interface therefore felt oversized. We introduced a global
`UI_SCALE` factor in `crates/rgate-ui/src/theme.rs` applied to both
`theme.font_size` and RGate's chrome dimensions (`ui_px`/`ui_units`), set to
`0.6` on Linux and `1.0` elsewhere so macOS is unchanged. The schematic canvas
keeps its own zoom and is not affected. No user-facing preference exists yet:
the View menu entry and persisted slider dialog are deferred until the default
is evaluated, at which point the constant can become a runtime preference.

## Consequences

- Any new chrome dimension must use `ui_px`/`ui_units` to follow the scale;
  canvas drawing code keeps raw `px`.
- Integrated editors (waveform, scope, VGA dialog, source editor) scale through
  the same factor, including their persisted sizes expressed in design units
  (converted with `UI_SCALE` at the layout boundary).
- Moving to an adjustable scale later means replacing the constant with a value
  stored in `Preferences`; call sites already funnel through the helpers.
