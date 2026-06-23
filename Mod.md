## Online Config Editor

Your config file got too long? Or you just find it tedious to edit manually?
Try the **[Online Config Editor](https://be-bub.github.io/bub-hub/)**

1. Upload your `genderbub.json`
2. Edit everything visually (checkboxes, number fields, add/remove mobs and items)
3. Copy or download the edited file
4. Replace the old config

Everything works in your browser. No data is sent anywhere.

# Magnifying Glass
<table>
  <tr>
    <td><img src="https://raw.githubusercontent.com/be-bub/genderbub/1.0.0-1.0.3/source/craft.png" width="350"></td>
    <td><strong>Main hand</strong> — shows gender in HUD on hover<br><strong>Offhand</strong> — HUD + icon above mobs within radius<br><br><strong>Command:</strong> <code>/give @s genderbub:magnifying_glass</code></td>
  </tr>
</table>

# Commands

### Server Commands (OP Level 2)

| Command | Values | Description |
| ------- | ------ | ----------- |
| /bub server reload | - | Reload server config |
| /bub server integration| reload, default | Reload integration rules from config files |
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

# Configuration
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

# Settings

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

> Calculated automatically. Sterile chance is `50 - chance` for each gender separately. Example: setting 45% male gives 45% normal male and 5% sterile male. Setting 0% male disables male entirely (no normal, no sterile). Setting 50% male gives 50% normal male and 0% sterile male. Setting 0% for both genders results in no gender assigned at all.

**Gender-only mobs**

> Mobs in `genderOnlyMobs` receive gender but never sterility and have no breeding restrictions. The mob must be added to both `genderOnlyMobs` and `enabledMobs`.

**Sync ConfigRules**

> Enable this if your client config differs from the server config. It ensures the server validates interactions, preventing phantom items. For example, if the server blocks milking male cows but your client allows it, you would get a phantom milk bucket that appears in your inventory but cannot be used and disappears on inventory update. However, syncing may cause some interaction sounds to be lost (e.g., milking sound may not play). Keep disabled if your config matches the server.

# Examples
> Click on the text to expand the spoiler and see the config, do not copy these examples directly into the config because JSON does not support // comments, they are added just to show what and where to add

<details>
<summary>How to add a mob?</summary>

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
</details>

<details>
<summary>How to add a mob for gender only (without breeding rules)?</summary>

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
</details>

<details>
<summary>How to add interaction blocking rules for a mob?</summary>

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
</details>

<details>
<summary>How to add egg laying blocking rules (for chickens and similar)?</summary>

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
</details>