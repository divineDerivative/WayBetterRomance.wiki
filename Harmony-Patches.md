For any of the prefix Harmony patches, you can write your own version and choose whether yours or mine is used. Especially for age related changes, I would recommend that you include your own so your race will behave correctly age wise even if Way Better Romance is not installed.

If you're fine with my calculations, add `[HarmonyAfter(new string[] { "rimworld.divineDerivative.romance" })]` before your patch, and make sure it returns true if it doesn't apply to your race. This will cause your patch to never run if Another Romance Mod is installed, and if its not, it won't interfere with other race's patches.

If you want to do your own calculations, add `[HarmonyBefore(new string[] { "rimworld.divineDerivative.romance" })]` before your patch, and again make sure it returns true if it doesn't apply to your race.

For postfix patches, if you don't like what I've done, you'll just have to recalculate the whole thing. Most age related patches are prefixes though.

## Example
Here is an example patch to make age related changes only to my race and only if Way Better Romance is not installed.

```csharp
    [HarmonyPatch(typeof(LovePartnerRelationUtility), "GetGenerationChanceAgeFactor")]
    [HarmonyAfter(new string[] { "rimworld.divineDerivative.romance" })]
    public static class LovePartnerRelationUtility_GetGenerationChanceAgeFactor
    {
        public static bool Prefix(Pawn p, ref float __result)
        {
            if (Utilities.IsRaksuran(p))
            {
                __result = Mathf.Clamp(GenMath.LerpDouble(20f, 35f, 0f, 1f, p.ageTracker.AgeBiologicalYearsFloat), 0f, 1f);
                return false;
            }
            return true;
        }
    }
```