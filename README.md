# Song → 3D Printable Record

A browser-based tool that turns an audio file into a **3D-printable vinyl-style record** (STL).

The audio waveform is encoded as a **spiral V-groove** cut into the top surface of a disc. The depth of the groove is modulated by the sound — the same idea used in classic experimental 3D-printed records (e.g. Amanda Ghassaei’s work).

Everything runs **locally in your browser**. No audio is uploaded anywhere.

---

## What you get

- A single HTML file (`song-to-record.html`)
- Interactive 3D preview (orbit / zoom)
- Binary STL download, units in millimetres

This is an **experimental** tool. Printed records are low-fidelity. Short clips at higher RPM (45 or 78) are the most realistic.

---

## How to use

1. Open `song-to-record.html` in a modern browser  
   (Chrome, Firefox, or Edge recommended).

2. **Load audio**  
   Drop a file or click to choose.  
   Supported: WAV, MP3, OGG, FLAC, M4A, and most other formats the browser can decode.  
   **Short clips work best** — aim for under 20–30 seconds.

3. Adjust parameters (optional)  
   - **Diameter** — overall disc size in mm  
   - **Center hole** — spindle hole diameter  
   - **Outer / inner groove radius** — where the spiral starts and ends  
   - **Thickness** — disc height  
   - **Groove pitch** — spacing between spiral turns (larger = fewer turns, clearer lands)  
   - **RPM** — used to map audio duration onto the spiral  
   - **Groove depth amplitude** — how deep the V-cut goes (higher = more visible)  
   - **Samples per revolution** — angular resolution of the spiral  
   - **Max duration** — how many seconds of audio to encode

4. Click **Generate record**  
   Wait a few seconds while the mesh is built.

5. Inspect the 3D preview  
   You should see a clear spiral of recessed grooves on the top surface.

6. Click **Download STL**  
   Import the file into your slicer (Bambu Studio, PrusaSlicer, Cura, etc.).

---

## Suggested starting settings

| Parameter              | Suggested value | Notes                                      |
|------------------------|-----------------|--------------------------------------------|
| Diameter               | 100–150 mm      | Fits most printers                         |
| Outer groove radius    | ~ diameter/2 − 5 mm | Leave a small outer rim                 |
| Inner groove radius    | 20–30 mm        | Leave room for a label area                |
| Thickness              | 2.0 mm          | Enough material under the groove           |
| Pitch                  | 1.4–1.8 mm      | Wider pitch = more visible land            |
| Amplitude              | 0.35–0.50 mm    | Deeper = easier to see / track             |
| RPM                    | 45 or 78        | More turns per second of audio             |
| Max duration           | 15–25 s         | Longer needs more radial space             |
| Samples per revolution | 360–480         | Higher = smoother groove                   |

---

## Printing tips

### FDM (filament)
- Layer height: **0.08–0.12 mm** (finer is better for the groove walls)
- Nozzle: 0.2 mm or 0.4 mm
- Print the disc **flat on the bed** (grooves facing up)
- Slow outer walls / top surfaces for cleaner geometry
- Cool thoroughly before removing from the bed

### Resin
- Much better at resolving the micro-geometry
- Use a high-resolution profile and orient for clean top surface

### Playback reality check
- These records are experimental.
- Expect hiss, limited frequency range, and “recognizable” rather than hi-fi.
- Higher RPM (45 / 78) and short clips give the best chance of audible results.
- A light tracking force and a robust stylus help.
- Some people use custom / 3D-printed turntables designed for these discs.

---

## How the encoding works

1. Audio is decoded and converted to mono.
2. Peak is normalized.
3. An Archimedean spiral is laid from the outer radius inward.
4. At each sample along the spiral, groove **depth** is set from the corresponding audio sample (vertical modulation).
5. A V-shaped cross-section is swept along the path.
6. Flat “land” fills the space between turns.
7. A solid base, outer rim, and center hole complete the disc.
8. The mesh is exported as a binary STL.

Because the top surface only contains the lands and the V walls (no solid face covering the trench), the grooves appear as real recesses in the STL and in the slicer preview.

---

## Limitations

- Browser performance limits resolution and length. Very long tracks or extremely high sample counts may be slow or fail.
- Groove geometry is an approximation; it is not a professional lacquer cut.
- FDM resolution is far coarser than real vinyl microgrooves.
- Stereo is mixed to mono.
- No RIAA equalization or advanced cutter physics (acceleration limits, etc.).

For more advanced / playable results, see projects such as:
- Amanda Ghassaei’s original 3D-printed records
- OpenVinyl / similar WAV→STL pipelines
- vinyl-engine (lateral modulation + direct G-code)

---

## Files

| File                 | Description                          |
|----------------------|--------------------------------------|
| `song-to-record.html`| The complete self-contained tool     |
| `README.md`          | This file                            |

No build step, no server, no dependencies beyond a modern browser and the Three.js CDN modules loaded by the page.

---

## License / use

Use freely for personal experiments, art, and education.  
Printed results are experimental — do not expect commercial vinyl quality.
