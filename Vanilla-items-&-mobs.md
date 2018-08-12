_See also: [Categorizable](categorizable)_

The **VanillaItem** class represents one type of a vanilla item.

## What exactly is a VanillaItem?
As of 1.13, a Material enum value is considered one vanilla item.

Before 1.13, each data value of the same material is considered an item if it is not a damage value. For example: "351:4" has its instance of VanillaItem because it represents lapis lazuli, which used to be a variation of the dye (or ink sac) material. However, the data value of "267:4" just determines the durability of the iron sword and is not considered an own vanilla item.

## How to get a vanilla item

`VanillaItem.values()` returns a Collection of _all_ vanilla items. This collection includes items that do not exist in the version that the server is running; it will, for example, contain the shield if the server runs 1.8.

`VanillaItem.getLoaded()` return just the vanilla items that are loaded in the current environment.

`CaliburnAPI#getExItem(org.bukkit.inventory.ItemStack)` returns the type of the ItemStack as an ExItem.

`CaliburnAPI#getExItem(Object)` handles numeric and String IDs and returns the respective ExItem.