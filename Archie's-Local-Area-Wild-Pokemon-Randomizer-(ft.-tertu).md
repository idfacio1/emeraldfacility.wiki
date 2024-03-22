Infinite thanks go to both [Archie](https://github.com/TeamAquasHideout) and [tertu](https://github.com/tertu-m) for their Championship-level work on creating a local area wild Pokemon randomizer than can be used with any number of Pokemon and in any area. I do not believe this code is a good or correct way to randomize Pokemon across an entire game map, but it is wonderfully functional for local areas. 

Without this code, Emerald Facility would have no reason to exist. This functionality is truly the sole purpose and reason for me making this hack. All credit goes to both Archie and tertu for making this a reality. As far as I know, the final version of this code is not available outside of Team Aquas' Hideout, and I share it here in the hope that someone might like to use it or find it inspiring. Thank you Archie, and thank you tertu for all your work on this code. 

If you use this code, please credit Archie and tertu, as this code is fully the result of their hard work, I just asked the annoying questions. 

In wild_encounter.c:

```diff
    // random nature
    return Random() % NUM_NATURES;

}

+ static const u16 gRandomMonListArray[] =
+ {
+ SPECIES_BULBASAUR,
+ SPECIES_IVYSAUR,
+ SPECIES_VENUSAUR,
+ SPECIES_CHARMANDER,
+ [...]
+ SPECIES_PECHARUNT,
+ }; 

static void CreateWildMon(u16 species, u8 level)
{
    bool32 checkCuteCharm;

    ZeroEnemyPartyMons();
    checkCuteCharm = OW_CUTE_CHARM < GEN_9;

+    if (gSaveBlock1Ptr->location.mapGroup == MAP_GROUP(SAFARI_ZONE_SOUTH)
+    && gSaveBlock1Ptr->location.mapNum == MAP_NUM(SAFARI_ZONE_SOUTH))
+    {
+        species = gRandomMonListArray[Random() % 1191];
+     }

    switch (gSpeciesInfo[species].genderRatio)

```

Add the wild Pokemon you'd like to randomly appear in the first added green section. I am not aware of a max for this array. Note that the number of Pokemon in this array must match and be entered in the `[Random() % ###];` at the end of the function. 

In the second set of added lines, make sure that you have the correct map info after each of the `MAP_GROUP` and `MAP_NUM` lines respectively. 