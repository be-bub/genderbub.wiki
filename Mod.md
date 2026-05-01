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

> Calculated automatically. Sterile chance is `50 - chance` for each gender separately. Example: setting 45% male gives 45% normal male and 5% sterile male. Setting 0% male disables male entirely (no normal, no sterile). Setting 50% male gives 50% normal male and 0% sterile male. Setting 0% for both genders results in no gender assigned at all.

**Gender-only mobs**

> Mobs in `genderOnlyMobs` receive gender but never sterility and have no breeding restrictions. The mob must be added to both `genderOnlyMobs` and `enabledMobs`.

**Sync ConfigRules**

> Enable this if your client config differs from the server config. It ensures the server validates interactions, preventing phantom items. For example, if the server blocks milking male cows but your client allows it, you would get a phantom milk bucket that appears in your inventory but cannot be used and disappears on inventory update. However, syncing may cause some interaction sounds to be lost (e.g., milking sound may not play). Keep disabled if your config matches the server.
## Commands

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
***
# How Gender Assignment Works
Trigger: GenderEvents.onEntityJoinWorld fires when an entity enters the world.
### 1. Check if gender already exists
```
if (GenderCore.getGender(entity).equals("none"))
```
- If entity already has gender → skip
### 2. Roll random gender with sterile chance
```
String[] res = GenderConfig.getRandomGenderWithSterile();
```
- GenderMatcher.getRandomGenderWithSterile() calculates distribution:
  - maleChance (default 45) → fertile male
  - 50 - maleChance (default 5) → sterile male
  - femaleChance (default 45) → fertile female
  - 50 - femaleChance (default 5) → sterile female
### 3. Apply to entity
```
GenderCore.setGender(entity, res[0]);        // "male" / "female"
GenderCore.setSterile(entity, Boolean.parseBoolean(res[1])); // true / false
```
- Gender stored via GenderHolder interface → EntityDataAccessor<String> GENDER
- Sterile stored via EntityDataAccessor<Boolean> STERILE
### 4. Special cases:
- Villagers: Only assign if enableVillagers = true
- Ice & Fire dragons: Override with native isMale() result
- Baby Naturalist/Primal lions: Get "baby" gender instead of male/female
Raw roll code:
```
int roll = RANDOM.nextInt(male + maleSterile + female + femaleSterile);
if (roll < male) → "male", false
else if (roll < male + maleSterile) → "male", true
else if (roll < male + maleSterile + female) → "female", false
else → "female", true
```
***
# How Interaction Blocking Works
Trigger: GenderEvents.onEntityInteract fires when player right-clicks an entity.
### 1. Check if item is scanner
```
if (GenderConfig.isScannerItem(event.getItemStack().getItem())) {
    event.setCanceled(true);  // Scanner never triggers blocking rules
    return;
}
```
### 2. Check if interaction should be blocked

```
if (shouldCancelInteraction(entity, event.getItemStack().getItem())) {
    event.setCanceled(true);
    event.setCancellationResult(InteractionResult.FAIL);
}
```
### 3. shouldCancelInteraction logic (GenderEvents.java):
```
private static boolean shouldCancelInteraction(LivingEntity entity, Item item) {
    // Get mob ID (e.g., "minecraft:cow")
    ResourceLocation mobId = BuiltInRegistries.ENTITY_TYPE.getKey(entity.getType());
    
    // Check if mob is enabled in config
    if (!GenderConfig.isMobEnabled(mobIdStr)) return false;
    
    // Get gender and sterile status
    String gender = GenderCore.getGender(entity);
    if (gender.equals("none")) return false;
    
    // Check rule from config
    return GenderConfig.isItemBlocked(mobIdStr, gender, GenderCore.isSterile(entity), item);
}
```
### 4. Rule checking (GenderData.java - InteractionRule):
```
public boolean isGenderMatch(String gender, boolean sterile) {
    for (String g : genders) {
        if (g.equals("any")) return true;
        if (g.equals("male") && (gender.equals("male") || sterile)) return true;
        if (g.equals("female") && (gender.equals("female") || sterile)) return true;
        if (g.equals("sterile") && sterile) return true;
    }
    return false;
}

public boolean isItemMatch(String itemId) {
    for (String id : itemIds) {
        if (id.equals(itemId)) return true;
        if (id.startsWith("#")) {
            // Tag support: e.g., "#minecraft:axes"
            TagKey<Item> tag = TagKey.create(Registries.ITEM, ResourceLocation.parse(id.substring(1)));
            if (item.builtInRegistryHolder().is(tag)) return true;
        }
    }
    return false;
}
```
Example config rule (genderbub.json):
```
{
  "mobId": "minecraft:cow",
  "genders": ["male", "sterile"],
  "itemIds": ["minecraft:bucket"]
}
```
**What happens:** Male cow or sterile cow → bucket usage blocked. Female fertile cow → milking works.

Server sync mode (if syncConfigRules = true):
- Client sends GenderPacket to server
- Server re-validates the rule
- Server executes entity.interact() if allowed
