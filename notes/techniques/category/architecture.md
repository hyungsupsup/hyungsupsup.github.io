---
title: "🧱 아키텍처 모듈"
date: 2026-12-30
tags: [technique-category]
---

<p class="tc-lead">모델을 조립하는 기본 블록과 조건 주입 방법.</p>
<div class="mh-section"><span>백본</span></div>
<div class="tc-grid"><a class="tc-card internal" href="/techniques/transformer"><h4>Transformer</h4><p>문장 속 모든 단어가 서로를 한 번에 훑어보며 '누가 누구랑 얼마나 관련 있나'를 점수로 매기는 방식으로, 순서대로 읽지 않고 통째로 병렬 처리하는 신경망 블록 (모든 학생이 서로 쪽지를 동시에 주고받는 교실 같은 것)</p><span class="tc-badge">초안</span></a><a class="tc-card internal" href="/techniques/vit"><h4>ViT</h4><p>이미지를 16x16 퍼즐 조각으로 잘라 '단어'처럼 한 줄로 늘어놓고, 문장 읽듯이 Transformer에 넣어 이해하는 이미지 인식 아키텍처</p><span class="tc-badge">초안</span></a><a class="tc-card internal" href="/techniques/dit"><h4>DiT</h4><p>이미지 생성 diffusion 모델의 뼈대인 U-Net을 ViT처럼 transformer로 갈아 끼운 것 — 이미지를 작은 퍼즐 조각(패치)으로 잘라 '단어'처럼 서로 대화시키는 방식</p><span class="tc-badge">초안</span></a><a class="tc-card internal" href="/techniques/u-net"><h4>U-Net</h4><p>U-Net은 이미지를 작게 줄였다가 다시 크게 늘리면서, 줄일 때 잃은 위치 정보를 옆으로 건너 연결해 픽셀 단위로 색칠하는 네트워크다.</p><span class="tc-badge">초안</span></a><a class="tc-card internal" href="/techniques/resnet"><h4>ResNet</h4><p>ResNet은 '원래 답을 그대로 복사해 주는 지름길'을 만들어, 깊은 신경망이 무엇을 더해야 하는지(잔차)만 배우게 하는 이미지 인식용 아키텍처 모듈이다.</p><span class="tc-badge">초안</span></a><a class="tc-card internal" href="/techniques/looped-transformer"><h4>Looped Transformer</h4><p>서로 다른 층을 깊게 쌓는 대신, 가중치를 공유하는 블록 하나를 여러 번 반복 통과시켜 파라미터는 그대로 두고 '생각하는 깊이'만 늘리는 transformer (같은 문제집을 여러 번 다시 풀며 답을 다듬는 것)</p><span class="tc-badge">초안</span></a><a class="tc-card internal" href="/techniques/graph-neural-network"><h4>Graph Neural Network</h4><p>Graph Neural Network(GNN)은 그래프(점과 선으로 된 관계망)에서 각 점이 이웃의 정보를 모아 자기 상태를 업데이트하는 신경망이다.</p><span class="tc-badge">초안</span></a><a class="tc-card internal" href="/techniques/vision-language-action-model"><h4>Vision-Language-Action Model (VLA)</h4><p>로봇의 눈(카메라)·귀(언어 지시)·손(행동)을 하나의 신경망에 묶어, '저 빨간 컵 집어줘' 같은 말을 곧바로 로봇 관절 명령으로 바꿔주는 통합 두뇌.</p><span class="tc-badge">초안</span></a></div>
<div class="mh-section"><span>조건 주입·연결</span></div>
<div class="tc-grid"><a class="tc-card internal" href="/techniques/film"><h4>FiLM</h4><p>FiLM(Feature-wise Linear Modulation)은 조건 정보를 채널별 볼륨과 음색 조절처럼 써서, 네트워크가 보는 특징을 살짝 늘리거나 줄이고 이동시키는 간단한 조절 모듈이다.</p><span class="tc-badge">초안</span></a><a class="tc-card internal" href="/techniques/perceiver"><h4>Perceiver</h4><p>Transformer(어텐션 기반 모델)가 큰 입력을 그대로 처리하느라 힘들 때, 작은 메모장(latent array, 학습 가능한 요약 슬롯)에 먼저 옮겨 담아 반복 정리하는 아키텍처</p><span class="tc-badge">초안</span></a><a class="tc-card internal" href="/techniques/q-former"><h4>Q-Former</h4><p>Q-Former(Querying Transformer)는 이미지 특징을 LLM이 바로 이해할 수 있는 고정 개수의 '요약 질문 카드'로 압축해주는 다리 모듈이다.</p><span class="tc-badge">초안</span></a><a class="tc-card internal" href="/techniques/retrieval-augmented-generation"><h4>Retrieval-Augmented Generation</h4><p>오픈북 시험처럼, 답하기 전에 관련 자료를 먼저 찾아 읽고 그걸 참고해 답을 쓰는 LLM 방식.</p><span class="tc-badge">초안</span></a></div>
<div class="mh-section"><span>정규화</span></div>
<div class="tc-grid"><a class="tc-card internal" href="/techniques/layer-normalization"><h4>Layer Normalization</h4><p>한 샘플(또는 한 토큰) 안의 특징 값들을 평균 0, 표준편차 1로 고르게 맞춰 주는 '자동 볼륨 노멀라이저'</p><span class="tc-badge">초안</span></a></div>
<div class="mh-section"><span>Convolution</span></div>
<div class="tc-grid"><a class="tc-card internal" href="/techniques/causal-convolution"><h4>Causal Convolution</h4><p>미래를 몰래 보지 않고 과거와 현재만 참고하는 1D 컨볼루션(입력 시퀀스에 작은 필터를 밀어 붙여 가중합을 계산하는 연산)입니다.</p><span class="tc-badge">초안</span></a></div>
<div class="mh-section"><span>디코더·헤드</span></div>
<div class="tc-grid"><a class="tc-card internal" href="/techniques/dpt-head"><h4>DPT Head</h4><p>ViT가 잘라낸 '패치 토큰 조각'들을 원래 위치의 2D 지도로 다시 펼쳐 끼워 맞추고, 여러 층의 조각을 겹쳐가며 픽셀마다 깊이·분할 값을 찍어내는 디코더 헤드.</p><span class="tc-badge">초안</span></a></div>

[[techniques/index|← 기법 사전 전체]]
