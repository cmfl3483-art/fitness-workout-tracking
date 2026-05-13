# Equipment Context in Workout Analysis

## The Smith Machine ↔ Free Barbell Trap

When the same exercise name maps to different equipment, weight comparisons are misleading.

### Real example from session (2026-05-11)

```sql
-- Example: same exercise name, different equipment
2026-01-06  杠铃卧推 (平板)   60kg x 6组
2026-04-14  自由杠铃卧推       50kg x 4x10   -- looks like "regression"
2026-04-29  自由杠铃卧推       60kg x 4x6    -- back to 60kg
2026-05-11  杠铃卧推          60kg x 4x10
```

**What the user corrected**: The January 60kg was likely on a Smith machine or a different setup. The April 50kg was starting free barbell bench press fresh — which is MUCH harder (needs shoulder stabilizers, core bracing, bar path control). Going from 50kg to 60kg in 3 weeks on free barbell is actually **great progress**, not a regression.

### How to detect equipment changes

Check the exercise_name column for these qualifiers:

| Qualifier | Equipment | Notes |
|-----------|-----------|-------|
| No qualifier ("杠铃卧推", "深蹲") | Likely Smith machine (common gym default) | Context-dependent |
| "自由杠铃卧推", "自由杠铃" | Free barbell | Harder, expect ~10-15% lower weight |
| "史密斯杠铃卧推", "史密斯深蹲" | Smith machine | Easier, expect higher weight |
| "哑铃..." | Dumbbell | Per-hand weight, compare to ~40% of barbell |
| "自重..." | Bodyweight | Usually around user bodyweight |
| Includes description e.g. "(整体厚度/核心稳定)" | Free barbell | Comment within name indicates free weight |

### If you can't tell from the name

Look at the raw calendar/import text. Later entries (April-May 2026 in this dataset) have rich descriptions in the exercise_name field that were concatenated from calendar descriptions.

### Rule of thumb for data presentation

When showing a weight progression that has gaps or qualitative changes in exercise_name:
1. **Group by exact exercise_name** before analyzing trends
2. Flag transitions: "Note: this changed from Smith to free bar here"
3. Never call a ~10-15% drop combined with an equipment change a "regression"
4. A quick recovery (50kg → 60kg in 3 weeks) is always impressive on free weights
