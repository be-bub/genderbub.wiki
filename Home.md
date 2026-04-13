# GenderBub Wiki
GenderBub is a mod for Minecraft that adds gender, sterility, and related reproduction mechanics to animals, villagers, and some modded mobs, as well as the ability to block certain interactions.

## Commands

| Command         |Description             |Permission |
| --------------- |----------------------- |---------- |
| /bub reload     |Reload config           |OP         |
| /bub reset      |Reset config to default |OP         |
| /bub scan       |Scan and add new mobs   |OP         |
| /bub clear      |Clear gender cache      |Player     |

> **Important:** After adding new mods that introduce animals, it is recommended to run `/bub scan` on the server or in singleplayer. The command also restores mobs that you previously manually removed from `enabledMobs`.

## Configuration
File: `.minecraft/config/genderbub/genderbub.json`

```
{
  "settings": {
    "maleChance": 45,
    "femaleChance": 45,
    "displayRadius": 24,
    "allowMaleMaleBreed": false,
    "allowFemaleFemaleBreed": false,
    "allowSterileBreed": false,
    "enableVillagers": true,
    "keepVillagerGender": true,
    "enabledMobs": []
    "genderOnlyMobs": []
  },
  "interactions": [],
  "eggRules": [],
  "autoScanComplete": false
}
```

## Settings

| Parameter              |Default |Description                                       |
| ---------------------- |------- |------------------------------------------------- |
| maleChance             |45      |Male chance (0-50)                                |
| femaleChance           |45      |Female chance (0-50)                              |
| displayRadius          |24      |Icon display radius (0-256)                       |
| allowMaleMaleBreed     |false   |Allow male-male breeding                          |
| allowFemaleFemaleBreed |false   |Allow female-female breeding                      |
| allowSterileBreed      |false   |Allow sterile breeding                            |
| enableVillagers        |true    |Enable genders for villagers                      |
| keepVillagerGender     |true    |Keep gender when curing zombie villagers          |
| enabledMobs            |[]      |List of mobs affected by the mod                  |
| genderOnlyMobs         |[]      |Gender only, no restrictions                      |
| autoScanComplete       |false   |Automatic mob scanning on first launch            |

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
    "allowMaleMaleBreed": false,
    "allowFemaleFemaleBreed": false,
    "allowSterileBreed": false,
    "enableVillagers": true,
    "keepVillagerGender": true,
    "enabledMobs": [minecraft:cow], // added a cow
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
    "allowMaleMaleBreed": false,
    "allowFemaleFemaleBreed": false,
    "allowSterileBreed": false,
    "enableVillagers": true,
    "keepVillagerGender": true,
    "enabledMobs": [minecraft:cow], // added a cow
    "genderOnlyMobs": [minecraft:cow], // we duplicate it here too
  },
  "interactions": [], // Even if you have logic for a mob that is in genderOnlyMobs, it will not apply to it.
  "eggRules": [], // Even if you have logic for a mob that is in genderOnlyMobs, it will not apply to it.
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
    "allowMaleMaleBreed": false,
    "allowFemaleFemaleBreed": false,
    "allowSterileBreed": false,
    "enableVillagers": true,
    "keepVillagerGender": true,
    "enabledMobs": [minecraft:cow], // added a cow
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
    "allowMaleMaleBreed": false,
    "allowFemaleFemaleBreed": false,
    "allowSterileBreed": false,
    "enableVillagers": true,
    "keepVillagerGender": true,
    "enabledMobs": [minecraft:chicken], // added chicken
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