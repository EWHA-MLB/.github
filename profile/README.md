# EWHA-MLB 🧅

> 이화여자대학교 기계학습(2026-2) 팀 프로젝트, Team MLB
> 패킷의 방향과 시간만 보고, 어떤 웹사이트에 접속했는지 맞힙니다

Tor 트래픽은 내용이 암호화되어 있어도 패킷의 방향과 시간 패턴은 남습니다.
MLB는 이 흔적만으로 사용자가 방문한 웹사이트를 식별하는
website fingerprinting을 머신러닝으로 구현하고 평가했습니다.

트래픽 기록에서 직접 설계한 110개 특징으로 Logistic Regression, SVM, Random Forest를 비교했고,
SVM과 Random Forest를 합친 앙상블로 95개 사이트를 **88.8%** 정확도로 식별했습니다.

## Repositories

| 레포지토리 | 내용 |
| --- | --- |
| [website-fingerprinting](https://github.com/EWHA-MLB/website-fingerprinting) | 특징 추출, LR · SVM · RF 실험, 앙상블, 결과 및 보고서 |

회의록, 일정, 실험 보고서는 [Notion 워크스페이스](https://app.notion.com/p/MLB-429d26b15166835aa8f3012bce53b0a2)에서 관리했습니다.

## Team MLB

| 이름 | 담당 영역 | GitHub |
| --- | --- | --- |
| 김미리 | Model · Logistic Regression | [@mirikim404](https://github.com/mirikim404) |
| 김가영 | Model · SVM | [@jasmin0202](https://github.com/jasmin0202) |
| 김기연 | Model · Random Forest | [@arky02](https://github.com/arky02) |
| 양윤서 | Data · 특징 추출 | [@Yangyoonseo27](https://github.com/Yangyoonseo27) |
| 김유진 | Data · 특징 추출 | [@kimyujin8575](https://github.com/kimyujin8575) |
| 김은규 | Data · 특징 추출 | [@angmang24](https://github.com/angmang24) |

모델 팀과 데이터 팀이 같은 특징, 같은 데이터 분할, 같은 교차검증 fold로 실험해 세 모델을 공정하게 비교했습니다.
