# MInescrafts

A Minecraft-inspired voxel game built in Unity, originally developed in 2021 and updated in 2026.

## Features
- Procedural voxel terrain generation with biomes
- Day/night lighting system
- Block placement and destruction
- Creative inventory
- World saving and loading
- Multithreaded chunk generation
- Water, transparent blocks and animated chunk loading

## Built With
- Unity 6000.4.6f1
- C#

## How to Run

### From Source
1. Clone the repository
2. Open the project in Unity 6
3. Open `Scenes/MainMenu` and press Play

### From Build
1. Download the latest build from [Releases](#)
2. Run `MInescrafts.exe`

## Known Issues
- High RAM usage with large world sizes — keep `loadDistance` below 5
- First-time world generation may take a few seconds

## Credits
Originally based on the [B3agz Minecraft Unity tutorial series](https://www.youtube.com/c/b3agz)
