# 음악의 음향적 특성을 활용한 인기도 예측 및 회귀 모델 성능 비교

기계학습실습 기말 프로젝트

## 1. 프로젝트 개요

본 프로젝트는 Spotify 음악 데이터의 음향적 특성을 활용하여 음악의 인기도(popularity)를 예측하는 회귀 문제를 다룬다. 다양한 회귀 모델의 예측 성능을 비교하고, 하이퍼파라미터 튜닝에 따른 성능 개선 효과를 분석하는 것을 목적으로 한다.

## 2. 데이터셋

- 데이터셋: Spotify Tracks Dataset
- 원본 데이터: 114,000개
- 중복 제거 후 데이터: 89,741개
- 실험에 사용한 데이터: 20,000개
- 입력 변수: 10개
- 목표 변수: popularity (0~100)

### 입력 변수

| Feature | 설명 |
|---|---|
| duration_ms | 음악 재생 시간 |
| danceability | 춤에 적합한 정도 |
| energy | 음악의 에너지 수준 |
| loudness | 음량 |
| speechiness | 음성 발화 비중 |
| acousticness | 어쿠스틱 특성 |
| instrumentalness | 보컬이 없는 정도 |
| liveness | 라이브 공연 특성 |
| valence | 음악의 긍정적 분위기 |
| tempo | 음악의 빠르기(BPM) |

## 3. 실험 방법

- track_id를 기준으로 중복 데이터 제거
- 20,000개의 데이터 무작위 샘플링
- 훈련 데이터와 테스트 데이터를 80:20으로 분할
- StandardScaler를 활용한 데이터 표준화
- random_state = 42로 실험 재현성 확보
- GridSearchCV 및 5-fold 교차검증을 활용한 하이퍼파라미터 튜닝

### 사용 모델

1. KNN Regression
2. Linear Regression
3. Ridge Regression
4. Random Forest Regression
5. HistGradientBoosting Regression

### 평가 지표

- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)
- R² (Coefficient of Determination)

## 4. 실험 결과

### 모델별 테스트 성능

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| KNN | 16.4316 | 20.9277 | -0.0491 |
| Tuned KNN | 15.8562 | 19.6462 | 0.0755 |
| Linear Regression | 16.5314 | 20.1052 | 0.0318 |
| Ridge | 16.5314 | 20.1052 | 0.0318 |
| Tuned Ridge | 16.5351 | 20.1060 | 0.0317 |
| **Random Forest** | **14.7858** | **18.7989** | **0.1535** |
| **Tuned Random Forest** | **14.7858** | **18.7989** | **0.1535** |
| HistGradientBoosting | 15.5226 | 19.3347 | 0.1046 |
| Tuned HistGradientBoosting | 15.5175 | 19.2770 | 0.1099 |

Random Forest가 가장 우수한 테스트 성능을 보였으며, 하이퍼파라미터 튜닝을 통해 KNN의 RMSE가 약 6.12% 개선되었다.

다만 전체적으로 R²가 낮게 나타났으며, 음향적 특성만으로 음악의 인기도를 예측하는 데 한계가 있음을 확인하였다.

## 5. 실행 환경

- Google Colab
- Python 3
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

별도의 GPU는 필요하지 않으며, Google Colab의 기본 CPU 환경에서 실행할 수 있다.

## 6. Google Colab 실행 방법

1. 본 GitHub 저장소에서 `기계학습실습_기말프로젝트_24013673.ipynb` 파일을 다운로드한다.
2. 아래 데이터 출처에서 `dataset.csv` 파일을 준비한다.
3. [Google Colab](https://colab.research.google.com/)에 접속한다.
4. 파일 → 노트북 업로드를 선택하여 `기계학습실습_기말프로젝트_24013673.ipynb` 파일을 업로드한다.
5. 좌측 파일 메뉴에서 `dataset.csv` 파일을 업로드한다.
6. 데이터셋의 경로가 `/content/dataset.csv`인지 확인한다.
7. 런타임 → 모두 실행을 선택한다.
8. 모델 학습, 하이퍼파라미터 튜닝, 성능 평가 및 시각화 결과를 확인한다.

※ Random Forest의 학습 및 GridSearchCV 수행 과정에서 다소 긴 실행 시간이 소요될 수 있다.

※ Colab 런타임이 초기화될 경우 데이터셋을 다시 업로드해야 한다.

## 7. 데이터 출처 및 라이선스

- 데이터셋: Spotify Tracks Dataset
- 제공자: maharshipandya (Kaggle)
- [원본 데이터셋](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset)
- 데이터베이스 라이선스: [Open Database License (ODbL) v1.0](https://opendatacommons.org/licenses/odbl/1-0/)
- 데이터 콘텐츠: © Original Authors

본 프로젝트는 해당 데이터셋을 학술 및 교육 목적으로 활용하였다. 데이터베이스 및 개별 콘텐츠에 대한 권리는 해당 권리자에게 있으며, 데이터 이용 시 원본 데이터셋의 라이선스 및 관련 이용 조건을 준수해야 한다.

## 8. 연구의 한계 및 향후 개선 방향

음악의 인기도는 음향적 특성뿐만 아니라 아티스트의 인지도, 발매 시기, 장르, 마케팅 등 다양한 외부 요인의 영향을 받을 수 있다.

향후 이러한 추가 변수를 활용하고 데이터 규모를 확대하여 예측 성능을 개선할 수 있을 것으로 기대된다.
