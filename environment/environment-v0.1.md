# 개발 환경 명세 | 야간 침실 모기 요격 시뮬레이션

문서 v0.1 · 개정일 2026-11-30 · 관련 [D06 시스템 구조](../architecture/architecture.md), [D07 장면 구성표](../scene-inventory/scene-inventory.md)

## 실행 환경

`mosquito-swatter-sim`에서 침실 로봇 팔 시험은 `.venv`로, Flybody 초파리의 학습된 제어 정책을 실행하는 실험은 `.flybody-policy-env`로 실행한다.

| 항목 | 침실 시뮬레이터 기본 환경 | Flybody 초파리 정책 실험 환경 |
|---|---|---|
| 운영체제 | Windows 11 26H2 x64 (빌드 26300.9974) | 같은 Windows 호스트 |
| 실행 파일 | `.venv/Scripts/python.exe` | `.flybody-policy-env/Scripts/python.exe` |
| 환경 관리 | 호스트의 `uv --version`은 0.12.10. 기본 프로젝트 의존성은 `pyproject.toml`과 `uv.lock`에 기록 | `pyvenv.cfg`에 기록된 환경 생성 당시 uv는 0.12.17 |
| CPython | 3.12.14 | 3.10.21 |
| MuJoCo 물리 엔진 | 4.0.1 | 3.3.0 |
| 주요 라이브러리 | NumPy 2.5.5 (수치 계산), pytest 9.2.0 (테스트) | NumPy 1.26.4 (수치 계산), Flybody 0.1.0 (초파리 모델), dm-control 1.0.28 (물리 환경 제어), TensorFlow 2.8.0 (정책 실행) |
| ROS 사용 여부 | 미사용. Python에서 MuJoCo를 직접 구동 | 미사용. Python에서 Flybody 정책과 물리 환경을 실행 |

## 확인 근거

아래 경로는 시뮬레이터 저장소 기준이다.

- **설정과 설치본** — 각 환경의 `pyvenv.cfg`와 `Lib/site-packages/*.dist-info`를 확인했다. 초파리 환경 설정에는 Python 버전이 `3.10`까지만 적혀 있어 각 환경의 Python을 실행해 패치 버전과 MuJoCo 엔진 버전을 확인했다.
- **침실 시험** — `reports/bedroom-four-arm-gate.out`의 pytest 실행 머리말에 `win32`, Python 3.12.14, pytest 9.2.0이 기록돼 있다.
- **초파리 실험** — `experiments/run_landed_fruit_feeding_14.ps1`은 초파리 환경의 실행 파일을 직접 호출한다. 같은 실험의 조건별 측정값과 원시 기록 경로는 `reports/landed-fruit-feeding-14/comparison.csv`에 있다.

## 개정 이력

| 버전 | 날짜 | 변경 내용 |
|---|---|---|
| v0.1 | 2026-11-30 | 침실 기본 환경과 Flybody 초파리 정책 환경의 적용 범위 및 설치 버전 기록 |

현재본은 `environment.md`에 둔다. 개정할 때 직전 판을 같은 폴더의 `environment-vX.Y.md`로 먼저 보관한다.
