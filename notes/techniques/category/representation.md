---
title: "👁️ 표현학습"
date: 2026-12-23
tags: [technique-category]
---

<p class="tc-lead">라벨 없이 좋은 표현을 배우는 법. VLA의 비전 인코더가 여기서 나온다.</p>
<div class="mh-section"><span>Vision-Language</span></div>
<div class="tc-grid"><a class="tc-card internal" href="/techniques/clip"><h4>CLIP</h4><p>사진과 설명 문장을 같은 공간에 붙여 놓는 '그림-글자 짝짓기' 학습으로, 나중에 새 물체 이름만으로도 이미지를 알아보는 모델.</p><span class="tc-badge">초안</span></a><a class="tc-card internal" href="/techniques/siglip"><h4>SigLIP</h4><p>이미지와 글을 '짝이면 1, 아니면 0'으로 하나하나 채점하는 방식으로 CLIP을 더 가볍고 유연하게 만든 이미지-텍스트 대조 학습법 — 반 전체 등수 매기기 대신 짝별 O/X 퀴즈로 공부시키는 셈.</p><span class="tc-badge">초안</span></a></div>
<div class="mh-section"><span>Self-Supervised Vision</span></div>
<div class="tc-grid"><a class="tc-card internal" href="/techniques/dino"><h4>DINO</h4><p>라벨 없이 '선생님 모델'과 '학생 모델'이 서로의 답을 맞춰보며 이미지 특징을 배우는 자기증류 학습(모델이 자기 자신을 선생님으로 삼아 학습하는 방식)</p><span class="tc-badge">초안</span></a><a class="tc-card internal" href="/techniques/dinov2"><h4>DINOv2</h4><p>라벨 없이 사진 여러 장을 보고, 같은 사물을 다른 크기·다른 각도로 잘라보며 '이건 같은 물건이야'라고 스스로 맞추는 비전 표현학습</p><span class="tc-badge">초안</span></a><a class="tc-card internal" href="/techniques/mae"><h4>MAE</h4><p>이미지의 일부 조각을 가리고 남은 조각으로 가려진 부분을 복원하게 해, 모델이 '무엇이 무엇인지'와 '공간이 어떻게 이어지는지'를 스스로 배우게 하는 방법</p><span class="tc-badge">초안</span></a><a class="tc-card internal" href="/techniques/contrastive-learning"><h4>Contrastive Learning (SimCLR)</h4><p>같은 사진의 여러 변형은 '친구', 다른 사진은 '남'으로 만들어 비슷한 표현끼리 붙이는 자기지도 학습</p><span class="tc-badge">초안</span></a></div>
<div class="mh-section"><span>Predictive</span></div>
<div class="tc-grid"><a class="tc-card internal" href="/techniques/jepa"><h4>JEPA</h4><p>사진의 모든 픽셀을 그대로 베끼는 대신 '장면의 의미'만 요약해서 예측하는 자기지도 학습 틀 — 눈 감고 그림 그리기가 아니라 눈 감고 '분위기' 맞히기.</p><span class="tc-badge">초안</span></a><a class="tc-card internal" href="/techniques/w2v-bert-2-0"><h4>W2V-BERT 2.0</h4><p>라벨 없는 엄청난 양의 음성 데이터를 '빈칸 채우기 퀴즈'로 스스로 학습해서, 음성의 의미·발음·화자를 두루 이해하는 만능 음성 인코더 (음성판 BERT)</p><span class="tc-badge">초안</span></a></div>
<div class="mh-section"><span>Dimensionality Reduction</span></div>
<div class="tc-grid"><a class="tc-card internal" href="/techniques/principal-component-analysis"><h4>Principal Component Analysis</h4><p>데이터에서 가장 크게 움직이는 방향 몇 개만 골라 뽑아, 복잡한 정보를 간단히 요약하는 '차원 압축기'</p><span class="tc-badge">초안</span></a><a class="tc-card internal" href="/techniques/partial-least-squares"><h4>Partial Least Squares</h4><p>입력 데이터와 목표값이 서로 가장 잘 설명하는 '공통 언어'를 찾아 차원을 줄이는 지도 학습형 압축 기법</p><span class="tc-badge">초안</span></a><a class="tc-card internal" href="/techniques/singular-value-decomposition"><h4>Singular Value Decomposition (SVD)</h4><p>SVD(행렬을 중요한 축과 강도로 분해하는 방법)는 데이터를 '주요 축, 축별 강도, 나머지 방향'으로 쪼개 핵심 패턴만 남기는 선형 압축·분해법</p><span class="tc-badge">초안</span></a></div>
<div class="mh-section"><span>3D Representation</span></div>
<div class="tc-grid"><a class="tc-card internal" href="/techniques/3d-gaussian-splatting"><h4>3D Gaussian Splatting</h4><p>수천만 개의 작은 반투명 색구름을 3D 공간에 뿌려 놓고, 카메라 방향에 따라 겹쳐서 그림을 그리는 3D 장면 표현</p><span class="tc-badge">초안</span></a><a class="tc-card internal" href="/techniques/mano"><h4>MANO</h4><p>MANO는 사람의 손을 몇 개의 숫자 조합으로 바꾸는 '손의 표준 틀'로, 손가락을 구부리고 손 모양을 늘리는 것처럼 3D 손 메시를 빠르게 만들 수 있게 해준다.</p><span class="tc-badge">초안</span></a><a class="tc-card internal" href="/techniques/structure-from-motion"><h4>Structure-from-Motion</h4><p>같은 장면을 여러 각도에서 찍은 사진 더미만 있으면, '각 사진을 어디서 찍었는지'와 '장면의 3D 점들이 어디 있는지'를 동시에 거꾸로 풀어내는 기법 — 사진 더미를 3D 지도로 되감는 역추적 마법.</p><span class="tc-badge">초안</span></a></div>

[[techniques/index|← 기법 사전 전체]]
