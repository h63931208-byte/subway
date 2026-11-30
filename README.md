# 🚇 서울 지하철 승하차 인원 분석 웹 애플리케이션

서울 열린데이터광장의 공공데이터 API를 활용하여 선택한 일자의 서울 지하철 호선별·역별 승하차 인원 데이터를 실시간으로 수집하고, 주요 통계 요약 및 상위 혼잡 역 현황을 시각화하는 **Streamlit** 기반 대시보드입니다.

---

## ✨ 주요 기능

1. **일자별 공공데이터 실시간 연동**
   - 사이드바의 날짜 선택기(`date_input`)를 통해 원하는 사용일자의 지하철 승하차 데이터를 서울 열린데이터광장 API(`CardSubwayStatsNew`)에서 실시간으로 불러옵니다.
2. **데이터 품질 및 기초 통계 요약**
   - **데이터 기본 정보**: 수집된 역/노선 수, 결측치 개수, 중복 행 개수를 자동으로 점검합니다.
   - **총승객수 통계 요약**: 승차 인원과 하차 인원을 합산한 '총승객수'의 최댓값, 최솟값, 평균값을 산출합니다.
3. **역별 승객수 순위 분석**
   - 노선을 통합한 순수 **역명 기준 총승객수 상위 3개 역**을 집계하여 순위별로 표시합니다.
4. **상위 10개 역(호선) 복합 그래프 시각화**
   - `역명(호선명)` 기준으로 총승객수 상위 10개 항목을 추출합니다.
   - 이중 축(`twinx`)을 활용하여 **총승객수(막대그래프)**와 **승차/하차 인원(꺾은선그래프)**을 한눈에 비교할 수 있도록 시각화합니다.

---

## 🛠️ 기술 스택

- **Language**: Python 3.8+
- **Web Framework**: Streamlit
- **Data Analysis**: Pandas, NumPy
- **Visualization**: Matplotlib
- **HTTP Client**: Requests

---

## ⚙️ 사전 준비 사항

### 1. 서울 열린데이터광장 API 인증키 발급
이 프로그램은 서울 열린데이터광장의 **서울시 지하철호선별 역별 승하차 인원 정보** 오픈 API를 사용합니다.
1. [서울 열린데이터광장](https://data.seoul.go.kr/)에 회원가입 및 로그인합니다.
2. 오픈 API 인증키를 발급받습니다. (`CardSubwayStatsNew` 서비스 활용)

### 2. 한글 폰트 설치 (`NanumGothic`)
그래프 내 한글 깨짐 방지를 위해 코드에 `NanumGothic`(나눔고딕) 폰트가 설정되어 있습니다. 실행 환경(OS 또는 배포 서버)에 나눔고딕 폰트가 설치되어 있어야 한글이 정상적으로 출력됩니다.
- **Ubuntu / Debian (또는 Streamlit Cloud `packages.txt` 활용 시)**:
  ```bash
  sudo apt-get update && sudo apt-get install -y fonts-nanum
  ```
- **Windows / macOS**: 나눔고딕 폰트 다운로드 및 시스템 폰트 등록 (필요시 Matplotlib 폰트 캐시 초기화)

---

## 🚀 설치 및 실행 방법

### 1. 필수 라이브러리 설치
프로젝트 폴더에서 아래 명령어를 실행하여 필요한 패키지를 설치합니다.

```bash
pip install streamlit pandas numpy matplotlib requests
```

*(선택 사항) `requirements.txt` 파일을 만들어 관리하려면 아래 내용을 저장한 뒤 `pip install -r requirements.txt`를 실행하세요.*
```text
streamlit
pandas
numpy
matplotlib
requests
```

### 2. Streamlit Secrets 설정 (API 인증키 등록)
보안을 위해 API 인증키는 코드에 직접 노출하지 않고 `st.secrets`로 관리합니다. 프로젝트 루트 디렉터리에 `.streamlit` 폴더를 생성하고, 그 안에 `secrets.toml` 파일을 만든 뒤 발급받은 인증키를 입력합니다.

**파일 경로**: `.streamlit/secrets.toml`
```toml
seoulkey = "발급받은_서울열린데이터광장_API_인증키"
```

### 3. 애플리케이션 실행
터미널에서 아래 명령어를 입력하여 웹 애플리케이션을 실행합니다.

```bash
streamlit run subwayapp.py
```
실행 후 브라우저가 자동으로 열리며 `http://localhost:8501`에서 대시보드를 확인할 수 있습니다.

---

## 📂 프로젝트 구조 예시

```text
📦 project-root
 ┣ 📂 .streamlit
 ┃ ┗ 📜 secrets.toml       # 서울 열린데이터광장 API 키 설정 파일 (Git 업로드 제외 권장)
 ┣ 📜 subwayapp.py         # 메인 Streamlit 웹 애플리케이션 코드
 ┣ 📜 requirements.txt     # (선택) 파이썬 패키지 목록
 ┗ 📜 README.md            # 프로젝트 설명 문서
```

---

## 📊 데이터 출처 및 참고 사항

- **데이터 출처**: [서울 열린데이터광장 - 서울시 지하철호선별 역별 승하차 인원 정보](https://data.seoul.go.kr/dataList/OA-12914/S/1/datasetView.do)
- **조회 가능 일자 안내**: 공공데이터 포털의 데이터 업데이트 주기(통상 3~4일 전 데이터까지 반영)에 따라, 미래 일자나 아직 집계되지 않은 최신 일자를 선택할 경우 *"해당 사용일자의 데이터가 없습니다. 다시 선택해주세요."* 안내 문구가 표시됩니다.