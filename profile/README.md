# beomsu-commerce

결제가 실패한 뒤에도 주문, 돈, 재고의 기록이 서로 맞게 만드는 이커머스 프로젝트입니다. 선택이 갈리는 문제는 먼저 재 보고 그 수치와 함께 결정 기록(ADR)으로 남겼습니다.

## 저장소

| 저장소 | 왜 필요한지 | 기술 |
|---|---|---|
| [backend](https://github.com/beomsu-commerce/backend) | 주문, 결제, 정산은 한 트랜잭션으로 묶여 있어 한 저장소에서 함께 바뀝니다. 설계 문서와 ADR 94편도 여기에 있습니다 | Java 21, Spring Boot, Spring Modulith, MySQL, Kafka, Redis |
| [personalization](https://github.com/beomsu-commerce/personalization) | 추천 모델은 언어와 데이터, 실험 주기가 결제와 다릅니다. 학습과 평가, 모델 서버, 실험 기록을 둡니다 | Python, PyTorch, LightGBM |
| [web](https://github.com/beomsu-commerce/web) | 화면은 백엔드 없이도 스텁으로 뜨고 따로 배포할 수 있습니다. 개인화 홈과 실험 콘솔, 숏폼, 라이브 화면입니다 | TypeScript, Next.js |

## 구조

<!-- archdeck:figure -->
<a href="README-diagrams/org.svg#gh-light-mode-only"><img alt="beomsu-commerce 저장소 구조" src="README-diagrams/org.svg"></a><a href="README-diagrams/org.dark.svg#gh-dark-mode-only" style="display:none"><img alt="beomsu-commerce 저장소 구조" src="README-diagrams/org.dark.svg"></a>

<details><summary>dg</summary>

```dg
fig org "beomsu-commerce 저장소 구조" box=row
cols c1 c2 c3 c4
rows r1 r2 r3 r4
node user "구매자" "브라우저" col=c1 row=r2 icon=screen
node web "Next.js 화면" "개인화 · 숏폼 · 라이브" col=c2 row=r1 icon=server
node pg "PG" "외부 결제사" col=c4 row=r1 icon=tabler:cloud
node back "커머스 앱" "주문 · 결제 · 검색" col=c3 row=r2 icon=server
node consumer "결제 알림 소비" "consumer-app" col=c4 row=r3 icon=tabler:bell
node db "MySQL" "도메인 · Outbox" col=c3 row=r3 icon=storage
node kafka "Kafka" "kafka 프로파일" col=c4 row=r2 icon=logo:apachekafka
node model "모델 서버" "설정 시 호출" col=c2 row=r3 icon=server
node batch "적재 스크립트" "손으로 실행" col=c2 row=r4 icon=tabler:terminal-2
zone zweb "web" : web
zone zback "backend" kind=ours : back consumer db kafka
zone zp "personalization" : model batch
user -> web k=sync
user -> back "상점 화면" k=sync
web -> back "HTTP API" k=sync
back -> pg "승인 · 조회" k=sync
back -> model "추천" k=sync
back -> db k=data
back -> kafka "발행" k=evt
db -> kafka "CDC" k=evt
kafka -> back "활동 · 색인" k=evt
kafka -> consumer "결제" k=evt
batch -> db "상품 · 인기" k=data
legend line sync "요청"
legend line data "쓰기"
legend line evt "이벤트"
```

</details>
<!-- /archdeck:figure -->

- Kafka 경로는 `kafka` 프로파일에서만 켜집니다. CDC는 Debezium 커넥터를 등록해야 하고 활동 문맥은 전달 방식을 바꿔야 Kafka를 거칩니다. 조건은 [backend의 「변경이 퍼지는 길」](https://github.com/beomsu-commerce/backend#변경이-퍼지는-길)에 있습니다
- 모델 서버 호출은 `app.recommendation.model.kind=genpage`일 때만 일어나고 기본값은 앱 안 `stub`입니다. 모델 서버가 느리거나 꺼져 있으면 백엔드는 인기 상품과 규칙으로 만든 줄을 내보냅니다
- web의 개인화 화면은 기본(`stub`)에서 백엔드 없이 뜹니다

## 측정한 것

수치는 로컬 장비 한 대에서 잰 값입니다. 조건과 원자료는 링크한 기록에 있습니다.

| 질문 | 결과 | 기록 |
|---|---|---|
| 느린 PG 앞에서 무엇을 먼저 거절할지 | 동시 호출 상한 40에서 PG 지연 3초일 때 조회 p95가 7,720ms에서 8ms로 줄었습니다. 결제 거절은 73.3%였습니다 | [성능 §14](https://github.com/beomsu-commerce/backend/blob/main/docs/performance/README.md), [ADR-022](https://github.com/beomsu-commerce/backend/blob/main/docs/adr/ADR-022-pg-brownout-resource-limits.md) |
| 타임아웃 난 결제를 언제 확정할 수 있는지 | 식으로 예측한 복구 시점은 106.5초, 실측은 106초였습니다 | [성능 §14.5](https://github.com/beomsu-commerce/backend/blob/main/docs/performance/README.md) |
| 재고를 어떤 방식으로 차감할지 | 실 MySQL 30스레드에서 조건부 UPDATE 40ms, 비관 락 75ms, 낙관 락 151ms. 초과 판매는 0건이었습니다 | [ADR-004](https://github.com/beomsu-commerce/backend/blob/main/docs/adr/ADR-004-stock-deduction-locking.md) |
| 배치를 다른 프로세스로 나누면 배포 중단이 줄어드는지 | 배치 재배포 중 결제 실패가 270건에서 0건이 됐습니다 | [ADR-029](https://github.com/beomsu-commerce/backend/blob/main/docs/adr/ADR-029-deployment-unit-vs-service-boundary.md) |
| ALS 추천 모델을 넣을지 | MAP@12가 0.0076으로 기준선(마지막 구매 재추천) 0.0234의 3분의 1이라 넣지 않았습니다 | [ADR-048](https://github.com/beomsu-commerce/backend/blob/main/docs/adr/ADR-048-als-model-not-adopted.md) |
| 홈 2쪽의 줄을 모델이 고르면 나아지는지 | 순위 모델과 합친 방식이 오프라인 페이지 nDCG에서 규칙보다 2.0% 높았습니다. 실제 사용자 A/B는 하지 않았습니다 | [ADR-079](https://github.com/beomsu-commerce/backend/blob/main/docs/adr/ADR-079-genpage-hybrid-default-on.md) |

## 자료

추천 실험은 H&M(Kaggle), Taobao 광고 노출(Tianchi), Amazon Reviews 2023 데이터를 씁니다. 원본 데이터와 상품 이미지는 저장소에 없고 각 제공처에서 받아야 합니다. H&M 데이터는 비상업 연구와 교육 목적으로만 쓸 수 있고 재배포가 금지되어 있습니다.

실제 결제가 일어나지 않는 개인 프로젝트이며 H&M, Taobao, Amazon과 관계가 없습니다.
