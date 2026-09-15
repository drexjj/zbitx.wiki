# Installation & Flashing

This page covers getting the software onto a fresh radio. There are two parts:

1. **The Pi software** — installed on the Raspberry Pi Zero 2 W (either from a ready‑made SD‑card image, or by cloning and building).
2. **The front‑panel firmware** — a `.uf2` file flashed onto the Pi Pico that runs the touchscreen.

> **Already running the software and just want a newer version?** See [Upgrading the Software](Upgrading-the-Software) instead — it's simpler.

---

## Before you begin — back up your data!

If you have *any* existing setup on the radio, **back it up first.** Your logbook, hardware calibration, and user settings all live in the `sbitx/data` folder, and your macros live in `sbitx/web`.

Open a terminal on the Pi and run:

```console
cd $HOME && mv sbitx sbitx_orig
```

This renames your current install to `sbitx_orig` so nothing is lost. You'll restore from it after installing (see the end of this page).

---

## Part 1 — The Pi software

You have two options.

### Option A — Flash the ready‑made SD‑card image (easiest)

A preconfigured Raspberry Pi image is provided in the project's **Releases** section. It targets a **32 GB SD card or USB drive** and comes with the zBitx software plus other useful ham tools already installed.

1. Download the latest image from the project **Releases** page.
2. Write it to a 32 GB card using **Raspberry Pi Imager** or **Balena Etcher**.
3. Insert the card into the Pi and power up.

This is the recommended path for most operators — everything is set up for you.

### Option B — Clone and build from source

If you're starting from an existing Raspberry Pi OS install (the **32‑bit "Bookworm"** image), you can install the software directly:

```console
cd $HOME && git clone https://github.com/drexjj/zbitx && mv zbitx sbitx
cd $HOME/sbitx
make
```

The build produces the `zbitx` application in the `sbitx` folder. The first build also creates the logbook database if it doesn't exist.

> This build targets the **32‑bit** Raspberry Pi OS. Make sure you're on the 32‑bit image, not 64‑bit.

---

## Part 2 — The front‑panel firmware (the `.uf2`)

The touchscreen is run by the Pi Pico, which needs its own firmware. You can either download the prebuilt file or build it yourself.

### Download the prebuilt UF2 (easiest)

The compiled `.uf2` is published in the front‑panel repository's **`build`** folder and in its **Releases**. Download the version that matches (or exceeds) what your Pi software requires.

### Flash the UF2 to the Pico

Flashing an RP2040 is a drag‑and‑drop operation — no special tools:

1. **Enter bootloader mode.** With the Pico powered off, hold its **BOOTSEL** button while connecting it to a computer via USB (or while powering it up). It will appear as a **USB drive** named `RPI-RP2`.
2. **Copy the file.** Drag the `.uf2` file onto that drive.
3. The Pico reboots automatically and starts running the new firmware. The drive disappears — that's normal and means it worked.

> The exact button/connector location depends on how your zBitx exposes the Pico. Consult your hardware documentation if you're unsure how to reach BOOTSEL.

### Build the UF2 yourself (optional)

If you want to compile the firmware, the front‑panel repository documents the full process using `arduino-cli`:

```console
# Install arduino-cli
curl -fsSL https://raw.githubusercontent.com/arduino/arduino-cli/master/install.sh | sh
sudo mv bin/arduino-cli /usr/local/bin/

# Add the RP2040 board support
arduino-cli config init
arduino-cli config add board_manager.additional_urls \
  https://github.com/earlephilhower/arduino-pico/releases/download/global/package_rp2040_index.json
arduino-cli core update-index
arduino-cli core install rp2040:rp2040

# Install the display library
arduino-cli lib install "TFT_eSPI"
arduino-cli lib install "Adafruit GFX Library"

# Clone and build
git clone https://github.com/drexjj/zbitxfrontpanel
```

Follow the repository's `README` and `build.sh` for the compile and export‑to‑UF2 steps.

---

## Part 3 — Match the versions

After installing both parts, confirm they're compatible:

1. Power up the radio.
2. On the front panel, open **Menu → SETUP**.
3. Read the two version lines:
   - **Panel version** — the front‑panel firmware (e.g. `5.11f`)
   - **Software version** — the Pi application (e.g. `zbitx v5.09s`)
4. Check the project's release notes (`release_notes.md` in the repository): each Pi release lists the minimum panel firmware it needs.

If the panel version is older than required, re‑flash the Pico with a newer `.uf2`.

---

## Part 4 — Restore your backup (if you made one)

If you backed up an existing install in the first step, bring your logbook, calibration, settings, and macros back:

```console
cd $HOME && cp -r sbitx_orig/web/*.mc sbitx/web/ && cp -r sbitx_orig/data/* sbitx/data/
```

Restart the software afterward so it picks up your restored settings.

---

## First‑time checklist

Once everything is installed:

- [ ] Both version numbers show up under **Menu → SETUP** and are compatible
- [ ] Set your **callsign** and **grid** (Menu → SETUP) — see [Setup Menu](Front-Panel-Setup-Menu)
- [ ] Connect to **WiFi** so you can use the web interface and time sync — see [WiFi Setup](WiFi-Setup)
- [ ] Connect an **antenna or dummy load** before your first transmit
- [ ] Do a quick **receive test** on a busy band (40 m in the evening is reliable)

---

**Next:** [Front Panel Operation »](Front-Panel-Operation)
