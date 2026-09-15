# Release Notes

This page summarizes what changed in each release of the **Pi software**, and — importantly — the **minimum front‑panel firmware** each one needs. Always keep the two in sync when you [upgrade](Upgrading-the-Software).

> **How to read this:** The version number (e.g. `v5.09`) is the **Pi application**. The "requires front panel firmware" line is the **minimum `.uf2`** you need flashed to the Pico for that release to work correctly. Your current versions are shown under **Menu → SETUP**.

---

## v5.09
- Fixed broken WiFi controls on the front panel.
- Added a BFO shutdown sequence at the end of the CW key‑down.
- Fixed the RR73 sequence in FT8.
- **Requires front‑panel firmware v5.11f or higher.**

## v5.08
- Added panel and software version display to the front panel (Menu → SETUP).
- **Requires front‑panel firmware v5.11f or higher.**

## v5.07
- Added **WiFi control** — scan, connect, and disconnect from WiFi networks on the front panel.
- Added **USB mode control** — switch the USB port between CAT control and keyboard/mouse control.
- Changed the **Apps button to VNC**, so it launches the web VNC desktop directly.
- Multiple tweaks and bug fixes.
- **Requires front‑panel firmware v5.07f.**

## v5.05
- First public release. Multiple fixes and changes to improve CW, the interfaces, and more.
- **Requires panel firmware v5.05z.**

## v5.02
- Fixed the SWR/PWR and battery voltage display for the GTK interface.
- **Requires front‑panel firmware v1.10.**

## v5.01
- Fixed the logbook open command for the web interface.
- Fixed the tune toggle function in the web interface.

## v5.0
- Modernized the web browser interface for a cleaner, more user‑friendly experience — added drag tuning, DX spot indicators, an updated grid map, and more.
- Added **remote TX from the web browser** — use your smartphone, tablet, or laptop microphone for voice modes.
- Added a web interface to view and control third‑party apps (WSJT‑X, JS8Call, FlDigi, etc.).
- Added the **WFCALL** feature, which transmitted your callsign into the waterfall. *(Note: WFCALL was removed in later builds on some hardware — check your version.)*
- Fixed delays between characters and words when using macros for CW.

---

## Version compatibility quick‑reference

| Pi software | Minimum panel firmware |
|---|---|
| v5.08 – v5.09 | **5.11f** |
| v5.07 | **5.07f** |
| v5.05 | **5.05z** |
| v5.02 | **1.10** |

If your panel firmware is older than the minimum for your Pi software, [flash a newer `.uf2`](Installation-and-Flashing#part-2--the-front-panel-firmware-the-uf2).

---

*For the authoritative, most current list, always check the project's `release_notes.md` and the Releases pages of both repositories.*

---

**Related:** [Upgrading the Software »](Upgrading-the-Software) · [Installation & Flashing »](Installation-and-Flashing)
