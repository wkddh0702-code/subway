# 서울시 지하철 승하차 인원 분석

서울시 열린데이터광장의 지하철 통계 API를 이용해 선택한 날짜의 역별
승차·하차 인원을 수집하고 분석하는 Streamlit 웹 애플리케이션입니다.

## 주요 기능

* 달력에서 사용일자 선택
* 서울시 지하철 통계 데이터 조회
* 수집된 역·노선 수, 결측치, 중복 행 확인
* 총승객수(승차 인원 + 하차 인원) 통계 요약
* 역명별 총승객수 상위 3개 역 확인
* 총승객수 상위 10개 역의 승차·하차 인원 시각화
* 상위 10개 역의 상세 데이터 확인

## 사용 기술

* Python
* Streamlit
* pandas
* NumPy
* Matplotlib
* Requests
* python-dotenv

## 프로젝트 구조

``` text
SubwayProject/
├── app.py
├── requirements.txt
├── .env
└── .gitignore
```

## 설치 및 실행 방법

### 1\. 저장소 내려받기

``` bash
git clone <저장소 주소>
cd SubwayProject
```

### 2\. 필요한 라이브러리 설치

``` bash
pip install -r requirements.txt
```

### 3\. API 인증키 설정

프로젝트 폴더에 `.env` 파일을 만들고 다음 형식으로 서울시 열린데이터광장
API 인증키를 입력합니다.

``` text
seoulkey=본인의\_API\_인증키
```

`.env` 파일은 인증정보를 포함하므로 GitHub에 업로드하지 마세요.

### 4\. 애플리케이션 실행

``` bash
streamlit run app.py
```

실행하면 브라우저에서 Streamlit 앱이 열립니다. 사이드바에서 사용일자를
선택한 뒤 **데이터 분석 실행** 버튼을 누르면 분석 결과가 표시됩니다.

## 데이터 출처

* 서울 열린데이터광장
* API: `CardSubwayStatsNew`
* 조회 형식: `/{인증키}/json/CardSubwayStatsNew/1/1000/{사용일자}`

API 이용을 위해 유효한 서울시 열린데이터광장 인증키가 필요합니다.

## 보안 및 GitHub 업로드 주의사항

`.gitignore` 파일에 아래 항목을 추가하여 인증키 파일과 불필요한 캐시
파일이 저장소에 올라가지 않도록 설정하세요.

``` text
.env
\_\_pycache\_\_/
```

이미 인증키를 GitHub에 공개했다면 저장소에서 파일을 삭제하는 것만으로는
충분하지 않을 수 있습니다. 해당 인증키를 재발급하거나 폐기하는 등 별도
조치를 취하세요.

## 참고

* 선택한 날짜에 API 데이터가 없으면 다른 날짜를 선택해야 합니다.
* API 응답 및 네트워크 상태에 따라 조회 결과가 달라질 수 있습니다.

