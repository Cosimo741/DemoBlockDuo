# DemoBlock Duo

A browser-based cosmic pixel-art platform game.

## Features
- Direct game menu: Play, Wardrobe, Multiplayer and Split Screen.
- 50 progressively generated platform levels.
- 10 cosmic ranks, from Polvere Stellare to Supernova.
- Earn gems by completing levels.
- Unlock color-blended creature skins and extra accessories.
- Local split-screen mode with two players on one device.
- Online rooms using PeerJS for browser-to-browser state sync.
- Keyboard and touch controls.
- Progress, gems and cosmetics saved in the browser's local storage.

## Run
Open `index.html` in a modern browser. No build step or package installation is required.

## Multiplayer note
Online rooms use the public PeerJS signaling service. Connectivity depends on network and NAT/firewall configuration. No paid game API or dedicated game server is included.

## Progression
The game contains 50 level configurations and 10 gem-threshold ranks. Gem rewards and unlocked cosmetics are stored locally in the browser; this version does not yet use account-based cloud saves or an authoritative anti-cheat server.
