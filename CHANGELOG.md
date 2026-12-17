# Changelog

## [1.0.3] - 2026-12-17
### Added
- **Instant Hide on Empty Desktop (`instantHideOnDesktop`):** Hides the taskbar immediately (`0ms` delay, no click required) as soon as the cursor leaves the taskbar while on the desktop.

### Fixed
- **Cloaked Windows 11 XAML/CoreWindow false lock:** Added `DwmGetWindowAttribute(DWMWA_CLOAKED)` and `IsWindowVisible` checks so invisible/cloaked Windows 11 Start/Search host windows never falsely keep the taskbar visible until clicked.

### Performance
- **Per-tick FrameContext caching:** `GetForegroundWindow`, `GetClassNameW`, `GetGUIThreadInfo`, and `GetWindowRect` are now queried once per poll tick instead of once per taskbar.
- **Throttled geometry checks:** Monitor/resolution/DPI geometry checks now run every `500ms` instead of every `50ms`, further reducing idle Win32 API overhead.

## [1.0.2] - 2026-12-17
### Fixed
- Removed global mouse-down lock that caused false reveals when dragging windows or gaming.
- Made `RestoreTaskbar()` synchronous with `RedrawWindow()` on mod unload.
- Added automatic monitor resolution/DPI drift recovery while hidden.
- Fixed Win32 exclusive `RECT` boundary checks and added live `g_settingsVersion` reload.
### Improved
- Strips temporary `WS_EX_LAYERED` when fully visible to preserve Windows 11 Acrylic/Mica.
- Added `disableInFullscreen` setting.

## [1.0.1] - 2026-12-17
### Fixed
- Fixed taskbar staying visible when `Shell_TrayWnd` remained the foreground window.
- Added `#include <climits>` for `INT_MIN` compatibility.

## [1.0.0] - 2026-12-16
### Added
- Initial release with Per-Monitor auto-hide, Zero Reflow, Smart Flyout Guard, and 4 animation modes.
