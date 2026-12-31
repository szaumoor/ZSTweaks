# Changelog

## Fixes

- Fixed SPLPROT bug that would lead the components in this mod that add custom ways of interacting in any way with some total damage immunity to act in the opposite manner as expected (returning TRUE when NOT IMMUNE, the opposite of what was intended). One such component is Drizzt's Sword overhaul, since it interacts with fire-immune targets to determine cold damage
