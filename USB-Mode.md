# USB Mode

The radio's USB port can serve **two different purposes**, and you can switch between them right from the front panel:

- **CAT mode** — the USB port acts as a **rig‑control (CAT) interface**, so an external computer can read and set your frequency, mode, and PTT for logging and digital software.
- **Mouse/Keyboard mode** — the USB port acts as a **keyboard/mouse input**, so you can plug in (or act as) input devices for the Pi.

Open it with **Menu → USB**.

---

## Switching modes

1. **Menu → USB** (shown on the button as **USB_Mode**).
2. Each tap **toggles** between the two modes.
3. The button shows the **current mode** — **CAT** or **MOUSE** — so you can see which one is active at a glance.

That's it — the switch takes effect immediately.

---

## When to use CAT mode

Choose **CAT** when you want an **external computer** to control the radio:

- Running a **logging program** that reads your frequency and mode.
- Running **WSJT‑X, JS8Call, FlDigi**, or similar on a laptop/PC connected to the radio.
- Any software that expects a hamlib/rig‑control connection.

In CAT mode, point your software at the radio as a hamlib‑compatible rig. The radio's built‑in CAT server handles frequency, mode, and PTT.

> If you'd rather run digital software **on the Pi itself** instead of an external computer, you don't need CAT mode — use the Pi desktop via [VNC](VNC-and-Remote-Desktop). CAT mode is specifically for an *external* computer over USB.

---

## When to use Mouse/Keyboard mode

Choose **MOUSE** (Mouse/Keyboard mode) when you want the USB port to handle **input devices** — for example, using a keyboard/mouse with the Pi's desktop environment.

---

## How it works (briefly)

Behind the scenes, the front‑panel button asks the Pi to run its USB‑mode helper, which reconfigures the port and reports back the new mode. The button then updates to show **CAT** or **MOUSE**. Because the radio remembers and displays the active mode, you always know which role the USB port is currently playing.

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| Button doesn't change mode | Make sure your Pi software and panel firmware are current — USB‑mode control is a newer feature. See [Upgrading](Upgrading-the-Software). |
| External software can't see the radio | Confirm the button reads **CAT**, check your USB cable, and point your software at the correct port as a hamlib device. |
| Keyboard/mouse not working | Confirm the button reads **MOUSE**. |

---

**Related:** [Voice & Digital Modes »](Voice-and-Digital-Modes) · [VNC & Remote Desktop »](VNC-and-Remote-Desktop)
