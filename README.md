<div align="center">

# ✨ Taskbar Auto-Hide (Hover Only)

**A lightweight, zero-reflow Windhawk Mod that smoothly auto-hides the Windows taskbar when your cursor isn't hovering over it.**

<p>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10/11" />
  <img src="https://img.shields.io/badge/Windhawk-Mod-6366F1?style=for-the-badge" alt="Windhawk Mod" />
  <img src="https://img.shields.io/badge/Version-1.0.3-10B981?style=for-the-badge" alt="Version 1.0.3" />
  <img src="https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge" alt="MIT License" />
</p>

</div>

---

## ✨ Key Features

- **⚡ Instant Hide on Empty Desktop:** Move your cursor off the taskbar on the desktop and it hides immediately — no extra click required.
- **🛡️ Cloaked-Window Aware Flyout Guard:** Uses `DWMWA_CLOAKED` detection so hidden Windows 11 Start/Search hosts never falsely lock the taskbar open.
- **🖥️ Per-Monitor Independent Auto-Hide:** Reveals the taskbar only on the active monitor (supports Bottom, Top, Left, and Right taskbars).
- **🎮 Fullscreen Detection:** Prevents accidental edge-trigger reveals in fullscreen games and videos.
- **🧊 Native DWM When Visible:** Strips temporary `WS_EX_LAYERED` at 100% visibility to preserve Windows 11 Acrylic/Mica and Floating Dock styling.
- **🚀 Ultra-Low CPU (~0% Idle):** Per-tick foreground caching and throttled geometry checks.

---

## ⚙️ Configuration

| Setting | Default | Description |
|:---|:---|:---|
| `hideDelayMs` | `450` | Delay before hiding after cursor leaves the taskbar |
| `instantHideOnDesktop` | `true` | Hide immediately (0ms, no click needed) on empty desktop |
| `showDelayMs` | `40` | Edge-touch delay to prevent accidental triggers |
| `triggerEdgePx` | `4` | Screen edge trigger thickness (pixels) |
| `hoverPaddingPx` | `8` | Extra hover margin around the taskbar (pixels) |
| `animationMode` | `slideFade` | `slideFade`, `slide`, `fade`, or `instant` |
| `animationDurationMs` | `180` | Slide/fade animation duration (ms) |
| `multiMonitorPerScreen` | `true` | Reveal taskbar only on the active monitor |
| `keepVisibleOnFlyout` | `true` | Keep visible when system menus/flyouts are open |
| `disableInFullscreen` | `true` | Suppress edge-trigger reveal in fullscreen apps/games |
| `pollIntervalMs` | `50` | Idle mouse polling interval (ms) |

## 📄 License

Distributed under the **MIT License**. See [LICENSE](LICENSE) for more information.
