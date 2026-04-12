# <img src="https://media.forgecdn.net/avatars/thumbnails/1750/310/64/64/639113999227712156.png" width="64" height="64" style="display: inline-block; vertical-align: middle; margin-right: 10px;"> GenderBub

GenderBub adds gender to animals and villagers. Each animal receives a random gender when spawning and can also be sterile. The mod allows you to configure interaction blocking, breeding control, and visual gender display.

## Features

- Random gender (male/female) with configurable chances
- Infertility — mobs can be sterile
- Visual icons above mobs
- Interaction blocking via config
- Breeding control

## Integration with other mods

| Link | Name | Description |
|---|---|---|
| <a href="https://www.curseforge.com/minecraft/mc-mods/jade"><img src="https://media.forgecdn.net/avatars/thumbnails/207/323/64/64/636965628804677340.png" width="32" height="32"></a> | **Jade** | When Jade is installed, gender information appears directly in the tooltip when hovering over a mob, if you already know the gender. |
| <a href="https://www.curseforge.com/minecraft/mc-mods/naturalist"><img src="https://media.forgecdn.net/avatars/thumbnails/1198/547/64/64/638774805203022090.png" width="32" height="32"></a> | **Naturalist** | Lion: male (has mane), female (no mane), cub has no gender until grown. |
| <a href="https://www.curseforge.com/minecraft/mc-mods/mod-primal"><img src="https://media.forgecdn.net/avatars/thumbnails/1729/618/64/64/639100640014276120.png" width="32" height="32"></a> | **Primal** | Lion: male (has mane), female (no mane). |
| <a href="https://www.curseforge.com/minecraft/mc-mods/alexs-mobs"><img src="https://media.forgecdn.net/avatars/thumbnails/543/777/64/64/637874731161865623.jpeg" width="32" height="32"></a> | **Alex's Mobs** | Emu: egg laying can be configured via eggBlockedMobs (male/sterile). |

## Magnifying Glass

- **Right-click on animal with magnifying glass in any hand** — shows gender and sterility status
- **Magnifying glass in offhand** — shows icons above all scanned animals within radius
- **Magnifying glass in main hand** — shows icon only when aiming at a specific mob

## Settings

| Parameter | Default | Description |
|-----------|---------|-------------|
| maleChance | 45 | Male chance (0-50) |
| femaleChance | 45 | Female chance (0-50) |
| displayRadius | 24 | Icon display radius (0-256). 0 = only when aiming |
| allowMaleMaleBreed | false | Allow male-male breeding |
| allowFemaleFemaleBreed | false | Allow female-female breeding |
| allowSterileBreed | false | Allow sterile breeding |
| enableVillagers | true | Enable genders for villagers |
| keepVillagerGender | true | Keep gender when curing zombie villagers |
| enabledMobs | [] | List of mobs affected by the mod |
| autoScanComplete | false | Automatic mob scanning on first launch |

Sterile chance is calculated automatically. By default 45% male and 45% female — the remaining 10% is split equally: 5% of males will be sterile and 5% of females will be sterile. If you set 50% male and 50% female — there will be no chance for sterility, and mobs will not receive sterility.

## Commands

| Command | Description | Permission |
|---------|-------------|------------|
| /bub reload | Reload config | OP |
| /bub reset | Reset config to default | OP |
| /bub scan | Scan and add new mobs | OP |
| /bub clearcache | Clear gender cache | Player |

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
  },
  "mobs": [],
  "eggBlockedMobs": [],
  "autoScanComplete": false
}
```

### Examples
<details><summary><b>Add a mob to enabledMobs</b></summary>

```
"enabledMobs": [
  "minecraft:cow"
]
```

</details><details> <summary><b>Prevent male and sterile cows from being milked</b></summary>

```
"mobs": [
  {
    "mobId": "minecraft:cow",
    "genders": [
      "male",
      "sterile"
    ],
    "itemIds": [
      "minecraft:bucket"
    ]
  }
]
```

</details><details> <summary><b>Prevent male and sterile chickens from laying eggs</b></summary>

```
"eggBlockedMobs": [
  {
    "mobId": "minecraft:chicken",
    "genders": [
      "male",
      "sterile"
    ]
  }
]
```

</details>

## Translations

| Language | Code | Translation |
|----------|------|-------------|
| English | en_us | ✅ |
| Russian | ru_ru | ✅ |
| Ukrainian | uk_ua | ✅ |
| German | de_de | ✅ |
| Spanish | es_es | ✅ |
| French | fr_fr | ✅ |
| Japanese | ja_jp | ✅ |
| Simplified Chinese | zh_cn | ✅ |
| Traditional Chinese | zh_tw | ✅ |

> Translations were made using artificial intelligence.