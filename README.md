# 로스트아크 모작 · 전투 / 애니메이션 / 이펙트 툴 담당

[![플레이 영상](https://img.youtube.com/vi/Y82l5NCeTlQ/hqdefault.jpg)](https://youtu.be/Y82l5NCeTlQ)

**▶ [플레이 영상 보기](https://youtu.be/Y82l5NCeTlQ)**

4인 팀이 C++와 DirectX 11 자체 엔진으로 만든 로스트아크 모작입니다.
판정은 서버가 하고 클라이언트는 표현을 맡는 구조이며, 저는 **클라이언트의 전투, 애니메이션, 이펙트 툴**을 맡았습니다.

| | |
|---|---|
| 기간 | 2026.07 ~ 2026.10 (4인 팀) |
| 기술 | C++, DirectX 11 자체 엔진, HLSL, ImGui |
| 본인 기여 | 커밋 270개 (병합 커밋 제외, 2026-07-29 ~ 09-30) |
| 기준 시점 | 이 브랜치는 팀 작업이 끝난 2026-10-01 커밋 [`9497dad`](https://github.com/juseungkim20230501/LostArk/commit/9497dad147485bd6baa910ffa36abb0b2373992e) 기준입니다 |

> 학습과 포트폴리오 목적의 모작입니다. 원작 리소스의 저작권은 원저작권자에게 있습니다.

---

## 제가 만든 것

| 주제 | 한 줄 요약 | 코드 |
|---|---|---|
| [천 시뮬레이션](#1-천-시뮬레이션) | 떨림·꼿꼿함·잔상을 다섯 원인으로 나눠 추적하고 솔버를 재작성. 치마 8갈래, 망토 3갈래 | [`BoneChainSimulation.cpp`](https://github.com/juseungkim20230501/LostArk/blob/9497dad147485bd6baa910ffa36abb0b2373992e/Client/Private/BoneChainSimulation.cpp) |
| [서버 히트 판정](#2-서버-히트-판정) | 클라이언트가 그리는 범위와 서버가 판정하는 범위를 같은 JSON 데이터로 통일 | [`Hit_ShapeOverlaps`](https://github.com/juseungkim20230501/LostArk/blob/9497dad147485bd6baa910ffa36abb0b2373992e/Server/Private/PlayerSkillSystem.cpp#L332) |
| [스킬 이동과 벽 정지](#3-스킬-이동과-벽-정지) | 루트 모션으로 스킬 이동을 구동하고, 돌진이 벽을 넘지 않도록 경계에서 정지 | [`Clamp_StepToWalkable`](https://github.com/juseungkim20230501/LostArk/blob/9497dad147485bd6baa910ffa36abb0b2373992e/Server/Private/PlayerSkillSystem.cpp#L1167) |
| [Effect Tool V2](#4-툴) | 파티클·데칼·트레일을 타임라인으로 묶어 코드 수정 없이 편집 | [`Effect_Tool_V2.cpp`](https://github.com/juseungkim20230501/LostArk/blob/9497dad147485bd6baa910ffa36abb0b2373992e/Client/Private/Effect_Tool_V2.cpp) |

<!-- GIF 1: 천 시뮬레이션 수정 전(떨림) / 수정 후 나란히, 5~8초 -->
<!-- GIF 2: 히트 범위 와이어가 켜진 상태에서 스킬 사용, 5초 -->
<!-- GIF 3: 돌진 스킬이 벽 경계에서 멈추는 장면, 4초 -->
<!-- GIF 4: Effect Tool V2 타임라인에서 이펙트를 옮기고 바로 재생, 8초 -->

---

## 1. 천 시뮬레이션

워로드의 치마와 망토가 떨리거나, 막대처럼 꼿꼿하게 서거나, 스킬 중에 잔상을 남겼습니다.
처음에는 값만 바꿔 가며 세 번 튜닝했지만 화면은 그대로였습니다.
그래서 증상을 원인별로 나눠 하나씩 확인했습니다. 같은 "떨림"이 서로 다른 원인에서 나오고 있었습니다.

| # | 증상 | 원인 | 조치 |
|---|---|---|---|
| 1 | 멈출 때 떨림 | 서버 동작 상태가 IDLE과 RUN을 짧게 왕복 | IDLE 전환을 150ms 늦춰 커밋하고, 그 안에 RUN이 돌아오면 취소 |
| 2 | 계속 떨림 | 본 회전을 틀린 좌표계에서 곱함. 엔진 규약은 `combined = local × parentCombined`인데, 모델 공간에서 구한 축을 local에 바로 곱하고 있었음 | 변환 식을 `L' = L·A·R·A⁻¹` (A = 위 프레임의 combined)로 다시 세움 |
| 3 | 솔버는 도는데 화면 변화 없음 | 리그 전체에 0.0001 스케일이 곱해져 정상 행렬식이 약 1e-12. `|det| ≥ 0.0001` 검사가 **모든 본을 특이 행렬로 오판**해 쓰기를 건너뜀 | 절대 임계값을 없애고, 역행렬 결과가 유한한지로 판별 |
| 4 | 중력을 올려도 꼿꼿함 | 마디를 애니메이션 위치로 되끄는 스프링이 중력을 상쇄. 평형 오프셋이 `g·dt²/k` = 4mm뿐 | 구조의 한계로 판단하고 솔버 재작성 |
| 5 | 스킬 중 잔상 | 30Hz 스냅샷 적용이 스켈레톤을 다시 구워, 시뮬레이션 포즈와 애니메이션 포즈가 번갈아 렌더됨 | 솔브 시점을 `Late_Update`로 이동 |

3번이 가장 오래 걸렸습니다. 세 번의 튜닝이 모두 효과가 없었던 이유가 값이 아니라 검사식이었습니다.

### 다시 쓴 솔버

- **복리 프레임**: 각 마디의 휴식 방향을 부모의 "이미 시뮬레이션된" 프레임 안에서 계산합니다.
  마디 1이 처지면 마디 2는 그 처진 프레임 위에서 또 처지므로, 끝으로 갈수록 처짐이 쌓입니다.
- **힘이 모양을 만들고 스프링은 따라가기만**: 강성은 몸을 따라올 최소한만 주고(망토 0.06), 형태는 중력과 바람이 만듭니다.
- 60Hz 고정 스텝(프레임당 최대 4스텝)의 Verlet 적분, 길이 보존, 스텝 사이 렌더 보간.

460줄 중 389줄이 본인 작성입니다 (`9497dad` 시점 `git blame` 기준).

- 코드: [`Client/Private/BoneChainSimulation.cpp`](https://github.com/juseungkim20230501/LostArk/blob/9497dad147485bd6baa910ffa36abb0b2373992e/Client/Private/BoneChainSimulation.cpp)
- 커밋: [`382d756`](https://github.com/juseungkim20230501/LostArk/commit/382d756) feat(animation): rewrite the cloth solver around compounding frames
- 당시 기록: [천 시뮬레이션 재작성 결과서](https://github.com/juseungkim20230501/LostArk/blob/9497dad147485bd6baa910ffa36abb0b2373992e/.md/JS/08-10/2026-08-10_LOSTARK_CLOTH_SPRINGBONE_REWRITE_RESULT.md)

---

## 2. 서버 히트 판정

판정은 서버가 하고 클라이언트는 표현만 하는 구조라, **화면에 보이는 범위와 실제 판정이 달라질 위험**이 가장 컸습니다.
그래서 두 쪽이 같은 데이터를 읽도록 형식을 정했습니다.

```mermaid
flowchart LR
    A["build_hitshapes.py<br/>직업별 히트 데이터 생성"] --> B[("hitshapes.json")]
    B --> C["팀 게시 스크립트<br/>값 검증 → 서버 데이터 변환"]
    C --> D["Server<br/>Hit_ShapeOverlaps<br/>원·링 / 전방 박스 / 부채꼴"]
    B --> E["Client<br/>히트 범위 와이어 표시"]
```

- 직업별 `hitshapes.json`을 만드는 스크립트를 작성했습니다:
  [`Tools/CharacterAnimationIntake/build_hitshapes.py`](https://github.com/juseungkim20230501/LostArk/blob/9497dad147485bd6baa910ffa36abb0b2373992e/Tools/CharacterAnimationIntake/build_hitshapes.py)
- 팀 게시 스크립트에 히트 데이터 검증과 서버 데이터 변환 단계를 넣었습니다.
- 서버에서 모양 값에 따라 원·링, 전방 박스, 부채꼴 검사를 고르는 분기를 작성했습니다:
  [`PlayerSkillSystem.cpp` `Hit_ShapeOverlaps`](https://github.com/juseungkim20230501/LostArk/blob/9497dad147485bd6baa910ffa36abb0b2373992e/Server/Private/PlayerSkillSystem.cpp#L332).
  겹침 계산 자체는 팀 공용 함수([`Shared` `CombatCollisionContract`](https://github.com/juseungkim20230501/LostArk/blob/9497dad147485bd6baa910ffa36abb0b2373992e/Shared/Private/Gameplay/CombatCollisionContract.cpp))를 호출합니다.
- 홀드 스킬과 투사체 판정을 구현했습니다.

당시 기록: [서버 피해 판정 결과서](https://github.com/juseungkim20230501/LostArk/blob/9497dad147485bd6baa910ffa36abb0b2373992e/.md/JS/08-16/2026-08-16_PLAYER_SKILL_HIT_SHAPE_SERVER_DAMAGE_RESULT.md) ·
[히트 범위 와이어 결과서](https://github.com/juseungkim20230501/LostArk/blob/9497dad147485bd6baa910ffa36abb0b2373992e/.md/JS/08-10/2026-08-10_LOSTARK_HIT_AREA_WIRE_OVERLAY_RESULT.md)

---

## 3. 스킬 이동과 벽 정지

### 루트 모션
스킬 이동을 애니메이션의 루트 모션으로 구동해, 서버 위치와 캐릭터가 따로 미끄러지던 문제를 없앴습니다.
창술사 클립 223개 중 181개에 루트 이동이 있었고, 스킬 19개의 이동 곡선을 뽑아 서버 이동에 적용했습니다.

### 돌진이 벽을 넘던 문제
루트 모션 이동이 이동 불가 영역을 무시하고 클립의 이동량만큼 그대로 나아갔습니다.

원인은 한 곳이었습니다. 루트 모션 적용부가 쓰던 `Project_Point`는 목적지가 막혀 있어도
반경 12칸 안에서 가장 가까운 이동 가능 칸을 찾아 성공을 돌려주는데, 코드는 그 투영 결과를 버리고 원래 좌표를 넣고 있었습니다.

고친 방식:

1. 이동 구간을 **반 칸 간격으로 훑어** 처음 막힌 지점을 찾습니다.
2. 그 구간만 **12번 이분 탐색**해 벽 경계에 붙입니다.

훑지 않고 이분 탐색만 하면, 긴 돌진이 막힌 띠를 넘어 반대편 이동 가능 칸에 닿을 때 "갈 수 있다"고 잘못 판단합니다.
실제로 첫 구현에 "목적지가 이동 가능하면 그대로 통과"시키는 조기 반환이 있었고, 아래 다섯 번째 테스트가 이를 잡아냈습니다.

```text
[PASS] Find a Valtan navigation boundary to clamp root motion against
[PASS] Stop root motion against the Valtan non-walkable boundary
[PASS] Preserve root motion that stays on walkable navigation
[PASS] Find walkable navigation beyond the blocked band
[PASS] Refuse root motion that would cross a blocked band in one step
```

테스트는 좌표를 하드코딩하지 않고, 실행 시점에 로드한 맵에서 실제 경계를 찾아 씁니다.

- 코드: [`Clamp_StepToWalkable`](https://github.com/juseungkim20230501/LostArk/blob/9497dad147485bd6baa910ffa36abb0b2373992e/Server/Private/PlayerSkillSystem.cpp#L1167) (이 파일에는 이후 팀 수정이 더해져 있습니다)
- 커밋: [`975bc61`](https://github.com/juseungkim20230501/LostArk/commit/975bc61) fix(skill): stop root motion at non-walkable navigation
- 당시 기록: [루트 모션 벽 정지 결과서](https://github.com/juseungkim20230501/LostArk/blob/9497dad147485bd6baa910ffa36abb0b2373992e/.md/JS/08-14/2026-08-14_ROOT_MOTION_NAVIGATION_CLAMP_RESULT.md)

### 애니메이션 크로스페이드
엔진에 클립 전환 크로스페이드를 추가했습니다:
[`Engine/Private/Bone.cpp` `Blend_TransformationMatrix`](https://github.com/juseungkim20230501/LostArk/blob/9497dad147485bd6baa910ffa36abb0b2373992e/Engine/Private/Bone.cpp#L48)

---

## 4. 툴

### Effect Tool V2
파티클, 데칼, 트레일을 그룹 타임라인으로 묶어 JSON으로 저장하는 ImGui 툴입니다.
이펙트와 발동 시점을 코드 수정 없이 편집하고 바로 재생해 볼 수 있습니다.

<!-- 스크린샷: Effect Tool V2 전체 화면 1장 -->

[`Client/Private/Effect_Tool_V2.cpp`](https://github.com/juseungkim20230501/LostArk/blob/9497dad147485bd6baa910ffa36abb0b2373992e/Client/Private/Effect_Tool_V2.cpp)
5,352줄 중 4,325줄이 본인 작성입니다. 편집 툴만 센 숫자이고 런타임 재생부는 포함하지 않았습니다.

### Animation Tool
초기 버전, 히트 구간 편집, 사운드·이펙트 이벤트를 만들었습니다:
[`Client/Private/Animation_Tool.cpp`](https://github.com/juseungkim20230501/LostArk/blob/9497dad147485bd6baa910ffa36abb0b2373992e/Client/Private/Animation_Tool.cpp)

---

## 5. 타격감과 로딩

- 스킬별 카메라 흔들림, 피격 시 몬스터 외곽 번쩍임과 넉백을 넣었습니다.
- **소환 스킬 첫 사용 때 화면이 멈추던 문제**를 고쳤습니다.
  컷인 이미지 575장(약 500MB)과 캐릭터 모델, 사운드를 스킬을 쓰는 순간 메인 스레드에서 읽고 있었습니다.
  로딩 스레드가 미리 읽어 대기열에 넣고 메인 스레드가 받아 가도록 바꿨고,
  로딩 스레드와 재생이 겹칠 수 있는 사운드 맵에는 잠금을 추가했습니다.

---

## 프로젝트 구조

```
Engine/   DLL. 렌더러, 모델·애니메이션, 충돌, 폰트
Client/   표현. 캐릭터, 스킬 연출, UI, 툴
Server/   판정. 스킬 피해, 이동, 보스 패턴
Shared/   Client와 Server가 함께 쓰는 프로토콜과 계산 코드
Tools/    데이터 생성·검증·게시 스크립트
Data/     스킬, 애니메이션, 판정 데이터(JSON)
```

---

## 개발 방식

팀이 정한 가이드([`CLAUDE.md`](https://github.com/juseungkim20230501/LostArk/blob/9497dad147485bd6baa910ffa36abb0b2373992e/CLAUDE.md), `.md/TEAM/`)에 맞춰 Claude Code를 설계, 구현, 디버깅에 사용했습니다.
기능마다 계획서에 범위와 검증 방법을 먼저 적고, 구현한 뒤 빌드와 실행으로 확인하고 결과서를 남겼습니다.

제 계획서와 결과서는 [`.md/JS/`](https://github.com/juseungkim20230501/LostArk/tree/9497dad147485bd6baa910ffa36abb0b2373992e/.md/JS) 아래에 140여 개 있습니다.
위 각 절의 "당시 기록" 링크가 그중 일부입니다.
