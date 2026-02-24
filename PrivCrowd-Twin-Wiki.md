# 1. 프로젝트 개요

## 1.1 서론

**PrivCrowd Twin**은 3D 디지털 트윈 기반 인파 관리 및 혼잡도 예측 시스템입니다.
실세계 지하철 승객 데이터를 학습하여 미래 혼잡도를 예측하고, 이를 Unity 기반 3D 환경에서 시각화하며, 동시에 개인정보 비식별화를 수행하는 통합 분석 플랫폼입니다.

본 프로젝트는 AI 예측 모델, FastAPI 백엔드, MongoDB 데이터베이스, Unity 시뮬레이션 엔진을 결합하여 **실시간 정책 시뮬레이션이 가능한 군중 관리 시스템**을 구현하는 것을 목표로 합니다.

### 목표

* 실세계 데이터 기반 미래 인파 예측
* 3D 디지털 트윈 환경에서 혼잡도 시각화
* 개인정보 보호를 고려한 안전한 데이터 처리
* 위험 상황 대응 정책(무정차 등) 시뮬레이션

### 개발 환경

* **Unity 2022.3.28f1 LTS**
* **Python 3.10.7**
* FastAPI
* MongoDB
* Prophet (시계열 예측 모델)

---

## 1.2 주요 특징

### 1) Prophet 기반 시계열 예측 모델

* 2022~2024년 지하철 승·하차 데이터 학습
* 요일, 월, 시간, 이벤트 여부(예: 할로윈) 반영
* 교차 검증을 통한 모델 성능 검증
* 예측 결과 DB 저장 후 Unity 반영

---

### 2) 실시간 API + DB 연동 구조

* FastAPI 서버를 통한 예측 요청 처리
* MongoDB에 예측 인원수 저장
* Unity에서 DB 조회 후 군중 객체 생성

---

### 3) 3단계 개인정보 비식별화 모델

```
Level 1 (Identifiable Personal Information Level)
: 모든 정보 포함 (전화번호, IMSI 등)

Level 2 (Partially Masked Personal Information Level)
: 전화번호 일부 마스킹(010-****-5432), IMSI 삭제, 나이 그룹화

Level 3 (Fully Masked Personal Information Level)
: 전화번호/IMSI 완전 삭제, 나이대 광범위 일반화(Youth, Senior 등)
```

---

# 2. 설치 및 실행 (Installation & Usage)

## 2.1 설치 방법 (Installation)

### 1) 저장소 클론 (Clone the Repository)

```bash
git clone https://github.com/SWU-HEROS/SWU_HEROS.git
cd SWU_HEROS
```

---

### 2) 개발 환경 요구사항

#### Unity

* Unity 2022.3.28f1 LTS 버전 필요
  Unity Hub에서 해당 버전을 설치한 후 프로젝트를 열어야 합니다.

#### Python

* Python 3.9 ~ 3.11 권장
* Python 버전 확인:

```bash
python --version
```

---

### 3) Python 의존성 설치 (Backend Dependencies)

각 백엔드 모듈 디렉토리에서 `requirements.txt`를 통해 패키지를 설치합니다.

#### dataGenerator 의존성 설치

```bash
cd dataGenerator
pip install -r requirements.txt
cd ..
```

#### predictAPI 의존성 설치

```bash
cd predictAPI
pip install -r requirements.txt
cd ..
```

가상환경 사용을 권장합니다.

가상환경 생성:

```bash
python -m venv venv
```

Windows:

```bash
venv\Scripts\activate
```

macOS / Linux:

```bash
source venv/bin/activate
```

이후 각 폴더에서 `pip install -r requirements.txt` 실행합니다.

---

## 2.2 사용 방법 (Usage)

### 1) 데이터베이스 설정

* MongoDB 서버 실행
* 수집된 지하철 승·하차 데이터를 MongoDB에 import
* DB 연결 정보는 각 백엔드 모듈 설정 파일에서 확인 가능

---

### 2) 백엔드 서버 실행

`predictAPI` 디렉토리에서 FastAPI 서버 실행:

```bash
cd predictAPI
uvicorn main:app --reload
```

서버 실행 후 예측 및 비식별화 API가 활성화됩니다.

기본 접속 주소:

```
http://127.0.0.1:8000
```

API 문서:

```
http://127.0.0.1:8000/docs
```

---

### 3) Unity 시뮬레이션 실행

1. Unity Hub에서 프로젝트 열기
2. 'Partial Masking' 또는 'Full Masking' 선택
3. Simulation 버튼 클릭
4. 무정차 옵션 선택 후 시뮬레이션 결과 확인

Unity는 MongoDB에 저장된 예측 인원 데이터를 조회하여 군중 객체를 생성합니다.

---

### 4) 결과 확인

* 디지털 트윈 화면에서 1m² 단위 셀별 색상 변화 확인
* 셀 내 인원 수에 따라 혼잡도 시각화
* 위험 임계값 초과 시 정책 로직(무정차) 발동
* 시뮬레이션 종료 후 확인 가능 항목:

  * 총 소요 시간
  * 무정차 통과 횟수
  * 위험 발생 통계

---

# 3.3 데이터 흐름 구조

1. 지하철 데이터 수집
2. Prophet 모델 학습
3. 예측 인원 DB 저장
4. Unity에서 인원 수 조회
5. 아바타 생성 및 이동
6. 셀 밀집도 계산 및 위험도 시각화
7. 정책(무정차) 적용 및 리포트 출력

---

# 4. 기여하기

## 4.1 버그 보고 및 기능 제안

GitHub Repository의 **Issues 탭**을 이용해 주세요.

---

## 4.2 코드 기여 방법

1. Repository Fork
2. 새 브랜치 생성

```
feature/new-feature
bugfix/issue-id
```

3. 변경 사항 커밋 및 Push
4. Pull Request 생성

---

# 5. 부록 및 라이선스

## 5.1 문의

Repository: SWU-HEROS/SWU_HEROS

관리자: HEROS 팀

---

## 5.2 프로젝트 현황

* 현재 버전: v1.0.0
* 최종 업데이트: 2025.09

---

## 5.3 라이선스

본 프로젝트는 **MIT License**에 따라 배포됩니다.
자세한 내용은 루트 디렉터리의 LICENSE 파일을 참조하십시오.

---

