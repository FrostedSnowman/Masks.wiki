Each mask is represented by its own configuration file with optional features represented by configuration sections. Below is the baby.yml, representing the default Baby mask.

```itemName: '&eBaby Mask'
lore:
 - '&7A mask!'

potionType:
 - WEAKNESS;2
 - SPEED;5

on-wear-commands:
 - 'give %player% diamond 1'

on-remove-commands:
 - 'give %player% diamond 2'

timed-commands:
  10:
   - 'example command %player%'
    - 'example command2 %player%'
  15:
   - 'example command3 %player%'

keep-on-death: true
hide-nametag: true

add-permission: 'example.permission'

chat-format: '&e[Baby] &d%player%: &a%message%'

custom-join-message: '&a&n%player%&d joined wearing %mask%.'

effects-on-pvp:
 - 'INCREASE_DAMAGE;3;5'

damage-modifiers:
  extra-damage: 5.0
  damage-reduction: 10.0

mask-disguise:
  entity-type: CREEPER
  custom-name: '&a&lCreeper'

enchantments:
  DAMAGE_ALL: 1
  DURABILITY: 2

gun-modifiers:
  bazooka:
    extra-damage: 30.0
    damage-reduction: 20.0
  grenade:
    extra-damage: 30.0
    damage-reduction: 20.0

custom-effects:
  AUTO_SMELT:
    particle-enabled: true
  MONEY_MULTIPLIER:
    multiplier: 2.0
    message-enabled: true
    message: '&aYour mask multiplier actually gave you&e $%money%&a!'
  NO_FALL_DAMAGE:
    message-enabled: true
    message: '&aAh.. what an easy landing!'
  SATURATION:
    message-enabled: true
    message: '&6Wow.. I suddenly got fed!'
  EXP_MULTIPLIER:
    multiplier: 2.0
    message-enabled: true
    message: '&aYour exp multiplier actually gave you &d%exp% &aexp!'
  EXTRA_HEALTH:
    max-health: 40.0

texture:
  value: eyJ0aW1lc3RhbXAiOjE1NTU0NTM1MDg3OTksInByb2ZpbGVJZCI6ImU3NmYwZDlhZjc4MjQyYzM5NDY2ZDY3MjE3MzBmNDUzIiwicHJvZmlsZU5hbWUiOiJLbGxscmFoIiwic2lnbmF0dXJlUmVxdWlyZWQiOnRydWUsInRleHR1cmVzIjp7IlNLSU4iOnsidXJsIjoiaHR0cDovL3RleHR1cmVzLm1pbmVjcmFmdC5uZXQvdGV4dHVyZS83OTY0YzY2NGQ3M2ZmOTFmMjgzZjVhZTg1OGFjYTEzNGZjYmE3MzM5YmYyMmFmYWZlNWZlNDk4ODA4Mzc2NTFiIn19fQ==
```

Here is a breakdown of each section within the configuration. 
### **\*** = required

* `*itemName` - Name to be displayed on the mask item
* `potionType` - The potion types to be applied when worn. The format is <POTION_TYPE>;<AMPLIFIER>
* `on-wear-commands` - The commands to run when the mask is put on
* `timed-commands` - The commands to run after the mask has been worn for the specified seconds
* `keep-on-death` - If the mask should remain worn even during death
* `hide-nametag` - Hides the player's nametag when wearing the mask
* `chat-format` - The chat format that should be used when wearing the mask
* `effects-on-pvp` - Effects to be applied when a player enter PVP comb.at The format is **\<POTION_TYPE>;\<AMPLIFIER>**;<SECONDS>
* `damage-modifiers` - Applies modifiers to damage dealt or received. Both values are in percentages. 5 = 5% more damage
* `mask-disguise` - This requires LibsDisguises. It will disguise a player during the duration of them wearing a mask.
* `enchantments` - This allows you to add enchantments to a mask. Put the enchantment name and the level separated by a semicolon. You can find all enchants here: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html
* `gun-modifiers` - This is for the [CrackShot](https://www.spigotmc.org/resources/crackshot-guns.48301/) plugin. You can add weapons as sections, as seen above. Each gun section has two subsections, one which allows extra damage to be applied when the gun is used, and the other is the reduced damage taken from that gun. **Both of these values are in percentages.**
* `texture-update-interval` - This is the delay between textures that will be applied to this mask. The update time for the mask animation.
* `custom-effects` - Here you can define custom effects but they must be in the format of a configuration section as seen in the example above. It's easier to copy and paste the ones in the example and modify them as you wish. This will prevent any kind of mistake from manually typing them. There are currently 4 types **(NAMES MUST BE EXACTLY AS SEEN BELOW)**:
  * AUTO_SMELT
  * EXP_MULTIPLIER
  * MONEY_MULTIPLIER
  * NO_FALL_DAMAGE
  * SATURATION
  * EXTRA_HEALTH
* `texture.value` - The value representing the mask's skin. Learn how to generate your texture value [here](https://github.com/FrostedSnowman/Masks/wiki/Texture-Generation). If you specify multiple textures separated by a comma, the mask will automatically cycle through the textures.
