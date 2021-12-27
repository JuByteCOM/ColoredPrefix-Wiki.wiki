## Messages config

You can configure the messages in the `messages.yml`. You will find variables in the standard config. You can recognize
them by these `{}` characters. The use of variables is that they replace an object. <br>
**Example:** `{prefix} = '&8[&eColored&bPrefix&8]'`

***

## Prefix config

You can manage prefixes in the Prefix Config. You can add, edit or delete prefixes. If you want to add a prefix, copy
and paste a prefix path. <br>
**Example:**<br>
*Before*

```json
{
  "resetPrefixEntry": {
    "enabled": true,
    "itemName": "&fPrefix zurücksetzen",
    "material": "BARRIER",
    "slot": 38
  },
  "prefixEntryList": [
    {
      "name": "Regenbogen",
      "itemName": "&c&lR&6&la&e&li&a&ln&b&lb&d&lo&c&lw &a&lP&b&lr&d&le&c&lf&6&li&e&lx",
      "itemLore": [
        "§7Vorschau: %prefix%",
        "&7",
        "%availability%"
      ],
      "permission": "prefix.rainbow",
      "material": "PLAYER_HEAD",
      "interval": 1,
      "slot": 44,
      "headValue": "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMTI0OTMyYmI5NDlkMGM2NTcxN2IxMjFjOGNkOWEyMWI2OWU4NmMwZjdlMzQyMWFlOWI4YzY0ZDhiOTkwZWI2MCJ9fX0=",
      "colors": [
        "&c&l",
        "&6&l",
        "&e&l",
        "&a&l",
        "&b&l",
        "&d&l"
      ]
    }
  ]
}
```

*After*

```json
{
  "resetPrefixEntry": {
    "enabled": true,
    "itemName": "&fPrefix zurücksetzen",
    "material": "BARRIER",
    "slot": 38
  },
  "prefixEntryList": [
    {
      "name": "Rainbow",
      "itemName": "&c&lR&6&la&e&li&a&ln&b&lb&d&lo&c&lw &a&lP&b&lr&d&le&c&lf&6&li&e&lx",
      "itemLore": [
        "§7Vorschau: %prefix%",
        "&7",
        "%availability%"
      ],
      "permission": "prefix.rainbow",
      "material": "PLAYER_HEAD",
      "interval": 1,
      "slot": 44,
      "headValue": "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMTI0OTMyYmI5NDlkMGM2NTcxN2IxMjFjOGNkOWEyMWI2OWU4NmMwZjdlMzQyMWFlOWI4YzY0ZDhiOTkwZWI2MCJ9fX0=",
      "colors": [
        "&c&l",
        "&6&l",
        "&e&l",
        "&a&l",
        "&b&l",
        "&d&l"
      ]
    },
    {
      "name": "Doublered",
      "itemName": "&4&lDo&c&lub&4&lle&c&lre&4&ld &c&lpr&4&lfi&c&lix",
      "itemLore": [
        "§7Vorschau: %prefix%",
        "&7",
        "%availability%"
      ],
      "permission": "prefix.doublered",
      "material": "REDSTONE_ORE",
      "interval": 2,
      "slot": 46,
      "headValue": "none",
      "colors": [
        "&4&l",
        "&c"
      ]
    }
  ]
}
```

***

## Prefix config keys

* ### `name:`

The `name` is the name of the prefix. This has to be unique, otherwise there will be problems.

* ### `itemName:`

The `itemName` is the name of the item in the inventory.

* ### `itemLore:`

The `itemLore` is the description off the item. You can add and remove lines.

* ### `permission:`

The `permission` is the right a player needs to be able to select this prefix.

* ### `material:`

The `material` is the item that is in the inventory. You can find a list of
materials [here](https://minecraftitemids.com)(1.17).

* ### `interval:`

The `interval` regulates how many characters each color should be set.<br>
**Example:** <br>
`interval: 1`<br>
![Interval 1](https://i.imgur.com/0Gz1wSd.png) <br>
`interval: 2`<br>
![Interval 2](https://i.imgur.com/Jv7sSwZ.png)

* ### `slot:`

The `slot` is the position of the item in the inventory.

* ### `headValue:`

The `headValue` is the metadata of a head. The headValue only needs to be set if you have specified _PLAYER_HEAD_ as the
material. You can get head values ​​from [this](https://minecraft-heads.com/custom-heads) website.
* ### `colors:`
The `colors` are [color codes](https://github.com/JustinSGD/ColoredPrefix-Wiki/wiki/Color_codes), which you can set as you wish.

***
## Inventory config
In this config you can edit the prefix inventory.
```json
{
  "inventoryEntryMap": {
    "PrefixGUI": {
      "name": "&6Prefix-Auswahl",
      "size": 45,
      "pages": 2,
      "fillInventory": true,
      "fillItemMaterial": "LIGHT_GRAY_STAINED_GLASS_PANE",
      "fillItemName": "&7",
      "previousItemMaterial": "PLAYER_HEAD",
      "previousHeadValue": "MHF_ArrowLeft",
      "previousName": "§8» &7Vorherige Seite",
      "previousItemSlot": 37,
      "nextItemMaterial": "PLAYER_HEAD",
      "nextHeadValue": "MHF_ArrowRight",
      "nextName": "&8» &7Nächste Seite",
      "nextItemSlot": 45
    }
  }
}
```