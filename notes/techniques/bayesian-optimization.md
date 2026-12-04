---
title: "Bayesian Optimization"
date: 2026-12-05
tags: [technique, training]
category: "학습 기법"
status: draft
---

> 비싼 실험을 조금만 하면서 최적값을 찾는 '추측-실험-갱신' 보물지도 그리기

**대표 논문**: Efficient Global Optimization of Expensive Black-Box Functions (1998) · **분류**: 학습 기법

## 해결한 문제
예전에는 격자 탐색이나 무작위 탐색처럼 많은 실험을 해야 했고, 각 실험이 비싸면 시간이 오래 걸렸다. 과거 결과가 다음 실험을 고르는 데 잘 쓰이지 않아서, 같은 실수를 반복하거나 정보 없는 지점을 계속 찍는 문제가 있었다.

## 핵심 아이디어
보물찾기처럼 지도를 계속 고친다. 먼저 Gaussian Process(관찰한 점들의 평균과 불확실성을 함께 주는 예측 모델)로 성능 곡선을 추정한다. Acquisition function(다음에 어디를 실험할지 점수를 매기는 규칙)이 '좋아 보이는 곳'과 '아직 모르는 곳'을 저울질해 다음 실험 지점을 고른다. 실제 실험 결과를 얻으면 모델을 갱신하고 이 과정을 반복한다.

## 왜 작동하나
무작위로 찍는 대신 지금까지의 결과로 가장 정보량이 큰 지점을 고른다. 비싼 평가 횟수를 줄이면서 좋은 해를 빨리 찾는다.

## 트레이드오프
- Gaussian Process 같은 모델은 데이터가 많아지면 계산이 느려질 수 있다.
- 실험 결과가 매우 시끄럽거나 고차원이면 예측이 어긋나기 쉽다.
- 초기 모델이 실제 문제를 잘못 표현하면 엉뚱한 곳으로 탐색할 수 있다.

## 계보
**이전**
- Grid Search
- Random Search
- Response Surface Methodology
- Kriging

**이후**
- TPE (Tree-structured Parzen Estimator)
- BOHB
- Multi-fidelity Bayesian Optimization
- Batch Bayesian Optimization

## 피지컬 AI에서의 쓰임
- 로봇 제어기 이득(gain)이나 학습 하이퍼파라미터를 시뮬레이션/실물 실험으로 적게 튜닝할 때.
- VLA(비전-언어-행동 모델)나 정책 네트워크의 학습 설정을 GPU 실험 비용이 클 때 탐색할 때.
- sim-to-real 보정 파라미터처럼 실물 로봇 실험이 비싸고 느린 문제를 최적화할 때.

## 💡 아이디어 훅
- 로봇이 실패 로그를 보며 다음 실험을 고르는 acquisition function을 만들면 어떨까?
- LLM 프롬프트 최적화에서 '프롬프트 점수'를 Gaussian Process로 모델링할 수 있을까?
- 월드모델 학습에서 시뮬레이션과 실물 데이터를 multi-fidelity BO로 섞으면 비용이 얼마나 줄까?

---
*LLM 초안 — 직접 검토 후 `status: draft`를 지울 것.*
