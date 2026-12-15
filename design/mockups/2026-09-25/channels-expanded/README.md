# Wii Channels: expanded direction

Three concept images generated with built-in imagegen: desktop multitasking, Files, and Sound settings. See prompts.md for the exact prompts and reference. These are design studies, not implemented screens.

## Shared design rules

- Pearl-white surfaces, ice-blue selection fills, slate text, colorful app icons.
- Central Home button returns to Channels without closing running apps.
- Running applications appear as labeled tabs in the bottom shelf.
- Shared rounded buttons, title bars, navigation rows and dialog treatments.
- Distinguish selection from focus: pale fill for selected sidebar category; strong blue outline only on the currently focused control or active window.
- Default to maximized apps on the Wii's 640x480 display. Windowed layout is an optional mode to validate with real content.
- Design at native resolution before implementation; the generated high-resolution screens do not prove readability or fit at 640x480.
- Render decorative gradients and shadows from small cached assets where practical; avoid continuous glow animation and live blur. Measure actual memory and redraw costs.

## Refinements before implementation

- Desktop concept repeats the clock; keep only the bottom shelf clock.
- Sound concept outlines both category and Done; apply the selection/focus distinction above.
- Offer a compact list view in Files for larger folders.
- Keep functional content ahead of oversized decorative headers when adapting to native resolution.

Next design step: a native-resolution interactive prototype validating launcher, maximized app layout, focus navigation, and Home/app switching.
