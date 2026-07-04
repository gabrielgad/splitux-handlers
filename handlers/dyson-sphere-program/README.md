# Dyson Sphere Program - Nebula Multiplayer

Co-op splitscreen using the Nebula multiplayer mod.

BepInEx and Nebula are automatically downloaded and installed.

## How to Play

1. Player 1: Multiplayer → New Game (Host)
2. Player 2: Multiplayer → Join Game → 127.0.0.1:8469

## Troubleshooting

**Mod not loading:**
- Check BepInEx/LogOutput.log for errors
- Clear mod cache: `rm -rf ~/.local/share/splitux/.cache/mods/thunderstore/dyson-sphere-program/`

**Cannot connect:**
- Make sure host has fully loaded into the game
- Try localhost instead of 127.0.0.1
