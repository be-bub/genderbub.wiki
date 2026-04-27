## Example of a custom vanilla cow model

assets/minecraft/optifine/cem/cow/
- cow.properties
- cow2.jem
- cow2.png

**`assets/minecraft/optifine/cem/cow/cow.properties`**
```properties
nbt.1.bubgender=male
models.1=cow2.jem

nbt.2.bubgender=female
models.2=cow3.jem
```

## Example of a custom vanilla cow texture.

assets/minecraft/optifine/random/cow/
- cow.properties
- cow2.png

**`assets/minecraft/optifine/random/cow/cow.properties`**
```properties
nbt.1.bubgender=male
textures.1=cow2.png

nbt.2.bubgender=female
textures.2=cow3.png
```

## Tips
Always leave the original files unchanged and start creating custom variants from number 2. You can add more variants: cow3.jem, cow4.png, and so on, using different NBT conditions.

---
I'm not an expert at resource packs. The method I've described here works and is used for mobs. There might be other ways to structure a resource pack, but I made this guide simply to help you understand how a resource pack works with my mod.