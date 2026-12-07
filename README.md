# MC CraftOS 1.8

ComputerCraft turtle programs for CraftOS 1.8: a quarry that measures its depth from bedrock
and a tree farm. Copy the `.lua` files into the turtle's computer directory and run the one
you want by name.

## Scripts

- `main.lua` is an unfinished quarry script designed to record the bedrock offset in
  `settings.conf` and then mine back to the surface.
- `mine.lua` is a standalone 25×25 quarry. It saves the turtle’s facing in `direction.log`
  and drops unwanted blocks as it mines.
- `ender_mine.lua` refuels the turtle to 1000 and does nothing else.
- `tree.lua` is aTreeFarm 1.04b by Kaikaku (2018-01-07). Follow its on-screen setup.
- `utils.lua`, `move.lua`, and `debug.lua` contain helper functions.

## License

Public domain under the [Unlicense](LICENSE). `tree.lua` (aTreeFarm by Kaikaku) is third-party code and not covered.
