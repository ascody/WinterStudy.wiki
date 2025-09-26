    개인의 능력과 문항의 특성 사이의 관계를 수학적 모델로 설명하는 이론

- 해당 문항을 맞출 확률을 계산하는 함수


- 1모수 로지스틱 모델: P(θ) = 1 / (1 + e^(-(θ-b)))
- 2모수 로지스틱 모델: P(θ) = 1 / (1 + e^(-a(θ-b)))
- 3모수 로지스틱 모델: P(θ) = c + (1-c) / (1 + e^(-a(θ-b)))

```
θ = 능력모수 (개인의 능력)
a = 변별도 모수
b = 난이도 모수
c = 추측도 모수 (추측으로 맞출 확률)
```

- 구한 확률과 [MLE](https://angeloyeo.github.io/2020/07/17/MLE.html), [EAP](https://en.wikipedia.org/wiki/Maximum_a_posteriori_estimation) 등을 활용해 θ를 계산

참고자료: [문항반응이론(IRT) 기초](https://testney.com/blog/%EB%AC%B8%ED%95%AD%EB%B0%98%EC%9D%91%EC%9D%B4%EB%A1%A0irt-%EA%B8%B0%EC%B4%88/)