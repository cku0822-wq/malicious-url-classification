# 악성 URL 분류 (Malicious URL Classification)

URL 문자열만으로 악성 여부를 판별하는 분류 모델을 만든 데이터 분석 프로젝트입니다.
데이콘 [악성 URL 분류 AI 경진대회](https://dacon.io/competitions/official/236451/overview/) 데이터로 연습 제출을 진행했습니다.

> 🚧 진행 중인 프로젝트입니다.

## 1. 개요

- **문제:** 피싱, 악성코드 배포 등에 쓰이는 악성 URL을 URL 텍스트 정보만으로 탐지
- **목표:** 정상/악성 이진 분류 모델 개발
- **평가 지표:** ROC-AUC
- **선택 이유:** 보안 전공에서 배운 공격 유형 지식을 데이터 분석·피처 엔지니어링에 연결해 보기 위해

## 2. 데이터

- 출처: 데이콘 악성 URL 분류 AI 경진대회 (데이터 파일은 대회 규정에 따라 저장소에 포함하지 않습니다)
- 구성: `train.csv`, `test.csv`, `sample_submission.csv`
- 주요 컬럼: (작성 예정)

## 3. 진행 과정

| 단계 | 노트북 | 내용 |
| --- | --- | --- |
| 탐색적 데이터 분석 | `notebooks/01_eda.ipynb` | 클래스 비율, URL 길이 분포, 악성/정상 URL 패턴 비교 |
| 피처 엔지니어링 | `notebooks/02_feature_engineering.ipynb` | URL에서 수치형 특징 추출 |
| 모델링 | `notebooks/03_modeling.ipynb` | 베이스라인 → 모델 비교 → 튜닝 |

### 만든 피처 (작성 예정)

| 피처 | 설명 | 보안 관점의 근거 |
| --- | --- | --- |
| URL 길이 | 전체 문자 수 | |
| 특수문자 개수 | `-`, `@`, `?`, `=` 등 | |
| IP 주소 포함 여부 | 도메인 대신 IP 사용 | |
| 서브도메인 개수 | `.` 개수 | |

## 4. 실험 기록

| # | 시도한 것 | ROC-AUC | 해석 |
| --- | --- | --- | --- |
| 1 | 베이스라인 | | |

## 5. 결과 및 배운 점

(작성 예정)

## 기술 스택

Python, pandas, scikit-learn, LightGBM, matplotlib

## 실행 방법

1. 데이콘 대회 페이지에서 데이터를 내려받아 `data/` 폴더에 넣습니다.
2. `pip install -r requirements.txt`
3. `notebooks/` 의 노트북을 순서대로 실행합니다.
