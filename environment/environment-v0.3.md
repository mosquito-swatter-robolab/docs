# 개발 환경 명세

v0.3 (2026-11-30)

| 항목 | 내용 |
|---|---|
| **운영체제** | Windows 11 x64 |
| **파이썬 환경** | **환경 관리**: uv<br>**침실 시뮬레이션**: CPython 3.12.14<br>**초파리 실험**: CPython 3.10.21 |
| **시뮬레이터** | **침실 시뮬레이션**: MuJoCo 4.0.1<br>**초파리 실험**: MuJoCo 3.3.0<br>두 환경 모두 Python에서 직접 실행하며 ROS는 사용하지 않는다. |
| **주요 라이브러리** | **침실 시뮬레이션**<br>NumPy 2.5.5, pytest 9.2.0<br><br>**초파리 실험**<br>NumPy 1.26.4, Flybody 0.1.0<br>dm-control 1.0.28, TensorFlow 2.8.0 |
| **모델 파일** | **형식**: MuJoCo MJCF (XML)<br>**침실 시뮬레이션**: UR10e 로봇팔 모델<br>**초파리 실험**: Flybody 초파리 모델 (`fruitfly.xml`) |
