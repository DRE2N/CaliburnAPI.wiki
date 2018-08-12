## What do item types do?
Item types determine what kind of item an item is. Some item traits, like damage values or banner patterns, cannot be applied to all items. Using the respective item type allows you to use settings that are not available for the default type.

## Settings that do not depend on item types
| Key | Value | Function |
|:---:|:-----:|:--------:|
| categoryDamageModifiers | [Map](data-types#map) of [category](categories) IDs / [double](data-types#primitive-values) attack damage modifiers | Allows you to modify the damage dealt to a category of mobs with this item. |
| mobDamageModifiers  | Map of mob IDs / double attack damage modifiers  | Allows you to modify the damage dealt to a mob type with this item. |

## Custom item types

### DEFAULT (CustomItem)
| Key  | Value | Function |
|:----:|:-----:|:--------:|
| material | [Item ID](data-types#item-id) | Sets the item to use as a base |
| name | [String](data-types#firework-effects) | Sets the display name. Color codes (e.g. &6) are supported |
| lores | [List](data-types#list) of Strings | Adds lore lines to the item. CCs are supported |
| enchantments | Map of [enchantments](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html) / [integer](data-types#primitive-values) levels | Adds enchantments |
| itemFlags | List of [item flags](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html) | Adds item flags |
| attributes | Map of attribute names and [attribute data](data-types#attribute-data) | 

### BANNER (CustomBanner)
| Key  | Value | Function |
|:----:|:-----:|:--------:|
| patterns | Map of [dye color](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/DyeColor.html) / [pattern type](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/block/banner/PatternType.html) | Adds a colored banner pattern |

### ENCHANTED_BOOK (CustomEnchantedBook)
| Key  | Value | Function |
|:----:|:-----:|:--------:|
| storedEnchantments | Map of enchantments / integer levels | Adds stored enchantments like used by enchanted books |

### EQUIPMENT (CustomEquipment)
| Key  | Value | Function |
|:----:|:-----:|:--------:|
| durability | [Short](data-types#primitive-values) | Sets a durability value. Not intended to be used to determine a pre 1.13 item type |
| unbreakable | [Boolean](data-types#primitive-values) | Makes the item unbreakable if set to true |

### FIREWORK (CustomFirework)
| Key  | Value | Function |
|:----:|:-----:|:--------:|
| power | Integer | Sets the firework power |
| effects | List of [firework effects](data-types#firework-effects) | Adds effects to the firework |

### HEAD (CustomHead)
| Key  | Value | Function |
|:----:|:-----:|:--------:|
| skullOwner | [UUID](data-types#uuid) or String | Sets a skull owner whose skin will be used |
| textureValue | [Base64](data-types#base64) | Sets a texture independently of the skull owner |
