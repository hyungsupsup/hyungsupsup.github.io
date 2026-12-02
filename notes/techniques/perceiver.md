---
title: "Perceiver"
date: 2026-12-03
tags: [technique, architecture]
category: "아키텍처 모듈"
status: draft
---

> Transformer(어텐션 기반 모델)가 큰 입력을 그대로 처리하느라 힘들 때, 작은 메모장(latent array, 학습 가능한 요약 슬롯)에 먼저 옮겨 담아 반복 정리하는 아키텍처

**대표 논문**: Perceiver: General Perception with Iterative Attention (2021) · **분류**: 아키텍처 모듈

## 해결한 문제
기존 Transformer는 입력 토큰이 많아지면 어텐션 계산이 급격히 느려져 영상, 3D 포인트 클라우드, 오디오 같은 고차원 센서 데이터를 다루기 비쌌다. 또한 입력 크기와 출력 형태가 고정된 경우가 많아 다양한 모달리티를 한 모델로 처리하기 어려웠다.

## 핵심 아이디어
비유하자면 사서가 두꺼운 책 여러 권을 한 번에 읽지 않고, 작은 메모장에 핵심만 옮겨 적은 뒤 메모장끼리 정리하고 다시 책을 참조하는 방식이다. Perceiver는 먼저 latent array(작은 메모 슬롯)를 만들고, cross-attention(메모가 입력을 참조하는 어텐션)으로 입력 정보를 요약한다. 그다음 self-attention(메모끼리 서로 정리하는 어텐션)으로 메모를 반복 개선하고, 필요하면 다시 입력을 참조한다. 마지막에는 task-specific output head(작업용 출력부)가 메모를 행동, 분류, 생성 같은 결과로 바꾼다.

## 왜 작동하나
무거운 어텐션 계산의 대부분을 고정 크기의 latent array에서 수행하므로 입력 길이가 길어져도 계산량이 크게 늘지 않는다. 반복적인 cross-attention과 self-attention으로 원본의 세부를 완전히 버리지 않고도 압축된 표현을 다듬을 수 있다.

## 트레이드오프
- 레이어와 반복 횟수를 늘리면 메모리 압축 이점이 줄고 학습이 느려질 수 있다.
- latent array가 너무 작으면 중요한 세부 정보가 손실되어 정밀한 제어나 세밀한 인식에 불리할 수 있다.
- CNN이나 Vision Transformer처럼 특정 데이터에 맞춘 모델보다 이미지 분류 같은 단순 작업에서 항상 빠르거나 정확하지는 않다.

## 계보
**이전**
- [[techniques/transformer|Transformer]]
- Set Transformer
- attention pooling
- latent variable models

**이후**
- Perceiver IO
- Perceiver AR
- Flamingo
- Perceiver-based multimodal models

## 피지컬 AI에서의 쓰임
- 카메라, LiDAR, IMU, 오디오 같은 여러 센서 데이터를 하나의 latent array로 합쳐 로봇이 주변을 이해하는 데 쓸 수 있다.
- VLA(Vision-Language-Action) 모델에서 긴 영상과 언어 지시를 요약해 다음 동작을 예측하는 중간 표현으로 사용할 수 있다.
- 월드모델(world model)에서 과거 관측을 압축해 미래 상태를 예측하는 latent state로 쓸 수 있다.

## 💡 아이디어 훅
- Perceiver의 latent array를 LLM의 KV cache(이전에 읽은 단어들의 핵심 정보를 저장하는 메모리)처럼 긴 대화 압축에 쓰면 어떨까?
- 로봇의 고차원 센서 입력을 Perceiver로 요약한 뒤 diffusion policy(노이즈에서 행동을 생성하는 정책)에 넣으면 더 안정적일까?
- Perceiver IO처럼 입력과 출력 크기를 자유롭게 바꾸는 구조를 VLA의 언어 지시와 로봇 관절 명령 사이에 적용할 수 있을까?

---
*LLM 초안 — 직접 검토 후 `status: draft`를 지울 것.*
