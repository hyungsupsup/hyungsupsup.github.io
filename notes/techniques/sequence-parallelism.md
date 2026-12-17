---
title: "Sequence Parallelism"
date: 2026-12-18
tags: [technique, efficiency]
category: "효율화·적응"
status: draft
---

> 긴 문장을 여러 GPU에 쪽수 단위로 토막내어 나눠 맡기고, attention 계산할 때만 서로 필요한 부분을 주고받는 방식 — 두꺼운 책을 여러 명이 나눠 들고 읽는 것.

**대표 논문**: Reducing Activation Recomputation in Large Transformer Models (2022, Megatron-LM) / Sequence Parallelism: Long Sequence Training from System Perspective (2022) · **분류**: 효율화·적응

## 해결한 문제
컨텍스트가 길어지면(예: 10만 토큰) 한 GPU 메모리로는 중간 계산 결과(activation)가 너무 커서 터진다. 기존 Tensor Parallelism은 가중치 행렬은 쪼개지만 LayerNorm·dropout처럼 토큰별로 독립인 부분은 모든 GPU가 시퀀스 전체를 똑같이 들고 있어야 해서 메모리가 낭비됐다. Data Parallelism은 시퀀스 길이 자체를 줄여주지 못한다.

## 핵심 아이디어
비유하자면 '책을 쪽수로 나눠 들고, 서로 관련된 페이지만 물어보며 읽기'다. 실제로는 (1) 입력 시퀀스를 GPU 수만큼 토막내 각 GPU가 자기 토막만 들고, (2) LayerNorm·MLP·dropout 같은 토큰별 독립 연산은 자기 토막만으로 처리하고, (3) attention에서만 각 GPU가 자기 토막의 Q/K/V를 만들어 all-gather나 ring 방식으로 다른 GPU의 K/V를 받아 계산한 뒤, (4) 다시 자기 토막만 남기고 다음 층으로 넘긴다.

## 왜 작동하나
activation 메모리가 GPU 수에 비례해 줄어들어 훨씬 긴 시퀀스를 한 모델에 넣을 수 있다. 통신이 attention의 K/V 교환에서만 일어나서, 매 층마다 여러 번 all-reduce를 하는 tensor parallelism보다 통신 효율이 좋다. 결과적으로 긴 컨텍스트 학습·추론이 현실적인 비용으로 가능해진다.

## 트레이드오프
- 시퀀스가 길수록 GPU 간 통신량이 커져서, 노드 간 연결이 느리면 오히려 병목이 된다.
- attention 계산 자체는 각 GPU가 전체 K/V를 봐야 하므로 계산량은 줄지 않고 메모리·통신만 분산된다.
- causal mask(뒤 토큰을 못 보게 하는 마스크)를 토막 경계에서 정확히 처리해야 해서 구현 난이도가 높다.

## 계보
**이전**
- Tensor Parallelism (Megatron-LM)
- Data Parallelism
- Pipeline Parallelism

**이후**
- Ring Attention
- Context Parallelism (Megatron-LM)
- DeepSpeed Ulysses
- Zig-Zag Ring Attention

## 피지컬 AI에서의 쓰임
- VLA(로봇을 보고-생각하고-움직이는 모델)에서 긴 관측 히스토리·다중 카메라 프레임을 한 번에 넣을 때 시퀀스 차원을 GPU 여러 장에 분산.
- 월드모델이 긴 미래 롤아웃(수백 스텝)을 예측할 때 토큰 시퀀스를 쪼개 여러 GPU로 병렬 처리.
- 로봇 텔레옵 데이터처럼 긴 에피소드(수천 스텝)를 학습할 때 메모리 초과를 피하는 용도.

## 💡 아이디어 훅
- Ring Attention처럼 통신을 겹쳐서(overlap) 계산과 통신을 동시에 돌리면 로봇의 실시간 제어 루프에서도 쓸 수 있을까?
- 시퀀스 토막을 '시간 순서'가 아니라 '의미 있는 구간(예: 에피소드 단위)'으로 나누면 로봇 학습에 더 유리하지 않을까?
- VLA에서 시각 토큰과 언어 토큰을 서로 다른 GPU에 나눠 두고 attention에서만 섞는 '이종 시퀀스 병렬'이 가능할까?

---
*LLM 초안 — 직접 검토 후 `status: draft`를 지울 것.*
