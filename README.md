# rebalanced_enchantments

Rebalances (mostly nerfs) effectiveness of some enchantments:
- Fortune effectiveness is nerfed by 1/2 (half effectiveness).
- Fortune has only one level.
- Looting has only one level.
- Protection base damage protection reduced from 1.0 -> 0.5 (halved).
- Unbreaking effectiveness is nerfed for tools, and buffed for armor.
  - Unbreaking effectiveness per level for TOOLS in vanilla: (1/2, 2/3, 3/4); math reference: https://www.wolframalpha.com/input?i=%281+%2B+1*x%29%2F%282+%2B+1*x%29+when+x%3D%280%2C1%2C2%29
  - Unbreaking effectiveness per level for ARMOR in vanilla: (1/5, 4/15, 3/10); math reference: https://www.wolframalpha.com/input?i=%282+%2B+2*x%29%2F%2810+%2B+5*x%29+when+x%3D%280%2C1%2C2%29
  - Unbreaking effectiveness per level for TOOLS with this datapack: (1/4, 1/3, 3/8); math reference: https://www.wolframalpha.com/input?i=%281+%2B+1*x%29%2F%284+%2B+2*x%29+when+x%3D%280%2C1%2C2%29
  - Unbreaking effectiveness per level for ARMOR with this datapack: (1/4, 1/3, 3/8) (matching with tools)
