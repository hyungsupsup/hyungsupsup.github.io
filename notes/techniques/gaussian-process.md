---
title: "Gaussian Process"
date: 2026-12-05
tags: [technique, training]
category: "학습 기법"
status: draft
---

> Gaussian Process는 '함수 자체'를 확률로 다루는 방법: 입력 지점들의 값이 서로 관련 있는 부드러운 함수 후보들의 집단이라고 보면 된다.

**대표 논문**: Gaussian Processes for Machine Learning (2006) · **분류**: 학습 기법

## 해결한 문제
기존에는 신경망처럼 매개변수 개수가 정해진 모델을 쓰면, 데이터가 적을 때 과적합하기 쉽고 '이 예측이 얼마나 불확실한지'를 자연스럽게 얻기 어려웠다. 특히 로봇처럼 위험한 판단을 해야 하는 분야에서는 평균 예측만으로는 부족하고, 모르는 영역에서 확신이 낮다는 신호가 꼭 필요하다.

## 핵심 아이디어
비유하자면 Gaussian Process는 '모든 지점의 값이 한꺼번에 정규분포를 따르는 무한한 후보 함수들의 오케스트라'다. 먼저 kernel(두 입력이 얼마나 비슷한지 정의하는 규칙)으로 함수의 부드러움과 상관관계를 정한다. 그다음 관측 데이터를 주면, 그 데이터를 통과하는 후보 함수들의 분포가 좁혀진다. 마지막으로 새로운 입력에 대해 평균 예측과 함께 분산, 즉 불확실성을 함께 계산한다.

## 왜 작동하나
모델을 '하나의 함수'가 아니라 '함수들의 확률 분포'로 보기 때문에, 데이터가 없는 곳에서는 분산이 커지고 데이터가 많은 곳에서는 분산이 작아지는 자연스러운 불확실성 표현이 가능하다. 또한 kernel이 유사한 입력끼리 비슷한 값을 갖도록 유도해서, 작은 데이터로도 부드러운 추측을 할 수 있다.

## 트레이드오프
- 데이터가 많아지면 계산이 급격히 무거워져서 대규모 문제에는 sparse approximation 같은 추가 기법이 필요하다.
- kernel 선택이 성능을 크게 좌우하는데, 어떤 kernel이 데이터에 맞는지 찾는 것이 쉽지 않다.
- 이미지·언어처럼 고차원 데이터에는 기본 Gaussian Process만으로는 한계가 있어 딥러닝과 결합하는 방식이 자주 쓰인다.

## 계보
**이전**
- Bayesian linear regression
- Kernel ridge regression
- Kriging

**이후**
- Sparse Gaussian Processes
- Variational Gaussian Processes
- Deep Gaussian Processes
- [[techniques/bayesian-optimization|Bayesian Optimization]]

## 피지컬 AI에서의 쓰임
- 로봇이 처음 보는 지형에서 '여기가 얼마나 위험할까'를 평균 높이와 불확실성으로 함께 추정하는 지형 맵핑에 쓸 수 있다.
- 로봇 제어 파라미터를 시험할 때, Bayesian Optimization으로 불확실성이 큰 영역을 먼저 탐색해 실험 횟수를 줄일 수 있다.
- VLA나 월드모델에서 행동 예측의 확신도를 붙여, 불확실성이 높으면 사람이 개입하거나 더 보수적으로 행동하게 만드는 안전 장치로 쓸 수 있다.

## 💡 아이디어 훅
- LLM의 embedding 공간에 Gaussian Process를 씌우면, 모델이 모르는 질문에서 '나는 확신이 낮다'는 신호를 더 잘 만들 수 있을까?
- Diffusion model의 노이즈 제거 과정을 Gaussian Process prior로 부드럽게 제약하면 생성 품질이나 안정성이 좋아질까?
- 로봇의 행동 계획에서 Gaussian Process 불확실성을 비용 함수에 넣으면, 위험한 미지의 영역을 자동으로 피할 수 있을까?

---
*LLM 초안 — 직접 검토 후 `status: draft`를 지울 것.*
