# Spider-Man, Iron Man & Doctor Doom — 3D Open World (WebGL2)

A WebGL2 3D open-world superhero game built for instant deployment on **GitHub + Vercel** with zero build steps.

## Features
- **3 Switchable Main Characters (`[1]`, `[2]`, `[3]`)**:
  - **Spider-Man**: Web-Swinging, Dual Web-Zip, Web-Wings Glide, Wall-Run, Web-Shot Cocoon, Web-Blossom Shockwave.
  - **Iron Man**: Supersonic Repulsor Flight, Mach Afterburner, Jet Dash, Repulsor Gauntlet Blasts, Homing Micro-Missiles, Chest Unibeam Laser.
  - **Doctor Doom**: Mystic Levitation Flight, Blink Teleport, Emerald Arcane Plasma Bolts, Latverian Sky Lightning, Doomsday Arcane Nova + Allied Doombot Drone.
- **5 Playable Open-World Maps**: Manhattan, Stark Island & Avengers HQ, Latveria: Castle Doom, Neon Cyber-Tokyo, and S.H.I.E.L.D. Helicarrier Sky Fleet.
- **Player Accounts & Progress Save**: Sign Up / Sign In to save XP, Level, Suits/Armors, Active Map, and Caches.
- **Review & Feedback + Word (`.docx`) Export**: Submit star ratings & feedback stamped with Time, Day, and Date, link a local Word folder, or download `.docx` files.

## Deploy on Vercel via GitHub
1. Upload or push **all files inside this folder** (`index.html`, `vercel.json`, `api/`, `js/`, `.gitignore`, `README.md`) to a GitHub repository.
2. Open [Vercel](https://vercel.com/new) → **Import Git Repository** → keep **Framework Preset: Other** and **Build Command: None** → click **Deploy**.
3. *(Optional)* To lock your live Vercel site into **Private / Shutdown Mode** using Vercel Environment Variables:
   - Set `SITE_PRIVATE` = `true` in **Vercel Project Settings → Environment Variables**.
   - Set `DEV_EMAIL` and `DEV_PASSWORD` in **Vercel Environment Variables** (never stored in GitHub) so only you can unlock the private site via `/api/dev-login`.
