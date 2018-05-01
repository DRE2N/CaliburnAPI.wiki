## What do item types do?
Item types determine what kind of item an item is. Some things, like damage values or banner patterns, cannot be applied to all items. Using the respective item type allows you to use settings that are not available for the default type.

## Settings that do not depend on item types
| Key | Value | Function |
|:---:|:-----:|:--------:|
| categoryDamageModifiers | Map of category IDs / double attack damage modifiers | Allows you to modify the damage dealt to a category of mobs with this item. |
| mobDamageModifiers  | Map of mob IDs / double attack damage modifiers  | Allows you to modify the damage dealt to a mob type with this item. |

## Custom item types

### DEFAULT
| Key  | Value | Function |
|:----:|:-----:|:--------:|
| material | Item ID | Sets the item to use as a base |
| name | String | Sets the display name. Color codes (e.g. &6) are supported |
| lores | List of Strings | Adds lore lines to the item. CCs are supported |
| enchantments | Map of enchantments / integer levels | Adds enchantments |
| itemFlags | List of item flags | Adds item flags |
| attributes | Map of attribute names and attribute data | 

### BANNER
| Key  | Value | Function |
|:----:|:-----:|:--------:|
| patterns | Map of DyeColor / pattern type | Adds a colored banner pattern |

### ENCHANTED_BOOK
| Key  | Value | Function |
|:----:|:-----:|:--------:|
| storedEnchantments| Map of enchantments / integer levels | Adds stored enchantments like used by enchanted books |

### EQUIPMENT
| Key  | Value | Function |
|:----:|:-----:|:--------:|
| durability | Short | Sets a durability value. Not intended to be used to determine a pre 1.13 item type |
| unbreakable | [Boolean](data-types#boolean) | Makes the item unbreakable if set to true |

### FIREWORK
| Key  | Value | Function |
|:----:|:-----:|:--------:|
| power | Integer | Sets the firework power |
| effects | List of [firework effects](data-types#firework-effects) | Adds effects to the firework |

### HEAD
| Key  | Value | Function |
|:----:|:-----:|:--------:|
| skullOwner | [UUID](data-types#uuid) or String | Sets a skull owner whose skin will be used |
| unbreakable | [Base64](data-types#base64) | Sets a texture independently of the skull owner |
