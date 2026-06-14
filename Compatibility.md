### The mod works with all mobs that extend the Animal class. However, some mobs require a special approach for gender detection. 

| Mod | Description |
|:---|:---|
| Alex's Mobs | Emu egg laying is blocked for males and sterile emus (built in egg rule). |
| Environmental | Deer gender detection based on antlers presence (`hasAntlers`). Gender icon hidden for baby deer. The gender will be corrected when the deer grows up and the chunk reloads or you rejoin the world. Duck egg laying is blocked for males and sterile ducks (built in egg rule). Yak interaction (buckets for milk) is blocked for males and sterile yaks (built in interaction rule). |
| Realistic Horse Genetics | Horse, donkey and mule gender detection based on `isMale` method. Sterility detection based on `isFertile` method. |
| Ice & Fire | Dragon gender detection (`isMale`). Since Ice and Fire has its own gender system, our mod only reads the dragon's gender and duplicates it into our system. Breeding rules are handled by Ice and Fire itself. Our mod does not impose any additional restrictions. |
| [Let's Do] Meadow | Water Buffalo interaction (buckets for milk) is blocked for males and sterile water buffalos (built in interaction rule). Wooly Cow interaction (buckets for milk) is blocked for males and sterile wooly cows (built in interaction rule). |
| MCA Reborn | Gender detection based on entity type (`male_villager`, `female_villager`, `male_zombie_villager`, `female_zombie_villager`). Sterility is always disabled for MCA villagers. Gender display respects the `enableVillagers` config setting. |
| Naturalist | Lion gender detection based on mane presence (`hasMane`). Gender icon hidden for baby lions. The gender will be corrected when the lion grows up and the chunk reloads or you rejoin the world. Duck egg laying is blocked for males and sterile ducks (built in egg rule). |
| Primal | Lion gender detection based on mane presence (`isManeless`). Gender icon hidden for baby lions. The gender will be corrected when the lion grows up and the chunk reloads or you rejoin the world. |
| Villagers Reborn | Gender detection based on entity type (`slimpatch:male_villager`, `slimpatch:female_villager`). Sterility is always disabled for Villagers Reborn villagers. Gender display respects the `enableVillagers` config setting. |
