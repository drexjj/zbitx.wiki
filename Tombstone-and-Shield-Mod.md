# Tombstone and Shield Modification (zBitx v1)

## Overview

The **“tombstone and shield” modification** is a hardware improvement for the original zBitx v1 designed to reduce spurious emissions, digital noise coupling, and unwanted mixing artifacts.

This modification focuses on two key improvements:

- **Tombstoning sensitive components** to reduce PCB coupling and stray capacitance  
- **Adding RF shielding** to isolate noisy digital and oscillator sections from the analog RF chain  


**See photos at the bottom of this page**

---

## Why This Mod Is Needed

The zBitx v1 design places high-speed digital circuitry (Raspberry Pi, Si5351 clock generator, display) in close proximity to sensitive RF stages.

This can lead to:

- Spurs caused by Si5351 mixing artifacts  
- Broadband noise from digital switching  
- Coupling into the IF and RF paths  
- Degraded spectral purity at lower output power  

The tombstone + shielding approach helps mitigate these issues by reducing parasitic coupling paths and containing radiated noise.

---

## What “Tombstoning” Means

“Tombstoning” is a technique where a component is mounted vertically (on end) instead of flat on the PCB.

### Purpose

- Reduce capacitive coupling to the PCB ground plane  
- Minimize unwanted RF paths  
- Improve isolation in sensitive nodes  

---

## What “Shielding” Means

Shielding involves adding conductive barriers (typically grounded metal) around noise sources or sensitive RF sections.

---

## Required Tools & Materials

- Fine-tip soldering iron  
- Tweezers and magnification  
- Small gauge wire (short jumpers)  
- Kapton tape for electrical insulation
- Copper tape or thin copper/brass sheet  

---

## Step-by-Step Modification

### 1. Tombstone R70

- Locate **R70** near the Si5351 section  
- Desolder resistor R70  
- Mount the resistor vertically (“tombstone”)  
- Solder it to the pad **closest to the Si5351**

---

### 2. Replace and Tombstone C33

- Remove the existing **C33**  
- Replace it with a **10pF 0805 capacitor**  
- Mount the capacitor vertically (“tombstone”)  
- Ensure it is positioned on the pad **closest to the Si5351**

---

### 3. Jumper the Open Leads

- Take a short piece of wire  
- Connect the **free (lifted) leads of R70 and C33 together**

**Important:**
- Keep this connection **as short as possible**
- Avoid long leads that could act as antennas

---

### 4. Grounding the Abandoned Trace at C33

- Take a short piece of wire or use a solder bridge 
- Connect the **open pad of C33 and R41 (closest to the C33 pad) together creating a bridge**

**Important:**
- Keep this connection **as short as possible**
- The pad that is no longer used by C33 and is now grounded to the closest side of R41.
- This provides an additional 1 to 2 DB spur reduction

---

### 5. Add the “Dog House” Shield

- Fabricate a small **U-shaped copper shield**
- Cover the shielding material with Kapton tape
- Position it over the **three nearby coils (inductors)**
- The shield should resemble a small “dog house” covering the components

#### Shielding Guidelines:

- Do **not** let the shield touch component leads  
- Keep a small air gap above components  
- Ensure the shield fully covers the coil area from the sides and top  

---

### 5. Ground the Shield

- Solder the shield to the capacitors **C52, C56, C58, C60, and C63** near the coils
- Do not solder the cystal filters!
- This provides a stable ground point and secures the shield in place

**Important:**
- Carefully inspect your work for unwanted solder bridges
- Check with a multimeter in continuity mode
- Avoid floating shields

---

## Expected Results

After performing the mod, users typically observe:

- Reduced spur levels  
- Cleaner transmitted spectrum  
- Improved performance at lower output power  
- Reduced digital noise coupling  

---

## Additional Notes

- This modification is specific to **zBitx v1 hardware**
- Clip the display leads to ensure that they do not come in contact with the dog house shield.
- zBitx v2 hardware improves isolation and does not require this mod  
- Results may vary depending on build quality and layout tolerances  

---

## Photos

![v1board](zv1board.jpg)
![solderbridge](zsolderbridge.png)
![soldershield](zsoldershield.png)
![shield](zshield.jpg)
![tombstone](ztombstone.jpg)

---

## References

- https://groups.io/g/BITX20/message/125435  
- https://groups.io/g/BITX20/message/121775

---

## Disclaimer

This modification requires fine soldering and RF awareness. Perform at your own risk. Improper implementation can degrade performance or damage the board.