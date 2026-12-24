# Ejafi Games Quality of Life (EGQoL)

EGQoL is a NeoForge mod for Minecraft 1.21.1 that adds small conveniences to vanilla play.

## Requirements

- Minecraft 1.21.1
- NeoForge 21.1.262 or later
- EGQoL on both the server and the client

## Player Guide

### String from Wool

Put any wool and a pair of shears in a crafting grid and you get 4 String. The shears stay in the grid and lose 1 durability, so you can convert a full stack of wool with one shift-click. The shears break when they use their last point of durability, and Unbreaking doesn't reduce the cost. Any shears in the `c:tools/shear` tag work, modded ones included.

If you want a different yield, override `data/egqol/recipe/crafting/string_from_wool.json` in a datapack.

## Support

Report a bug or ask for a feature in the [issue tracker](https://github.com/EjafiSoftware/minecraft-egqol/issues). [CHANGELOG.md](CHANGELOG.md) lists what changed in each version.

## Development

[AGENTS.md](AGENTS.md) covers the build, the tests, and the source layout. EGQoL uses Mojang's official mapping names with Parchment parameter names, under the [Mojang License](https://github.com/NeoForged/NeoForm/blob/main/Mojang.md).

## License

EGQoL is available under the [MIT License](LICENSE).
