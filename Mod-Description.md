Romance overhaul with support for alien race mods.

* Assigns all adult pawns a sexuality trait, gay, straight, bisexual, or asexual.
* **This does not use a trait slot! Sexuality traits are assigned after all other traits are generated.**
* Asexual pawns will be assigned romantic orientations with adjustable percentages.
* Adds faithful and philanderer traits.
* Adds 'romantic fun' as a joy type: pawns will seek out casual hookups for recreation.
* Adds dates and hangouts as an option for 'social' joy type: pawns will ask others out on dates or to hang out for recreation.
* Changes some vanilla calculations to be a little more progressive. Gay people can be parents too!
* Mod settings allow you to change the distribution of sexuality traits, rate of hookups and dates, rate of cross species lovin', and chance of cheating.
* A whole bunch of def mod extensions for race modders to use to further customize their race.

You might think this sounds very similar to Rainbeau's Rational Romance, and that's because it is! I started with one of Mlie's reuploads and then went over every line of code, making adjustments and comparing things to current vanilla code. A lot of code has been completely redone. Then I added a robust set of def mod extensions that other modders can use to control how their content interacts with Way Better Romance, along with a bunch of new Harmony Patches to apply those settings. Mostly intended for race mods that use the Humanoid Alien Races Framework, all settings can also be added to pawnkinds and HAR is not required for this mod to work. Please check out the wiki on github for instructions on using these features.

## Minor Changes from Rational Romance
* Adjusted mood/opinion stacking for lovin' memory.
* Changed assigning orientation to existing pawns that are already in relationships to take settings into account more instead of just defaulting to bisexual if the chosen orientation doesn't match.
* Code optimization.
* Added jobs to stop hookup attempts.
* Pawns will not accept or make marriage proposals if their race/pawnkind does not allow spouses. (I do not change spouse relation generation chances, since that can be done with HAR)
* Does not reduce secondary lovin chance factor to 0 if partner is the wrong gender for the initiator's orientation, just makes it very low.
* Updated a lot of code to reflect improvements/changes in the base game.
* Changed romance attempt selection weight to only check the initiator's current love relations, and not the recipient's.
* Alien love chance will not apply to races that are marked as not xenophobic towards each other with HAR.
* Pawns with existing partners can still initiate hookups, and will consider asking partners they don't share a bed with.
* Dates are no longer limited to existing relationships.
* Asexual pawns will participate in dates.
* Made it more likely for underage pawns to be attracted to other underage pawns. (In human terms, this is 14-21)
* Pawns will no longer ask the same pawn for a hookup multiple times in a row. If a pawn says no, they cannot ask that person again for about a day.

## Minor Changes from Vanilla
* Default minimum age for pawns to generate as lovers changed from 14 to 16.
* Changed default age for sex drive to start declining from 25 to 30.
* Made age gap factor in relation generation chance more forgiving.
* Removed anti-gay bias in LovePartnerRelationGenerationChance.
* Some places that just grabbed the first love partner have been changed to grab the most liked partner, where that makes sense.
* Removed a calculation that seemed designed to keep humans under age 18 from having lovers. With changes mentioned above, young pawns should mostly be considering other young pawns, so I don't think this additional check is necessary anymore.
* The effect of beauty spectrum traits now goes from 0.3 to 1.6 instead of 0.3 to 2.3, and uses the beauty of both pawns to give more varied results.

## Major Changes
* Added def mod extensions so race authors can define their own sexuality settings per race; if not defined user settings apply.
* Def mod extension added to disallow hookups and to disregard cheating considerations. Can also set hookup rate and alien love chance. (Make sure you disable the cheating thoughts with HAR as well!)
* Def mod extension added to define age related lovin' preferences; min/max age for lovin', max age gap, etc.
* Def mod extension added to define a custom age curve for the fertility stat.
* Extensions can also be added to a pawnkind, which will override settings from the race.
* Most hard coded calculations related to age have been redone to use race/pawnkind settings, if those are present. If you find any I've missed please let me know.
* Made code to check if pawns consider an interaction cheating easier to use.
* Took out the polyamorous trait from Rational Romance. This functionality is currently provided by ideoligions, and trying to get that to work with the trait is proving to be too cumbersome. I may add it back later but will start from scratch and not use Rational Romance as a base for that.
* Removed the gender variations based on culture from Rational Romance. I think the implementation is at odds with the current state of the game. I might add a similar feature later, but I have to think about how to handle it.
* Asexual pawns have a stat called 'sex repulsion', which ranges from 0%-100%. Pawns with repulsion above 80% will never agree to lovin' and will only accept marriage proposals from another asexual pawn. With repulsion between 80% and 50%, they will only agree to lovin' with existing partners. Pawns with repulsion below 50% can accept hookups from anyone, but their chance of accepting scales with their repulsion. If an asexual pawn does any lovin' their thoughts about it scale with their repulsion, and can be negative. Asexual pawns will still never initiate lovin' no matter their sex repulsion.
* Sex repulsion can be changed in dev mode.
* Asexual pawns are also given a romantic orientation, instead of always being biromantic. If added to an existing game, anyone with the vanilla asexual trait will become aromantic.
* Added hangouts. Basically a copy of dates, but will be used when a pawn picks a partner they're not actually romantically attracted to.
* Added ordered hookups. Very similar to the romance button added with Biotech, this allows you to order a pawn to ask another pawn to hook up. They can't be forced to ask someone outside of their orientation and the other party still has to agree, though there is a 20% boost to the acceptance chance.
* Joy need can be added to prisoners and slaves to allow them to attempt hookups as recreation.
* Non-hostile visitors can end up on the potential partner list for a hook up/date/hangout.

## Interaction with Ideology
* Additional spouses/lovers are possible if ideoligion allows.
* Pawns from ideoligions with the "Lovin' - Free and Approved" precept don't care about cheating or being cheated on.
* Pawns only consider their ideoligion when deciding if an action is cheating, but partners from different ideoligions can still get upset about it. Those with the faithful trait will consider their partners' ideoligions.
* Precepts that limit lovin' to spouses only have a chance to agree to extra-marital lovin' anyways. 1% for Horrible, 10% for Strict, 20% for Moderate, and 40% for Mild.
* Adds a precept for no spouses, which prevents marriage.
* Adds a lover count issue, which allows more lovers in addition to the allowed spouses.

## Interaction with Biotech
* Pregnancy is possible from hookups, with the same chances as vanilla.
* Pre-empt assigning orientation traits so that user settings can be used.
* Support for custom age based fertility curves.
* Right click romancing now only looks at the initiator's orientation, to align with changes to regular romance attempts.
* Pawns with the Non-senescent gene will not have their sex drive reduced by age.

## Planned Features
* Might add a way for users to overwrite a race's settings, or at the very least view them somehow.
* Additional activities for dates/hangouts.
* Play dates for kids.
* Functionality for long distance relationships. When a caravan randomly contains a lover or spouse that your colonist didn't tell you about until they showed up, there should be some way to either ask them to join the colony, or use the comms console to communicate and continue the relationship.
