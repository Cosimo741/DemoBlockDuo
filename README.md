# DemoBlock Duo

A pixel-art cosmic platform game, built with vanilla HTML/CSS/JavaScript.

## Play
Open the Vercel deployment. The game opens directly at its game menu.

## Features
- Direct game menu with Play, Wardrobe, Multiplayer and Split Screen.
- 50 generated platform levels with increasing variation.
- 10 cosmic ranks: Polvere Stellare, Luna, Cometa, Nebulosa, Pulsar, Quasar, Supernova, Galassia, Astra, Cosmo.
- Three collectible crystals per level and a gem reward on each first completion.
- Persistent progress, unlocked levels, gem wallet and owned cosmetics using browser localStorage.
- Ten color-blended blob/panzerotto skins purchasable with gems; separate accessory shop with extra gem prices.
- Single player, local two-player split screen, and peer-to-peer online room mode.
- Keyboard and touch controls.

## Controls
Player 1: A/D or arrows to move, W/Up/Space to jump.
Player 2 in split-screen: J/L to move, I to jump.
Touch buttons appear on supported small screens.

## Multiplayer
Online mode uses PeerJS public signaling. Create a room and share its code. The remote creature is rendered only after peer state data arrives. Connection quality depends on NAT/firewall/network conditions and the public signaling service. No paid APIs or dedicated game server are used.

Progress is saved in the current browser profile. Clearing site data resets local progress.
