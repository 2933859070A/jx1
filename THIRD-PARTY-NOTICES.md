# Legacy Nightreign PC save format references

The pack-specific default UI statically reads the `Jimi.Catalog` resource of the user's locally installed JimiRelicStudio 2.8.1. It does not redistribute JimiRelicStudio or its resource, run its code, or change its files. The independent recipe writer matches the normal local `.txt.inbox` format. See [the pack manual](https://hajiminr.fun/?compose=1#/wiki) for game-side rules.

## Legacy format

Independent C# implementation based on the published layout and cross-checked against local test copies. It does not embed or run another editor.

- [alfizari/Elden-Ring-Nightreign-Save-Editor — PC BND4 wrapper](https://github.com/alfizari/Elden-Ring-Nightreign-Save-Editor/blob/0d2ad1494c372098e689c23159656df70ff2d76d/src/packer/_pc.py) and [inventory records](https://github.com/alfizari/Elden-Ring-Nightreign-Save-Editor/blob/0d2ad1494c372098e689c23159656df70ff2d76d/src/inventory_handler.py), MIT.
- [sganggs/nightreign-relic-checker — independent read-only PC format documentation in source](https://github.com/sganggs/nightreign-relic-checker/blob/6fe8267682149568058649b5f25a1481ac06384e/macos/Sources/RelicCore/SaveFile.swift), consulted for structure and occupancy facts, no source distributed here.
- The embedded catalog is produced locally from the installed pack's `AttachEffectParam`, `AttachEffectTableParam`, `EquipParamAntique`, and item strings, not downloaded from a public database. Game and mod data belong to their respective owners.

## MIT notice for the PC save format reference

MIT License

Copyright (c) 2024 Ahmed

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
