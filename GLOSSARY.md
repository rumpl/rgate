# RGate

Circuit editor and simulator: chrome around a schematic canvas.

## Language

**Chrome**:
The application interface around the schematic: menus, toolbars, sidebars,
status bar, dialogs and integrated editors.
_Avoid_: UI (when distinguishing from the canvas)

**Canvas**:
The schematic drawing surface, with its own viewport zoom and pan.
_Avoid_: View (reserved for the View menu)

**UI scale**:
The factor applied to chrome geometry and fonts, independent of the canvas
viewport zoom.
_Avoid_: Zoom (for chrome sizing)
