# Quiver - ClassicAPI

ClassicAPI adaptation of [SabineWren's Quiver](https://github.com/SabineWren/Quiver) for the Vanilla 1.12.1 client, with a focus on OctoWoW/Turtle WoW reliability.

**Current build:** `3.7.0-Octo5-LegacyRotation1`  
**Requires:** [ClassicAPI](https://github.com/brues-code/ClassicAPI) **1.14.0 or newer**  
**Optional:** [nampower](https://github.com/brues-code/nampower) and [UnitXP_SP3](https://codeberg.org/konaka/UnitXP_SP3/wiki) -- detected automatically, see [Optional client mod enhancements](#optional-client-mod-enhancements).

Use `/quiver` or `/qq` to open the configuration menu.

> [!NOTE]
> This fork replaces several Vanilla-era inference methods with ClassicAPI's spellcast, movement, aura, and range APIs. It is currently distributed with automatic diagnostics enabled so intermittent player reports can be investigated from SavedVariables.

<img src="https://raw.githubusercontent.com/SabineWren/Quiver/main/Media/Config_UI_0f9e20.jpg" height="400px">

## Installation

1. Install [ClassicAPI](https://github.com/brues-code/ClassicAPI) **1.14.0 or newer** first -- Quiver won't load without it.
2. Download or clone this repository.
3. Copy the whole folder into your WoW installation's `Interface/AddOns/` directory, so the path reads `Interface/AddOns/Quiver/Quiver.toc`.
4. Restart the client (or `/reload` if it's already running) and enable **Quiver** on the AddOns screen if it isn't already checked.
5. Optional: install [nampower](https://github.com/brues-code/nampower) and/or [UnitXP_SP3](https://codeberg.org/konaka/UnitXP_SP3/wiki) for the enhancements described in [Optional client mod enhancements](#optional-client-mod-enhancements) below -- both are detected automatically, nothing to configure.

## Features

- [Aspect Tracker](#aspect-tracker)
- [Auto Shot Timer](#auto-shot-timer)
- [Castbar](#castbar)
- [Range Indicator](#range-indicator)
- [Tranq Shot Announcer](#tranq-shot-announcer)
- [Trueshot Aura Alarm](#trueshot-aura-alarm)
- [Macro API](#macro-api)
- [Automatic Diagnostics](#automatic-diagnostics)

### Aspect Tracker

Never lose track of your current aspect.

<table>
   <tr>
      <td>None</td>
      <td>Pack</td>
      <td>Cheetah</td>
   </tr>
   <tr>
      <td><img src="https://raw.githubusercontent.com/SabineWren/Quiver/main/Media/Aspect_None.png" height="64px"></td>
      <td><img src="https://raw.githubusercontent.com/SabineWren/Quiver/main/Media/Aspect_Pack.png" height="64px"></td>
      <td><img src="https://raw.githubusercontent.com/SabineWren/Quiver/main/Media/Aspect_Cheetah.jpg" height="64px"></td>
   </tr>
</table>

- No warning UI while the normal Hawk state is active.
- Displays the Hawk texture when no aspect is enabled.
- Highlights Aspect of the Pack.
- Hides appropriately while travelling by taxi when frames are locked.
- Aura state is read through ClassicAPI rather than tooltip/texture guessing.

### Auto Shot Timer

<figure>
   <figcaption>Shooting</figcaption>
   <img src="https://raw.githubusercontent.com/SabineWren/Quiver/main/Media/Bar_1_Shooting.jpg" height="180px">
</figure>
<figure>
   <figcaption>Reloading</figcaption>
   <img src="https://raw.githubusercontent.com/SabineWren/Quiver/main/Media/Bar_2_Reloading.jpg" height="180px">
</figure>

Tracks the Auto Shot aim and reload phases from confirmed ClassicAPI spellcast events and real player movement speed.

This fork no longer relies on `ITEM_LOCK_CHANGED`, map-coordinate movement checks, action-icon matching, or instant-shot guessing to determine when an Auto Shot fired.

Inspired by:
- [HunterSwissKnife](https://github.com/anstellaire/HunterSwissKnife)
- [YaHT](https://github.com/Aviana/YaHT/tree/1.12.1)

### Castbar

<img src="https://raw.githubusercontent.com/SabineWren/Quiver/main/Media/Bar_3_Casting.jpg" height="180px">

Shows:
- Aimed Shot
- Multi-Shot
- Steady Shot

Cast timing comes from `C_Spell.UnitCastingInfo("player")` and ClassicAPI cast GUIDs, so macros, corrected server cast durations, failed casts, and interruptions do not depend on Quiver replacing `CastSpell`, `CastSpellByName`, or `UseAction`.

### Range Indicator

[<img src="https://raw.githubusercontent.com/SabineWren/Quiver/main/Media/Range_Indicator_Thumbnail.jpg" height="180px">](https://youtu.be/UxLJJ1ne52E)

Based on [Egnar](https://github.com/Medeah/Egnar).

The ClassicAPI build checks range directly by numeric spell ID with `C_Spell.IsSpellInRange`.

- No dedicated copy of Wing Clip, Hunter's Mark, Auto Shot, Scare Beast, or Scatter Shot is required on an action bar.
- Abilities can be used through macros without breaking the range display.
- Wing Clip can be used as the melee-distance probe even before it has been learned.

### Tranq Shot Announcer

<img src="https://raw.githubusercontent.com/SabineWren/Quiver/main/Media/Tranq_UI.png">

Shows the Tranquilizing Shot cooldown of hunters and can announce Tranq casts and failures.

Announcements obey the configured **None / Say / Raid** channel. The ClassicAPI build correlates failures with a recent confirmed Tranq instead of treating unrelated combat failures as a Tranq miss.

### Trueshot Aura Alarm

<table>
   <tr>
      <td>None</td>
      <td>Expiring</td>
   </tr>
   <tr>
      <td><img src="https://raw.githubusercontent.com/SabineWren/Quiver/main/Media/Trueshot_None.png" height="64px"></td>
      <td><img src="https://raw.githubusercontent.com/SabineWren/Quiver/main/Media/Trueshot_Low.png" height="64px"></td>
   </tr>
</table>

If Trueshot Aura is talented, Quiver tracks the real aura and remaining duration and warns when it needs to be recast.

### Macro API

Quiver exposes several helpers for hunter macros.

#### Auto Shot timing

- `Quiver.GetSecondsRemainingReload()`
- `Quiver.GetSecondsRemainingShoot()`
- `Quiver.PredMidShot()`
- `Quiver.CastNoClip(spellName)`

Example:

```lua
/run local a,b=Quiver.GetSecondsRemainingShoot(); local c=a and b < -0.25; local f=c and CastSpellByName or Quiver.CastNoClip; f("Steady Shot")
```

#### CastShotRotation (MM Hunter Macro — Turtle WoW 1.18.1)

`/run Quiver.CastShotRotation()` is a **single-keybind Marksmanship (MM) Hunter shot-rotation macro built specifically for Turtle WoW 1.18.1**. It handles Turtle WoW's Enhanced Ammunition procs and Aimed Shot cooldown reset "fishing" automatically.

```lua
/run Quiver.CastShotRotation()
```

Priority on every call:

1. **Consume Enhanced Ammunition procs** from a prior Aimed Shot (`58111` Enchanted -> Arcane Shot, `58110` Poisonous -> Serpent Sting, `58109` Explosive -> Multi-Shot) -> cast that shot, unless it is on a real cooldown or (with nampower) just proved `IMMUNE` against the current target (skipped for 20s per target so it does not stall).
2. **Aimed Shot** if off cooldown -> cast it.
3. **Cooldown-reset fishing** while Aimed Shot is on cooldown -> strictly alternate Steady Shot and Arcane Shot on each press (landing either one, or Aimed Shot itself, can reset Aimed Shot's cooldown in Turtle WoW 1.18.1). The alternation only advances on presses that actually cast something, so it stays 1:1 even when spammed continuously.

Every branch goes through the same no-clip guard as the example above -- it will never clip your pending Auto Shot any more than that macro would, and will not interrupt/restart a cast already in flight either.

#### CastShotRotationLegacy

The original (3.3.0-era) rotation, kept available separately for comparison: proc -> Aimed Shot if ready -> otherwise always plain Steady Shot. No Steady/Arcane fishing while Aimed Shot is on cooldown, and no skip logic for a proc whose shot is on cooldown or immune -- it will stall on those the way `CastShotRotation` used to before 3.6.1/3.6.3. Still gets the underlying no-clip and cooldown-detection fixes, since those live in shared helpers rather than in the rotation logic itself.

```lua
/run Quiver.CastShotRotationLegacy()
```

#### CastPetAction

Find and cast a pet action if possible.

```lua
/run Quiver.CastPetAction("Furious Howl"); CastSpellByName("Multi-Shot")
```

#### FdPrepareTrap

Spammable Feign Death / trap preparation helper. It checks Feign Death cooldown, trap cooldown, player combat, and pet combat, then handles Feign Death and pet passive/follow state.

```lua
-- Standard trap macro for most servers
/run CastSpellByName("Frost Trap"); Quiver.FdPrepareTrap()

-- Workaround for Turtle WoW CC2
/run --CastSpellByName("Freezing Trap")
/run Quiver.FdPrepareTrap(); CastSpellByName("Freezing Trap")
```

> [!WARNING]
> `FdPrepareTrap()` can pull your pet back even while your character is stunned or otherwise unable to act.

> [!NOTE]
> The macro examples above use English spell names. Use your client's localized spell names where a macro calls `CastSpellByName` directly.

## Automatic Diagnostics

`3.1.5-Octo5-Diag1` and newer builds record a bounded diagnostic trace automatically. Players do **not** need to enable debugging before an intermittent issue occurs.

If something visibly goes wrong, add a marker as soon as possible:

```text
/qdiag mark short description of what happened
```

Useful commands:

- `/qdiag status`
- `/qdiag mark <description>`
- `/qdiag snapshot`
- `/qdiag selftest`
- `/qdiag stop`
- `/qdiag start`
- `/qdiag clear`

After testing, use `/reload` or exit WoW normally so SavedVariables are written, then send:

```text
WTF\Account\<account folder>\SavedVariables\Quiver.lua
```

The trace is stored in `Quiver_Diagnostics`. It records Quiver/ClassicAPI runtime state such as spellcast events, cast timing, movement speed, range decisions, aura state, FPS/latency snapshots, and Quiver module transitions.

> [!IMPORTANT]
> The diagnostic trace may contain in-game character names and combat text. It does **not** contain the account password and Quiver does not upload the trace anywhere.

The recorder keeps the newest evidence in a rolling buffer, so a bug that occurs late in a long play session can still be captured.

## Optional client mod enhancements

Quiver detects [nampower](https://github.com/brues-code/nampower) and [UnitXP_SP3](https://codeberg.org/konaka/UnitXP_SP3/wiki) automatically at login (no configuration needed) and reports whichever it found:

```text
Quiver Octo: detected nampower 4.5.2, UnitXP_SP3 -- using enhanced timing/range where applicable.
```

Neither is required. Every check is safely guarded, and Quiver's ClassicAPI-only behavior is exactly what runs when they aren't installed.

- **Range Indicator** appends a live numeric distance from UnitXP_SP3, e.g. `Short Range (18.4y)`. The range classification itself (Melee/Dead Zone/Ranged/etc.) is unaffected -- it's still driven entirely by server-confirmed spell-range checks. Disable the suffix with `Quiver_Store.ModuleStore.RangeIndicator.ShowDistanceYards = false`.
- **Castbar** reads nampower's real-time remaining/duration instead of a local clock delta, removing frame-timing jitter from the bar, and reacts to nampower's pushback event immediately.
- **Auto Shot Timer** cross-checks its casted-shot state against nampower each frame and self-corrects if a `STOP`/`FAILED` event is ever lost, instead of leaving the bar stuck.
- **`Quiver.CastShotRotation()`** (macro API, see below) uses `C_UnitAuras`/SuperWoW's `GetPlayerBuffID` to detect ammo procs by spell ID, and nampower/ClassicAPI cooldown checks for the Aimed Shot / Steady Shot decision.
- **Tranq Shot Announcer** uses nampower's `SPELL_MISS_SELF` event for exact miss/resist/dodge/etc. detection on your own Tranquilizing Shot, instead of parsing localized combat-log text.
- **`Quiver.CastShotRotation()`** also uses `SPELL_MISS_SELF` to detect when an ammo-proc shot (Arcane Shot/Serpent Sting/Multi-Shot) is immune against the current target, and skips retrying it for 20s instead of stalling on an unconsumable proc.

SuperWoW is also used directly by `Quiver.CastShotRotation()`'s proc detection (`GetPlayerBuffID`) as an independent fallback alongside ClassicAPI's own by-ID aura lookups. [VanillaHelpers](https://github.com/isfir/VanillaHelpers) is detected (visible in `/qdiag` output) for future use, but nothing in the current build reads data from it.

## ClassicAPI changes in this fork

The current stabilization pass also includes fixes for:

- ClassicAPI startup/version validation.
- Correct `C_Spell.UnitCastingInfo` namespace use.
- Auto Shot event-order/FPS issues.
- Aimed Shot macro and incorrect-duration behavior.
- Same-icon spell/action collisions.
- Aspect taxi visibility.
- Trueshot and Tranq event handling.
- Disabled configuration buttons still accepting clicks.
- Border-style callback dispatch.
- UI-scale CVar parsing.
- Trinket bag/item identity handling.
- SavedVariables migration spelling.

See [Changelog.md](Changelog.md) for version history and [AUDIT-OCTOWOW.md](AUDIT-OCTOWOW.md) for the stabilization audit.

## Credits

- Original addon and design: [SabineWren/Quiver](https://github.com/SabineWren/Quiver)
- ClassicAPI: [brues-code/ClassicAPI](https://github.com/brues-code/ClassicAPI)
- OctoWoW / ClassicAPI compatibility work: this fork

The screenshots above are from the original Quiver repository and are used here to document the inherited UI/features.

## Test status

The current build (see the version badge at the top) is the active **player-test candidate**. Static validation and the ClassicAPI interface audit are complete for this branch, while automatic diagnostics remain enabled specifically to capture server/runtime behavior that cannot be proven from static inspection alone.
