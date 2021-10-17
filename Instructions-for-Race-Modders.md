# Instructions for Race Modders

There are a few sets of mod extensions that can be used to customize how your race interacts with the various features of this mod. I will list them here how they should appear in your xml, with the default values. You can simply not include a tag if you want the default value. If there's not a default value shown below, then that setting is not used without being set explicitly.

## Sexuality chances
Custom percentages for distribution of sexuality traits. These must add up to 100, so if you use this setting you must provide values for all four sexualities. These settings are all available in the mod settings, so if a player has changed them, their settings will apply instead of the defaults shown below.
```xml
  <li Class="BetterRomance.SexualityChances">
    <asexualChance>10</asexualChance>
    <bisexualChance>50</bisexualChance>
    <gayChance>20</gayChance>
    <straightChance>20</straightChance>
  </li>
```

## Casual sex settings
Set whether your race cares about cheating, if they'll participate in hookups at all, the rate of hookups and cross species lovin'.
Hookup rate and alien love chance are available as mod settings, so if you don't use those the user's settings will apply.
Otherwise the default value shown below will be used.
Hookup triggers is for the regular casual hookups. Ordered hookup triggers are used for ordering pawns to initiate a hookup.
These triggers are not fully implemented yet.

```xml
  <li Class="BetterRomance.CasualSexSettings">
    <caresAboutCheating>True</caresAboutCheating>
    <willDoHookup>True</willDoHookup>
    <hookupRate>100</hookupRate>
    <alienLoveChance>33</alienLoveChance>
    <hookupTriggers>
      <minOpinion>-5</minOpinion>
      <hasTrait>defName</hasTrait>
      <mustBeFertile>False</mustBeFertile>
    </hookupTriggers>
    <orderedHookupTriggers>
      <minOpinion>-5</minOpinion>
      <hasTrait>defName</hasTrait>
      <mustBeFertile>False</mustBeFertile>
    </orderedHookupTriggers>
  </li>
```

## Regular sex settings
These are intended for races that do not have lifespans similar to humans. Vanilla pawns practically stop having sex at age 80, which doesn't make sense if your race lives 300 years. It also doesn't make sense that they'll never have sex before age 14 if they only live ten years.

In some places min age is used as an absolute, like the chance that an NPC pawn will randomly generate a love relation with a colonist, and others where it's more of a soft cap.
When calculating lovin' mtb, for instance, it will never happen at min age - 2, becomes most frequent at min age, stays there until decline age, then becomes less frequent as max age is approached. The min age - 2 thing is me trying to keep the calculations for humans the same as vanilla while removing static numbers as much as possible. Anyways, all that is to say that if don't like my calculations, it's fairly easy to preempt them. Check the Harmony Patches part of the wiki for help with that.

```xml
  <li Class="BetterRomance.RegularSexSettings">
    <minAgeForSex>16</minAgeForSex>
    <maxAgeForSex>80</maxAgeForSex>
    <maxAgeGap>40</maxAgeGap>
  </li>
```

## Relation settings
Set whether spouses or children are allowed. There's also settings for childbearing ages for each gender, which is mostly used in the random generation of parent/child relations. Max children desired is the number after which a female will never get a random new child. Does not effect births at all, if a pregnancy mod is used. Minimum opinion for romance attempts is also in this section.

```xml
  <li Class="BetterRomance.RelationSettings">
    <spousesAllowed>True</spousesAllowed>
    <childrenAllowed>True</childrenAllowed>
    <minFemaleAgeToHaveChildren>16</minFemaleAgeToHaveChildren>
    <maxFemaleAgeToHaveChildren>45</maxFemaleAgeToHaveChildren>
    <usualFemaleAgeToHaveChildren>27</usualFemaleAgeToHaveChildren>
    <minMaleAgeToHaveChildren>14</minMaleAgeToHaveChildren>
    <maxMaleAgeToHaveChildren>50</maxMaleAgeToHaveChildren>
    <usualMaleAgeToHaveChildren>30</usualMaleAgeToHaveChildren>
    <maxChildrenDesired>3</maxChildrenDesired>
  </li>
```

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

## Important note!
If a pawn has settings on both its race and its pawnkind, settings left blank on the pawnkind WILL NOT default to the race settings; the regular default value will be used. So you'll have to make sure any settings on the race that you want to be used are also present on the pawnkind.