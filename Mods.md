# GenderBub Wiki
GenderBub is a mod for Minecraft that adds gender, sterility, and related reproduction mechanics to animals, villagers, and some modded mobs, as well as the ability to block certain interactions.

## Commands

### Server Commands (OP Level 2)

| Command | Values | Description |
| ------- | ------ | ----------- |
| /bub server reload | - | Reload server config |
| /bub server scan | - | Scan and add new mobs |
| /bub server default | - | Reset server config to default |
| /bub server maleChance | 0-50, default | Set male chance |
| /bub server femaleChance | 0-50, default | Set female chance |
| /bub server allowMaleMaleBreed | true, false, default | Toggle male-male breeding |
| /bub server allowFemaleFemaleBreed | true, false, default | Toggle female-female breeding |
| /bub server allowSterileBreed | true, false, default | Toggle sterile breeding |
| /bub server enableVillagers | true, false, default | Toggle villager genders |
| /bub server keepVillagerGender | true, false, default | Keep gender on villager conversion |

### Client Commands (Player)

| Command | Values | Description |
| ------- | ------ | ----------- |
| /bub client reload | - | Reload client settings |
| /bub client default | - | Reset client settings to default |
| /bub client displayRadius | 0-128, default | Set icon display radius |
| /bub client hideWithJade | true, false, default | Hide HUD when Jade installed |
| /bub client requireScanner | true, false, default | Require scanner to see gender |
| /bub client syncConfigRules | true, false, default | Sync interaction rules with server |

> **Important:** After adding new mods that introduce animals, it is recommended to run `/bub server scan` on the server or in singleplayer. The command also restores mobs that you previously manually removed from `enabledMobs`.

## Configuration
File: `.minecraft/config/genderbub/genderbub.json`

```
{
  "settings": {
    "maleChance": 45,
    "femaleChance": 45,
    "displayRadius": 24,
    "hideWithJade": true,
    "requireScanner": true,
    "syncConfigRules": false,
    "allowMaleMaleBreed": false,
    "allowFemaleFemaleBreed": false,
    "allowSterileBreed": false,
    "enableVillagers": true,
    "keepVillagerGender": true,
    "enabledMobs": [],
    "genderOnlyMobs": []
  },
  "interactions": [],
  "eggRules": [],
  "autoScanComplete": false
}
```

## Settings

| Parameter | Default | Description |
| --------- | ------- | ----------- |
| maleChance | 45 | Male chance (0-50) |
| femaleChance | 45 | Female chance (0-50) |
| displayRadius | 24 | Icon display radius (0-128) |
| hideWithJade | true | Hide HUD when Jade is installed |
| requireScanner | true | Require scanner to see gender |
| syncConfigRules | false | Sync interaction rules with server |
| allowMaleMaleBreed | false | Allow male-male breeding |
| allowFemaleFemaleBreed | false | Allow female-female breeding |
| allowSterileBreed | false | Allow sterile breeding |
| enableVillagers | true | Enable genders for villagers |
| keepVillagerGender | true | Keep gender when curing zombie villagers |
| enabledMobs | [] | List of mobs affected by the mod |
| genderOnlyMobs | [] | Gender only, no breeding restrictions |
| autoScanComplete | false | Automatic mob scanning on first launch |

**Sterile chance**  
Calculated automatically. By default 45% male and 45% female — the remaining 10% is split equally: 5% of males will be sterile and 5% of females will be sterile. If you set 50% male and 50% female there will be no chance for sterility, and mobs will not receive sterility.

**Gender-only mobs**  
Mobs in `genderOnlyMobs` never receive sterility. To work, the mob must be added to both `genderOnlyMobs` and `enabledMobs`.

## Examples

### How to add a mob?
```
{
  "settings": {
    "maleChance": 45,
    "femaleChance": 45,
    "displayRadius": 24,
    "hideWithJade": true,
    "requireScanner": true,
    "syncConfigRules": false,
    "allowMaleMaleBreed": false,
    "allowFemaleFemaleBreed": false,
    "allowSterileBreed": false,
    "enableVillagers": true,
    "keepVillagerGender": true,
    "enabledMobs": ["minecraft:cow"], // added a cow
    "genderOnlyMobs": []
  },
  "interactions": [],
  "eggRules": [],
  "autoScanComplete": true
}
```
### How to add a mob for gender only (without breeding rules)?
```
{
  "settings": {
    "maleChance": 45,
    "femaleChance": 45,
    "displayRadius": 24,
    "hideWithJade": true,
    "requireScanner": true,
    "syncConfigRules": false,
    "allowMaleMaleBreed": false,
    "allowFemaleFemaleBreed": false,
    "allowSterileBreed": false,
    "enableVillagers": true,
    "keepVillagerGender": true,
    "enabledMobs": ["minecraft:cow"], // added a cow
    "genderOnlyMobs": ["minecraft:cow"] // we duplicate it here too
  },
  "interactions": [], // If rules exist they will still apply even for genderOnlyMobs
  "eggRules": [], // If rules exist they will still apply even for genderOnlyMobs
  "autoScanComplete": true
}
```
### How to add interaction blocking rules for a mob?
```
{
  "settings": {
    "maleChance": 45,
    "femaleChance": 45,
    "displayRadius": 24,
    "hideWithJade": true,
    "requireScanner": true,
    "syncConfigRules": false,
    "allowMaleMaleBreed": false,
    "allowFemaleFemaleBreed": false,
    "allowSterileBreed": false,
    "enableVillagers": true,
    "keepVillagerGender": true,
    "enabledMobs": ["minecraft:cow"], // added a cow
    "genderOnlyMobs": []
  },
  "interactions": [
    {
      "mobId": "minecraft:cow", // added a cow
      "genders": [
        "male", // added gender for blocking
        "sterile"
      ],
      "itemIds": [
        "minecraft:bucket" // added an item
      ]
    }
  ],
  "eggRules": [],
  "autoScanComplete": true
}
```
### How to add egg laying blocking rules (for chickens and similar)?
```
{
  "settings": {
    "maleChance": 45,
    "femaleChance": 45,
    "displayRadius": 24,
    "hideWithJade": true,
    "requireScanner": true,
    "syncConfigRules": false,
    "allowMaleMaleBreed": false,
    "allowFemaleFemaleBreed": false,
    "allowSterileBreed": false,
    "enableVillagers": true,
    "keepVillagerGender": true,
    "enabledMobs": ["minecraft:chicken"], // added chicken
    "genderOnlyMobs": []
  },
  "interactions": [],
  "eggRules": [
    {
      "mobId": "minecraft:chicken", // added chicken
      "genders": [
        "male", // added gender for blocking
        "sterile"
      ]
    }
  ],
  "autoScanComplete": true
}
```