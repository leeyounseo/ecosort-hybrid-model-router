# ecosort-hybrid-model-router
Tabular ML-based dynamic router for on-device and cloud LLM
프로젝트 개요: 졸업 캡스톤 '배출의 민족' 온디바이스 AI 구현 이후 발견한 추론 비용-품질 최적화 문제를 해결하기 위한 경량 정형 데이터 라우터 모델

폴더 구조 설명 (data/routing_tabular.csv, notebooks/main_colab.ipynb)

Colab 실행 방법:

notebooks/main_colab.ipynb 파일을 Google Colab에서 엽니다.

상단 메뉴에서 런타임 -> 모두 실행(Run all)을 클릭합니다.

첫 번째 셀에서 자동으로 현재 저장소를 복제(git clone)하고 ./data/routing_tabular.csv를 불러와 패키지 설치, 학습, 평가, 시각화까지 별도 설정 없이 일괄 실행됩니다.
