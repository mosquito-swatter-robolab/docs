# 개발 환경 명세

v0.2 · 2026-11-30

| 항목 | 내용 |
|---|---|
| 운영체제 | Windows 11 x64 |
| 파이썬 환경 | uv · 침실 시뮬레이션은 CPython 3.12.14, 초파리 실험은 CPython 3.10.21 |
| 시뮬레이터 | MuJoCo · 침실 4.0.1, 초파리 3.3.0 · 두 환경 모두 Python에서 직접 실행 (ROS 미사용) |
| 주요 라이브러리 | **침실** NumPy 2.5.5, pytest 9.2.0<br>**초파리** NumPy 1.26.4, Flybody 0.1.0, dm-control 1.0.28, TensorFlow 2.8.0 |
| 모델 파일 | MuJoCo MJCF (XML) · 침실의 UR10e 로봇팔 모델, Flybody의 초파리 모델 `fruitfly.xml` |
