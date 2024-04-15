There are a few sets of mod extensions that can be used to customize how your race interacts with the various features of this mod. I will list them here how they should appear in your xml, with the default values. You can simply not include a tag if you want the default value. If there's not a default value shown below, then that setting is not used without being set explicitly.

**Note:** Anything you put on your race will override user settings, so think very carefully about adding settings that aren't important to how your race works. Setting alien love chance makes sense if your race's lore includes being xenophobic or xenophilic; otherwise, don't include it and let the user decide. For reference, user settings are available for sexuality chances, hookup rate, alien love chance, minimum opinion for romance and minimum opinion for hookup.

## Sexuality chances
Custom percentages for distribution of sexuality traits and romantic orientations for asexual pawns. Each set must add up to 100, so if you use this setting you must provide values for all four sexualities and/or orientations. These settings are all available in the mod settings, so if you don't include this, the player's settings will apply instead of the defaults shown below.
```xml
  <li Class="BetterRomance.SexualityChances">
    <sexual>
      <hetero>3</hetero>
      <homo>3</homo>
      <bi>92</bi>
      <none>2</none>
    </sexual>
    <asexual>
      <hetero>5</hetero>
      <homo>5</homo>
      <bi>60</bi>
      <none>30</none>
    </asexual>
  </li>
```
The old syntax is still valid.

## Casual sex settings
Set whether your race cares about cheating, if they'll participate in hookups at all, the rate of hookups and cross species lovin'. Hookup rate and alien love chance are available as mod settings, so if you don't provide those the user's settings will apply. Otherwise the default value shown below will be used. Hookup rate can go up to 200, alien love chance goes up to 100.

Hookup triggers is for the regular casual hookups. Ordered hookup triggers are used for ordering pawns to initiate a hookup. `forBreedingOnly` only works for ordered hookups.

```xml
  <li Class="BetterRomance.CasualSexSettings">
    <caresAboutCheating>True</caresAboutCheating>
    <willDoHookup>True</willDoHookup>
    <canDoOrderedHookup>True</canDoOrderedHookup>
    <hookupRate>100</hookupRate>
    <alienLoveChance>33</alienLoveChance>

    <hookupTriggers>
      <minOpinion>-5</minOpinion>
    </hookupTriggers>

    <orderedHookupTriggers>
      <minOpinion>-5</minOpinion>
      <forBreedingOnly>False</forBreedingOnly>
    </orderedHookupTriggers>
  </li>
```

If you want a trait requirement for ordered hookups, you'll need to add a setting to the TraitDef specifying what races and/or pawnkinds it should apply to. You must provide at least one race or pawnkind. If the trait does not have degrees that field can be omitted.

```xml
  <li Class="BetterRomance.HookupTrait">
    <races>
        <li>ThingDef1</li>
        <li>ThingDef2</li>
    </races>
    <pawnkinds>
        <li>PawnkindDef1</li>
        <li>PawnkindDef2</li>
    </pawnkinds>
    <degrees>
        <li>1</li>
        <li>-1</li>
    </degrees>
  </li>
```

## Regular sex settings
These are intended for races that do not have lifespans similar to humans. Vanilla pawns practically stop having sex at age 80, which doesn't make sense if your race lives 300 years. It also doesn't make sense that they'll never have sex before age 14 if they only live ten years.

In some places min age is used as an absolute, like the chance that an NPC pawn will randomly generate a love relation with a colonist, and others where it's more of a soft cap. When calculating lovin' mtb, for instance, it will never happen at min age - 2, becomes most frequent at min age, stays there until decline age, then becomes less frequent as max age is approached. The min age - 2 thing is me trying to keep the calculations for humans the same as vanilla while removing static numbers as much as possible. Anyways, all that is to say that if you don't like my calculations, it's fairly easy to preempt them. Check the Harmony Patches part of the wiki for help with that.

Min age is also used to determine if a pawn is eligible for romance attempts.

```xml
  <li Class="BetterRomance.RegularSexSettings">
    <minAgeForSex>16</minAgeForSex>
    <maxAgeForSex>80</maxAgeForSex>
    <maxAgeGap>40</maxAgeGap>
    <declineAtAge>30</declineAtAge>
  </li>
```

## Relation settings
Set whether spouses or children are allowed. There's also settings for childbearing ages for each gender, which is mostly used in the random generation of parent/child relations. Max children desired is the number after which a female will never get a random new child. Does not effect births at all, if a pregnancy mod or Biotech is used. Minimum opinion for romance attempts is also in this section.

The various pawnkind tags should only be used if childrenAllowed is false. It is used to provide a different pawnkind when generating parents. Do not use all three, only provide global, or male and female.

```xml
  <li Class="BetterRomance.RelationSettings">
    <spousesAllowed>True</spousesAllowed>
    <childrenAllowed>True</childrenAllowed>
    <pawnKindForParentGlobal></pawnKindForParentGlobal>
    <pawnKindForParentFemale></pawnKindForParentFemale>
    <pawnKindForParentMale></pawnKindForParentMale>
    <minFemaleAgeToHaveChildren>16</minFemaleAgeToHaveChildren>
    <maxFemaleAgeToHaveChildren>45</maxFemaleAgeToHaveChildren>
    <usualFemaleAgeToHaveChildren>27</usualFemaleAgeToHaveChildren>
    <minMaleAgeToHaveChildren>14</minMaleAgeToHaveChildren>
    <maxMaleAgeToHaveChildren>50</maxMaleAgeToHaveChildren>
    <usualMaleAgeToHaveChildren>30</usualMaleAgeToHaveChildren>
    <maxChildrenDesired>3</maxChildrenDesired>
    <minOpinionRomance>5</minOpinionRomance>
  </li>
```

Notes on spouse/child allowed usage:

HAR allows you to set relation chance modifiers for certain relations, but it only patches the generation chance. For children and spouses specifically, there are places the base game will generate those relations without checking generation chances, so HAR's patches do nothing to prevent them. So, if you have a race or pawnkind that should never have spouses or children, simply add the appropriate def mod extension and Way Better Romance will patch those edge cases. Additionally, certain places where vanilla looks for a spouse relation, like trying to find another parent for a generated child, are patched to look at other love relations if spouses are not allowed.

## Love relations
These settings go on a PawnRelationDef instead of a race/pawnkind and are really only useful if you have race specific relations. Set isLoveRelation to true if you want the relation to be considered a love relation. This will automatically make pawns in those relations want to sleep in the same bed, be eligible for breakups, and care about who the other is having sex with, ideo and settings permitting.

When a pawn gets a new lover, vanilla behavior is to break up with lovers and fiances, but not spouses, assuming a new lover is not allowed by their ideoligion. So set shouldBreakForNewLover to true to have your relation treated like lover/fiance, or false to be treated like spouse.

If there is an ex version of this relation, include the defName. If none is provided, ex-lover will be used when they break up.

```xml
  <li Class="BetterRomance.LoveRelations">
    <isLoveRelation>True</isLoveRelation>
    <shouldBreakForNewLover>True</shouldBreakForNewLover>
    <exLoveRelation>defName</exLoveRelation>
  </li>
```

## Biotech Settings
This includes a custom fertility curve and effect of age on child birth outcomes.

```xml
  <li Class="BetterRomance.BiotechSettings">
    <maleFertilityAgeFactor>
      <points>
        <li>(14, 0)</li>
        <li>(18, 1)</li>
        <li>(50, 1)</li>
        <li>(90, 0)</li>
      </points>
    </maleFertilityAgeFactor>
    <femaleFertilityAgeFactor>
      <points>
        <li>(14, 0)</li>
        <li>(20, 1)</li>
        <li>(28, 1)</li>
        <li>(35, 0.5)</li>
        <li>(40, 0.1)</li>
        <li>(45, 0.02)</li>
        <li>(50, 0)</li>
      </points>
    </femaleFertilityAgeFactor>
    <noneFertilityAgeFactor>
      <points>
        <li>(14, 0)</li>
        <li>(18, 1)</li>
        <li>(50, 1)</li>
        <li>(90, 0)</li>
      </points>
    </noneFertilityAgeFactor>
    <ageEffectOnChildbirth>
      <points>
        <li>(14, 0)</li>
        <li>(15, 0.3)</li>
        <li>(20, 0.5)</li>
        <li>(30, 0.5)</li>
        <li>(40, 0.3)</li>
        <li>(65, 0)</li>
      </points>
    </ageEffectOnChildbirth>
</li>
```

Note that HAR also has fertility curves for male and female, so this setting will do nothing if I detect that it is set in HAR for those genders. None is useful for non-gendered races that are still supposed to be capable of reproduction.

~~## Important note!~~
~~If a pawn has settings on both its race and its pawnkind, settings left blank on the pawnkind WILL NOT default to the race settings; the regular default value will be used. So you'll have to make sure any settings on the race that you want to be used are also present on the pawnkind.~~
I now use an improved system that saves settings to a comp on the pawn. First race settings are copied over, then pawnkind settings, and then anything still not assigned is given default values.

## Example

This is the patch I use to add settings to my race if Way Better Romance is installed. You see can in the RegularSexSettings section how I provided the full set for the queen pawnkinds, even though some of the settings are the same as the race above. At the very end, you can see that I have settings to make them almost all bisexual, but if Way Better Romance is not found, I just put the bisexual trait on everyone.

```xml
<Patch>
  <Operation Class="PatchOperationFindMod">
    <mods>
      <li>Way Better Romance</li>
    </mods>
    <match Class="PatchOperationSequence">
      <operations>
        <li Class ="PatchOperationAddModExtension">
          <xpath>Defs/AlienRace.ThingDef_AlienRace[@Name="TWR_RaceBase"]</xpath>
          <value>
            <li Class="BetterRomance.CasualSexSettings">
              <caresAboutCheating>False</caresAboutCheating>
              <willDoHookup>True</willDoHookup>
              <hookupTriggers>
                <minOpinion>0</minOpinion>
              </hookupTriggers>
              <orderedHookupTriggers>
                <minOpinion>-5</minOpinion>
                <forBreedingOnly>False</forBreedingOnly>
              </orderedHookupTriggers>
            </li>
          </value>
        </li>
        <li Class="PatchOperationAddModExtension">
          <xpath>Defs/AlienRace.ThingDef_AlienRace[@Name="TWR_RaceBase"]</xpath>
          <value>
            <li Class="BetterRomance.RegularSexSettings">
              <minAgeForSex>20</minAgeForSex>
              <maxAgeForSex>110</maxAgeForSex>
              <maxAgeGap>60</maxAgeGap>
              <declineAtAge>60</declineAtAge>
            </li>
          </value>
        </li>
        <li Class="PatchOperationAddModExtension">
          <xpath>Defs/PawnKindDef[@Name="TWR_QueenBase" or defName="TWR_PlayerQueen"]</xpath>
          <value>
            <li Class="BetterRomance.RegularSexSettings">
              <minAgeForSex>20</minAgeForSex>
              <maxAgeForSex>110</maxAgeForSex>
              <maxAgeGap>80</maxAgeGap>
              <declineAtAge>80</declineAtAge>
            </li>
          </value>
        </li>
        <li Class="PatchOperationAddModExtension">
          <xpath>Defs/AlienRace.ThingDef_AlienRace[@Name="TWR_RaceBase"]</xpath>
          <value>
            <li Class="BetterRomance.RelationSettings">
              <maxFemaleAgeToHaveChildren>100</maxFemaleAgeToHaveChildren>
              <maxMaleAgeToHaveChildren>100</maxMaleAgeToHaveChildren>
              <spousesAllowed>False</spousesAllowed>
              <minFemaleAgeToHaveChildren>25</minFemaleAgeToHaveChildren>
              <usualFemaleAgeToHaveChildren>35</usualFemaleAgeToHaveChildren>
              <minMaleAgeToHaveChildren>25</minMaleAgeToHaveChildren>
              <usualMaleAgeToHaveChildren>35</usualMaleAgeToHaveChildren>
              <maxChildrenDesired>15</maxChildrenDesired>
            </li>
          </value>
        </li>
        <li Class="PatchOperationAddModExtension">
          <xpath>Defs/PawnKindDef[@Name="TWR_QueenBase" or defName="TWR_PlayerQueen"]</xpath>
          <value>
            <li Class="BetterRomance.RelationSettings">
              <maxFemaleAgeToHaveChildren>150</maxFemaleAgeToHaveChildren>
              <maxMaleAgeToHaveChildren>150</maxMaleAgeToHaveChildren>
              <spousesAllowed>False</spousesAllowed>
              <minFemaleAgeToHaveChildren>25</minFemaleAgeToHaveChildren>
              <usualFemaleAgeToHaveChildren>35</usualFemaleAgeToHaveChildren>
              <minMaleAgeToHaveChildren>25</minMaleAgeToHaveChildren>
              <usualMaleAgeToHaveChildren>35</usualMaleAgeToHaveChildren>
              <maxChildrenDesired>15</maxChildrenDesired>
            </li>
          </value>
        </li>
        <li Class="PatchOperationAddModExtension">
          <xpath>Defs/PawnKindDef[defName="TWR_NPCWarrior" or defName="TWR_PlayerWarrior"]</xpath>
          <value>
            <li Class="BetterRomance.RelationSettings">
              <childrenAllowed>False</childrenAllowed>
              <pawnKindForParentFemale>TWR_NPCQueen</pawnKindForParentFemale>
              <pawnKindForParentMale>TWR_NPCConsort</pawnKindForParentMale>
              <maxFemaleAgeToHaveChildren>100</maxFemaleAgeToHaveChildren>
              <maxMaleAgeToHaveChildren>100</maxMaleAgeToHaveChildren>
              <spousesAllowed>False</spousesAllowed>
              <minFemaleAgeToHaveChildren>25</minFemaleAgeToHaveChildren>
              <usualFemaleAgeToHaveChildren>35</usualFemaleAgeToHaveChildren>
              <minMaleAgeToHaveChildren>25</minMaleAgeToHaveChildren>
              <usualMaleAgeToHaveChildren>35</usualMaleAgeToHaveChildren>
              <maxChildrenDesired>15</maxChildrenDesired>
            </li>
          </value>
        </li>
        <li Class="PatchOperationAddModExtension">
          <xpath>Defs/PawnRelationDef[defName="RelationConsort"]</xpath>
          <value>
            <li Class="BetterRomance.LoveRelations">
              <isLoveRelation>True</isLoveRelation>
              <shouldBreakForNewLover>False</shouldBreakForNewLover>
              <exLoveRelation>RelationExConsort</exLoveRelation>
            </li>
          </value>
        </li>
        <li Class="PatchOperationAddModExtension">
          <xpath>Defs/AlienRace.ThingDef_AlienRace[defName="AeriatRace"]</xpath>
          <value>
            <li Class="BetterRomance.BiotechSettings">
              <maleFertilityAgeFactor>
                <points>
                  <li>(14, 0)</li>
                  <li>(18, 1)</li>
                  <li>(50, 1)</li>
                  <li>(90, 0)</li>
                </points>
              </maleFertilityAgeFactor>
              <femaleFertilityAgeFactor>
                <points>
                  <li>(14, 0)</li>
                  <li>(20, 1)</li>
                  <li>(28, 1)</li>
                  <li>(35, 0.5)</li>
                  <li>(40, 0.1)</li>
                  <li>(45, 0.02)</li>
                  <li>(50, 0)</li>
                </points>
              </femaleFertilityAgeFactor>
              <ageEffectOnChildbirth>
                <points>
                  <li>(20, 0)</li>
                  <li>(23, 0.3)</li>
                  <li>(25, 0.5)</li>
                  <li>(40, 0.5)</li>
                  <li>(100, 0.3)</li>
                  <li>(120, 0)</li>
                </points>
              </ageEffectOnChildbirth>
            </li>
          </value>
        </li>

        <li Class="PatchOperationAddModExtension">
          <xpath>Defs/AlienRace.ThingDef_AlienRace[@Name="TWR_RaceBase"]</xpath>
          <value>
            <li Class="BetterRomance.SexualityChances">
              <sexual>
                <hetero>3</hetero>
                <homo>3</homo>
                <bi>92</bi>
                <none>2</none>
              </sexual>
              <asexual>
                <hetero>5</hetero>
                <homo>5</homo>
                <bi>60</bi>
                <none>30</none>
              </asexual>
            </li>
          </value>
        </li>
      </operations>
    </match>
    <nomatch Class="PatchOperationAdd">
      <xpath>Defs/AlienRace.ThingDef_AlienRace[@Name="TWR_RaceBase"]/alienRace/generalSettings/forcedRaceTraitEntries</xpath>
      <value>
        <li>
          <defName>Bisexual</defName>
        </li>
      </value>
    </nomatch>
  </Operation>

</Patch>
```