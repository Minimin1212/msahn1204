---
title: "Self-Attention"
aliases: [intra-attention, 셀프 어텐션, 자기 어텐션]
type: concept
category: architecture
first_introduced: "[[attention-is-all-you-need]]"
status: complete
created: 2026-12-23
tags:
  - type/concept
  - domain/nlp
  - status/complete
---

# Self-Attention

> [!abstract] In One Sentence
> 한 문장 안의 모든 위치가 같은 문장의 모든 위치를 직접 훑어보고, 필요한 만큼 가중해서 자기 표현을 다시 쓰는 연산이다.

> [!note] 출처 표기
> 셀프 어텐션은 이 논문이 처음 만든 것이 아니다. 논문 2절은 독해, 추상적 요약, 함의 관계 판단 등에서 이미 쓰였다고 인용한다. 이 항목의 "처음 소개한 논문"은 이 위키 안에서 처음 다룬 논문이라는 뜻이다.

---

## Intuition First

"The animal didn't cross the street because it was too tired"라는 문장에서 "it"이 무엇인지 알려면 "animal"을 봐야 한다. 순환 모델은 단어를 왼쪽부터 한 칸씩 읽으며 기억을 은닉 상태 하나에 눌러 담기 때문에, 멀리 떨어진 "animal"의 정보가 "it"에 닿으려면 여러 단계를 거쳐야 한다.

셀프 어텐션은 이 거리를 없앤다. "it"의 자리에서 문장의 모든 단어를 한 번에 보고, "animal"에는 큰 가중치를, 나머지에는 작은 가중치를 준다. 가중치로 섞은 결과가 "it"의 새로운 표현이 된다. 거리가 가까운지 먼지는 아무 상관이 없다.

"자기(self)"라는 이름은 질의, 키, 값이 모두 같은 문장에서 나온다는 뜻이다. 번역의 인코더-디코더 어텐션은 질의는 디코더에서, 키와 값은 인코더에서 오지만, 셀프 어텐션은 셋 다 같은 층의 출력에서 온다.

## The Formal Version

> $$\text{SelfAttn}(X)=\text{softmax}\!\left(\frac{(XW^Q)(XW^K)^T}{\sqrt{d_k}}\right)XW^V$$

- $X$: 문장의 모든 위치 표현을 쌓은 행렬 ($n\times d_{model}$)
- $W^Q, W^K, W^V$: 같은 $X$를 질의, 키, 값으로 바꾸는 학습된 행렬
- 계산 세부는 [[scaled-dot-product-attention]] 참고

논문 표 1의 비교: 층 하나의 계산량 $O(n^2\cdot d)$, 순차 연산 $O(1)$, 두 위치 사이 최대 경로 $O(1)$. 순환은 $O(n\cdot d^2)$, $O(n)$, $O(n)$이다.

## Worked Example (층 하나가 하는 일)

"I love you" 세 단어가 각각 벡터 $x_1,x_2,x_3$로 표현되어 있다고 하자. 셀프 어텐션 한 층은 세 가지를 한 번에 계산한다.

1. 각 단어를 질의, 키, 값으로 바꾼다 ($x_i W^Q,\ x_i W^K,\ x_i W^V$).
2. 단어 $i$의 질의와 모든 단어 $j$의 키를 비교해 $3\times3$ 점수표를 만든다. $(i,j)$ 칸은 "$i$가 $j$를 얼마나 참고할까"다.
3. 각 행에 softmax를 해서 합이 1인 가중치로 만들고, 그 가중치로 값들을 섞어서 $z_1,z_2,z_3$을 얻는다.

결과 $z_i$는 단어 $i$의 새 표현이고, 입력과 같은 개수와 같은 차원이다. 그래서 층을 그대로 쌓을 수 있다. 점수표가 $n\times n$이라는 점이 $O(n^2\cdot d)$ 비용의 출처다.

## How to Think About It (Mental Model)

회의실에서 모든 참석자가 동시에 "지금 내 발언에 가장 관련 있는 사람이 누구지?"라고 둘러보고, 관련 있는 사람의 말을 더 많이 반영해 자기 의견을 고쳐 쓴다고 생각해 보자. 이 과정이 한 번에 모두에게 일어난다. 이것이 한 층이다. 층을 쌓으면 이 둘러보기가 여러 번 반복된다.

## Common Misconceptions

> [!danger] Watch Out
> - **"셀프 어텐션만 있으면 순서를 안다."** 아니다. 위치를 서로 바꿔도 결과가 단어별로 똑같이 바뀔 뿐이다. 순서 정보는 [[positional-encoding]]으로 따로 넣어야 한다.
> - **"계산이 항상 더 싸다."** 층당 비용은 $O(n^2 d)$라서 문장 길이 $n$이 표현 차원 $d$보다 작을 때만 순환($O(n d^2)$)보다 싸다고 논문이 말한다.
> - **"어텐션 가중치 = 모델의 설명."** 논문은 어텐션이 문법적 구조와 비슷한 행동을 보이는 사례가 있다고만 말한다. 인과적 설명이라고는 주장하지 않는다.

## Variants and Extensions

- 제한된 셀프 어텐션: 각 위치가 이웃 $r$개만 본다. 경로가 $O(n/r)$이 되는 대신 긴 입력에서 싸진다. 논문이 향후 과제로 남겼다.
- 디코더의 마스크 셀프 어텐션: 미래 위치를 못 보게 막는다 ([[encoder-decoder-architecture]]).
- [[multi-head-attention]]: 한 번이 아니라 여러 부분공간에서 병렬로 수행.

## When to Use It (and When Not To)

> [!tip] Practical Guidance
> - **Works well when**: 먼 위치 사이의 의존 관계가 중요하고, 병렬 계산을 활용할 수 있을 때.
> - **Breaks down when**: 입력이 아주 길어서 $n^2$이 부담일 때.
> - **Prefer X instead when**: 순서가 본질이고 입력이 짧다면 순환이나 합성곱도 여전히 후보다 (논문 밖의 일반론이며, 이 논문은 그 비교를 번역과 구문 분석에서만 했다).

---

## Papers

| Paper | How it's used |
|-------|--------------|
| [[attention-is-all-you-need]] | 순환과 합성곱을 대체하는 유일한 시퀀스 처리 층으로 사용 |
