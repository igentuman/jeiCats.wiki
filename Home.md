
# How to define items in config file?

**modid:itemid@meta**

meta is a numeric value. not required if it is 0

so you can define

modid:itemid@0 -- equals to modid:itemid

use crafttweaker to see item ids

**/ct hand**

**/ct liquids**


items separated by comma and space

**modid:itemid,lava** - is bad

**modid:itemid, lava ** - is good


`# Configuration file`

 `general {`

 `fluidoutputs {`

 `# First item is a machine block always.`

 `# Format: somemod:machine@meta, fluid`

 `# Example: minecraft:furnace, lava`

 `S:fluid_recipes <`

 `minecraft:furnace, lava`

 `ic2:te@5, ic2preheated_water`

 `>`

 `}`


 `itemoutputs {`

 `# First item is a machine block always.`

 `# Format: somemod:machine@meta, somemod:item@meta`

 `# Example: minecraft:furnace, minecraft:stone`

 `S:item_recipes <`

 `minecraft:furnace, minecraft:flint`

 `minecraft:furnace, minecraft:stone`

 `>`

 `}`


 `}`