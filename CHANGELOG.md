# Changelog

## [1.0.2] - 2026-12-17
### Fixed
- **Mouse-down false positive:** Removed global `VK_LBUTTON`/`VK_RBUTTON` monitor lock that caused the taskbar to stay visible when dragging windows, selecting text, or gaming.
- **Synchronous restore on unload:** Removed `SWP_ASYNCWINDOWPOS` from `RestoreTaskbar()` and added `RedrawWindow()` to prevent dropped/out-of-order restoration when Explorer exits.
- **Monitor resolution / DPI drift:** Automatically detects monitor rect changes even while hidden and re-anchors `baseRect` safely inside the new display bounds.
- **Win32 exclusive RECT bounds:** Fixed off-by-one boundary checks in `IsPointInPaddedRect` and `IsPointOnTriggerEdge` for multi-monitor setups.
- **Live settings reload:** Added atomic `g_settingsVersion` so changing animation modes takes effect immediately without waiting for the next hover cycle.

### Improved
- **Native DWM when visible:** Strips temporary `WS_EX_LAYERED` when `hideProgress == 0.0f` to preserve Windows 11 Acrylic/Mica backdrop quality.
- **Fullscreen detection (`disableInFullscreen`):** New setting (enabled by default) that suppresses accidental edge-trigger reveals while playing fullscreen games or watching fullscreen videos.

## [1.0.1] - 2026-12-17
### Fixed
- Fixed an issue where the taskbar stayed visible after moving the cursor away if `Shell_TrayWnd` remained the foreground window.
- Added `#include <climits>` for `INT_MIN` compatibility.

## [1.0.0] - 2026-12-16
### Added
- Initial release with Per-Monitor auto-hide, Zero Reflow, Smart Flyout Guard, and 4 animation modes (`slideFade`, `slide`, `fade`, `instant`).
