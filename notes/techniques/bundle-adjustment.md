---
title: "Bundle Adjustment"
date: 2026-12-15
tags: [technique, robotics]
category: "로봇 특화"
status: draft
---

> 여러 장의 사진(또는 여러 센서 관측)에서 '카메라 위치'와 '3D 점 위치'를 따로따로 믿지 않고, 둘을 동시에 조금씩 흔들어 보면서 모든 점이 모든 사진에 가장 잘 겹쳐 보이는 배치를 찾아내는 마지막 정리 작업

**대표 논문**: Bundle Adjustment — a Modern Synthesis (2000, Triggs·McLauchlan·Hartley·Fitzgibbon) — 개념 자체는 사진측량(photogrammetry)에서 훨씬 오래전부터 쓰임 · **분류**: 로봇 특화

## 해결한 문제
예전에는 카메라 자세를 먼저 추정하고 그다음 3D 점을 삼각측량하거나, 반대로 점을 믿고 카메라를 맞추는 식으로 단계를 나눠 처리했다. 그래서 앞 단계에서 생긴 작은 오차가 뒤 단계에서 고칠 수 없이 굳어버리고, 사진을 많이 볼수록 오차가 누적돼 지도가 점점 휘어졌다(드리프트).

## 핵심 아이디어
단체 사진에서 '모두 같은 피사체를 보고 있다'는 사실만으로 각자의 서 있는 위치를 역추적하는 것과 같다. 작동 방식은 (1) 현재 추정한 카메라 자세와 3D 점 좌표로 '이 점이 이 사진 어디에 찍혀야 하는지' 예상 픽셀 위치를 계산하고, (2) 실제로 검출된 특징점 픽셀과의 차이(재투영 오차, reprojection error)를 재고, (3) 카메라의 회전·위치와 3D 점 좌표를 동시에 조금씩 움직여 전체 오차 제곱합을 줄이고, (4) 이 과정을 수렴할 때까지 반복한다. 변수가 수만 개라도 '한 점은 몇 개 사진에만 보인다'는 희소 구조를 이용해(Levenberg–Marquardt + Schur complement) 실제로 풀 수 있게 만든 것이 핵심이다.

## 왜 작동하나
오차를 '픽셀 단위'로 재기 때문에 우리가 실제로 신경 쓰는 것(사진에 얼마나 잘 맞아 보이는가)과 목표가 정확히 일치한다. 또 카메라와 점을 함께 조정하면 한쪽의 실수를 다른 쪽이 부분적으로 보상해주므로, 단계별로 따로 최적화할 때 남는 계통 오차가 상쇄된다. 결과적으로 같은 입력으로도 지도와 궤적이 훨씬 '일관된' 형태로 정리된다.

## 트레이드오프
- 카메라와 점 개수가 늘면 계산량이 급격히 커져서, 실시간 로봇에서는 보통 소규모 창(windowed)이나 키프레임 단위로만 돌린다.
- 초기 추정이 나쁘면 엉뚱한 국소 최솟값에 빠져 오히려 지도를 망칠 수 있다.
- 잘못 매칭된 특징점(이상치, outlier) 하나에 전체 결과가 끌려갈 수 있어 robust loss나 outlier 제거가 필수다.
- 단안(monocular) 카메라만으로는 전체 스케일(실제 크기)을 알 수 없어, BA만으로는 미터 단위 지도가 나오지 않는다.

## 계보
**이전**
- 삼각측량(triangulation)
- PnP(Perspective-n-Point) 자세 추정
- 사진측량의 최소제곱 조정(least-squares adjustment)
- [[techniques/structure-from-motion|증분식 Structure-from-Motion]]

**이후**
- Pose Graph Optimization / Factor Graph (g2o, GTSAM, iSAM2)
- Ceres Solver
- ORB-SLAM 계열의 local/global BA
- Differentiable BA (DROID-SLAM 등 학습 기반 BA)
- 3D Gaussian Splatting·NeRF의 포즈 정제

## 피지컬 AI에서의 쓰임
- Visual SLAM 백엔드: 루프 클로징 후 누적된 드리프트를 한 번에 펴주는 '마지막 정리'로 쓰인다(예: ORB-SLAM의 global BA).
- VIO(visual-inertial odometry): IMU 제약과 재투영 오차를 한 최적화 문제에 넣어 VINS-Mono·OKVIS 같은 시스템의 자세를 정밀화한다.
- 다중 카메라/센서 캘리브레이션과 로봇 팔-카메라 hand-eye 보정에서, '모든 관측이 동시에 잘 맞는' 파라미터를 찾는 데 그대로 응용된다.

## 💡 아이디어 훅
- BA를 미분 가능하게 만들어 신경망 학습 루프 안에 넣으면, 포즈 추정기 자체를 'BA가 잘 풀리는 방향'으로 학습시킬 수 있지 않을까?
- VLA나 월드모델에서 여러 시점의 관측을 일관되게 맞추는 데 BA를 쓰면, 장면 기하 일관성이 얼마나 좋아질까?
- 로봇 팔의 관절 오프셋·링크 길이 보정(kinematic calibration)도 결국 재투영 오차 최소화 문제인데, BA 도구를 그대로 쓸 수 있지 않을까?

---
*LLM 초안 — 직접 검토 후 `status: draft`를 지울 것.*
