# Mosquito Swatter RoboLab

문서 v0.7 · 개정일 2026-11-30

잠든 사람 곁으로 모기가 날아올 때, 침대 주위의 로봇 팔 네 대가 사람에게 닿지 않고 모기를 먼저 잡을 수 있을까요? 컴퓨터 안에 침실을 만들고 같은 100가지 시작 조건에서 장치가 없을 때, 포충등을 켰을 때, 로봇을 썼을 때를 비교했습니다. MuJoCo는 그 안에서 물체의 움직임과 접촉을 계산하는 프로그램입니다.

처음이라면 [사용자의 문제](./problem-statement/problem-statement.md) → [어느 결과면 성공인가](./requirements/requirements.md) → [시험 결과](./test-plan/test-plan.md) 순서로 읽으세요. 서쪽 팔 배치를 바꾼 뒤 모기의 진입은 36회에서 29회로 줄어 내부 목표인 31회 이하를 충족했습니다. 같은 팔의 부품끼리 충돌하고 관절 속도와 가속도가 한계를 넘어 안전 시험은 미달입니다.

## 문서 목록

| 일차 | 문서 | 작성 양식 | 강의 제출 항목 |
|---|---|---|---|
| 1 | [D02 팀 차터 v0.7](./charter/charter.md) | [양식](./charter/template.md) | `docs/charter.md` |
| 1 | [산출물 목록 v0.13](./register/register.md) | [양식](./register/template.md) | `docs/register.md`, 공유 저장소 주소 |
| 2 | [D01 문제 정의서 v0.7](./problem-statement/problem-statement.md) | [양식](./problem-statement/template.md) | `docs/problem.md` |
| 3 | [D03 요구사항 명세 v0.11](./requirements/requirements.md) | [양식](./requirements/template.md) | `docs/requirements.md`, `tests/test_judge.py`, `src/judge.py` |
| 4 | [D06 시스템 구조 v0.8](./architecture/architecture.md) | [양식](./architecture/template.md) | `docs/architecture.md` |
| 4 | [D07 장면 구성표 v0.5](./scene-inventory/scene-inventory.md) | [양식](./scene-inventory/template.md) | [장면 XML](./scenes/bedroom-v0.xml), [스크린샷](./scenes/bedroom-v0.png), [확인 출력](./scenes/bedroom-v0-check.json) |
| 4 | [D08 안전 개념 v0.9](./safety-concept/safety-concept.md) | [양식](./safety-concept/template.md) | `docs/architecture.md`에 D06과 함께 제출 |
| 5 | [D04 테스트 시나리오·추적표 v0.10](./test-plan/test-plan.md) | [양식](./test-plan/template.md) | 3일차 추적표 예시 참고 |
| 5 | [D05 일정·위험 목록 v0.7](./schedule-risks/schedule-risks.md) | [양식](./schedule-risks/template.md) | 1일차 산출물 목록 참고 |
| 5 | [D09 기능 분해서 v0.6](./functions/functions.md) | — | `docs/functions.md` |
| 5 | [D10 개념 설계서 v0.5](./concept/concept.md) | — | `docs/concept.md` |
| 5 | [D11 개발 환경 명세 v0.3](./environment/environment.md) | — | `docs/env.md` |

1~5일차 초안은 UR10e 네 대를 사용한 침실 실험을 반영했습니다. D04의 시험 ID는 D03의 요구사항과 연결됩니다.

설계 목표(중앙 제어 처리 장치의 판정, 팔당 카메라 2대, 총 8대, 장착 위치 미정, 무선 우선 통신, 팔의 로컬 안전 정지)는 구현하지 않았고 검증하지 않았습니다. 전원 방식과 설치 위치는 미정입니다. 현행 실험의 결과와 구분해 [D06](./architecture/architecture.md)과 [D08](./safety-concept/safety-concept.md)에 적었습니다.

## 실험 근거

100시드 비교, 머리맡 410042 재생, 진입 후 36회 진단은 이 저장소에서 확인할 수 있습니다. [실험 기록과 데이터](./evidence/README.md)

실험 영상과 판정 근거는 [실험 뷰어](https://mosquito-swatter-robolab.github.io/experiment-viewer/)에서 볼 수 있습니다. 발표용 영상만 보려면 [발표 묶음](https://mosquito-swatter-robolab.github.io/experiment-viewer/?category=present)을 여세요. 뷰어 저장소는 [mosquito-swatter-robolab/experiment-viewer](https://github.com/mosquito-swatter-robolab/experiment-viewer)입니다.

## 문서 개정 방법

이 저장소의 문서를 개정할 때는 현재 파일을 같은 폴더의 `문서명-v현재버전.md`로 먼저 이름 변경한다. 보관한 본문을 복사해 원래 파일명으로 새 현재본을 만들고, 변경 내용과 새 버전·개정일을 기록한다. 예를 들어 D03 v0.4는 `requirements-v0.4.md`에 보관하고 v0.5는 `requirements.md`에서 편집한다.

보관본은 원문 그대로 유지한다. 개정 후 산출물 목록의 버전을 맞춘다. 이 README의 이전 판은 `archive/`에 보관하며 저장소에는 올리지 않는다. 현재본 링크는 기본 파일명으로, 특정 시점의 판정 근거는 해당 버전 파일명으로 연결한다.
