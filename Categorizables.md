**Categorizable** is the parent class of most of Caliburn's structures. Tree:

* Categorizable
  * Category<T extends Categorizable>: This is more or less what tags in Vanilla Minecraft are
  * ExItem: The parent class of all items
    * VanillaItem: An item that exists in Vanilla Minecraft
    * CustomItem: A custom item that is not represented by org.bukkit.Material, but by Caliburn
      * CustomEquipment
      * CustomBanner
      * _and more specific types_
  * ExMob: The parent class of all mobs
    * VanillaMob: A mob that exists in Vanilla Minecraft
    * CustomMob: A custom item that is not represented by org.bukkit.entity.EntityType, but by Caliburn
