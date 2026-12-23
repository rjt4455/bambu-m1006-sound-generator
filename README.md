# Bambu Lab M1006 Sound & Melody G-code Generator

A single-file, zero-dependency web application that converts classic video game jingles, console startups, TV/movie themes, workshop alert chimes, and standard `M300` G-code sequences into valid 3-channel **`M1006`** end-of-print G-code for Bambu Lab 3D printers.

---

## Features

- **Curated Multi-Category Preset Library:**
  - **Super Mario Bros. (4 Sounds):** Stage Clear Flagpole Fanfare, Coin Chime, 1-Up Jingle, Power-Up Mushroom
  - **The Legend of Zelda (4 Sounds):** Triforce / Dungeon Clear Fanfare, Item Catch Chest Chime, Secret Puzzle Chime, Overworld Opening Hook
  - **Sonic the Hedgehog (4 Sounds):** Act Clear Fanfare, Ring Collect, 1-Up / Extra Life, Chaos Emerald Fanfare
  - **Donkey Kong Arcade (4 Sounds):** Stage Clear / Rescue Fanfare, Stage Start Intro, Hammer Power-Up, Jump / Barrel Clear
  - **Pokémon (4 Sounds):** Level Up Fanfare, Pokémon Center Heal, Wild Encounter Intro, Item Obtained
  - **Final Fantasy (4 Sounds):** Victory Fanfare, Chocobo Theme Hook, Prelude Arpeggio, Cursor Confirm
  - **Portal & Half-Life (4 Sounds):** Still Alive Opening Hook, Turret Startup, Turret Shutdown, HEV Suit Power-Up
  - **Console & System Startups (4 Sounds):** Game Boy Boot, PlayStation 1 Startup, Sega Chime, Windows XP Startup
  - **Workshop Utility Alerts (4 Sounds):** Gentle Two-Tone Night Chime, Triple Filament-Change (`M600`) Alert, Sonar Ping, Crisp Confirm Beep
  - **Movie & TV Themes:** Star Wars (Imperial March), Jurassic Park, Harry Potter (Hedwig's Theme), Indiana Jones (Raiders March), The Simpsons, Mission: Impossible, Star Trek (TOS), Star Trek (TNG), Doctor Who, The Office (US), Green Acres, SpongeBob SquarePants (Instrumental)
- **Real-Time Browser Audio Preview:** Built-in Web Audio API synthesizer calibrated to match Bambu Lab piezo buzzer and stepper motor playback pitch.
- **Hardware-Specific Formatting:**
  - **Piezo Buzzer Mode (H2D / H2C):** Tuned default volume (`L55`) to prevent piezo harshness and vibrato.
  - **Stepper Motor Mode (P2S / P1S / X1C / A1):** High-torque coil drive (`L99`) with `M17` / `M18` motor enable/disable wrappers.
- **Fine-Grained Pitch, Tempo & Volume Controls:**
  - Re-baselined `0.0` octave center with **`0.5` half-octave** pitch shift steps (`-2.0` to `+2.0`).
  - **Tempo (`%`)** slider (`50%` to `150%`) scaling all duration parameters (`B`, `D`, `F`) proportionally.
  - Synced **Volume (`L`)** slider and numeric input field (`10` to `99`).
- **Standard `M300` to `M1006` Converter:** Paste legacy Marlin/Prusa `M300 S<Hz> P<ms>` and `G4 P<ms>` G-code blocks to automatically map frequencies to MIDI note numbers and durations to `10 ms` units.
- **50-Line Buffer Counter & Auto-Chunking:** Tracks active `M1006` note lines and automatically inserts `M1006 W` and `M400` flush breaks every 50 lines so Bambu controllers never truncate longer melodies.
- **One-Click Copy & Export:** Copy formatted G-code directly to the clipboard or download as a `.gcode` file.


## Links

- Live Web App: https://rjt4455.github.io/bambu-m1006-sound-generator/   
- MakerWorld Guitar Pick Sound Test Token: https://makerworld.com/en/models/3891713-bambu-m1006-sound-melody-g-code-generator-pick#profileId-4512307  
- Source Repository: https://github.com/rjt4455/bambu-m1006-sound-generator  

---

## How to Install Custom End-of-Print Sounds in Bambu Studio

1. Open **Bambu Studio** and navigate to the **Prepare** tab.
2. Click the **Edit** (preset) icon next to your selected printer profile (e.g., `Bambu Lab H2D` or `Bambu Lab P2S`).
3. Switch to the **Machine G-code** tab and scroll down to **Machine end G-code**.
4. Locate the existing printer finish sound block between `M17` and `M18`:
   ```gcode
   ;=====printer finish sound=========
   M17
   M400 S1
   M1006 S1
   ...
   M1006 W
   ;=====printer finish sound=========
   M400
   M18
   ```
5. Replace that section with the G-code copied from the generator.
6. Save your modified printer preset under a custom name (e.g., `Bambu Lab H2D - Custom Sound`) and ensure that preset is selected on the **Prepare** tab before slicing.

---

## Troubleshooting & Hardware Notes

- **Check Printer Sound Settings:** Ensure **Print Sound / Prompt Tone** is enabled on your printer's touchscreen (`Settings → General / Sound`). Muting system tones causes the firmware to silently ignore `M1006` commands.
- **Keep `M17` and `M18` Wrappers:** Even on printers equipped with a dedicated piezoelectric speaker (such as the H2D), Bambu firmware requires `M17` before `M1006 S1` to initialize the audio subsystem.
- **3-Channel Format Required:** Every note line must include all three voice channels (`A.. B.. L.. C.. D.. M.. E.. F.. N..`), padding unused channels with `0` (`C0 D15 M0 E0 F15 N0`).
- **Testing Without Printing:** Bambu H2/P2 series controllers ignore standalone raw `.gcode` files on USB/SD unless packaged inside a `.gcode.3mf` container or sliced onto a small dummy primitive (`2 × 2 × 0.2 mm` cube) in Bambu Studio.

---

## Hosting on GitHub Pages

This project is completely self-contained inside `index.html` with no build step, external scripts, or backend dependencies:

1. Create a new public repository on GitHub and upload `index.html` and `README.md`.
2. Open your repository's **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose `main` (root `/`), and click **Save**.
4. Your live web app will be published at `https://<your-username>.github.io/<repository-name>/`.
