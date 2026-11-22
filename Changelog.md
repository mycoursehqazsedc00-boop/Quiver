# 3.7.0-Octo5-LegacyRotation1

Added `Quiver.CastShotRotationLegacy()` alongside `Quiver.CastShotRotation()`, so both the original and current rotation logic are available as separate, independently bindable macros:

- `Quiver.CastShotRotation()` -- current (3.6.3): proc (skipping one that's on cooldown or just proved immune) -> Aimed Shot if ready -> Steady/Arcane fishing while Aimed Shot is on cooldown.
- `Quiver.CastShotRotationLegacy()` -- original (3.3.0-era): proc (no skip logic at all) -> Aimed Shot if ready -> otherwise always plain Steady Shot, no fishing.

Both go through the same `castNoClipGuarded`/`predOffCd` helpers, so both still benefit from the no-clip mid-cast fix (3.5.2) and the shared-GCD-vs-real-cooldown fix (3.5.1) -- those are correctness fixes in shared infrastructure, not part of the rotation strategy itself, so the legacy version isn't a full revert to 3.3.0's file, just its decision-making logic. It does, intentionally, still reproduce the proc-cooldown-stall and immune-target-stall behaviors from before those were fixed, for direct comparison.

Tested: no proc + Aimed ready -> Aimed Shot; Aimed on cooldown -> always plain Steady Shot with no alternation; and a proc whose shot is on cooldown is still attempted anyway (confirming the legacy version reproduces the old stall behavior rather than silently inheriting the newer fix).

# 3.6.3-Octo5-ImmuneProcBlock1

Fixed: if a target was immune to poison (Serpent Sting) or arcane (Arcane Shot) damage, `Quiver.CastShotRotation()` would keep re-attempting that same shot on every press, endlessly, as long as its ammo proc buff stayed up -- since the proc is only consumed when the shot actually lands, and against an immune target it never does.

Fix: added nampower's `SPELL_MISS_SELF` event (`casterGuid, targetGuid, spellId, missInfo`) as a small always-on tracker in `GlobalFunctions.wow.lua`, the same pattern already used for Tranq Shot's miss detection (3.5.0). When it reports `IMMUNE` for one of the three proc-associated spell IDs, that spell is blocked from the proc branch for 20 seconds. `IMMUNE` specifically (not `MISS`/`DODGE`/`PARRY`/`RESIST`) is what triggers the block: it's a fixed property of the target for that damage school, not a percentage roll, so one observed result is already conclusive -- unlike the others, which can still land on a later attempt and so are left to retry normally. While blocked, `CastShotRotation` falls through to the normal Aimed Shot / Steady-Arcane fishing rotation instead of stalling, exactly like the cooldown-stall fix from 3.6.1.

This only activates with nampower installed, matching everything else in this build that depends on it -- without nampower, behavior is unchanged (the shot will still be endlessly re-attempted against an immune target, since there's no reliable non-nampower signal to detect the immunity from).

Tested: an immune result stops further attempts at that shot while its proc is still up (falls to Steady/Arcane fishing instead); the block expires and the shot is retried automatically; a different proc's block doesn't affect an unrelated proc; and normal proc consumption is unaffected when nothing is blocked.

# 3.6.2-Octo5-StuckCastBackstop1

Fixed: reported as "randomly, while spamming continuously, all Quiver macros suddenly stop responding until I manually cast Steady Shot or Aimed Shot, then it works again."

Root cause: `isCastingShot` is meant to be cleared by `finishTrackedCast` when a tracked cast's terminal event (`UNIT_SPELLCAST_STOP`/`FAILED`/`SUCCEEDED`) arrives with a GUID matching `currentCastGuid`. If that event is ever lost -- more likely under heavy spam -- `isCastingShot` stays `true` forever, and since `CastNoClip` refuses to cast anything while `IsCastingShot()` is true (see 3.5.2), every macro built on it (`CastShotRotation`, and `Quiver.CastNoClip` itself) goes dead. Manually casting a shot through the normal UI starts a *new* tracked cast, which updates `currentCastGuid` to something fresh -- so when *that* cast completes normally, its terminal event's GUID finally matches, `finishTrackedCast` fires, and everything unblocks. That's the exact "fixes itself after a manual cast" behavior reported.

There was already a nampower-based backstop for this (3.4.0-era `checkNampowerBackstop`, ~0.5s), but it depends on nampower being installed and `GetCurrentCastingInfo()` reporting correctly every time -- if that specific check ever misses, nothing recovers.

Fix: added `checkStuckCastBackstop`, a second, unconditional backstop that doesn't depend on nampower at all. If `isCastingShot` has been `true` for more than 5 seconds (comfortably above Aimed Shot's ~3s base cast time plus latency/haste slop, but far below anything a legitimate cast should ever take), it force-clears the state directly -- no manual cast required. Runs alongside the existing nampower backstop, not instead of it; the nampower one is faster (~0.5s) when it works, this one is the guaranteed last-resort floor.

Tested: a legitimate 2s-old cast is left alone; a cast stuck for 5.1s with no terminal event is force-cleared; and the backstop achieves full recovery without requiring any manual Steady Shot/Aimed Shot cast, confirming it replaces the workaround rather than just working alongside it.

# 3.6.1-Octo5-ProcStallFix1

Fixed: if an ammo proc (58111/58110/58109) was up while its matching shot happened to be on its own real cooldown, `Quiver.CastShotRotation()` would take no action at all, on every press, until that cooldown cleared -- not even falling back to Steady Shot. The proc-check loop cast the matching shot and `return`ed unconditionally; on a press where that shot couldn't actually fire, the function still returned immediately, never reaching the Aimed Shot / fishing logic below it.

Fix: each proc branch now checks `predOffCd` on its matching shot before committing to it. If that shot is genuinely on cooldown, the loop no longer returns -- it falls through to the normal Aimed Shot / Steady-Arcane fishing rotation instead, and the proc is picked up automatically on a later press once its shot comes off cooldown.

Also hardened `castFiller` (the Steady/Arcane fishing alternation from 3.6.0) the same way: if the filler due next is on a real cooldown, it now tries the other filler instead of wasting the press on a cast that's guaranteed to fail. If both happen to be on cooldown (a GCD edge case), it takes no action that press rather than firing a doomed cast -- but this is a genuinely rare, brief window, unlike the proc case which could otherwise persist for the shot's entire cooldown.

Tested 4 scenarios: proc up with its shot on a real cooldown (falls through to Steady Shot every press, never stalls, never wastes an attempt on the cooling-down shot); the shot coming off cooldown mid-fishing (proc consumed on the very next press); the fishing rotation itself skipping Arcane Shot while it's on cooldown; and the normal alternation staying exact once both fillers are available again.

# 3.6.0-Octo5-AimedFishing1

`Quiver.CastShotRotation()`'s fallback (when Aimed Shot is on cooldown) is no longer just Steady Shot. This server's Aimed Shot cooldown can be reset by Aimed Shot itself, by Arcane Shot, or by Steady Shot landing -- so while it's on cooldown, the rotation now "fishes" for that reset by strictly alternating Steady Shot and Arcane Shot, one cast each per press:

1. Ammo proc up -> consume it (unchanged).
2. Aimed Shot off cooldown -> cast it (unchanged).
3. Aimed Shot on cooldown -> alternate Steady Shot / Arcane Shot / Steady Shot / Arcane Shot / ..., each landed cast being a separate roll at the reset. Auto shot fires on its own via the existing no-clip timing -- there's nothing extra to cast for it, it's just never blocked.

The alternation only advances on a press that actually casts something. `CastNoClip`/`castNoClipGuarded` now return whether they actually fired -- under continuous spam, most presses land while the previous filler is still mid-cast and get withheld (see 3.5.2); those withheld presses no longer also flip the Steady/Arcane toggle, so the pattern stays exactly Steady, Arcane, Steady, Arcane, ... one-for-one with real casts, regardless of how fast the macro is spammed. If Aimed Shot resets mid-fishing, the very next press picks it up immediately.

Tested: clean alternation over 6 presses, an Aimed Shot reset landing mid-fishing, and 7 blocked spam presses mid-cast producing zero leaked casts with the alternation staying exact.

# 3.5.2-Octo5-NoClipMidCastFix1

Fixed: spamming `Quiver.CastShotRotation()` (or `Quiver.CastNoClip` directly) continuously could cast the same shot over and over and never let auto shot fire at all, instead of alternating normally.

Root cause: `CastNoClip`'s guard only checked `PredMidShot()`, which answers "are we in the risky final ~0.5s aim window right now" -- it does NOT check whether a cast is already in flight. Since `PredMidShot()` itself requires "not currently casting a shot" to be true, being mid-cast made it return `false`, which `CastNoClip` read as "safe to cast" and fired `CastSpellByName` again right on top of the in-progress cast. That cancels and restarts the cast -- so a rapidly-repeated press never let any single cast actually finish. Auto shot fires right after a tracked casted shot *completes*; if the cast never completes, auto shot never gets triggered either, which is exactly the "just spams Steady Shot, never auto-shoots" symptom reported (weapon speed 2.85s, well within normal spam-click intervals).

Fix: added `AutoShotTimer.IsCastingShot()` and `CastNoClip` now refuses to cast when either `PredMidShot()` or `IsCastingShot()` is true -- two separate questions ("are we in the risky window" vs. "is something already in flight") that both need to gate the same call. `PredMidShot()` itself is untouched, so external macros calling `Quiver.PredMidShot()` directly see no change in its meaning.

Simulated a continuous-spam timeline (2.85s weapon speed, 1.8s cast time, presses every 0.2s): every cast now runs to full completion before the next one starts, with no restarts.

# 3.5.1-Octo5-GcdFix1

Fixed: `Quiver.CastShotRotation()` would cast only Steady Shot when the macro was spammed continuously (faster than the ~1.5s global cooldown), instead of alternating in Aimed Shot.

Root cause: vanilla's `GetSpellCooldown` reflects the shared global cooldown on *every* spellbook slot while it's active, not just the ability that was actually cast. `predOffCd` (used to decide "is Aimed Shot ready") treated any nonzero cooldown as "on cooldown" -- so on a press that landed while the GCD from the *previous* cast (of anything) was still ticking, Aimed Shot's slot read as "on cooldown" even though it has no real cooldown of its own on this server, and the rotation fell through to Steady Shot. Each Steady Shot then re-armed the GCD, so once it happened once, rapid spam kept re-triggering the same false reading indefinitely.

Fix: `predOffCd` now checks the cooldown's *duration*, not just whether one is running. A duration of exactly 1.5 (the same GCD constant `Api.Spell.CheckNewGCD` already keys off of elsewhere in this codebase) means it's just the global cooldown, and the spell is treated as available. A real multi-second cooldown (e.g. Immolation Trap, Feign Death, or a genuine Aimed Shot cooldown if this server has one) is unaffected -- its duration won't be exactly 1.5, so it's still correctly detected as on cooldown. This also incidentally fixes the same latent false-negative in `FdPrepareTrap`'s cooldown checks.

# 3.5.0-Octo5-TranqNampower1

Full pass over the remaining modules (Aspect Tracker, Tranq Shot Announcer, Trueshot Aura Alarm) to find any more genuine client-mod wins, on top of the ones already made to Range Indicator/Castbar/Auto Shot Timer/CastShotRotation.

- **Tranq Shot Announcer:** when nampower is installed, miss/resist/dodge/parry/immune/etc. detection for your own Tranquilizing Shot now comes from nampower's `SPELL_MISS_SELF` event (`casterGuid, targetGuid, spellId, missInfo`) -- an exact spell-ID match -- instead of pattern-matching the localized `CHAT_MSG_SPELL_SELF_DAMAGE` text against escaped `SPELLMISSSELFOTHER`/`SPELLRESISTSELFOTHER`/etc. GlobalStrings. That text-parsing path (with its legacy-locale fallback table) is real fragility this removes for nampower users: it depended on the combat log line matching one of several localized formats within a 3-second window. The old path is untouched and still used automatically when nampower isn't installed; when it is, the text-parsing path is disabled outright to avoid a double announcement.

- **Aspect Tracker, Trueshot Aura Alarm:** reviewed, no changes made. Both already key off real, well-known spell IDs (the Aspect spells, Trueshot Aura) that resolve reliably through ClassicAPI's existing localized-name aura tracking -- unlike the ammo procs or Tranq's miss text, there's no fragile step here for a client mod to replace. Trueshot Aura Alarm's cast-success detection is already spell-ID-based via ClassicAPI's own event args.

# 3.4.0-Octo5-SuperWowAuraFallback1

Added a SuperWoW-backed tier to `Api.Aura.PredBuffActiveByIdDirect`'s spell-ID aura lookup: if SuperWoW is installed, `GetPlayerBuffID(index)` is scanned as a middle tier, between ClassicAPI's direct by-ID calls and the older `GetAuraDataByIndex` enumeration.

This one is not redundant with the ClassicAPI tiers either side of it: `GetPlayerAuraBySpellID`/`GetUnitAuraBySpellID`/`GetAuraDataByIndex` all read from ClassicAPI's own `C_UnitAuras` aura tracking, so if that tracking has a gap for a specific custom-server proc spell ID, all three miss it for the same underlying reason. SuperWoW's `GetPlayerBuffID` reads the client's raw buff array directly, bypassing ClassicAPI's aura layer entirely -- a genuinely independent data path, not just a different function name over the same data.

`Diag.Trace("AURA_ACTIVE_BY_ID", ...)` now also records which tier actually matched (`ClassicAPI:GetPlayerAuraBySpellID` / `ClassicAPI:GetUnitAuraBySpellID` / `SuperWoW:GetPlayerBuffID` / `ClassicAPI:GetAuraDataByIndex`), so `/qdiag` can show exactly which mechanism is catching the ammo procs on a given ClassicAPI/SuperWoW combination.

Falls back cleanly (via `pcall`) if SuperWoW isn't installed or `GetPlayerBuffID` errors -- doesn't change behavior at all for players without SuperWoW.

# 3.3.1-Octo5-AuraByIdFallback1

Hardened proc-buff detection for `CastShotRotation`. It previously called `C_UnitAuras.GetPlayerAuraBySpellID` directly; that's now `Api.Aura.PredBuffActiveByIdDirect(spellId)`, a proper three-tier lookup:

1. `C_UnitAuras.GetPlayerAuraBySpellID(spellId)`
2. `C_UnitAuras.GetUnitAuraBySpellID("player", spellId, "HELPFUL")`
3. Manual `GetAuraDataByIndex("player", i, "HELPFUL")` scan comparing `.spellId`, for ClassicAPI builds that don't expose either by-ID helper -- the same scan pattern `GetIsActiveAndTimeLeftByTexture` already used elsewhere in this file.

None of these depend on resolving the buff to a localized name first, which matters here: the existing `PredBuffActiveBySpellId` helper resolves ID -> name -> name-search, and these three ammo procs (`58111`/`58110`/`58109`) aren't guaranteed to round-trip through `Api.Spell.GetLocalizedName` the way a normal castable spell does.

# 3.3.0-Octo5-ShotRotation1

Added `Quiver.CastShotRotation()` -- a single macro-bindable function implementing an Aimed Shot / Steady Shot priority rotation with proc-shot handling, built entirely on Quiver's existing no-clip machinery (`AutoShotTimer.PredMidShot`/`GetSecondsRemainingShoot`, the same guard the README's own no-clip macro uses).

Priority order, every time it's called:
1. If one of the "enhanced ammunition" procs from a prior Aimed Shot is up (spell IDs `58111`/`58110`/`58109` -- Enchanted/Poisonous/Explosive Ammunition), casts the matching shot (Arcane Shot / Serpent Sting / Multi-Shot) via `C_UnitAuras.GetPlayerAuraBySpellID`.
2. Otherwise casts Aimed Shot if it's off cooldown.
3. Otherwise casts Steady Shot.

Every cast in all three branches goes through the same no-clip guard as `Quiver.CastNoClip`/the README macro, plus the same ">0.25s overdue -> hard-cast anyway" desync escape hatch, so it never withholds a cast any more strictly (or loosely) than the documented pattern already did.

Usage: bind `/run Quiver.CastShotRotation()` to a key, or `/click` it from a macro.

# 3.2.0-Octo5-Nampower1

Optional enhancements for two more community client mods, on top of ClassicAPI. Both are detected automatically and degrade to the existing ClassicAPI-only behavior when absent -- nothing changes for players without them.

- Added a `Compat/Mods` detection layer for nampower, UnitXP_SP3, SuperWoW, and VanillaHelpers (`pcall`-guarded; never errors if a mod is missing or a call misbehaves). Prints which of nampower/UnitXP_SP3 were detected once Quiver finishes initializing, and records the full set in the diagnostics trace.
- **Range Indicator:** when UnitXP_SP3 is installed, appends a live numeric distance (e.g. `Short Range (18.4y)`) from `UnitXP("distanceBetween", ...)` to the displayed range text. This is a display-only addition -- the Melee/Ranged/Dead Zone/etc. classification itself is unchanged and still comes entirely from server-confirmed spell-range checks. Can be turned off per-account by setting `Quiver_Store.ModuleStore.RangeIndicator.ShowDistanceYards` to `false`.
- **Castbar:** when nampower is installed, the visible bar fill and countdown now read nampower's real-time `GetCastInfo().castRemainingMs`/`castDurationMs` instead of a local `GetTime()` delta, removing local frame-timing/clock-drift jitter from the display. Falls back automatically (per-frame) to the previous local-clock calculation whenever nampower's info doesn't match the spell currently shown. Also listens for nampower's `SPELL_DELAYED_SELF` event to react to spell pushback immediately, ahead of ClassicAPI's own `UNIT_SPELLCAST_DELAYED`.
- **Auto Shot Timer:** when nampower is installed, cross-checks casted-shot state (Aimed Shot/Multi-Shot/Steady Shot) against nampower's `GetCurrentCastingInfo()` casting/channeling flags each frame. If Quiver still thinks a casted shot is in flight half a second after nampower reports nothing active -- the same "lost STOP/FAILED event" bug class this fork's ClassicAPI stabilization already targets -- the stuck state is cleared automatically instead of leaving the bar frozen. Also logs nampower's `SPELL_CAST_EVENT` to the diagnostic trace as an independent, observation-only confirmation channel; it does not drive Auto Shot state.

# 3.1.5-Octo5-Diag1

Corrected stabilization build with automatic diagnostics retained for player testing.

- Requires and version-gates ClassicAPI 1.14.0+ (`CLASSIC_API_VERSION >= 11400`).
- Defers Quiver feature custom-event registration until the ClassicAPI contract passes.
- Removed dead/unnecessary startup API requirements.
- Uses stable spell IDs plus ClassicAPI-localized names for hunter combat logic.
- Range Indicator uses numeric spell IDs directly; no dedicated action-bar spell is required and Wing Clip can probe melee range even when unlearned.
- Fixed Aspect Tracker being re-shown while already on a taxi.
- Fixed Tranq miss/failure announcements bypassing the configured None/Say/Raid channel.
- Improved Tranq failure correlation with localized Vanilla combat GlobalStrings and a post-Tranq time window.
- Fixed visually disabled buttons still running click callbacks.
- Trinket swap now prefers exact item IDs/item links, refuses ambiguous shared-icon texture requests, preserves the real bag slot, and returns the replaced trinket to that source slot instead of leaving it on the cursor.
- Preserves previous ClassicAPI Auto Shot, castbar, movement, border-style, UI-scale, migration, bag-ID and updater fixes.
- Rewrote OctoWoW documentation to match the current DLL-only ClassicAPI architecture.
- Keeps `Quiver_Diagnostics` active by default so intermittent player bugs can be reconstructed from SavedVariables; its 20,000-record cap is rolling so late-session evidence replaces the oldest block instead of being discarded.

# 3.1.5-Octo4-Diag1

Diagnostic-only build based on the working Octo4 runtime. Adds SavedVariables tracing of ClassicAPI spellcast events/API snapshots and Quiver module state transitions. No stabilization fixes from the post-Octo4 audit are applied in this build; it exists to collect dynamic evidence before Octo5.

# 3.1.5-Octo4

- Fixed ClassicAPI cast API namespace: Quiver now uses `C_Spell.UnitCastingInfo` instead of the intentionally-unregistered global `UnitCastingInfo`.
- Fixed the ClassicAPI readiness gate to test `C_Spell.UnitCastingInfo`.
- Startup diagnostics now name the exact missing ClassicAPI function instead of reporting a generic failure.
- Verified the supplied ClassicAPI 1.14.0 DLL contains every API required by this build.

# 3.1.5-Octo3

- Fixed addon startup on DLL-only ClassicAPI installations. Removed the incorrect hard TOC dependency on a separate `!!!ClassicAPI` addon folder.
- Quiver remains ClassicAPI-only through runtime API validation.
- Initialization now retries at `PLAYER_LOGIN` if ClassicAPI APIs were not ready at `VARIABLES_LOADED`.
- `/quiver` and `/qq` are registered immediately and report a clear ClassicAPI initialization error instead of silently doing nothing.

# 3.1.5
- Fix a [bug](https://github.com/SabineWren/Quiver/pull/59) where unlocked frames overwrote shot timer state.

# 3.1.4
- [@Otari98](https://github.com/Otari98) [#54](https://github.com/SabineWren/Quiver/pull/54) Remove aspect + trueshot alerts while flying/taxiing
- (TWoW) Aspect Tracker - Added Fox and Viper aspects
- (TWoW) Cast Bar - Added variable Aimed Shot cast time

# 3.1.3
- Added support for Baited Shot.
- Fixed a regression bug related to instant shots.

# 3.1.2
- Fixed issue with frames resetting saved position for some users.
- Removed workaround for a [bug](https://github.com/gashole/Aero/issues/2) in pre-2025 versions of Aero.

# 3.1.1
Config menu improvements:
- [Aero](https://github.com/gashole/Aero) integration (dialog animations)
- Escape key closes the dialog
- Open/Close dialog sound effects

# 3.1.0-twow-cc2
Added "Steady Shot" alias for "Trueshot".
- Only necessary for English clients on Turtle WoW 1.17.2 servers

# 3.1.0
### Features
Implemented tooltip border style option for auto shot timer and castbar. Improved grid-snapping for these frames when dragging or resizing.

API functions:
- Quiver.FdPrepareTrap
- Quiver.GetSecondsRemainingReload
- Quiver.GetSecondsRemainingShoot
```lua
-- Spammable FD-Trap macro
-- Checks: FD CD, Trap CD, is-player-in-combat, is-pet-in-combat
-- Casts: FD, petPassive, petFollow
-- WARNING: this will pull your pet even if you're stunned etc.
/script CastSpellByName("Frost Trap"); Quiver.FdPrepareTrap()
```

Timing functions return true/false (isShooting/isReloading) and the time remaining (zero if false).
```lua
-- This macro detects when the auto shot timer bugs out by more than
-- 0.25 seconds, and switches from CastNoClip to CastSpellByName.
-- Steady Shot can hang a while before firing, so tune the cutoff.
/script local a, b = Quiver.GetSecondsRemainingShoot(); local c = a and b < -0.25; local f = c and CastSpellByName or Quiver.CastNoClip; f("Steady Shot")
```

### Bugfixes
1. Fixed Multi-Shot occasionally triggering a reload on the auto shot bar.
2. Adjusted shoot time from 0.65 to 0.5 seconds. This is different from other addons, but seems more accurate.

# 3.0.0
### Breaking Changes
1. Quiver now has a build step. See Readme for updated installation instructions.

2. Removed specialized /qq-macros. Instead, Quiver exposes global functions for use within user-defined macros.

CastNoClip – Cast spell by name if it won't clip a shot.
```lua
-- ex. equivalent to the old /qqtrueshot
/script Quiver.CastNoClip("Trueshot")
```

CastPetAction – Find and cast pet action if possible.
```lua
/script Quiver.CastPetAction("Furious Howl"); CastSpellByName("Multi-Shot")
```

PredMidShot – Low level predicate for no-clip behavior. Used internally to implement CastNoClip.
```lua
/script if not Quiver.PredMidShot() then DEFAULT_CHAT_FRAME:AddMessage("Reloading") end
```

### Features
Implemented localization. Translation files for zhCN locale.

### Bugfixes
Fixes several common problems with the Range Indicator or Castbar not working. You no longer need raw spell abilities on your bars for Quiver to detect them, although this might fix edge cases. Macros that use textures of important spells (ex. Multi-Shot, Hunter's Mark) and cast unrelated spells can interfere with Quiver.

# 2.7.1
Fixes bugs reported by brcz:
- Spells can partially reset auto shot timer
- Aspect of the Beast uses correct texture

# 2.7.0
### Features
Added new default mode for auto shot timer "left-to-right". You can revert to "both-directions" using a config dropdown.

### Fixes
Fixed the auto shot timer getting stuck*.

[*] The game _must _trigger__ an ITEM_LOCK_CHANGED event for Quiver to handle a shot. If that event isn't there, then it's not a Quiver bug. If you think there's a bug in the auto shot timer, enable "verbose logging" in the config menu and record it to verify the game fired events. Movement often doesn't reset the timer inside instances, and that's also a game bug.

# 2.6.3
- New optional debug logging (dropdown in config menu).
- Fixed a bug (reported by Khoni) where the auto shot timer could break by treating auto shots as casted shots.
- There's still a bug where on rare occasions auto shot doesn't trigger an event, resulting a stuck timer bar. If you can reproduce any bugs related to the auto shot timer, please turn on debug logging and send me a video recording.

# 2.6.2
Fixed ranged weapon haste calculation.

# 2.6.1
Fixes false positives on Trueshot Alarm due to Turtle WoW update.

# 2.6.0
Auto Shot Timer module also enables macros that avoid clipping auto shot:
- Aimed Shot `/qqaimedshot`
- Multi-Shot `/qqmultishot`
- Trueshot `/qqtrueshot`

Casting this way won't interrupt current cast, so move first if casting volley.

Added chat warnings when missing the corresponding action bar icons for castable shots.

# 2.5.3
- Fixed false-positive Tranquilizing Shot announcements (for real this time).
- Fixed saving frame positions when moving them following a frame reset.
- Fixed default frame positions when "Use UI Scale" disabled in video settings.

# 2.5.2
- Added dropdown for Tranq Announce channel (say, raid, none).
- Tranq progress bars now perceptually uniform brightness (the green was too bright).
- Fixed Castbar when using Kiss of the Spider trinket.

# 2.5.1
Fixed a bug where Tranquilizing Shot announced without firing (facing away, stunned, etc.). This version checks you fired a shot before announcing. You can intentionally trigger the bug by mashing Tranq while casting another spell, but that's unlikely to happen in raid.

# 2.5.0 beta
Rebuilt Tranq Announce module with UI for showing cooldowns of other hunters.

# 2.4.1
Added full color customization.
Fixed several strata hierarchy problems.

# 2.3.1
Created "Reset Frames" options for each individual module.
Fixed previous colour -> color config migration for auto shot.

# 2.3.0
New Feature - Update Notifier

# 2.2.1
New Feature - Aspect Tracker
Trueshot Aura Alarm using dynamic update frequency for aura refreshes.

# 2.1.0 beta
New feature - Trueshot Aura Alarm

Some changes to frame positioning due to UI scaling.

# 2.0.1
- Fixed version checking

# 2.0.0
- Added first pass of migration support. This allows updates without damaging saved variables.
- Renamed Auto Shot Castbar to Auto Shot Timer, and changed 'colours' to American spelling.
- Increased Trueshot cast time from the spellbook value of 1.0 to an under-estimate of 1.3. This improves the user experience for now, but isn't perfect.
