---
title: "Policy Mirror Descent"
date: 2026-12-29
tags: [technique, training]
category: "학습 기법"
status: draft
---

> 정책을 '한 번에 확 바꾸지 말고, 기존 정책과의 차이(KL)를 벌점으로 두고 조금씩 옮기는' 강화학습 업데이트 방식 — 요리 레시피를 새로 쓰지 않고 기존 레시피에 조미료를 조금씩 더해가는 것과 비슷하다.

**대표 논문**: Policy Mirror Descent for Regularized Reinforcement Learning: A Generalized Framework with Linear Convergence (2021, Lan et al.) — 뿌리는 Natural Policy Gradient(2001)·TRPO(2015)에 있음 · **분류**: 학습 기법

## 해결한 문제
기존 정책 경사(Policy Gradient)는 파라미터 공간에서 조금만 움직여도 정책의 행동 분포가 확 뒤집혀 학습이 폭주하곤 했다. TRPO·PPO는 '신뢰 영역(trust region)'이나 클리핑으로 이를 막으려 했지만, 사실상 휴리스틱이라 왜·얼마나 좋아지는지에 대한 깔끔한 이론적 보장이 약했다.

## 핵심 아이디어
비유: 기존 정책을 '기준점'으로 두고, 새 정책은 기준점에서 너무 멀리 못 가게 고무줄(KL 벌점)을 건 채 이득(advantage)이 큰 방향으로만 살짝 이동시킨다. 실제 작동은 (1) 현재 정책으로 이득(advantage, 어떤 행동이 평균보다 얼마나 좋았는지)을 추정하고, (2) '이득을 최대화하되 현재 정책과의 KL 발산(두 확률분포가 얼마나 다른지 재는 척도)에 벌점을 매기는' 작은 최적화 문제를 풀고, (3) 그 해는 닫힌 형태로 '새 정책 ∝ 옛 정책 × exp(이득/온도)'가 되어 곧바로 정책을 갱신한다. 이걸 반복한다.

## 왜 작동하나
KL 벌점이 '정책이 갑자기 다른 정책으로 점프하는 것'을 막아 성능이 떨어지지 않게(monotonic improvement) 보장해 준다. 또 정책은 확률분포(심플렉스) 위에 사는 대상인데, 미러 디센트는 유클리드 거리 대신 KL 같은 '분포에 맞는 거리'로 이동하기 때문에 같은 스텝 크기라도 훨씬 자연스럽고 안정적으로 움직인다.

## 트레이드오프
- KL 벌점의 세기(온도 η)를 잘못 잡으면 너무 소심하게 움직여 학습이 느려지거나, 반대로 너무 크게 움직여 불안정해진다.
- 닫힌 형태 해는 KL 같은 특정 정규화 항에서만 깔끔하게 나오고, 다른 정규화를 쓰면 매 스텝 수치 최적화를 따로 풀어야 한다.
- 이득(advantage) 추정이 부정확하면 KL로 묶여 있어도 잘못된 방향으로 조금씩 계속 흘러갈 수 있다.

## 계보
**이전**
- Natural Policy Gradient (NPG)
- Trust Region Policy Optimization (TRPO)
- Proximal Policy Optimization (PPO)

**이후**
- Mirror Descent Policy Optimization (MDPO)
- Maximum a Posteriori Policy Optimization (MPO)
- Advantage-Weighted Regression (AWR) / REPS 계열
- KL-regularized RLHF·DPO 계열 정렬 기법
- GRPO 등 KL 페널티 기반 LLM 정책 최적화

## 피지컬 AI에서의 쓰임
- 로봇 조작(manipulation)에서 오프라인 RL로 정책을 학습할 때, 데이터에 너무 벗어난 행동을 하지 않도록 KL로 묶는 안전장치로 쓰인다.
- VLA(로봇을 조종하는 비전-언어-행동 모델)를 소량의 시연 데이터로 파인튜닝할 때, 기존 사전학습 정책에서 급격히 벗어나지 않게 KL 정규화로 붙잡아 둔다.
- 시뮬레이션에서 학습한 보행·비행 정책을 실제 로봇으로 옮길 때, 정책 변화 폭을 제한해 시뮬-투-리얼 격차를 완화하는 데 활용된다.

## 💡 아이디어 훅
- KL 대신 다른 거리(예: Wasserstein, TV distance)를 벌점으로 쓰면 어떤 문제에서 더 잘 움직일까?
- PMD의 '옛 정책 × exp(이득/η)' 형태를 LLM의 선호도 정렬(RLHF/DPO)에 그대로 옮기면 어떤 이점과 함정이 생길까?
- 로봇의 안전 제약(예: 관절 토크 한계)을 KL 벌점과 함께 '제약 있는 미러 디센트'로 묶으면 어떻게 될까?

---
*LLM 초안 — 직접 검토 후 `status: draft`를 지울 것.*
