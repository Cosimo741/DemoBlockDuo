# DemoBlock Duo

A browser-based pixel-art platform adventure built with vanilla HTML, CSS and JavaScript.

## Run locally
Open `index.html` in a modern browser. No build step or package installation is required.

## Deploy
The repository is configured for Vercel static hosting. Import the GitHub repository or connect it to an existing Vercel project. Every push to `main` can trigger a deployment.

## Controls
- Move: A / D or arrow keys
- Jump: W, Up Arrow or Space
- Touch controls are available on small screens.

## Multiplayer
The optional room mode uses PeerJS for browser-to-browser data connections. Create a room and share its six-character code. A remote character is drawn only after state data is received from an actual peer. The public PeerJS signaling service is used; connectivity depends on the network and NAT/firewall configuration. No game server or paid API is included.

## Notes
This is an early playable demo: three handcrafted levels, crystal collection, hazards, exit gates, character color selection, keyboard/touch controls and peer-to-peer room connection.
