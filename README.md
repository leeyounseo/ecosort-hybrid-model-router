# 온디바이스와 클라우드 AI 선택을 위한 정형 머신러닝 모델
졸업 캡스톤 프로젝트 '배출의 민족'에 온디바이스 모델(Gemma 4 E2B)을 적용할 때 발생하는 클라우드 API 비용과 응답 품질 간의 충돌을 해결하기 위해, 정형 수치 피처 기반의 경량 동적 라우터 모델을 설계하고 검증한 프로젝트입니다.

## 1. 저장소 구조
- `data/routing_tabular.csv` : 공개 LLM 라우팅 벤치마크(`ray-project/llm-applications`)에서 13개 정형 수치 피처를 추출한 데이터셋 (2,375행 x 15열, 0.1875MB, 결측치 0건)
- `notebooks/ML_21011924.ipynb` : EDA, 파생변수 검증, 7개 모델 성능·속도·용량 비교, 임계값 파레토 분석, 오류 진단 및 결측치(NaN) 강건성 검증 전체 코드

## 2. Google Colab 실행 방법
별도의 데이터 다운로드, 수동 업로드, Google Drive 마운트 없이 기본 CPU 런타임에서 실행할 수 있습니다.

1. 아래 링크로 Colab 노트북을 엽니다.
   https://colab.research.google.com/github/leeyounseo/ecosort-hybrid-model-router/blob/main/notebooks/ML_21011924.ipynb
   (직접 열기: Colab -> 파일 -> 노트 열기 -> GitHub 탭 -> `leeyounseo/ecosort-hybrid-model-router` 검색 -> `notebooks/ML_21011924.ipynb` 선택)
2. 상단 메뉴에서 `런타임` -> `모두 실행(Run all)`을 클릭합니다.
3. 외부 노트북 실행 경고 창이 뜨면 `무시하고 계속하기`를 클릭합니다.
4. 1번 셀에서 저장소가 `/content/ecosort-hybrid-model-router`로 자동 클론되며, `./data/routing_tabular.csv`를 불러와 `catboost` 설치부터 시각화까지 끝까지 실행됩니다.

## 3. 주요 실험 결과
- 파생변수 효과(5-Fold CV): 3개 기본 피처 대비 13개 피처 적용 시 ROC-AUC가 HistGradientBoosting 0.6043 -> 0.6630, LightGBM 0.6053 -> 0.6635로 상승했습니다.
- 최종 모델 선정: 7개 모델 중 CatBoost가 Test PR-AUC 0.9709, Test F1 0.9539, 단건 추론 0.553ms, 용량 278.7KB로 최우수 모델에 선정되었습니다.
- 비용 절감 및 결측 강건성: 임계값 0.564 기준 클라우드 API 비용 9.06% 절감 및 응답 성공률 94.60%를 기록했고, 피처 20% 결측(NaN) 주입 시에도 별도 대치 없이 Test PR-AUC 0.9639를 유지했습니다.
