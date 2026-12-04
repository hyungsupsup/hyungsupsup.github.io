---
title: "RLHF"
date: 2026-12-05
tags: [technique, training]
category: "학습 기법"
status: draft
---

> 사람이 '이 답이 더 좋아'라고 순위를 매기면, AI가 그 취향을 점수처럼 배워 더 좋은 답을 고르게 하는 학습법

**대표 논문**: Training language models to follow instructions with human feedback (2022) · **분류**: 학습 기법

## 해결한 문제
기존 언어 모델은 다음 단어를 맞추는 데만 강해서, 사람이 원하는 톤·안전성·도움을 주는 정도를 직접 점수로 만들기 어려웠다. 지도 학습으로 좋은 예시를 보여줘도 '왜 더 좋은지'를 세밀하게 배우기 부족했다.

## 핵심 아이디어
마치 선생님이 학생 답안을 여러 개 놓고 '더 좋은 답'에 표를 주는 것과 같다. 먼저 사람이 선호하는 답변으로 모델을 학습하고(SFT, Supervised Fine-Tuning), 사람이 비교한 결과를 점수화하는 보상 모델(reward model, 선호도를 점수로 매기는 모델)을 만든다. 그다음 모델이 답변을 생성할 때마다 보상 모델이 점수를 주고, 강화 학습(PPO, Proximal Policy Optimization)으로 높은 점수를 받는 방향으로 답을 고쳐가되 원래 모델에서 너무 멀어지지 않게 제한한다.

## 왜 작동하나
사람이 직접 '이게 더 낫다'고 말해주는 신호를 점수로 바꾸면, 정답이 하나인 문제뿐 아니라 어조·유용성·안전성 같은 미묘한 선호도 배울 수 있다. 보상 모델이 중간 평가자 역할을 해서, 사람이 모든 답변을 일일이 고치지 않아도 모델이 계속 개선될 수 있다.

## 트레이드오프
- 사람이 선호도를 라벨링하는 비용과 시간이 크고, 라벨 품질에 결과가 크게 흔들린다.
- 보상 모델이 좋아하는 말투나 형식만 과하게 배우는 보상 해킹(reward hacking, 점수만 올리고 실제 품질은 안 좋아지는 현상)이 생길 수 있다.
- 안전성이나 정직성 같은 가치도 '평균적 선호'로만 배우면 특정 사용자나 문화에 치우칠 수 있다.

## 계보
**이전**
- [[techniques/supervised-fine-tuning|Supervised Fine-Tuning (SFT)]]
- Reinforcement Learning from Human Preferences
- Reward Modeling

**이후**
- Direct Preference Optimization (DPO)
- RLAIF
- Constitutional AI
- [[techniques/group-relative-policy-optimization|Group Relative Policy Optimization (GRPO)]]

## 피지컬 AI에서의 쓰임
- 로봇이 여러 동작 후보를 만들 때 사람이 '더 자연스럽고 안전한 동작'을 고르면, 보상 모델이 그 취향을 배워 로봇 정책(policy, 행동을 고르는 규칙)을 개선한다.
- VLA(Vision-Language-Action, 보고·말하고·움직이는 로봇 모델)가 명령을 수행할 때, 사람이 선호하는 말투나 안전 행동으로 답변/동작을 고르게 튜닝한다.
- 이미지 생성 모델에서 사람이 '더 좋은 그림'을 고르면, 그 선호를 보상 신호로 삼아 디퓨전 모델의 결과 품질과 안전성을 맞춘다.

## 💡 아이디어 훅
- 로봇이 실패한 영상을 사람이 '이 실패가 덜 위험하다'고 비교하면, RLHF처럼 보상 모델을 만들 수 있을까?
- LLM 에이전트가 도구 사용 순서를 여러 개 생성할 때, 사람이 최종 결과만 선호하면 중간 단계를 어떻게 보상할 수 있을까?
- DPO처럼 보상 모델 없이 선호 데이터로 바로 학습하면, 로보틱스의 물리적 안전 제약도 함께 배울 수 있을까?

---
*LLM 초안 — 직접 검토 후 `status: draft`를 지울 것.*
