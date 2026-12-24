---
title: "🦾 로봇 특화"
date: 2026-12-25
tags: [technique-category]
---

<p class="tc-lead">로봇 정책·데이터·시뮬레이션에서 자주 쓰이는 기법.</p>
<div class="mh-section"><span>Action 표현</span></div>
<div class="tc-grid"><a class="tc-card internal" href="/techniques/action-chunking"><h4>Action Chunking</h4><p>로봇에게 '한 걸음씩' 명령하는 대신 '앞으로 몇 초치 동작 묶음(청크)'을 한 번에 내려주는 기법 — 계단을 한 칸씩 오르지 않고 여러 칸을 미리 내다보며 오르는 것.</p><span class="tc-badge">초안</span></a><a class="tc-card internal" href="/techniques/diffusion-policy"><h4>Diffusion Policy</h4><p>로봇의 다음 동작을 한 번에 정답처럼 맞추는 대신, 잡음에서 그림을 그려내듯 여러 단계로 다듬어 만드는 정책 학습법</p><span class="tc-badge">초안</span></a><a class="tc-card internal" href="/techniques/action-tokenization"><h4>Action Tokenization (FAST)</h4><p>로봇의 길고 자잘한 행동 궤적을 'MP3 압축하듯' 주파수로 눌러 담아, 몇 개의 토큰으로 줄여버리는 행동 토크나이저</p><span class="tc-badge">초안</span></a></div>
<div class="mh-section"><span>데이터</span></div>
<div class="tc-grid"><a class="tc-card internal" href="/techniques/teleoperation-data-collection"><h4>Teleoperation Data Collection</h4><p>사람이 로봇을 원격 조종하며 '이렇게 해'라고 시연하고, 그 조작 기록을 학습 데이터로 쌓는 방법</p><span class="tc-badge">초안</span></a><a class="tc-card internal" href="/techniques/co-training"><h4>Co-training</h4><p>두 개의 관점(예: 시뮬레이션과 실물, 카메라와 관절 센서)을 따로 가르친 뒤, 라벨 없는 데이터에서 확신하는 답을 서로에게 붙여주며 함께 실력을 올리는 학습법</p><span class="tc-badge">초안</span></a></div>
<div class="mh-section"><span>Sim2Real·월드모델</span></div>
<div class="tc-grid"><a class="tc-card internal" href="/techniques/domain-randomization"><h4>Domain Randomization</h4><p>시뮬레이터를 일부러 마구잡이로 흔들어 놓고 학습시켜서, 진짜 세상이 와도 '또 하나의 변형판'처럼 느껴지게 만드는 sim-to-real(시뮬레이션→실제 전이) 요령</p><span class="tc-badge">초안</span></a><a class="tc-card internal" href="/techniques/world-model"><h4>World Model (Dreamer)</h4><p>로봇이 머릿속에 '세상의 축소판 시뮬레이터'를 만들어 두고, 그 안에서 상상으로 수없이 연습한 뒤 실제 행동을 결정하는 기법 (체스 두기 전에 머릿속으로 몇 수 앞을 그려보는 것)</p><span class="tc-badge">초안</span></a></div>
<div class="mh-section"><span>State Estimation</span></div>
<div class="tc-grid"><a class="tc-card internal" href="/techniques/kalman-filter"><h4>Kalman Filter</h4><p>Kalman Filter는 '예측한 위치'와 '센서로 본 위치'를 불확실성에 따라 적절히 섞어 현재 상태를 추정하는 필터다.</p><span class="tc-badge">초안</span></a><a class="tc-card internal" href="/techniques/bundle-adjustment"><h4>Bundle Adjustment</h4><p>여러 장의 사진(또는 여러 센서 관측)에서 '카메라 위치'와 '3D 점 위치'를 따로따로 믿지 않고, 둘을 동시에 조금씩 흔들어 보면서 모든 점이 모든 사진에 가장 잘 겹쳐 보이는 배치를 찾아내는 마지막 정리 작업</p><span class="tc-badge">초안</span></a></div>

[[techniques/index|← 기법 사전 전체]]
