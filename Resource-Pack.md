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

If you need a different model for the baby, use this:
```properties
baby.1=true
models.3=cow_baby.jem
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

If you need a different texture for the baby, use this:
```properties
baby.1=true
textures.3=cow_baby.png
```

## Tips
Always leave the original files unchanged and start creating custom variants from number 2. You can add more variants: cow3.jem, cow4.png, and so on, using different NBT conditions.

If you decide to make a separate model or texture for the baby, write it before configuring the adults. For example, if you have 3 models (Male, Female, and Baby), first write the Baby in the properties file, then the parents.
