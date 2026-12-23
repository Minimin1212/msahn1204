---
title: "Multi-Head Attention"
aliases: [MHA, 멀티헤드 어텐션]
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

# Multi-Head Attention

> [!abstract] In One Sentence
> 어텐션을 한 번 하는 대신, 입력을 서로 다른 방식으로 $h$번 투영해서 각각 어텐션을 한 뒤 결과를 이어 붙여 다시 섞는 층이다.

---

## Intuition First

한 문장을 읽을 때 우리는 동시에 여러 가지를 본다. 동사의 주어가 누구인지, 대명사가 무엇을 가리키는지, 바로 옆 단어와 어떻게 이어지는지. 어텐션이 한 번뿐이면 이 모든 관계를 하나의 가중치 분포로 뭉뚱그려야 한다. 논문은 이를 "단일 헤드에서는 평균(averaging)이 이것을 방해한다"고 표현한다. 가중 평균 하나로는 서로 다른 종류의 관계를 동시에 표현하기 어렵다는 뜻이다.

멀티헤드는 같은 문장을 여러 사람이 각자의 안경(투영)으로 읽고 메모를 합치는 것과 같다. 안경마다 학습으로 서로 다른 것을 보게 된다. 논문은 "서로 다른 표현 부분공간의 정보에 서로 다른 위치에서 동시에 주목할 수 있다"고 쓴다.

## The Formal Version

> $$\text{MultiHead}(Q,K,V)=\text{Concat}(\text{head}_1,\dots,\text{head}_h)\,W^{O},\quad \text{head}_i=\text{Attention}(QW_i^Q,\ KW_i^K,\ VW_i^V)$$

- $W_i^Q,W_i^K\in\mathbb{R}^{d_{model}\times d_k}$, $W_i^V\in\mathbb{R}^{d_{model}\times d_v}$: 헤드 $i$의 투영 행렬. 헤드마다 따로 학습된다
- $h=8$: 헤드 개수. $d_k=d_v=d_{model}/h=64$
- $W^O\in\mathbb{R}^{hd_v\times d_{model}}$: 이어 붙인 결과를 원래 차원으로 되돌리는 행렬

**비용이 늘지 않는 이유.** 헤드 하나의 차원을 $512/8=64$로 줄였기 때문에 전체 계산량은 단일 헤드(차원 512)와 비슷하다. 파라미터도 질의, 키, 값, 출력 투영이 각각 $512\times512$에 해당하는 크기라서 어텐션 하위 층 전체가 $4\times512^2=1{,}048{,}576$개다 (직접 계산한 값이며 논문이 명시한 수치는 아니다).

## Worked Example (논문 표 3 행 A)

기본 모델(헤드 8개, $d_k=64$)의 개발셋 BLEU가 25.8이다. 계산량을 일정하게 유지하면서 헤드 수만 바꾸면:

| 헤드 수 $h$ | $d_k=d_v$ | BLEU (dev) |
|---|---|---|
| 1 | 512 | 24.9 |
| 4 | 128 | 25.5 |
| 8 (base) | 64 | 25.8 |
| 16 | 32 | 25.8 |
| 32 | 16 | 25.4 |

헤드를 1개에서 8개로 늘리면 0.9 BLEU 오르고, 32개로 가면 오히려 내려간다. 논문은 "너무 많은 헤드에서도 품질이 떨어진다"고만 말하고 이유를 설명하지는 않는다. 헤드가 많아질수록 헤드당 $d_k$가 작아지는 것이 관련이 있어 보인다. 표 3 행 B에서 $d_k$만 줄여도(16 → 25.1, 32 → 25.4) 품질이 떨어지기 때문이다. 이것은 제 해석이다.

## How to Think About It (Mental Model)

"한 개의 큰 스포트라이트" 대신 "작은 손전등 여덟 개"를 켠다고 생각하자. 손전등마다 비추는 곳이 다를 수 있고, 마지막에 $W^O$가 여덟 개의 빛을 하나로 합친다. 손전등이 지나치게 많고 작으면 각각이 너무 어두워진다.

## Common Misconceptions

> [!danger] Watch Out
> - **"헤드마다 역할이 다르게 설계돼 있다."** 아니다. 헤드는 구조가 모두 같고 초기화와 학습 과정에서 달라질 뿐이다. 논문은 개별 헤드가 서로 다른 과제를 학습하는 것처럼 보인다고 부록에서 시각화하지만, 본문 설명은 관찰이다.
> - **"헤드를 늘리면 계산이 $h$배가 된다."** 헤드당 차원을 $1/h$로 줄이므로 총 비용은 비슷하다.
> - **"헤드는 많을수록 좋다."** 표 3에서 32개는 8~16개보다 낮다.

## Variants and Extensions

이 위키 안에서는 아직 변형 논문이 없다. 논문 안에서는 같은 멀티헤드가 세 곳에 쓰인다: 인코더-디코더 어텐션, 인코더 셀프 어텐션, 디코더 마스크 셀프 어텐션 ([[encoder-decoder-architecture]]).

## When to Use It (and When Not To)

> [!tip] Practical Guidance
> - **Works well when**: 하나의 가중 평균으로는 못 담는 여러 종류의 관계가 입력에 섞여 있을 때.
> - **Breaks down when**: 모델 차원이 작은데 헤드를 너무 많이 쪼갰을 때(헤드당 $d_k$가 너무 작아짐).
> - **Prefer X instead when**: 단일 헤드는 0.9 BLEU를 잃었으니 번역 과제에서는 우선순위가 낮다.

---

## Papers

| Paper | How it's used |
|-------|--------------|
| [[attention-is-all-you-need]] | 모든 어텐션 층에 $h=8$(base), $h=16$(big)로 사용 |
