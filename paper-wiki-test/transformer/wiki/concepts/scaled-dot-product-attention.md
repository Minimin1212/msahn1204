---
title: "Scaled Dot-Product Attention"
aliases: [scaled dot-product, 스케일드 닷프로덕트 어텐션]
type: concept
category: method
first_introduced: "[[attention-is-all-you-need]]"
status: complete
created: 2026-12-23
tags:
  - type/concept
  - domain/nlp
  - status/complete
---

# Scaled Dot-Product Attention

> [!abstract] In One Sentence
> 질의와 모든 키의 내적을 $\sqrt{d_k}$로 나눠 softmax로 가중치를 만들고, 그 가중치로 값들의 합을 구하는 어텐션이다.

---

## Intuition First

도서관 검색을 떠올리자. 질의(query)는 "내가 찾는 주제", 각 책의 키(key)는 "이 책이 다루는 주제 태그", 값(value)은 "책의 실제 내용"이다. 질의와 키가 비슷할수록 점수가 높고, 점수를 확률처럼 바꿔서 그 비율대로 책 내용을 섞은 것이 답이다. 한 권만 고르는 것이 아니라 여러 권을 비율로 섞는다는 점이 중요하다. 그래서 전체가 미분 가능하고 학습이 된다.

점수는 질의와 키의 내적이다. 두 벡터가 같은 방향이면 크고, 직각이면 0에 가깝다. 이 방식이 빠른 이유는 모든 질의와 모든 키의 점수를 행렬 곱 하나로 한꺼번에 구할 수 있기 때문이다.

## The Formal Version

> $$\text{Attention}(Q,K,V)=\text{softmax}\!\left(\frac{QK^{T}}{\sqrt{d_k}}\right)V$$

- $Q$: $n_q\times d_k$ 질의 행렬. 질의가 한 줄씩
- $K$: $n_k\times d_k$ 키 행렬
- $V$: $n_k\times d_v$ 값 행렬
- $QK^T$: $n_q\times n_k$ 점수 행렬. $(i,j)$ 항목은 $i$번째 질의와 $j$번째 키의 내적
- softmax: 각 행을 합이 1인 가중치로 바꾼다
- $\sqrt{d_k}$: 점수가 너무 커지는 것을 막는 나눗수

**왜 $\sqrt{d_k}$로 나누나.** 논문의 각주 설명이다. 질의와 키의 각 성분이 평균 0, 분산 1인 독립 확률변수라면, 내적 $q\cdot k=\sum_{i=1}^{d_k}q_ik_i$의 평균은 0이고 분산은 $d_k$다. 차원이 클수록 내적의 크기가 커지고, 큰 값이 softmax에 들어가면 한 곳에만 거의 1이고 나머지는 거의 0인 상태가 되어 기울기가 아주 작아진다. $\sqrt{d_k}$로 나누면 분산이 다시 1이 된다.

## Worked Example (손으로 따라가 보기)

차원 $d_k=4$인 질의 하나와 키 세 개, 값 세 개(차원 2)가 있다고 하자.

- 질의 $q=[1,0,1,0]$
- 키 $k_1=[1,0,1,0],\ k_2=[0,1,0,1],\ k_3=[1,1,0,0]$
- 값 $v_1=[1,0],\ v_2=[0,1],\ v_3=[1,1]$

내적은 $q\cdot k_1=2,\ q\cdot k_2=0,\ q\cdot k_3=1$이다. $\sqrt{d_k}=2$로 나누면 $1,\ 0,\ 0.5$. softmax를 취하면 가중치는 약 $[0.506,\ 0.186,\ 0.307]$이고, 출력은 $0.506\,v_1+0.186\,v_2+0.307\,v_3\approx[0.814,\ 0.494]$다.

스케일링을 하지 않았다면 점수 $2,0,1$이 그대로 softmax에 들어가 가중치가 $[0.665,\ 0.090,\ 0.245]$로 더 뾰족해진다. 차원이 4일 때는 차이가 작지만, 차원이 커질수록 내적의 분산이 $d_k$에 비례해 커진다. 직접 시뮬레이션하면 성분이 독립 표준정규일 때 내적의 분산이 $d_k=4,\,64,\,512$에서 각각 약 4, 64, 516이고, $\sqrt{d_k}$로 나눈 뒤에는 모두 약 1이다 (논문의 각주 4와 같은 결과).

## How to Think About It (Mental Model)

softmax의 입력은 "온도 조절 손잡이"가 달린 선택기라고 생각하면 된다. 점수가 커지면 날카롭게 한 곳만 고르고, 작으면 고르게 섞는다. 스케일링은 차원 수와 상관없이 손잡이를 중간쯤에 맞춰 두는 일이다.

## Common Misconceptions

> [!danger] Watch Out
> - **"스케일링이 성능을 올린다는 실험이 있다."** 이 논문에는 없다. 논문은 additive 어텐션이 큰 $d_k$에서 스케일 없는 내적보다 낫다는 선행 연구를 인용하고, 큰 내적이 softmax를 포화시킨다고 "의심한다"고 쓴다. 표 3에 스케일링 유무를 비교한 행은 없다.
> - **"내적 어텐션이 additive보다 표현력이 좋다."** 논문은 이론적 복잡도는 비슷하고, 내적 쪽이 최적화된 행렬 곱 코드로 구현돼서 실제로 훨씬 빠르고 메모리를 덜 쓴다는 점을 이유로 든다. 표현력 비교가 아니다.
> - **마스크는 별개의 기능이 아니다.** 디코더에서는 허용되지 않는 연결의 점수를 softmax 직전에 $-\infty$로 바꿔 넣는다 ([[encoder-decoder-architecture]]).

## Variants and Extensions

- additive 어텐션 (Bahdanau 등): 점수를 은닉층이 하나인 작은 신경망으로 계산
- [[multi-head-attention]]: 이 계산을 서로 다른 투영으로 $h$번 병렬로 수행
- 제한된 어텐션: 이웃 일부만 보도록 점수 행렬을 희소하게 만드는 방향 (논문의 향후 과제)

## When to Use It (and When Not To)

> [!tip] Practical Guidance
> - **Works well when**: 행렬 곱이 빠른 하드웨어(GPU)에서 많은 위치를 한꺼번에 처리할 때.
> - **Breaks down when**: 점수 행렬이 $n\times n$이라서 $n$이 크면 메모리와 계산이 제곱으로 는다.
> - **Prefer X instead when**: 이 논문 안에서는 선택지로 additive 어텐션이 언급될 뿐 직접 비교 실험은 없다.

---

## Papers

| Paper | How it's used |
|-------|--------------|
| [[attention-is-all-you-need]] | 모든 어텐션 층의 기본 계산으로 도입 |
