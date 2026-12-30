Going pure **HTML5 + CSS3 + Vanilla JavaScript** (zero frameworks, zero libraries) is a great constraint—it forces the project to stay lean, fast, and permanently playable in any browser.

Using raw **WebGL 1.0** + **HTML5 Canvas** + **Web Audio API**, we can actually build all three stages of your prototype in a **single self-contained HTML file**.

### How NASA Imagery Fits Without Breaking Offline / Browser Security
WebGL blocks external images unless the server sends strict CORS headers (`Access-Control-Allow-Origin: *`), which can break if you open the file locally (`file://`) or if a URL changes. To get the best of both worlds:
1. **Default:** The game procedurally paints a detailed, Juno/Voyager-inspired equirectangular Jupiter map (belts, zones, storms, and Great Red Spot) onto an offscreen `<canvas>` at startup—so it loads instantly and works offline.
2. **Real NASA Textures:** Inside the greenhouse's **Environmental Terminal (`E`)**, there is a **"Load NASA Jupiter Texture"** button where you can drop in *any* downloaded NASA cylindrical Jupiter map (e.g., from NASA Solar System Exploration / JunoCam), or fetch one via NASA's public API with automatic fallback.

---

### Playable Prototype

---

### What's Included in This Vanilla Prototype
- **Zero external libraries** (no Three.js, no CDN scripts, no CSS frameworks).
- **Stage 1 (The World):** Full geodesic dome with glass transparency + structural ribs, Ganymede cratered icy terrain, sister domes/tunnels, blinking comms tower, moving orbital cargo ships, starfield, and a rotating Jupiter with atmospheric bands and the Great Red Spot (plus Io & Europa).
- **Stage 2 (Gardening):** Six hydroponic bays (`A-01` to `B-03`), three crops (**Lettuce**, **Tomatoes**, **Strawberries**) with multi-stage visual growth, water/nutrient/health tracking, and an introductory objective checklist that transitions into free-play mode.
- **Stage 3 (Atmosphere & Comfort):**
  - **Environmental Terminal (`E`)** adjusting temperature, humidity, grow-light intensity, auto-irrigation, and **Jupiter Scale (`V`: Cinematic vs. Scientific ~7.6°)**.
  - **Observation Deck** with chair (`E` to sit) and coffee mug facing Jupiter.
  - **Web Audio API** ambient ventilation/water soundscape (`M` to mute).
  - **NASA Texture Support** right inside the terminal (both a local file loader for downloaded Juno/Voyager maps and an optional NASA Image API button).

---

### Note If You Also Want to Update Your Master Prompt
If you feed the original Master Prompt into another AI coding assistant later, simply replace **Section 10 (Technical Requirements)** with:
> - Build using **pure HTML5, CSS3, and Vanilla JavaScript (ES6+)** with **no third-party dependencies, frameworks, or external CDNs**.
> - Render 3D scenes with **raw WebGL 1.0**, procedural `<canvas>` textures (with optional user/NASA public-domain cylindrical map loading), and **Web Audio API** for synthesized ambient soundscapes.

If you'd like to expand this prototype next (e.g., adding realistic glass reflections, misting particle effects when irrigating, or a botanical sample microscope station), let me know which detail you want to build!
