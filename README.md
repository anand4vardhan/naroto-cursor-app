# Naruto Tailed Beast Mode — Windows Desktop Overlay (Option 1)

A lightweight native Windows system-tray overlay (`NarutoCursorOverlay.exe`) compiled with built-in `.NET Framework 4.x` (`csc.exe`, zero external installs). It floats click-through above every Windows app and desktop window using `UpdateLayeredWindow` and a global `WH_MOUSE_LL` mouse/wheel hook.

## Run

1. Double-click [`NarutoCursorOverlay.exe`](NarutoCursorOverlay.exe) (or [`Launch-Naruto-Desktop.bat`](Launch-Naruto-Desktop.bat)) to open the **Naruto Tailed Beast Mode — Desktop Cursor Hub**.
2. In the Control Hub you can:
   - Adjust cursor size smoothly from **Small to Big** (`28 px` to `84 px` slider, plus `Small 32`, `Med 48`, `Big 64`, `Giant 80` presets)
   - Switch forms (`Kurama KCM2`, `Sage-Kurama`, `Stealth Mode`)
   - Review all cursor/scroll actions and test them in the built-in Quick Test strip
   - Click **Hide to Tray** (or close `X`) to keep Naruto running in the background while you work
3. Global shortcuts & tray controls:
   - **Alt + N**: Pause / Resume cursor overlay
   - **Ctrl + Alt + Q**: End / exit the process completely
   - **Double-click tray icon**: Re-open the Control Hub

## Actions Across Every Windows App

| Trigger | Behavior |
| :--- | :--- |
| Idle | Gentle floating bob + auto-sleeping render timer (0% CPU when still) |
| Fast Move | Shunshin lean + golden chakra sparks & afterimages |
| Link / Text Cursor | Detects Windows `IDC_HAND` (ready Rasengan + lock-on seal) and `IDC_IBEAM` (dims gently for readability) |
| Left Click | Cyan **Rasengan Strike** shockwave + forward lunge |
| Double Click | Twin golden **Shadow Clones** + spinning **Rasenshuriken** |
| Right Click | **Kurama Crimson Seal Roar** + guard recoil |
| Left Hold (&gt;0.5s) | Charges **Bijudama (Tailed Beast Bomb)** explosion |
| Drag | Stretching golden **Kurama Chakra Arm** tether |
| Scroll Wheel | **Kurama Dive** / **Chakra Ascent** + **1–9 blazing Kurama tails** |

## Rebuild from Source

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```
