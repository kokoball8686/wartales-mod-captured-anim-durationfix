# Captured Animation & Duration Fix

**English** · [한국어](README.ko.md)

Fixes both the missing cast animation and the endless duration of the Captured skill (S_Captured_5_2).

> ## ✅ Still required on the new version (Wartales v1.0.49836)
>
> This mod was written for the **old version v1.0.48274**.
> On **v1.0.49836** (Knights of Fardensa DLC update) we compared the targets: `skill/S_Captured_5_2` (875-char script, props, levels) and `status/Handcuffed` (props `{"value": 50}`) are **completely identical to the old version** → Shiro Games **did not fix this bug.**
> We also re-checked whether the animation trigger (`play()`/`specialAnim`) moved elsewhere: `S_Captured_5_2` still has **no `play()` / no `specialAnim`**, and no animation-related keys were added to the `skill`/`status` sheets.
> **So this mod is still valid on the new version — use it as-is.**

## Install / Download

1. Download the latest `captured-anim-durationfix.zip` from this repository's **Releases**.
2. Launch **WTMM** (Wartales Mod Manager) and put the zip into WTMM's `mods` folder (drag and drop into the window also works).
3. Check this mod in the list and press **Apply Changes**.
4. To revert, untick the mod in WTMM and press **Apply Changes**.

> Environment: **WTMM launcher** · **Wartales v1.0.48274** · mod package `captured-anim-durationfix.zip` (v2.1.0, id `legbreaker.captured-anim-2stage-durationfix`)

---

> Target game: **Wartales** (Shiro Games), v1.0.48274
> Target of modification: `res.pak` > `data.cdb` → `skill` sheet `S_Captured_5_2` / `status` sheet `Handcuffed`
> Output (mod): captured-anim-durationfix.zip (WTMM mod package, v2.1.0, `legbreaker.captured-anim-2stage-durationfix`)
> Older mods (kept for record): `captured-anim-2stage.zip` (v2.0.0, animation only — superseded) · `captured-anim-restore.zip` (v1.1.0)
> Related docs: 족쇄채우기_지속시간_조사.md (root-cause investigation) · 모드매니저_JACKOB_전환.md (package spec)
> Work log: 작업일지.md §13-22·23 (animation cause) / §13-28·29 (2-stage anim) / §13-36 (33rd, integration)
> Authored: 2026-11-18 (anim) → **integrated 2026-11-25**

This document is **the manual for a single mod (`captured-anim-durationfix.zip`, v2.1.0)**.
This mod fixes **two different bugs** in the Captured skill (`S_Captured_5_2`).

1. **The cast motion not appearing** (animation)
2. **[Handcuffed] lasting forever** (duration)

Originally these were separate mods/documents (① = `captured-anim-2stage.zip`, ② = duration fix). However, since ①'s animation fix and ②'s patch A both touch **the same `skill/S_Captured_5_2/script` field** and collide in WTMM, they were **merged into a single mod** (§4). This document is **a manual that merges the two previous documents** (animation fix / duration fix) **into one**.

---

## 0. Summary (TL;DR)

| Item | Content |
|---|---|
| Problem fixed ① (anim) | Using the skill produces **no character motion at all** |
| Problem fixed ② (duration) | [Handcuffed], contrary to the tooltip ("1 round"), **lasts until the battle ends** |
| Cause ① (anim) | The skill script `onSkill()` has **no `play()` call**. The animation trigger was missing |
| Cause ② (duration) | The skill applies it with `isTemporary=false` (goes in as `count`) + `Handcuffed` has no `cancelOn` → excluded from the engine's automatic expiry |
| Fix ① (anim) | Add `play();` to `onSkill()` + set `props.specialAnim` + a 2nd-stage `wait(0.1); play("Heal");` |
| Fix ②-A (duration) | Skill script: `addStatus(Status.Handcuffed, vars.nbRounds)` → `..., vars.nbRounds, true)` (`isTemporary=true`) |
| Fix ②-B (duration) | `status` sheet `Handcuffed`: add `props.cancelOn` (none → **1** = EndTurn) |
| Anim values | `specialAnim` = **`"AttackLeftHand"`** (boarding pull-in) → 2nd-stage `play("Heal")` (binding) = **2-stage** composition |
| Reason for integration | Fix ②-A touches **the same `script` field** as the existing 2-stage anim mod, colliding → merged into one mod |
| Method | WTMM CDB patch (`JACKOB_CDB_PATCH_V1`, `Set` op), `expected` based on baseline (vanilla) |
| Result | Animation 2-stage **succeeds in-game** (2026-11-21) / duration fix **in-game verification pending** |
| Rollback | Untick the mod in WTMM and press **Apply Changes** → restore vanilla |

The two key lines:
> **Animation**: The animation didn't appear not because the data lacked an animation, but because **the script didn't call `play()`**. You need **both** `specialAnim` (what) and `play()` (playback).
> **Duration**: We made the cuffs match **the exact same pattern as the Slowdown status** (skill applies as temporary `,true` / status has `cancelOn`), so it clears at round end.

---

## 1. The two problems this mod fixes

The Captured skill (`S_Captured_5_2`, French name "Menottage") is a non-attack skill that applies [Handcuffed] to the target. The original had **two defects**.

### 1-1. Problem ① — The cast motion doesn't appear

- Symptom: Using the skill makes the character **do nothing at all** (lifeless).
- First attempt (19th pass): Adding only `"specialAnim": "Heal"` to the data → **still no motion in-game**.
  - → "The value is there yet it doesn't play" = a decisive clue that **another trigger that starts playback is missing**.
- Real cause: The skill **script `onSkill()` has no `play()` call**. `specialAnim` is only the **value** that decides "what to play," while `play()` is the trigger that actually **plays** it.
- Related details: §2.

### 1-2. Problem ② — [Handcuffed] lasts forever

- Symptom: The tooltip says "1 round," but in practice it **doesn't end at 1 round and effectively lasts forever** (user measured in-game).
- Cause:
  - The skill uses `addStatus(Status.Handcuffed, vars.nbRounds)` — **2 arguments** → takes the `isTemporary=false` path → the passed `1` goes into **`count`**, not `tempCount`.
  - `Handcuffed`'s `props` are only `{"value": 50}` → **no `cancelOn`**, and no `persistent` either.
  - The engine's `cancelStatusOn` auto-expiry condition only applies **when `cancelOn` exists or `tempCount > 0`**, but the cuffs are **neither** → excluded from decrement/expiry → lasts until battle end.
- → The tooltip/data says "1 round" but the engine doesn't honor it = **mismatch = bug**.
- Detailed investigation/evidence: 족쇄채우기_지속시간_조사.md. Detailed fix: §3.

---

## 2. Animation — why we chose this animation (root-cause identification)

### 2-1. Confirming the animation playback path (`getAttackAnim` → `a_play` → `playAnimFX`)

By disassembling the `hlboot.dat` bytecode we confirmed the following path.

```
[skill script]  play()
      │  (the script interpreter resolves dynamically)
      ▼
[engine] battle.skill.SkillApi.a_play        findex=30959, func#11604, fun(5)->void, 247 ops
      │  op65: OCall2 ... 9435  → calls Skill.getAttackAnim
      ▼
[engine] battle.skill.Skill.getAttackAnim     findex=9435, func#10976, fun(2)->String, 281 ops
      │  op40: OField ... 58   → reads this.props.specialAnim
      │  op41: OJNull          → if specialAnim == null, branches to the "default attack anim" path
      │  op47~: checks whether the unit actually has that animation, then adopts it
      ▼
[engine] Unit.playAnimFX  (actual motion playback)
```

- In other words, **`specialAnim` is the "value" that getAttackAnim reads**, and **`play()` (= `a_play`) is the "trigger" that turns that value into actual playback**.

### 2-2. Bare names in scripts are dynamically bound to `SkillApi.a_<name>`

`a_play`/`playAnim`/`a_capture` had **zero direct call sites in the bytecode**. That is, they are not called by compiled code but **dynamically resolved by name by the skill script interpreter**.

| Name used in the script | SkillApi function it binds to |
|---|---|
| `play()` | `a_play` (30959) |
| `capture()` | `a_capture` (30946) |
| `liberate()` | `a_liberate` |

Evidence: `SkillApi`'s proto list has **no** name called `play`. Yet actual skill scripts use **bare names** like `play()`·`capture()`. → The interpreter maps `name → a_name`. (The form with arguments `play(null,false,true)` is also allowed.)

### 2-3. Comparing all 18 skills — "every skill that plays an animation calls `play()`"

We dumped and cross-checked the scripts of the condition-matched sample (**mode=0, non-attack, has `specialAnim`**, 18 kinds).

| Skill | specialAnim | `play()` in script |
|---|---|---|
| `FirstAid` | Heal | **Yes** (first line of `onSkill()`) |
| `Taunt` | Taunt | **Yes** (end of `onSkill()`) |
| `LastEffort` / `PolearmSpe5Skill1` / `CurativePreparation` / `NetThrow` / `ChillingHowl` / `Cart_Repare` | (Yes) | **Yes** |
| `Door_E3Burning_Free` | (Yes) | **Yes** (`play(null,false,true)`) |
| **`S_Captured_5_2`** | Heal | **No** ← the only one |

→ **Every non-attack skill that plays an animation calls `play()` somewhere in `onSkill()`.** `S_Captured_5_2` was the sole exception with none.

> **Pitfall**: The first investigation script only checked **long names** like `a_play(` / `playAnim(` and **missed the bare `play()`.** It must be broadened to a `play\s*\(` level and re-verified via full dump.

### 2-4. Why `play()` alone isn't enough (you need both)

The branch in `getAttackAnim` (func#10976): it reads `props.specialAnim` and, **if null, falls into the "default attack anim"** path.

| State | Result |
|---|---|
| No anim, no `play()` (original) | **No motion at all** |
| `specialAnim` only (1st attempt) | **No motion at all** (value present, no trigger) |
| `play()` only | An ordinary attack motion |
| `play()` + `specialAnim:"Heal"` (20th pass, first success) | **Heal motion = the Captured presentation** |
| `play()` + `specialAnim:"AttackLeftHand"` (25th pass, current) | **Boarding animation playback** |

Also, the game **has no dedicated "cuffs/shackles" animation at all**. The animation names a skill can use are effectively limited to the CDB `specialAnim` vocabulary, so we borrow other skills' animations. In the 20th pass we used `Heal` ("approaching the target and manipulating with hands"), and **from the 25th pass we use the rope-grapple "boarding" (`Boarding`) animation `AttackLeftHand`**.

### 2-5. 2-stage animation — auto-chaining pull-in then binding

- On cast it plays as 2 stages: **1st = boarding animation (`AttackLeftHand`, pull-in) → 2nd = `Heal` (binding)**.
- Auto-transitioning via an animation-end callback is **impossible because it isn't exposed to the skill DSL** (the callers of `playTwoAnim`/`ent.Entity.play` are all engine-internal). The verified vanilla approach is **a 2nd-stage animation after a `wait(N)` delay** (precedent: `A2MundenFightModifier` = `wait(1.); u.playAnim("StandDrink_D");`).
- The 2nd stage gives the animation name directly as an argument: `play("Heal")`. Since `a_play` is **non-blocking** when `extraFx` is null, without a `wait(N)` the 2nd stage immediately overlaps the 1st.
- In-game tuning of the `wait` value (2026-11-21): `1.0` (too long, boring) → `0.3` → **`0.1` (final)**.
- **In-game verification complete (2026-11-21): both stages play correctly.**

---

## 3. Duration — why we fix it this way (patch A + B)

### 3-1. Patch A — the skill applies it as a "temporary status"

| Item | Content |
|---|---|
| File | `skill` sheet > `S_Captured_5_2` > `script` |
| Change | `t.target.addStatus(Status.Handcuffed, vars.nbRounds);` → `..., vars.nbRounds, true);` |

- The 3rd argument `true` = `isTemporary=true` → the `bool==true` path in `_addStatus` → goes in as **`tempCount = nbRounds`** → decrements on round tick → expires.
- All **89 other "lasts N rounds" skills** in the game use this `true`. Only the cuffs were missing it.

### 3-2. Patch B — the status data handles expiry

| Item | Content |
|---|---|
| File | `status` sheet > `Handcuffed` > `props.cancelOn` |
| Change | (none) → **`1`** (= EndTurn) |

- Giving it a `cancelOn` makes the status data itself carry the expiry trigger (the engine reads this value on each EndTurn and clears it).
- The value **1** is **identical** to the game's other control-type statuses (`Slowdown`, `Confus`, `Brutality`, `Protection`, `Weakening`, `Fragility`, `Disarm`).

### 3-3. Why we do both A / B

| Pattern | Composition | Examples in the game |
|---|---|---|
| Type A | no `cancelOn` + `addStatus(X, N, true)` | `Motivation`, `Frenzy`, `Berserk` … |
| Type B | has `cancelOn` + `addStatus(X, N)` (2 args) | `Aim` (cancelOn 5), `Riposte` (2) … |
| Type A+B | has `cancelOn` + uses `,true` too | **`Slowdown`**, `Confus`, `Brutality`, `Protection`, `Weakening`, `Fragility`, `Disarm` |

- **Either one alone fixes the bug** (both Type A and Type B are valid patterns present in vanilla).
- Doing both makes the cuffs a **Type A+B** exactly like the game's standard control family (the `Slowdown` family) → **more reliable**.

---

## 4. Integration decision — why we merged into one mod

- The field patch A fixes (`skill/S_Captured_5_2/script`) is **exactly the field the existing 2-stage anim mod (`legbreaker.captured-anim-2stage`) already fixes**.
- WTMM **reconstructs (rebases) `res.pak` from baseline (vanilla) through installed mods in order**, checking each patch's `expected` against the immediately preceding state.
- If two mods try to change the same `script` to different values, **the second mod hits an `expected` mismatch → WTMM halts on conflict** (nothing is applied).
- → So we **merged animation + patch A + patch B into a single mod**.
- The old `captured-anim-2stage.zip` (v2.0.0) is **preserved, not deleted** (for record). Use this integrated mod instead.

---

## 5. Mod package spec

WTMM `JACKOB_CDB_PATCH_V1`, `expected` based on baseline (vanilla):

```json
{
  "format": "JACKOB_CDB_PATCH_V1",
  "operations": [
    { "op": "set", "sheet": "skill", "id": "S_Captured_5_2",
      "path": ["props", "specialAnim"], "expected": null,          "value": "AttackLeftHand" },
    { "op": "set", "sheet": "skill", "id": "S_Captured_5_2",
      "path": ["script"], "expected": "<875-char vanilla script>", "value": "<917-char integrated script>" },
    { "op": "set", "sheet": "status", "id": "Handcuffed",
      "path": ["props", "cancelOn"],    "expected": null,          "value": 1 }
  ]
}
```

The integrated `script`'s `onSkill()` (after animation 2-stage + patch A):

```js
function onSkill() {
	play();                                                       // 1st: pull-in (specialAnim = AttackLeftHand)
	for (t in skill.getTargets()) {
		t.target.pushback({unit : skill.unit}, getPushback(t), t);
		t.target.addStatus(Status.Handcuffed, vars.nbRounds, true); // ← A: , true (temporary status → round expiry)
	}
	wait(0.1);
	play("Heal");                                                  // 2nd: binding
}
```

- `null` expected = **newly adding** keys absent from vanilla (`specialAnim`, `cancelOn`).
- Baseline verification: `skill/S_Captured_5_2` script = **875 chars** (no play()), no `specialAnim` / `Handcuffed` props = `{"value": 50}` (no `cancelOn`) — measured and confirmed on the baseline WTMM captured.
- Build tool: `work/_make_jackob_capfix.py` (load baseline bin → generate integrated script → output zip + self-verify).

---

## 6. Install · Rollback

> ⚠️ **Before installing**: **untick and press Apply Changes** for the existing **`족쇄 채우기 2단 애니메이션`(legbreaker.captured-anim-2stage)** mod.
> Both mods touch the same skill script, so keeping them enabled together makes WTMM halt on conflict.

1. Remove the existing 2-stage anim mod in WTMM.
2. Install `captured-anim-durationfix.zip` (drag-and-drop).
3. Launch the game → use the Captured skill → confirm the animation plays in 2 stages + **whether Handcuffed clears at round end**.

**Rollback**: Unticking the mod in WTMM and pressing **Apply Changes** restores vanilla. (Backup from the old mod manual era: `res.pak.bak_capPlay` — now superseded by the WTMM toggle.)

---

## 7. Verification (in-game)

| Item | Result |
|---|---|
| Anim: 2-stage (pull-in→bind) plays correctly | **Success** (2026-11-21) |
| Anim: `wait(0.1)` feels right | **Confirmed** (2026-11-21) |
| Duration: [Handcuffed] clears at round end | ⏳ **Verification pending** |
| Duration: same behavior in other battles | ⏳ Verification pending |

Checklist:
- [ ] Use the Captured skill → [Handcuffed] is applied to the target
- [ ] **[Handcuffed] clears when a round passes** (not endless) ← key
- [ ] 2-stage animation (pull-in → bind) plays correctly
- [ ] Same behavior in other battles

---

## Appendix A. Related files / tools

| File | Description |
|---|---|
| `mods_jackob\captured-anim-durationfix.zip` | **This mod** (v2.1.0, `legbreaker.captured-anim-2stage-durationfix`) |
| `mods_jackob\captured-anim-2stage.zip` | Old 2-stage anim mod (v2.0.0, superseded — preserved) |
| `mods_jackob\captured-anim-restore.zip` | 1st anim mod (v1.1.0, preserved) |
| `work/_make_jackob_capfix.py` | **Integrated mod generator** (load baseline → generate script → zip + verify) |
| `work/_jackob_check_baseline.py` | Baseline (vanilla) measurement verification |
| `work/_cap_play_patch.py` | Animation `play()` in-place patch script (20th pass) |
| `work/_cap18.py` | Cross-check of `play()` calls in 18 condition-matched skills |
| `work/_callers_aplay.py` | Caller tracing of `a_play` etc. (confirms dynamic binding) |
| `work/_getattackanim.txt` / `_aplay.txt` | `getAttackAnim` / `a_play` disassembly |
| `res\data.cdb` | Working copy of the cdb (for checking vanilla values) |

## Appendix B. Reproduction / verification commands

```powershell
cd work
# Regenerate the integrated mod (backup handle → zip output + self-verify)
python _make_jackob_capfix.py
# Check whether baseline is vanilla
python _jackob_check_baseline.py
```

---

*First authored: 2026-11-18 (anim) / 2026-11-25 (duration, 33rd pass) → **merged into the 2026-11-25 integrated manual** · Basis: 족쇄채우기_지속시간_조사.md (cause confirmed) + WTMM baseline measurement + `work/_make_jackob_capfix.py` + hlboot bytecode disassembly*
