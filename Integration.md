# Integration

> Mod automatically detects and displays genders for creatures from supported mods. However, some mods may require manual configuration for proper integration.
Below is the list of mods that are already properly configured. They correctly display and assign genders without any additional setup.

| Mod | Links | Description |
|---|:---:|---|
| Naturalist | [CurseForge](https://www.curseforge.com/minecraft/mc-mods/naturalist) [Modrinth](https://modrinth.com/mod/naturalist) | Lion gender detection based on mane presence (`hasMane`). Gender icon hidden for baby lions. The gender will be corrected when the lion grows up and the chunk reloads or you rejoin the world. If your lion has already grown but still shows as a baby, simply reload the chunk (walk away and come back) or rejoin the world. |
| Primal | [CurseForge](https://www.curseforge.com/minecraft/mc-mods/mod-primal) [Modrinth](https://modrinth.com/mod/mod-primal) | Lion gender detection based on mane presence (`isManeless`). Gender icon hidden for baby lions. The gender will be corrected when the lion grows up and the chunk reloads or you rejoin the world. If your lion has already grown but still shows as a baby, simply reload the chunk (walk away and come back) or rejoin the world. |
| Ice&nbsp;and&nbsp;Fire | [CurseForge](https://www.curseforge.com/minecraft/mc-mods/ice-and-fire-dragons) [Modrinth](https://modrinth.com/mod/ice-and-fire-dragons) | Dragon gender detection (`isMale`). Since Ice and Fire has its own gender system, our mod only reads the dragon's gender and duplicates it into our system. Breeding rules are handled by Ice and Fire itself our mod does not impose any additional restrictions. |