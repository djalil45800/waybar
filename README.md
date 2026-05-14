# Waybar Configuration

Tokyo Night styled status bar for Sway.

## Layout

```
Left:    Workspaces | Mode
Center:  Clock
Right:   Idle Inhibitor | Network | Bluetooth | Audio | Tray | Power
```

## Modules

| Module | Description | Interaction |
|---|---|---|
| `sway/workspaces` | 5 persistent workspaces, scroll disabled | — |
| `sway/mode` | Shows resize mode indicator | — |
| `clock` | 24h format (`%H:%M`), calendar on hover | — |
| `idle_inhibitor` | Toggle screen sleep | Click |
| `network` | WiFi/Ethernet status, SSID + signal on hover | Click → WiFi manager |
| `bluetooth` | BT status, connected device on hover | Click → Bluetooth manager |
| `pulseaudio` | Volume icon + levels, mute state | Click → volume mixer, scroll to adjust |
| `tray` | System tray, 14px icons | — |
| `custom/power` | Power off icon | Click → power menu |

## Styling

Tokyo Night palette throughout (matching Ghostty and Sway):

- **Bar:** transparent `#1a1b26` at 95%
- **Workspaces:** muted `#565f89`, focused/hover turns `#7aa2f7` with subtle highlight
- **Network:** `#7aa2f7` blue, `#f7768e` when disconnected
- **Bluetooth:** `#7aa2f7`, `#bb9af7` when connected, `#565f89` when disabled
- **Audio:** `#9ece6a` green, muted turns `#f7768e` with highlight
- **Idle inhibitor:** muted `#565f89`, `#e0af68` when activated
- **Power:** `#f7768e`, hover inverts to dark bg
- **Tooltips:** `#1f2335` bg, `#3b4261` border, `#c0caf5` label text
- **Font:** Iosevka Nerd Font 14px semibold
- **Height:** 34px, top layer, smooth transitions on hover
