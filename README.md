# ecosort-hybrid-model-router

온디바이스와 클라우드 AI 선택을 위한 정형 머신러닝 라우터 모델

졸업 캡스톤 프로젝트 '배출의 민족'에서 온디바이스 모델(Gemma 4 E2B)과 클라우드 LLM을 병행할 때 발생하는 호출 비용과 응답 품질 충돌을 완화하기 위해, 정형 수치 피처 기반의 경량 라우터 모델을 학습·검증하고 서빙 아티팩트를 구성하는 저장소입니다.

## 1. 저장소 구조 및 산출물

- data/routing_tabular.csv : 2,375행 x 15열 데이터셋 (결측치 0건, 원본 split 기준 train 1,801행 / test 574행, 중복 열 제거 후 최종 12개 정형 피처 사용; 클라우드 1 비율 17.31%, 온디바이스 0 비율 82.69%)
- router_modeling (1).ipynb : EDA, 피처 Ablation, 데이터 누수 점검, 7종 모델 성능·속도·용량 비교, OOF 임계값 분석, 오판 점검, 결측치(NaN) 강건성 검증 및 아티팩트 저장 코드 (저장소 내 실제 파일명 확인 필요)
- models/catboost_router.cbm : 학습 완료된 CatBoost 라우터 모델 파일
- models/metadata.json : 운영 임계값(0.105) 등 추론 메타데이터

## 2. Google Colab 실행 방법

별도의 데이터 다운로드, 수동 업로드, Google Drive 마운트 없이 기본 CPU 런타임에서 실행할 수 있습니다.

1. Colab에서 저장소 노트북을 엽니다. (파일 -> 노트 열기 -> GitHub 탭 -> leeyounseo/ecosort-hybrid-model-router 검색)
2. 상단 메뉴에서 런타임 -> 모두 실행(Run all)을 클릭합니다.
3. 외부 노트북 실행 경고 창이 뜨면 계속하기를 클릭합니다.
4. 저장소 경로를 맞춘 뒤 ./data/routing_tabular.csv를 불러와 패키지 설치부터 아티팩트 저장까지 실행합니다.

## 3. 주요 실험 결과 (확인된 수치 기준)

- 누수 방지 설계: 원본 split 고정 분리, train 내부 5-Fold StratifiedKFold 교차검증, 파이프라인 내 전처리 분리, train OOF 기반 임계값 선정 후 test 고정 적용
- 피처 Ablation(5-Fold CV): 3개 길이 피처 대비 12개 피처 적용 시 HistGradientBoosting과 LightGBM 모두 CV 지표가 상승해 12개 피처 구성을 유지했습니다.
- 최종 모델 선정: 7종 모델 비교 결과 CatBoost가 CV PR-AUC 0.4442, Test F1 0.4390, Test ROC-AUC 0.7879, 단건 추론 지연시간 0.523ms, 용량 276.6KB를 기록해 최종 선정되었습니다. (Test PR-AUC 단독 1위는 XGBoost 0.4209)
- 운영 임계값 검증(Test 574건, 임계값 0.105): 응답 성공률 99.30%(실패율 0.70%)를 유지하면서 클라우드 호출 비율을 63.41%로 낮추고 36.59%를 온디바이스로 분산했습니다. (호출 횟수 비율 기준이며 실제 API 요금·전력 비용 실측값은 아님)
- 결측치(NaN) 강건성: 단건 결측 입력 시 무중단 추론이 가능했으나, 20% 결측 주입 시 CatBoost PR-AUC는 0.3951 -> 0.2136으로 하락해 HistGradientBoosting(0.3074) 대비 하락 폭이 컸습니다.

## 4. 향후 구현 계획 (FastAPI / Docker)

- 공통 피처 계산 모듈(src/features.py) 분리로 학습·추론 피처 정의 일치
- 입력 검증 및 결측·빈 입력 폴백(안전 경로/클라우드 전환) 적용
- POST /route, GET /health 기반 FastAPI 추론 서버 및 Docker 이미지 패키징
