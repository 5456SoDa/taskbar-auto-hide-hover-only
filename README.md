<div align="center">

# ✨ Taskbar Auto-Hide (Hover Only)

**A lightweight, zero-reflow Windhawk Mod that smoothly auto-hides the Windows taskbar when your cursor isn't hovering over it.**

<p>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10/11" />
  <img src="https://img.shields.io/badge/Windhawk-Mod-6366F1?style=for-the-badge" alt="Windhawk Mod" />
  <img src="https://img.shields.io/badge/Version-1.0.1-10B981?style=for-the-badge" alt="Version 1.0.1" />
  <img src="https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge" alt="MIT License" />
</p>

</div>

---

## 🎯 Why This Mod?

Windows' built-in taskbar auto-hide often causes **window reflow/jitter**, breaks **Floating Dock** themes (like *Windows 11 Taskbar Styler*), and hides unexpectedly while using system menus.

**Taskbar Auto-Hide (Hover Only)** solves all of these using pure Win32 APIs — no fragile XAML hooks that break after Windows Updates.

| Feature | Windows Built-in Auto-Hide | Taskbar Auto-Hide (Hover Only) |
|:---|:---|:---|
| Window Reflow / Jitter | Causes window resize flicker | **Zero Reflow** (windows never move) |
| Floating Dock / Taskbar Styler | Often misaligned or clipped | **100% Compatible** |
| Multi-Monitor Control | All monitors or inconsistent | **Per-Monitor Independent Hover** |
| Animation Styles | Fixed slide only | **4 Modes** (`slideFade`, `slide`, `fade`, `instant`) |
| Idle CPU Usage | System shell managed | **~0% CPU** (adaptive 50ms idle polling) |

---

## ✨ Key Features

- **🖥️ Per-Monitor Independent Auto-Hide:** Hovering on Monitor 2 only reveals the taskbar on Monitor 2 (supports Bottom, Top, Left, and Right taskbars).
- **🛡️ Smart Flyout Guard:** Automatically keeps the taskbar visible when **Start Menu, Search, Quick Settings, Notification Center, System Tray Overflow, Context Menus**, or **drag-and-drop** are active.
- **🎞️ 4 Smooth Animation Modes:**
  - `slideFade` *(Recommended)* — Smooth ease-out cubic slide + opacity fade
  - `slide` — Classic smooth slide
  - `fade` — Opacity fade with automatic click-through when hidden
  - `instant` — Instant toggle for lowest resource usage
- **♻️ Safe 100% Restoration:** Automatically restores taskbar position, opacity, and window styles when disabled or uninstalled.

---

## 🚀 Installation

1. Install **[Windhawk](https://windhawk.net/)**.
2. Disable Windows built-in auto-hide to prevent conflicts:
   > `Settings` → `Personalization` → `Taskbar` → `Taskbar behaviors` → Uncheck **Automatically hide the taskbar**
3. Open Windhawk and click **Create a new mod** (bottom-right).
4. Copy the full source code from [`mods/taskbar-auto-hide-hover-only.wh.cpp`](mods/taskbar-auto-hide-hover-only.wh.cpp) and paste it into the editor.
5. Click **Compile Mod** → **Exit Editing Mode** → Enable the mod.

---

## ⚙️ Configuration

Customize everything directly inside Windhawk's **Settings** tab:

| Setting | Default | Recommended | Description |
|:---|:---|:---|:---|
| `hideDelayMs` | `450` | `300–600` | Delay before hiding after cursor leaves the taskbar |
| `showDelayMs` | `40` | `0–80` | Edge-touch delay to prevent accidental triggers |
| `triggerEdgePx` | `4` | `3–6` | Screen edge trigger thickness (pixels) |
| `hoverPaddingPx` | `8` | `6–12` | Extra hover margin around the taskbar (pixels) |
| `animationMode` | `slideFade` | `slideFade` | `slideFade`, `slide`, `fade`, or `instant` |
| `animationDurationMs` | `180` | `140–220` | Slide/fade animation duration (ms) |
| `multiMonitorPerScreen` | `true` | `true` | Reveal taskbar only on the active monitor |
| `keepVisibleOnFlyout` | `true` | `true` | Keep visible when system menus/flyouts are open |
| `pollIntervalMs` | `50` | `40–60` | Idle mouse polling interval (ms) |

---

## 📝 Changelog

See [CHANGELOG.md](CHANGELOG.md) for full version history.

## 📄 License

Distributed under the **MIT License**. See [LICENSE](LICENSE) for more information.
