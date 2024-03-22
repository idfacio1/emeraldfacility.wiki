Infinite thanks go to both [Archie](https://github.com/TeamAquasHideout) and [tertu](https://github.com/tertu-m) for their Championship-level work on creating a local area wild Pokemon randomizer than can be used with any number of Pokemon and in any area. I do not believe this code is a good or correct way to randomize Pokemon across an entire game map, but it is wonderfully functional for local areas. 

Without this code, Emerald Facility would have no reason to exist. This functionality is truly the sole purpose and reason for me making this hack. All credit goes to both Archie and tertu for making this a reality. As far as I know, the final version of this code is not available outside of Team Aquas' Hideout, and I share it here in the hope that someone might like to use it or find it inspiring. Thank you Archie, and thank you tertu for all your work on this code. 

If you use this code, please credit Archie and tertu, as this code is fully the result of their hard work, I just asked the annoying questions. 

In wild_encounter.c:

```
    // random nature
    return Random() % NUM_NATURES;

}

 static const u16 gRandomMonListArray[] =
{
SPECIES_BULBASAUR,
SPECIES_IVYSAUR,
SPECIES_VENUSAUR,
SPECIES_CHARMANDER,
[...]
SPECIES_PECHARUNT,
}; 

static void CreateWildMon(u16 species, u8 level)
{
    bool32 checkCuteCharm;

    ZeroEnemyPartyMons();
    checkCuteCharm = OW_CUTE_CHARM < GEN_9;

    if (gSaveBlock1Ptr->location.mapGroup == MAP_GROUP(SAFARI_ZONE_SOUTH)
    && gSaveBlock1Ptr->location.mapNum == MAP_NUM(SAFARI_ZONE_SOUTH))
    {
        species = gRandomMonListArray[Random() % 1191];
     }

    switch (gSpeciesInfo[species].genderRatio)
    {
    case MON_MALE:
    case MON_FEMALE:
    case MON_GENDERLESS:
        checkCuteCharm = FALSE;
        break;
    }

    if (checkCuteCharm
        && !GetMonData(&gPlayerParty[0], MON_DATA_SANITY_IS_EGG)
        && GetMonAbility(&gPlayerParty[0]) == ABILITY_CUTE_CHARM
        && Random() % 3 != 0)
    {
        u16 leadingMonSpecies = GetMonData(&gPlayerParty[0], MON_DATA_SPECIES);
        u32 leadingMonPersonality = GetMonData(&gPlayerParty[0], MON_DATA_PERSONALITY);
        u8 gender = GetGenderFromSpeciesAndPersonality(leadingMonSpecies, leadingMonPersonality);

        // misses mon is genderless check, although no genderless mon can have cute charm as ability
        if (gender == MON_FEMALE)
            gender = MON_MALE;
        else
            gender = MON_FEMALE;

        CreateMonWithGenderNatureLetter(&gEnemyParty[0], species, level, USE_RANDOM_IVS, gender, PickWildMonNature(), 0);
        return;
    }

    CreateMonWithNature(&gEnemyParty[0], species, level, USE_RANDOM_IVS, PickWildMonNature());
}
#ifdef BUGFIX
#define TRY_GET_ABILITY_INFLUENCED_WILD_MON_INDEX(wildPokemon, type, ability, ptr, count) TryGetAbilityInfluencedWildMonIndex(wildPokemon, type, ability, ptr, count)
#else
#define TRY_GET_ABILITY_INFLUENCED_WILD_MON_INDEX(wildPokemon, type, ability, ptr, count) TryGetAbilityInfluencedWildMonIndex(wildPokemon, type, ability, ptr)
#endif

```

```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```