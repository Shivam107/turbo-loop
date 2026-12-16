# TURBO LOOP

A browser-based arcade racer based on the supplied Turbo Loop screen designs. Race on **Harbor Loop**, a single 4.1 km mountain highway circuit, with up to four racers. Built with vanilla JavaScript, Canvas 2D perspective rendering, and an optional dependency-free Node.js LAN server. No database or accounts required.

## Quick start (recommended for LAN)

Requirements: Node.js 20+ and a modern browser. No npm dependencies to install.

```sh
npm start
```

Open `http://localhost:3000` on the host machine. The terminal prints LAN addresses such as `http://192.168.1.10:3000`. Everyone else on the same Wi-Fi opens the printed LAN address (not their own localhost). Select **Host multiplayer**, choose a car and share the four-digit room code. Guests use **Join code**, enter the room code, and ready up. The host sets rules and starts the race. Allow inbound TCP port 3000 in the host firewall if necessary. Guest Wi-Fi networks may isolate devices. Keep the host terminal running. Only use the HTTP LAN server on a trusted local network; do not expose it to the public internet.

## GitHub Pages (free static edition)

1. Create a new GitHub repository called `turbo-loop` (public if you want free public Pages).
2. Push the contents of this folder to `main` (not the enclosing folder).
3. Open Settings → Pages → Build and deployment → Deploy from a branch → `main` → `/ (root)` → Save.
4. Open the published Pages URL once deployment completes.

From a terminal with GitHub CLI installed and logged in:

```sh
git init -b main
git add .
git commit -m "Build Turbo Loop multiplayer racer"
gh repo create turbo-loop --public --source=. --remote=origin --push
```

GitHub Pages serves static HTML/CSS/JS, not the Node server. In the static edition, select **Vs bots** for immediate play, or use **Host multiplayer → Add player** to generate a direct WebRTC invite. Share the entire invitation with one friend. The friend opens the same game URL, selects **Join code**, chooses a car, pastes the invite and generates an answer. They send the entire answer back to the host, who pastes it in the lobby and clicks **Connect player**. Repeat per guest (up to three guests). The four-digit label in the static lobby is informational; the longer invitation and answer establish the connection. No central signaling service or STUN/TURN relay is used. Same-LAN WebRTC depends on browser ICE/mDNS and network policy; if direct connections fail, use the local Node LAN mode instead. Keep the host browser tab visible and awake.

## Controls

| Control | Keyboard |
| --- | --- |
| Accelerate | W / Up arrow |
| Brake | S / Down arrow |
| Steer | A/D or Left/Right arrows |
| Nitro | Space |
| Pause / resume | Escape |

On-screen buttons also support touch. In multiplayer, pause enables autopilot while the other racers continue. Solo pause freezes the simulation.

## Rules and game mechanics

Host can change 1–10 laps, 2–4 slots, traffic, nitro, collision penalties, and bot fill. Four cars have different speed, acceleration and handling. The simulation tracks distance, position, laps, best lap, top speed, near misses and finish time. Coins are stored locally on each browser. A rematch returns the same room to the lobby. If at least one human finishes, remaining racers have 45 seconds to finish before results mark them DNF.

## Source layout

- `index.html`, `style.css`, `app.js`: eight-screen UI, controls, HUD, session management
- `engine.js`: shared rules, simulation, race lifecycle and rankings
- `render.js`: procedural pseudo-3D road, scenery, traffic and cars
- `peer.js`: manual WebRTC negotiation for static hosting
- `server.mjs`: authoritative LAN room server and static hosting
- `assets/`: SVG artwork extracted from the supplied screen designs (no bundled font files)
- `engine.test.js`: simulation tests, run with `npm test`

The game uses a pseudo-3D arcade renderer, not a full WebGL physics engine. The fixed circuit is procedural; the small lobby map is a stylized course illustration. Paint selection changes the in-race car color. Google Fonts are optional; system fallback fonts work offline. No public matchmaking, persistent accounts, voice chat, or internet relay is implemented. Direct WebRTC needs validation on your actual devices/network. The Node LAN API was integration tested with two sessions; browser end-to-end tests could not run in the development sandbox due to browser network policy.