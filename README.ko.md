# 족쇄 채우기 애니메이션·지속시간 통합 수정

[English](README.md) · **한국어**

족쇄 채우기(S_Captured_5_2)의 발동 모션 누락과 무한 지속 문제를 함께 고친다.

> ## ✅ 신버전(Wartales v1.0.49836)에서도 이 패치가 여전히 필요합니다
>
> 이 모드는 **구버전 v1.0.48274 기준**으로 작성되었습니다.
> **신버전 v1.0.49836**(Knights of Fardensa DLC 업데이트) 대조 결과, 대상 `skill/S_Captured_5_2`(script 875자·props·levels)와 `status/Handcuffed`(props `{"value": 50}`)가 **구버전과 완전히 동일**했습니다 → 시로게임즈가 이 버그를 **고치지 않았습니다.**
> 애니메이션 트리거(`play()`/`specialAnim`)가 다른 곳으로 옮겨졌는지도 재확인했으나, 여전히 `S_Captured_5_2`에는 `play()`·`specialAnim`이 없고 `skill`/`status` 시트에도 애니 관련 키가 추가되지 않았습니다.
> **따라서 신버전에서도 이 모드를 그대로 사용하면 됩니다.**

## 설치 / 다운로드

1. 이 저장소의 **Releases** 에서 최신 `captured-anim-durationfix.zip` 을 내려받는다.
2. **WTMM**(Wartales Mod Manager)을 실행하고, WTMM 폴더의 `mods` 에 zip 을 넣는다(창에 드래그 앤 드롭도 가능).
3. 목록에서 이 모드를 체크하고 **변경 적용** 을 누른다.
4. 되돌리려면 WTMM에서 이 모드를 체크 해제한 뒤 **변경 적용** 을 누른다.

> 환경: **WTMM 런처** · **Wartales v1.0.48274** · 모드 패키지 `captured-anim-durationfix.zip` (v2.1.0, id `legbreaker.captured-anim-2stage-durationfix`)

---

> 대상 게임: **Wartales** (Shiro Games), v1.0.48274
> 수정 대상: `res.pak` > `data.cdb` → `skill` 시트 `S_Captured_5_2` / `status` 시트 `Handcuffed`
> 산출물(모드): captured-anim-durationfix.zip (WTMM 모드 패키지, v2.1.0, `legbreaker.captured-anim-2stage-durationfix`)
> 구버전 모드(기록용 보존): `captured-anim-2stage.zip`(v2.0.0, 애니 단독 — 대체됨) · `captured-anim-restore.zip`(v1.1.0)
> 관련 문서: 족쇄채우기_지속시간_조사.md(원인 조사) · 모드매니저_JACKOB_전환.md(패키지 규격)
> 작업일지: 작업일지.md §13-22·23(애니 원인) / §13-28·29(2단 애니) / §13-36(33차, 통합)
> 작성: 2026-11-18(애니) → **2026-11-25 통합**

이 문서는 **모드 하나(`captured-anim-durationfix.zip`, v2.1.0)의 설명서**다.
이 모드는 족쇄 채우기(`S_Captured_5_2`)의 **서로 다른 두 버그**를 함께 고친다.

1. **발동 모션이 안 나오던 문제** (애니메이션)
2. **[Handcuffed]가 무한 지속되던 문제** (지속시간)

원래는 각각 별도 모드/문서였다(① = `captured-anim-2stage.zip`, ② = 지속시간 수정). 그러나 ①의 애니 수정과 ②의 수정 A가 **같은 `skill/S_Captured_5_2/script` 필드**를 건드려 WTMM에서 충돌하므로, **한 개의 모드로 통합**했다(§4). 이 문서는 기존 두 문서(애니메이션_수정 / 지속시간_수정)를 **하나로 합친 설명서**다.

---

## 0. 요약 (TL;DR)

| 항목 | 내용 |
|---|---|
| 고치는 문제 ① (애니) | 스킬을 써도 **캐릭터 모션이 전혀 없음** |
| 고치는 문제 ② (지속시간) | [Handcuffed]가 툴팁("1라운드")과 달리 **전투가 끝날 때까지 무한 지속** |
| 원인 ① (애니) | 스킬 스크립트 `onSkill()`에 **`play()` 호출이 없음**. 애니 재생 방아쇠가 빠져 있었음 |
| 원인 ② (지속시간) | 스킬이 `isTemporary=false`로 부여(`count`로 들어감) + `Handcuffed`에 `cancelOn` 없음 → 엔진 자동 만료 대상에서 제외 |
| 수정 ① (애니) | `onSkill()`에 `play();` 추가 + `props.specialAnim` 설정 + 2차 `wait(0.1); play("Heal");` |
| 수정 ②-A (지속시간) | 스킬 스크립트: `addStatus(Status.Handcuffed, vars.nbRounds)` → `..., vars.nbRounds, true)` (`isTemporary=true`) |
| 수정 ②-B (지속시간) | `status` 시트 `Handcuffed`: `props.cancelOn` 추가 (없음 → **1** = EndTurn) |
| 애니 값 | `specialAnim` = **`"AttackLeftHand"`**(출전 땡겨오기) → 2차 `play("Heal")`(묶기) = **2단** 구성 |
| 통합 이유 | 수정 ②-A가 기존 2단애니 모드와 **같은 `script` 필드**를 건드려 충돌 → 한 모드로 합침 |
| 방법 | WTMM CDB 패치(`JACKOB_CDB_PATCH_V1`, `Set` op), baseline(vanilla) 기준 `expected` |
| 결과 | 애니 2단 **인게임 성공**(2026-11-21) / 지속시간 수정 **인게임 검증 대기** |
| 롤백 | WTMM에서 모드 체크 해제 후 **변경 적용** → vanilla 복원 |

핵심 두 줄:
> **애니**: 애니가 안 나온 건 데이터에 애니가 없어서가 아니라 **스크립트가 `play()`를 호출하지 않아서**였다. `specialAnim`(무엇을) + `play()`(재생) **둘 다** 필요하다.
> **지속시간**: 족쇄를 **느려짐(`Slowdown`)과 똑같은 패턴**(스킬은 임시 부여 `,true` / 상태는 `cancelOn`)으로 맞춰, 라운드가 끝나면 풀리게 만들었다.

---

## 1. 이 모드가 고치는 두 가지 문제

족쇄 채우기(`S_Captured_5_2`, 프랑스어명 "Menottage")는 대상에게 [Handcuffed]를 부여하는 비공격 스킬이다. 원본에는 **두 가지 결함**이 있었다.

### 1-1. 문제 ① — 발동 모션이 안 나온다

- 증상: 스킬을 써도 캐릭터가 **아무 동작도 하지 않는다**(밋밋함).
- 1차 시도(19차): 데이터에 `"specialAnim": "Heal"`만 추가 → **인게임에서 여전히 모션 없음**.
  - → "값은 있는데도 안 나온다" = 재생을 시작시키는 **다른 트리거가 빠져 있다**는 결정적 단서.
- 진짜 원인: 스킬 **스크립트 `onSkill()`에 `play()` 호출이 없음**. `specialAnim`은 "무엇을 틀지"를 정하는 **값**일 뿐이고, `play()`가 그걸 실제로 **재생**시키는 방아쇠다.
- 관련 상세: §2.

### 1-2. 문제 ② — [Handcuffed]가 무한 지속된다

- 증상: 툴팁은 "1라운드"라고 하는데, 실제로는 **1라운드로 끝나지 않고 사실상 무한 지속**(사용자 인게임 실측).
- 원인:
  - 스킬은 `addStatus(Status.Handcuffed, vars.nbRounds)` — **인자 2개** → `isTemporary=false` 경로 → 넘긴 `1`이 `tempCount`가 아니라 **`count`** 로 들어감.
  - `Handcuffed`의 `props`는 `{"value": 50}` 뿐 → **`cancelOn` 없음**, `persistent`도 없음.
  - 엔진 `cancelStatusOn`의 자동 만료 조건은 **`cancelOn`이 있거나 `tempCount > 0`** 인 경우만인데, 족쇄는 **둘 다 아님** → 감소/만료 대상에서 제외 → 전투 종료까지 무한 지속.
- → 툴팁·데이터는 "1라운드"라 말하는데 엔진이 안 지킴 = **불일치 = 버그**.
- 상세 조사·근거: 족쇄채우기_지속시간_조사.md. 상세 수정: §3.

---

## 2. 애니메이션 — 왜 이 애니로 정했나 (원인 규명)

### 2-1. 애니 재생 경로 확정 (`getAttackAnim` → `a_play` → `playAnimFX`)

`hlboot.dat` 바이트코드를 디스어셈블해 다음 경로를 확정했다.

```
[스킬 스크립트]  play()
      │  (스크립트 인터프리터가 동적 해석)
      ▼
[엔진] battle.skill.SkillApi.a_play        findex=30959, func#11604, fun(5)->void, 247 ops
      │  op65: OCall2 ... 9435  → Skill.getAttackAnim 호출
      ▼
[엔진] battle.skill.Skill.getAttackAnim     findex=9435, func#10976, fun(2)->String, 281 ops
      │  op40: OField ... 58   → this.props.specialAnim 읽음
      │  op41: OJNull          → specialAnim == null 이면 "기본 공격 애니" 경로로 분기
      │  op47~: 유닛이 그 애니를 실제로 보유하는지 검사 후 채택
      ▼
[엔진] Unit.playAnimFX  (실제 모션 재생)
```

- 즉 **`specialAnim`은 getAttackAnim이 읽는 "값"**, **`play()`(= `a_play`)가 그 값을 실제 재생으로 넘기는 "방아쇠"** 다.

### 2-2. 스크립트 bare 이름은 `SkillApi.a_<이름>` 로 동적 바인딩된다

`a_play`/`playAnim`/`a_capture` 는 **바이트코드에서 직접 호출하는 곳이 0개**였다. 즉 컴파일된 코드가 부르는 게 아니라 **스킬 스크립트 인터프리터가 이름으로 동적 해석**한다.

| 스크립트에서 쓰는 이름 | 바인딩되는 SkillApi 함수 |
|---|---|
| `play()` | `a_play` (30959) |
| `capture()` | `a_capture` (30946) |
| `liberate()` | `a_liberate` |

검증 근거: `SkillApi`의 proto 목록에 `play`라는 이름은 **없다**. 그런데 실제 스킬 스크립트들은 `play()`·`capture()` 같은 **bare 이름**을 쓴다. → 인터프리터가 `이름 → a_이름` 으로 매핑한다. (인자 있는 형태 `play(null,false,true)`도 허용.)

### 2-3. 18개 스킬 전수 비교 — "나오는 스킬은 전부 `play()`를 부른다"

조건을 맞춘 표본(**mode=0, 비공격, `specialAnim` 보유** 18종)의 스크립트를 전부 덤프해 대조했다.

| 스킬 | specialAnim | 스크립트에 `play()` |
|---|---|---|
| `FirstAid` | Heal | **있음** (`onSkill()` 첫 줄) |
| `Taunt` | Taunt | **있음** (`onSkill()` 끝) |
| `LastEffort` / `PolearmSpe5Skill1` / `CurativePreparation` / `NetThrow` / `ChillingHowl` / `Cart_Repare` | (있음) | **있음** |
| `Door_E3Burning_Free` | (있음) | **있음** (`play(null,false,true)`) |
| **`S_Captured_5_2`** | Heal | **없음** ← 유일 |

→ **애니가 나오는 모든 비공격 스킬은 `onSkill()` 어딘가에서 `play()`를 호출**한다. `S_Captured_5_2`만 유일하게 없었다.

> **함정**: 1차 조사 스크립트는 `a_play(` / `playAnim(` 같은 **긴 이름만** 검사해 **bare `play()`를 놓쳤다.** 이후 `play\s*\(` 수준으로 넓히고 전수 덤프로 재검증해야 한다.

### 2-4. 왜 `play()` 만으로는 부족한가 (둘 다 필요)

`getAttackAnim`(func#10976)의 분기: `props.specialAnim`을 읽고 **null이면 "기본 공격 애니"** 경로로 빠진다.

| 상태 | 결과 |
|---|---|
| 애니 없음, `play()` 없음 (원본) | **아무 모션 없음** |
| `specialAnim`만 (1차 시도) | **아무 모션 없음** (값만 있고 방아쇠 없음) |
| `play()`만 | 평범한 공격 모션 |
| `play()` + `specialAnim:"Heal"` (20차, 1차 성공) | **Heal 모션 = 족쇄 채우기 연출** |
| `play()` + `specialAnim:"AttackLeftHand"` (25차, 현재) | **출전 애니 재생** |

또한 게임에는 **"족쇄/포박" 전용 애니 자체가 없다**. 스킬이 쓸 수 있는 애니 이름은 CDB `specialAnim` 어휘로 사실상 한정되므로 다른 스킬의 애니를 빌려 쓴다. 20차에는 "대상에게 다가가 손으로 조작하는" `Heal`을, **25차부터는 밧줄 갈고리 "출전"(`Boarding`)의 `AttackLeftHand`** 를 쓴다.

### 2-5. 2단 애니메이션 — 땡겨오기 후 묶기 자동 연결

- 발동 시 **1차 = 출전 애니(`AttackLeftHand`, 땡겨오기) → 2차 = `Heal`(묶기)** 2단으로 재생한다.
- 애니 종료 콜백으로 자동 전환하는 것은 **스킬 DSL에 노출되지 않아 불가**하다(`playTwoAnim`/`ent.Entity.play` 호출자는 전부 엔진 내부). 검증된 바닐라 방식은 **`wait(N)` 대기 후 2차 애니**다(선례: `A2MundenFightModifier` = `wait(1.); u.playAnim("StandDrink_D");`).
- 2차는 `play("Heal")` 로 애니 이름을 인자로 직접 준다. `a_play`는 `extraFx`가 null이면 **비블로킹**이므로, `wait(N)` 없으면 2차가 1차와 즉시 겹친다.
- `wait` 값 인게임 튜닝(2026-11-21): `1.0`(길어서 지루) → `0.3` → **`0.1`(확정)**.
- **인게임 검증 완료(2026-11-21): 2단 모두 정상 재생.**

---

## 3. 지속시간 — 왜 이렇게 고치나 (패치 A + B)

### 3-1. 패치 A — 스킬이 "임시상태"로 부여

| 항목 | 내용 |
|---|---|
| 파일 | `skill` 시트 > `S_Captured_5_2` > `script` |
| 변경 | `t.target.addStatus(Status.Handcuffed, vars.nbRounds);` → `..., vars.nbRounds, true);` |

- 3번째 인자 `true` = `isTemporary=true` → `_addStatus`의 `bool==true` 경로 → **`tempCount = nbRounds`** 로 들어감 → 라운드 틱에서 감소 → 만료.
- 게임의 다른 "N라운드 지속" 스킬 **89개가 모두 이 `true`를 쓴다**. 족쇄만 빠져 있었다.

### 3-2. 패치 B — 상태 데이터가 만료 담당

| 항목 | 내용 |
|---|---|
| 파일 | `status` 시트 > `Handcuffed` > `props.cancelOn` |
| 변경 | (없음) → **`1`** (= EndTurn) |

- `cancelOn`을 주면 상태 데이터 자체가 만료 트리거를 갖게 된다(엔진이 매 EndTurn에 이 값을 보고 해제).
- 값 **1**은 게임의 다른 제어계 상태(`Slowdown`, `Confus`, `Brutality`, `Protection`, `Weakening`, `Fragility`, `Disarm`)와 **동일**하다.

### 3-3. A / B 를 둘 다 하는 이유

| 패턴 | 구성 | 게임 내 예 |
|---|---|---|
| A형 | `cancelOn` 없음 + `addStatus(X, N, true)` | `Motivation`, `Frenzy`, `Berserk` … |
| B형 | `cancelOn` 있음 + `addStatus(X, N)` (2인자) | `Aim`(cancelOn 5), `Riposte`(2) … |
| A+B형 | `cancelOn` 있음 + `,true` 도 사용 | **`Slowdown`**, `Confus`, `Brutality`, `Protection`, `Weakening`, `Fragility`, `Disarm` |

- **어느 한쪽만으로도 버그는 고쳐진다**(A형·B형 모두 바닐라에 존재하는 정상 패턴).
- 둘 다 하면 족쇄가 **게임 표준 제어계(`Slowdown` 계열)와 완전히 같은 A+B형**이 된다 → **더 확실**.

---

## 4. 통합 결정 — 왜 한 모드로 합쳤나

- 패치 A가 고치는 필드(`skill/S_Captured_5_2/script`)는 **기존 2단 애니 모드(`legbreaker.captured-anim-2stage`)가 이미 고치는 바로 그 필드**다.
- WTMM은 `res.pak`을 **baseline(vanilla)에서부터 설치 모드를 순서대로 재구성(rebase)** 하며 각 패치의 `expected`를 직전 상태와 대조한다.
- 두 모드가 같은 `script`를 서로 다른 값으로 바꾸려 하면 **두 번째 모드에서 `expected` 불일치 → WTMM이 충돌로 중단**(아무것도 반영 안 됨).
- → 그래서 **애니 + 패치 A + 패치 B 를 한 개의 모드로 통합**했다.
- 기존 `captured-anim-2stage.zip`(v2.0.0)은 **삭제하지 않고 보존**(기록용). 대신 이 통합 모드를 쓰면 된다.

---

## 5. 모드 패키지 사양

WTMM `JACKOB_CDB_PATCH_V1`, baseline(vanilla) 기준 `expected`:

```json
{
  "format": "JACKOB_CDB_PATCH_V1",
  "operations": [
    { "op": "set", "sheet": "skill", "id": "S_Captured_5_2",
      "path": ["props", "specialAnim"], "expected": null,          "value": "AttackLeftHand" },
    { "op": "set", "sheet": "skill", "id": "S_Captured_5_2",
      "path": ["script"], "expected": "<875자 vanilla script>",    "value": "<917자 통합 script>" },
    { "op": "set", "sheet": "status", "id": "Handcuffed",
      "path": ["props", "cancelOn"],    "expected": null,          "value": 1 }
  ]
}
```

통합 `script`의 `onSkill()` (애니 2단 + 패치 A 적용 후):

```js
function onSkill() {
	play();                                                       // 1차: 땡겨오기 (specialAnim = AttackLeftHand)
	for (t in skill.getTargets()) {
		t.target.pushback({unit : skill.unit}, getPushback(t), t);
		t.target.addStatus(Status.Handcuffed, vars.nbRounds, true); // ← A: , true (임시상태 → 라운드 만료)
	}
	wait(0.1);
	play("Heal");                                                  // 2차: 묶기
}
```

- `null` expected = vanilla에 없는 키(`specialAnim`, `cancelOn`)를 **신규 추가**.
- baseline 검증: `skill/S_Captured_5_2` script = **875자**(play() 없음), `specialAnim` 없음 / `Handcuffed` props = `{"value": 50}` (`cancelOn` 없음) — WTMM이 캡처한 baseline에서 실측 확인.
- 제작 도구: `work/_make_jackob_capfix.py` (baseline bin 로드 → 통합 script 생성 → zip 출력 + 자체 검증).

---

## 6. 설치 · 롤백

> ⚠️ **설치 전**: 기존 **`족쇄 채우기 2단 애니메이션`(legbreaker.captured-anim-2stage)** 모드를 **체크 해제한 뒤 변경 적용** 한다.
> 두 모드가 같은 스킬 스크립트를 건드려 함께 켜두면 WTMM이 충돌로 중단한다.

1. WTMM에서 기존 2단애니 모드 제거.
2. `captured-anim-durationfix.zip` 설치(드래그앤드롭).
3. 게임 실행 → 족쇄 채우기 사용 → 애니 2단 재생 + **Handcuffed가 라운드 종료 시 풀리는지** 확인.

**롤백**: WTMM에서 이 모드를 체크 해제한 뒤 **변경 적용** 하면 vanilla로 복원된다. (구 모드 설명서 시절 백업: `res.pak.bak_capPlay` — 지금은 WTMM 토글로 대체)

---

## 7. 검증 (인게임)

| 항목 | 결과 |
|---|---|
| 애니: 2단(땡겨오기→묶기) 정상 재생 | **성공** (2026-11-21) |
| 애니: `wait(0.1)` 체감 적정 | **확정** (2026-11-21) |
| 지속시간: [Handcuffed]가 라운드 종료 시 해제 | ⏳ **검증 대기** |
| 지속시간: 다른 전투에서도 동일 동작 | ⏳ 검증 대기 |

체크리스트:
- [ ] 족쇄 채우기 사용 → 대상에 [Handcuffed] 부여됨
- [ ] **라운드가 지나면 [Handcuffed]가 해제됨** (무한 지속 아님) ← 핵심
- [ ] 2단 애니메이션(땡겨오기 → 묶기) 정상 재생
- [ ] 다른 전투에서도 동일하게 동작

---

## 부록 A. 관련 파일 / 도구

| 파일 | 설명 |
|---|---|
| `mods_jackob\captured-anim-durationfix.zip` | **이 모드** (v2.1.0, `legbreaker.captured-anim-2stage-durationfix`) |
| `mods_jackob\captured-anim-2stage.zip` | 구버전 2단 애니 모드 (v2.0.0, 대체됨 — 보존) |
| `mods_jackob\captured-anim-restore.zip` | 1차 애니 모드 (v1.1.0, 보존) |
| `work/_make_jackob_capfix.py` | **통합 모드 생성기** (baseline 로드 → script 생성 → zip + 검증) |
| `work/_jackob_check_baseline.py` | baseline(vanilla) 실측 검증 |
| `work/_cap_play_patch.py` | 애니 `play()` in-place 패치 스크립트 (20차) |
| `work/_cap18.py` | 조건 일치 18종 스킬 `play()` 호출 대조 |
| `work/_callers_aplay.py` | `a_play` 등 호출자 추적(동적 바인딩 확인) |
| `work/_getattackanim.txt` / `_aplay.txt` | `getAttackAnim` / `a_play` 디스어셈블 |
| `res\data.cdb` | 작업본 cdb (vanilla 값 확인용) |

## 부록 B. 재현 / 검증 명령

```powershell
cd work
# 통합 모드 재생성(백업 핸들 → zip 출력 + 자체 검증)
python _make_jackob_capfix.py
# baseline이 vanilla인지 확인
python _jackob_check_baseline.py
```

---

*최초 작성: 2026-11-18(애니) / 2026-11-25(지속시간, 33차) → **2026-11-25 통합 설명서로 병합** · 근거: 족쇄채우기_지속시간_조사.md(원인 확정) + WTMM baseline 실측 + `work/_make_jackob_capfix.py` + hlboot 바이트코드 디스어셈블*
