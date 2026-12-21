# RTA Gear Tool

A gear planner for Epic Seven RTA. Load your inventory, pick the heroes you play, and it works out the best builds for all of them at once from the gear you own. Pieces go where they matter most.

Everything runs in your browser. Your inventory never leaves your computer.

## How to use it

1. Open the site (or `index.html` in a browser).
2. Import your inventory: a Fribbels optimizer file (`gear.txt` or `autosave.json`) or a compatible inventory JSON export.
3. Pick your heroes. Higher in your pick order means first claim on gear.
4. Press **Calculate plan**. Each hero card shows the planned build, what changed from what it wears now, and where every piece comes from.

## What it aims for

- **Real Legend builds, not inflated targets.** Targets start from what Legend-rank players actually run (the 25% mark), and from a high-level community build guide and a high-ranked player's builds. The targets are a floor: a hero keeps getting better past them, especially in the stat it scales with (HP, Attack or Defense).
- **What each hero wants.** Every hero has its own sets, main stats and priorities. Openers push speed. Crit DPS aim for 100% crit chance. HP-scaling tanks and bruisers favour HP over Defense.
- **The whole roster.** It doesn't stop at one hero. It plans every pick together, keeps a build you already wear if it can't be beaten, and only takes gear from a lower pick when that's worth it overall.

## Per-hero settings

Click a hero to set:

- **Build:** the ways that hero is commonly built (for example a slow or a fast Effectiveness build), or an archetype from the ones that fit that hero.
- **Sets** it must run.
- **Speed floor and cap.**
- **Stat limits and targets:** a floor, a cap or an aim for any stat, plus Effective HP, Damage (Attack with average crit) and Max crit damage.
- **Keep current build.**

Settings are saved in your browser. **Reset my settings** in the options clears them.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app |
| `rules.json` | Per-hero build rules (sets, main stats, stat targets, alternate builds) |
| `img/` | Hero icons |
| `favicon.png` | Site icon |

To change how a hero is built, edit its entry in `rules.json`.

## Notes

- Not affiliated with Smilegate or STOVE. Epic Seven and its hero names belong to their owners.
- Results depend on your inventory export. Export again after you enhance, reforge or sell gear.
