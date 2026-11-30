# D10 개념 설계서 | 야간 침실 모기 요격 시뮬레이션

D10 · 개념 설계서 · 작성 gm(초안 보조 Codex · v0.3 개정 보조 haiku 5.5) · 검토 gm 예정 · 상태 초안 · 버전 v0.3 · 개정일 2026-11-30 · 관련 [D02](../charter/charter.md), [D03](../requirements/requirements.md), [D05](../schedule-risks/schedule-risks.md), [D06](../architecture/architecture.md), [D07](../scene-inventory/scene-inventory.md), [D08](../safety-concept/safety-concept.md), [D09](../functions/functions.md)

## 1. 하는 일과 비교 기준

- 하는 일: 소등된 침실에서 날아오는 모기를 사람 모형 주변 보호 구역에 들어가기 전에 채로 잡는다. 같은 시작 조건에서 장치 없음, 포충등과 보호 구역 진입률을 비교한다 ([D02](../charter/charter.md)).
- 비교 기준: [D03](../requirements/requirements.md)의 R-01~R-08과 설계 목표 R-11~R-14다. R-09와 R-10은 후속 실험 목표라서 배치를 고르는 기준에 넣지 않았다.
- 비교 기준은 요구사항 표에서 가져왔다. "멋있다", "최신이다"는 기준이 아니다.

## 2. 후보 3개와 한계

| 후보 | 설명 | 근거 | 상태 |
|---|---|---|---|
| ① 기준 배치 | UR10e 네 대. 팔별 제어기가 판정한다. 카메라 2대. 머리맡 제어는 `clearance` | [D07](../scene-inventory/scene-inventory.md) 장면 표와 비교 조건 | 현행 실험 |
| ② 서쪽 개선 배치 | ①과 같은 구조에서 서쪽 팔 배치를 바꾼 개선안 | [D03](../requirements/requirements.md) 100회 비교 판정, [README](../README.md) | 현행 실험 (배치 변형) |
| ③ 중앙 제어 처리 장치 판정 구조 | 팔 4대 (방향 1~4, 장착 위치 미정). 팔당 카메라 2대, 합계 8대. 중앙 제어 처리 장치가 관측을 종합하고 담당권, 승인, 안전 정지를 판정한다. 통신은 무선을 우선한다. 팔은 연결이 끊기면 로컬 안전 정지를 한다 | [D06](../architecture/architecture.md) §3, [D09](../functions/functions.md) | 설계 목표. 미구현·미검증 |

**한계 (명시)**: ①과 ②는 같은 제어 구조에서 배치만 바꾼 것이다. ③은 제어 구조와 카메라 수, 통신 방식이 다르지만 구현도 측정도 없다. 그래서 ③의 성능 수치는 없다. ③의 요구사항 대조는 '설계상 충족'과 '시험 미수행'으로 나눠 적었다. 현행 실험의 카메라 2대와 설계 목표의 카메라 8대는 다르다. 전원 방식과 설치 위치는 미정이다.

## 3. 요구사항 대조

| 요구사항 | ① 기준 배치 | ② 서쪽 개선 배치 | ③ 중앙 판정 구조 (설계) | 근거 |
|---|---|---|---|---|
| R-01 같은 조건으로 비교 | 예 | 예 | 불확실 (측정 없음) | [D03](../requirements/requirements.md) 판정 표, [D07](../scene-inventory/scene-inventory.md) 비교 조건 |
| R-02 포획 기준 | 적용 (정의 기준으로 집계) | 적용 (정의 기준으로 집계) | 적용 (정의 기준) | [D03](../requirements/requirements.md) R-02 |
| R-03 진입 31회 이하 | 아니오 (36회) | 예 (29회) | 불확실 (측정 없음) | [D03](../requirements/requirements.md) 판정 표 |
| R-04 보호 구역·팔 간·부품 간 접촉 0건 | 예 (0건) | 아니오 (시드 410030에서 자체 접촉 2건) | 설계상 충족. 시험 미수행 (T-10, T-15, T-17, T-22) | [D03](../requirements/requirements.md) 판정 표, [D05](../schedule-risks/schedule-risks.md) K-02 |
| R-05 관절·망 운동 한계 위반 0건 | 예 (0건) | 아니오 (관절 속도·가속도 초과 1회) | 설계상 충족. 시험 미수행 (T-17) | [D03](../requirements/requirements.md) 판정 표, [D05](../schedule-risks/schedule-risks.md) K-03 |
| R-06 카메라 지연·누락 | 예 (현행 실험 설정) | 예 (현행 실험 설정) | 불확실 (8대 카메라 측정 없음). 무선 요건은 R-13 | [D07](../scene-inventory/scene-inventory.md) 비교 조건, [D03](../requirements/requirements.md) R-06 |
| R-07 베개 추가 조도 0 lx | 불확실 (수치 없음) | 불확실 (수치 없음) | 불확실 (수치 없음) | [D03](../requirements/requirements.md) R-07 |
| R-08 동작 금지 박스 (직접 외곽 검사) | 미검증 (T-07 미수행) | 미검증 (T-07 미수행) | 설계상 d 식 확정. 외곽 검사 시험 미수행 (T-15, T-16, T-17, T-18) | [D03](../requirements/requirements.md) R-08, [D08](../safety-concept/safety-concept.md) §2 |
| R-11 중앙 판정과 단일 담당권 | 아니오 (중앙 판정 구조 없음) | 아니오 (중앙 판정 구조 없음) | 설계상 충족. 시험 미수행 (T-10, T-12~T-14) | [D03](../requirements/requirements.md) R-11 |
| R-12 불명 시 승인 억제와 안전 정지 | 아니오 (중앙 판정 구조 없음) | 아니오 (중앙 판정 구조 없음) | 설계상 충족. 시험 미수행 (T-11, T-13~T-15) | [D03](../requirements/requirements.md) R-12 |
| R-13 무선 우선 통신과 유선 전환 | 해당 없음 (현행 실험에 무선 채널 없음) | 해당 없음 (현행 실험에 무선 채널 없음) | 설계상 무선 우선. 요건 값 미정. 시험 미수행 (T-19~T-21) | [D03](../requirements/requirements.md) R-13 |
| R-14 팔 로컬 안전 정지 | 아니오 (로컬 정지 기능 없음) | 아니오 (로컬 정지 기능 없음) | 설계상 충족. 시험 미수행 (T-22~T-24) | [D03](../requirements/requirements.md) R-14 |

## 4. 종합 판정 (기록)

- ①: R-03 미달 (36회, 내부 목표 31회 이하 미충족). R-08 미검증. 종합 미달 ([D03](../requirements/requirements.md) 판정 표).
- ②: R-04와 R-05 미달 (자체 접촉 2건, 운동 한계 초과). R-08 미검증. 종합 미달. [D03](../requirements/requirements.md)은 "개선안의 종합 판정은 미달"이라고 적고 있다.
- ③: 측정 기록이 없다. 종합 판정을 내릴 수 없다. 설계상 충족 항목은 시험으로 확인하기 전까지 충족이라고 쓰지 않는다.

## 5. 선택: ③ 중앙 제어 처리 장치 판정 구조

- **선택: ③.** 사용자가 2026-11-30에 확정했다 (head 경유 전달, 원문은 아래 인용).
- **확정 사항 1 (판정 위치, 사용자 확정)**: "중앙 제어 처리 장치가 있고 거기서 판정하는 플로우로 구성." 승인, 거부, 안전 정지의 판정은 중앙 제어 처리 장치(CC)가 한다. 팔은 CC의 승인 없이 움직이지 않는다 ([D06](../architecture/architecture.md) §3.4).
- **확정 사항 2 (여유, 사용자 확정)**: 전신 기준 박스의 각 면을 바깥으로 d = max(10 cm, 채 반지름 + 5 cm) 확장한다. 큰 쪽을 쓴다. 사유 원문: "여유가 적으면 그것으로인해 예측하지 못한 accident 가 발생할 수 있다." ([D08](../safety-concept/safety-concept.md) §2.2).
- **확정 사항 3 (통신, 사용자 확정)**: 카메라 관측, 팔 명령과 상태 회신, 사용자 단말의 통신은 무선을 우선한다. 원문: "방안이 난잡해지니까 전부다 무선으로 해보고 도저히 렉 이런거로 안되는경우에 유선으로 가자." 요건을 충족하지 못한 채널만 유선으로 바꾼다. 요건 값과 유선 전환의 기준은 시험 결과 뒤에 정한다 ([D06](../architecture/architecture.md) §3.7).
- **이유 한 문장**: 판정은 중앙 한 곳에서 하고, 여유는 큰 쪽을 써서 작은 여유에서 예측하지 못한 사고가 날 위험을 낮추며, 통신은 무선을 먼저 시도해 배선 방안이 복잡해지는 것을 피한다.
- **설계 의도 (해석, 사용자 확정 아님)**: 담당권과 승인을 한 곳에 두어 두 팔이 같은 표적에 동시에 움직이는 일을 막는다. 정보가 부족하면 승인하지 않아 불명 상태에서 기본 동작이 정지가 되게 한다. 팔의 로컬 안전 정지는 중앙 최종 승인과 다른 기능이다. 로컬 정지는 움직임을 멈출 뿐 허가하지 않는다 ([D06](../architecture/architecture.md) §3.6).
- **주의**: ③은 구현되지 않았고 검증되지 않았다. 성능 수치(R-03)를 주장하지 않는다. 실물 인증이나 완료를 주장하지 않는다.

## 6. 선택으로 생기는 위험

| 위험 | 근거 |
|---|---|
| 중앙 제어 처리 장치가 판정의 단일 지점이다. 장애가 나면 승인이 멈춘다. 승인이 없으면 팔은 새 명령을 실행하지 않는다. 장애 복구의 세부는 미정이다 | [D06](../architecture/architecture.md) §3.4 CC-1, §5 OQ-5, [D08](../safety-concept/safety-concept.md) §7 OQ-14 |
| 카메라 8대의 관측 종합 방법이 없다 | [D09](../functions/functions.md) F-15, [D06](../architecture/architecture.md) §5 OQ-2 |
| 장착 위치, 전원 방식, 설치 위치가 미정이다. 시야와 경계 구간을 정할 수 없다 | [D06](../architecture/architecture.md) §3.1, [D08](../safety-concept/safety-concept.md) §7 OQ-11 |
| 무선 지연, 누락, 단절이 요건을 넘으면 관측과 명령이 신선하지 않게 되어 승인이 자주 억제된다. 요건 값은 없다 | [D06](../architecture/architecture.md) §3.7, [D08](../safety-concept/safety-concept.md) S-17, §7 OQ-7 |
| 로컬 안전 정지의 정지 궤적이 금지 박스와 겹치지 않는지 설계와 시험으로 확인해야 한다 | [D08](../safety-concept/safety-concept.md) §4.2, T-22 |
| 큰 여유는 요격 가능한 영역을 줄여 진입 횟수(R-03)에 불리할 수 있다. 추론이며 측정은 없다 | [D08](../safety-concept/safety-concept.md) §7 위험 |
| 카메라 8대는 시뮬레이터 저장소 결정 003, 020의 16대(ASSUMED)와 다르다 | [D08](../safety-concept/safety-concept.md) §7 OQ-12, [D09](../functions/functions.md) OQ-8 |
| 현행 실험의 위험 K-02(팔 충돌)와 K-03(운동 한계)은 ②에서 실제로 나타났다. ③에서 같은 위험이 줄어드는지는 시험으로 확인해야 한다 | [D05](../schedule-risks/schedule-risks.md) K-02, K-03 |

## 7. 남은 판단과 열린 질문

- **OQ-1** ③의 성능 시험. 설계 시험 세트에 R-03 성능 시험이 없다. 현행 T-01과 같은 방식으로 넣을지 정한다.
- **OQ-2** 기준 박스 B의 정의 확인 ([D08](../safety-concept/safety-concept.md) §7 OQ-10).
- **OQ-3** 도구 치수(그물 반지름 r의 값과 외곽 형상) 확인 ([D08](../safety-concept/safety-concept.md) §7 OQ-2).
- **OQ-4** 카메라 장착 위치와 4방향 배정, 전원 방식과 설치 위치 ([D08](../safety-concept/safety-concept.md) §7 OQ-11).
- **OQ-5** 관측 종합 방법(F-15)과 승인 유효 기간, 인수인계와 정지 확인의 제한 시간, 생존 신호 주기 ([D08](../safety-concept/safety-concept.md) §7 OQ-3, OQ-6).
- **OQ-6** 무선 요건 값(R-13)과 유선 전환의 기준 ([D08](../safety-concept/safety-concept.md) §7 OQ-7).
- **OQ-7** 카메라 수 8대(설계 목표)와 시뮬레이터 저장소 결정 003, 020의 16대(ASSUMED) 중 어느 기준을 쓸지 ([D08](../safety-concept/safety-concept.md) §7 OQ-12).
- **OQ-8** D02 팀 범위 문구(카메라 두 대)를 설계 목표에 맞게 바꿀지. 팀이 정한다 ([D02](../charter/charter.md)).
- **OQ-9** R-07 조도 수치를 두 구성 모두에 대해 확보할지 ([D09](../functions/functions.md) OQ-6).
