---
title: "Learning-Rate Warmup (Noam Schedule)"
aliases: [warmup, 학습률 워밍업, inverse square root schedule]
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

# Learning-Rate Warmup (Noam Schedule)

> [!abstract] In One Sentence
> 훈련 초반에는 학습률을 0에서 서서히 올리다가, 정해 둔 스텝(워밍업)을 지나면 스텝 수의 제곱근에 반비례해 줄여 가는 학습률 일정이다.

> [!note] 출처 표기
> 이 논문이 학습률 스케줄을 처음 쓴 것은 아니다. 이 위키에서는 이 논문이 쓴 구체적인 식과 값을 기록한다. "Noam 스케줄"이라는 별명은 논문이 아닌 이 식을 설명하는 후대의 통칭이다. 이 이름의 유래는 논문에서 확인할 수 없다.

---

## Intuition First

자동차를 출발할 때 처음부터 가속 페달을 끝까지 밟으면 바퀴가 헛돌거나 차가 튀어 나간다. 천천히 속도를 올려서 안정된 속도에 도달한 뒤, 목적지가 가까워질수록 속도를 줄이는 것이 안전하다. 학습률도 비슷하다. 훈련 초반에는 가중치가 무작위여서 기울기 방향이 믿을 만하지 않고, 이때 큰 걸음을 내딛으면 훈련이 불안정해질 수 있다.

주의: 위 "초반에 기울기가 믿을 만하지 않다"는 설명은 일반적으로 알려진 직관이다. 이 논문은 워밍업이 필요한 이유를 설명하지 않고 식과 값만 제시한다.

## The Formal Version

> $$lrate=d_{model}^{-0.5}\cdot\min\!\big(step\_num^{-0.5},\ step\_num\cdot warmup\_steps^{-1.5}\big)$$

- $d_{model}=512$: 모델 차원. 큰 모델일수록 학습률이 작아진다
- $step\_num$: 지금까지의 훈련 스텝 수
- $warmup\_steps=4000$
- $\min$의 첫째 항 $step\_num^{-0.5}$: 줄어드는 구간 (역제곱근 감소)
- $\min$의 둘째 항 $step\_num\cdot warmup\_steps^{-1.5}$: 늘어나는 구간 (스텝에 비례)
- 두 항은 $step\_num=warmup\_steps$에서 같아지고, 그 전에는 둘째 항이 작아서 선형 증가, 그 후에는 첫째 항이 작아서 감소한다

함께 쓰는 Adam 설정: $\beta_1=0.9,\ \beta_2=0.98,\ \epsilon=10^{-9}$.

## Worked Example (base 모델의 실제 값)

$d_{model}=512,\ warmup\_steps=4000$으로 계산한 학습률이다 (직접 계산한 값).

| 스텝 | 학습률 | 구간 |
|---|---|---|
| 1 | $1.7\times10^{-7}$ | 증가 |
| 1,000 | $1.7\times10^{-4}$ | 증가 |
| 4,000 | $7.0\times10^{-4}$ | **정점** |
| 10,000 | $4.4\times10^{-4}$ | 감소 |
| 100,000 | $1.4\times10^{-4}$ | 감소 (base 모델 훈련 끝) |
| 300,000 | $8.1\times10^{-5}$ | 감소 (big 모델 훈련 끝) |

정점은 $512^{-0.5}\times4000^{-0.5}\approx7.0\times10^{-4}$이다. 첫 스텝의 학습률이 정점의 약 $1/4000$이라는 점에서 "서서히 올린다"는 말이 실감 난다.

## How to Think About It (Mental Model)

산 모양 그래프다. 왼쪽 오르막은 직선이고, 정점에서 꺾여 오른쪽으로 느리게 내려간다. 오르막의 기울기는 $warmup\_steps$로 정해지고, 정점의 높이는 $d_{model}^{-0.5}\cdot warmup\_steps^{-0.5}$로 정해진다. 워밍업 스텝을 늘리면 정점이 낮아지고 오르막이 길어진다.

## Common Misconceptions

> [!danger] Watch Out
> - **"워밍업 값 4000이 보편적인 최적값이다."** 논문은 이 값을 한 가지만 쓴다. 다른 값과의 비교는 없다.
> - **"학습률은 $d_{model}$과 무관하다."** 식에 $d_{model}^{-0.5}$가 들어 있어서 모델 폭이 클수록 학습률이 작다. big 모델($d_{model}=1024$)은 정점이 더 낮다 (직접 계산: 약 $4.9\times10^{-4}$).
> - **"워밍업은 Adam이 아니면 소용없다."** 이 논문은 Adam과 함께 쓴 경우만 다룬다.

## Variants and Extensions

이 위키에는 아직 변형을 다룬 논문이 없다. 일반론으로는 감소 구간을 코사인이나 선형 감소로 바꾸는 변형이 흔히 쓰이지만, 이 논문에서 확인되는 내용은 아니다.

## When to Use It (and When Not To)

> [!tip] Practical Guidance
> - **Works well when**: 이 논문처럼 깊은 어텐션 모델을 Adam으로 처음부터 훈련할 때 (이 논문의 설정에 한정).
> - **Breaks down when**: 설정을 크게 바꾸면 정점 값을 다시 맞춰야 한다. $d_{model}$과 $warmup\_steps$에 따라 정점 높이가 바뀐다.
> - **Prefer X instead when**: 판단 보류. 이 논문에는 다른 스케줄과의 비교가 없다.

---

## Papers

| Paper | How it's used |
|-------|--------------|
| [[attention-is-all-you-need]] | 모든 번역, 구문 분석 모델의 훈련에 사용 ($warmup\_steps=4000$) |
