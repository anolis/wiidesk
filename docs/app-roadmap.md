# WiiDesk application roadmap

This records the core suite agreed in the development conversation. Keep it
updated as features are implemented and verified. An app appearing in the
launcher does not by itself mean its planned feature set is complete.

## Current priority

Build a **640×480 interactive prototype of the selected Wii Channels design**.
Validate the launcher, maximized app layout, focus navigation, and Home/app
switching before changing the production desktop. The visual direction is
selected; the mockups are not implemented UI.

Physical audio now works through the HDMI adapter: the user confirmed clean output at 10% test volume,
correct left/right channels, and clean pause/resume. Five muted playback runs
under combined CPU/storage load also passed without reported underruns; see
[audio verification and limits](audio-player.md). Cold-boot module autoload
and a refreshed OS image with the apps, dependencies, and audio changes remain
pending. Pointer/window responsiveness remains a hardware acceptance criterion
for the new UI.

## Wii Channels design roadmap

Direction recorded December 15, 2026, from the September concept work.

The selected [Wii Channels home concept](../design/mockups/2026-09-25/01-wii-channels.png)
uses pearl-white surfaces, ice-blue accents, slate text, colorful app icons,
and large rounded controls. The red desktop and dark concepts are retained
as explorations, not the selected direction. Expanded concepts cover
[desktop multitasking](../design/mockups/2026-09-25/channels-expanded/01-desktop.png),
[Files](../design/mockups/2026-09-25/channels-expanded/02-files.png), and
[Sound settings](../design/mockups/2026-09-25/channels-expanded/03-settings.png).
See the [shared design rules and refinements](../design/mockups/2026-09-25/channels-expanded/README.md).

| Milestone | Scope and acceptance | Status |
| --- | --- | --- |
| Visual direction | Select the Channels look and extend it across app windows and settings | Selected; concept images saved |
| Native-resolution prototype | Exercise launcher → app → Home → running app at 640×480; check readable text, clipping, mouse and keyboard/controller focus navigation | Next; not implemented |
| Shared controls and shell | Reusable buttons, title bars, navigation rows, dialogs and focus states; central Home returns to Channels without closing apps; labeled running-app tabs | Planned |
| Core app adaptation | Apply shared controls to Files, Editor, Music and Settings first, then the rest of the suite; preserve existing functionality and error handling | Planned |
| Hardware acceptance | Verify PowerPC builds, input responsiveness, redraw cost and memory use on the Wii; repeat relevant app/session tests and audio playback during UI activity | Pending implementation |
| Release integration | Verify audio autoload after cold boot, refresh the OS image, and test login, launcher, app switching, lock/unlock and logout on the resulting image | Pending |

Default to maximized applications at 640×480; keep windowed multitasking
optional. Use pale fills for selected categories and a distinct blue outline
for current focus. Keep one clock in the system shelf. Include a compact Files
list view for larger folders. Validate actual native-resolution layouts rather
than treating high-resolution concept images as proof of usability.

Prefer small cached decorative assets and bounded redraws; avoid live blur and
continuous glow animation. Measure memory and rendering costs on hardware
before accepting the visual treatment. Settings mockups depict proposed
controls, not evidence that a system mixer or speaker-test UI exists today.

| App | Planned initial scope | Status |
| --- | --- | --- |
| Text Editor | Open/save dialogs, plain-text editing, search, undo, selection, clipboard, and configuration editing | Implemented and host-tested for bounded ASCII text; hardware file/control tests and startup/display verified |
| File Manager | Extend Files with copy, move, rename, new folders, and recoverable trash | Implemented and host-tested for regular-file copy, same-filesystem moves, and last-trash restore; hardware file/control tests and startup verified |
| Process Manager | Per-process CPU/memory, refresh, selection, and deliberate termination of stuck applications | Implemented and host-tested, including confirmed termination of a disposable process; hardware startup/display verified |
| Network Settings | Connection status, IP/DNS details, connectivity checks, and connection configuration | Host-tested including profile rollback/cancellation; hardware status and local TCP check passed; real Wi-Fi profile switching remains unverified |
| Image Viewer | Browse pictures, fit-to-screen, zoom, and bounded image decoding | Implemented for PNG/JPEG with fit, zoom/pan, bounded folder navigation and cancellable decoding; host/16-bit and Wii GUI checks passed; installed, launcher updates on next login; see [limits and evidence](image-viewer.md) |
| Log Viewer | Follow logs, filter messages, pause, and search | Host-tested for bounded regular ASCII logs, pause, rotation/truncation and filtering; hardware open/filter/append/rotation passed |
| Archive Manager | List and extract archives, with progress and cancellation | Implemented for ZIP/tar with bounded streaming, private output folders and incomplete markers; host/16-bit and Wii extraction/cancellation checks passed; installed, launcher updates on next login; see [rules and evidence](archive-manager.md) |
| Calculator | Basic arithmetic, scientific functions, and history | Host and hardware tests passed for evaluation, errors and history; radians, bounded parser and 64-entry in-memory history |
| Package Installer | Inspect/install transferred `.deb` bundles using `dpkg`; resolve/download dependencies on the host | Implemented with bounded snapshots, metadata review, sudo terminal and verified dpkg results; host/16-bit checks and Wii installation passed; see [limits and verification](package-installer.md) |
| Audio Player | Local playback, playlists, and simple controls | Implemented for bounded WAV/MP3 and local M3U playlists; host and Wii controls passed; user confirmed clean audible output and channel routing; five muted combined-load runs passed; cold-boot autoload and OS-image integration remain pending; see [verification and limits](audio-player.md) |

## Existing desktop components

- WiiDesk X11 window manager and application launcher: implemented; continue
  compatibility testing as the suite grows.
- Terminal: uses xterm in the X11 session.
- System: live CPU, memory/swap, uptime, network counters, and graphics presence.
- Settings: persistent desktop background/accent colors.
- Session: XDM login, XSecureLock lock/unlock, polite/cancellable logout and
  separately confirmed force logout, configurable idle locking, and supervised
  X11 boot with native fallback; see [X11 sessions](x11-sessions.md).
- Native DRM desktop and greeter: retained as the boot fallback.
- Suspend/hibernate: unavailable in the current kernel; separate resume work.

## Constraints and completion criteria

- Keep the Wii's memory and CPU limits central: bounded data, no required large
  GUI toolkit, and suspend periodic refresh when apps are hidden.
- Run apps as the session user. Privileged operations need a narrow, explicit
  mechanism when those features are designed.
- Never run APT on the Wii, including simulations. Resolve/download packages on
  the host, transfer `.deb` files, and use `dpkg` on the Wii.
- File editing and operations must report errors, avoid silent data loss, and
  preserve a recovery path where practical.
- Test new app behavior directly in an isolated host X session, then verify
  PowerPC builds and the relevant behavior on hardware.
- Mark features complete only after implementation and appropriate verification;
  record remaining limits in [the X11 documentation](x11.md).

The ordering after the first three apps is intentionally open. The table is the
planned suite, not a promise to implement every app in one development pass.
