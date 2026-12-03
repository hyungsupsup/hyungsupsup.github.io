---
title: "Q-Former"
date: 2026-12-04
tags: [technique, architecture]
category: "아키텍처 모듈"
status: draft
---

> Q-Former(Querying Transformer)는 이미지 특징을 LLM이 바로 이해할 수 있는 고정 개수의 '요약 질문 카드'로 압축해주는 다리 모듈이다.

**대표 논문**: BLIP-2: Bootstrapping Language-Image Pre-training with Frozen Image Encoders and Large Language Models (2023) · **분류**: 아키텍처 모듈

## 해결한 문제
이미지 인코더와 LLM을 붙이려면 시각 특징이 너무 많거나 두 모델을 함께 학습해야 해서 데이터와 계산이 크게 든다. 또한 LLM은 텍스트 토큰에 맞춰져 있어 이미지 특징을 그대로 넣으면 비싸고 불안정하다.

## 핵심 아이디어
마치 여러 명의 기자가 사진 한 장을 보고 '무엇이 있나'를 질문하는 것처럼, 학습 가능한 query(질문 벡터)들이 이미지 특징과 cross-attention(질문과 이미지 특징을 연결하는 주의 메커니즘)을 한다. query들은 서로 self-attention으로 정보를 조율하고, 최종적으로 고정 개수의 요약 토큰을 만든다. 이 토큰을 LLM의 입력으로 보내면 LLM은 이미지를 텍스트처럼 읽을 수 있다.

## 왜 작동하나
고정 개수의 query로 시각 정보를 압축하면 LLM이 처리하는 토큰 수를 줄여 계산량을 낮출 수 있다. 또한 이미지 인코더와 LLM을 얼려두고 Q-Former만 학습하면 두 큰 모델을 다시 학습하지 않아도 되므로 데이터와 계산 부담이 줄어든다.

## 트레이드오프
- query 개수가 적으면 작은 글씨나 세밀한 공간 정보는 사라질 수 있다.
- cross-attention 구조가 단순 선형 투영보다 학습과 추론이 더 복잡할 수 있다.
- 이미지 인코더와 LLM의 표현 공간이 너무 다르면 Q-Former만으로는 정렬이 어려울 수 있다.

## 계보
**이전**
- BLIP
- [[techniques/perceiver|Perceiver]]
- Perceiver IO
- Flamingo

**이후**
- InstructBLIP
- MiniGPT-4
- BLIP-2 파생 VLM

## 피지컬 AI에서의 쓰임
- 로봇이 여러 카메라 영상을 Q-Former로 요약해 LLM/VLA에 입력하고 '문 앞에 있는 빨간 컵을 잡아' 같은 지시를 이해하는 데 쓸 수 있다.
- 월드모델에서 과거 프레임과 현재 관측을 고정된 query로 압축해 LLM이 다음 행동을 예측하는 조건으로 넣을 수 있다.
- 드론이나 자율주행에서 고해상도 영상 특징을 VLA가 처리하기 좋은 작은 토큰으로 줄여 지연 시간을 낮출 수 있다.

## 💡 아이디어 훅
- Q-Former의 query를 '관심 대상'별로 고정하면 로봇이 특정 물체만 추적하는 모듈로 쓸 수 있을까?
- query 개수를 동적으로 조절해 중요한 장면에서는 더 많은 요약 토큰을 쓰면 성능과 속도를 더 잘 균형 잡을 수 있을까?
- Q-Former를 텍스트 요약에도 적용해 긴 문서에서 LLM이 읽을 핵심 질문 카드를 만들 수 있을까?

---
*LLM 초안 — 직접 검토 후 `status: draft`를 지울 것.*
