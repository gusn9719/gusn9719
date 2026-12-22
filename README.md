# 임현우 / Hyunwoo Lim

소프트웨어 개발과 IT 인프라에 관심이 있는 임현우입니다.

1학년 때 Java와 Python으로 프로그래밍의 기초를 배우면서 같은 쇼핑몰을 두 번 만들었습니다. 첫 학기에 [Java로 만든 콘솔 쇼핑몰](https://github.com/gusn9719/DecaDiveConsole)을 다음 학기에는 [웹으로 옮겨 봤습니다](https://github.com/gusn9719/decadive). 장바구니에 상품을 담는 기능을 다시 만들면서, 이번에는 화면에서 보낸 요청을 서버가 받아 처리하는 과정까지 직접 구현했습니다.

2학년 때는 AI를 활용하면서 그동안 만들어 보고 싶었던 것들을 좀 더 자유롭게 시도할 수 있었습니다. 그런데 막상 예상과 다른 결과가 나오면 제가 그 분야를 얼마나 알고 있느냐에 따라 어디부터 살펴보고 무엇을 다시 요청할지가 달라졌습니다.

[포트폴리오 보기](https://gusn9719.github.io/)

## 대표 프로젝트

### [Security Hub](https://github.com/gusn9719/security_hub)

문자로 받은 링크가 의심스러워도 어떤 내용인지 확인은 해 보고 싶을 때가 있습니다. 그럴 때 제 휴대폰 대신 격리된 가상 브라우저에서 먼저 열어 보면 어떨까 싶어 팀원들에게 제안한 졸업작품입니다.

세 명이 함께 개발했고, 저는 앱 기획과 Flutter 화면 구현, FastAPI 서버 연동을 맡았습니다. 사용자가 링크의 위험도와 판정 근거를 보고 직접 사이트를 둘러볼지, 자동 검사를 맡길지 선택할 수 있게 했습니다.

[Security Hub 시연 영상 보기](https://gusn9719.github.io/projects/security-hub/)

### [ReviewFit](https://github.com/gusn9719/WebCrawling) → [BeautyLens](https://github.com/gusn9719/beautylens-mvc)

화장품을 고를 때는 별점이 높은 상품이라도 써 본 사람들이 어떤 점을 불편해했는지 궁금했습니다. 같은 부정적인 후기라도 배송이 늦은 건지, 피부에 자극이 있었던 건지에 따라 제 선택은 달라질 것 같았습니다.

웹 크롤링 과제로 만든 ReviewFit에서는 피부 타입별로 리뷰를 분석했습니다. 이후 Spring 수업에서 웹 서비스를 만들게 됐는데, 이왕이면 제가 직접 수집한 데이터를 다시 써 보고 싶었습니다. 그래서 리뷰와 추천 점수를 Oracle에 옮기고, BeautyLens에서 추천 상품과 후기 원문을 함께 볼 수 있게 했습니다.

상품 상세 화면은 열리는데 조회 기록이 남지 않아 [서버 로그와 Tomcat 배포 경로를 확인한 과정](https://gusn9719.github.io/projects/reviewfit-beautylens/#review-solving)도 정리해 두었습니다.

### [Gemma 4 T17 RAG](https://github.com/gusn9719/gemma4-t17-rag-finetuning)

바이브 코딩으로 진행한 기말 실습에서 Gemma 4를 파인튜닝하고, 영문 장비 매뉴얼에서 근거를 찾아 질문에 답하는 프로그램을 만들었습니다.

실습 전에 짧은 PDF로 연습하다가 엉뚱한 답이 나와 AI가 만든 데이터셋을 열어 봤습니다. 그림 하나만 필요한 질문에 페이지 전체가 연결돼 있었습니다. 한 페이지에 그림이 여러 개인데, 이 중 어떤 그림을 보고 답을 만들었을까 싶었습니다.

그래서 그림을 따로 추출하고 해당 문단에서 설명하는 그림만 연결하도록 프롬프트를 고쳤습니다. 그림은 [질문과 답변을 원문과 대조할 때](https://gusn9719.github.io/projects/gemma4-t17-rag/#gemma-overview) 쓰고, 파인튜닝에는 텍스트만 사용했습니다.

학습이 생각보다 오래 걸려 검색 기능까지 구현할 시간이 부족할 것 같았습니다. 적은 데이터로 먼저 점검할 방법을 찾다가 [스모크 테스트](https://github.com/gusn9719/gemma4-t17-rag-finetuning/blob/main/submission/reports/smoke_e4b_report.md)를 알게 됐고, 학습용 32건과 검증용 8건으로 결과가 저장되는 데까지 확인했습니다.
