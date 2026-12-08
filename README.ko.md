# AI News Crawler

[English README](README.md)

AI News Crawler는 공개 기술 뉴스와 개발 자료를 수집하고, 선택적으로 LLM 분석을 거쳐 PDF 및 XLSX 기술 동향 리포트로 만드는 Python 프로젝트입니다. 수집, 정제, 분석, 리포트 생성, 전달 단계를 분리해 반복 가능한 파이프라인으로 구성했습니다.

**데모:** [데모 영상 보기](https://github.com/user-attachments/assets/89b7d284-a93e-4390-adac-8e9c6647b418)

## 주요 기능

- RSS 피드와 GitHub API를 통해 공개 자료를 수집합니다.
- URL 정규화, 필수 필드 검증 및 중복 제거를 수행합니다.
- LLM을 활용해 요약, 분류, 키워드 및 실무 적용 포인트를 생성합니다.
- 중요도 기준으로 자료를 선별합니다.
- PDF 리포트, XLSX 워크북, JSON 실행 로그를 생성합니다.
- 설정된 SMTP를 통해 발송하거나 수동 전달용 EML 파일을 생성합니다.
- LLM 요청이 실패하거나 사용할 수 없을 때 규칙 기반 대체 분석으로 파이프라인을 이어갑니다.
- 외부 자료 수집 없이 Streamlit 화면과 리포트 형식을 확인할 수 있도록 샘플 데이터를 제공합니다.

## 처리 흐름

~~~text
RSS / GitHub API / 샘플 데이터
             |
             v
          Collector
             |
             v
         Preprocess
   URL 정규화 / 필드 검증
        / 중복 제거
             |
             v
         LLM Insight
   요약 / 분류 / 키워드
       / 실무 적용 포인트
             |
       +-----+------+
       |            |
       v            v
     LLM 응답     백업 규칙
       |            |
       +------+-----+
              |
              v
        Report Generator
          |     |     |
          v     v     v
         PDF   XLSX  JSON
              |
              v
          이메일 / EML
~~~

## 기술 스택

- Python
- Streamlit
- Playwright 및 BeautifulSoup
- Pandas
- ReportLab 및 openpyxl
- OpenRouter API
- SMTP 이메일 발송

## 요구 사항

- Python 3.10 이상
- 설정한 공개 자료 소스에 접근할 네트워크
- LLM 분석을 사용하는 경우 OpenRouter API 키
- 이메일을 직접 발송하는 경우 SMTP 설정

## 데모 실행

Linux 또는 macOS:

~~~bash
chmod +x scripts/run_demo.sh
./scripts/run_demo.sh
~~~

스크립트는 가상환경을 만들고 의존성을 설치한 뒤, 필요한 경우 .env.example을 .env로 복사하고 Streamlit 애플리케이션을 실행합니다.

Streamlit이 출력하는 로컬 주소를 브라우저에서 엽니다. 외부 기사를 수집하지 않고 화면을 확인하려면 사이드바에서 샘플 데이터를 선택합니다. LLM 분석을 사용하려면 OpenRouter API 키를 입력합니다.

## 환경 설정

프로젝트 루트에 .env 파일을 생성합니다.

~~~dotenv
OPENROUTER_API_KEY=발급받은_API_키
OPENROUTER_MODEL=openrouter/free
~~~

현재 세션에서는 Streamlit 사이드바에서도 API 키와 모델을 입력할 수 있습니다.

활성 자료 소스 목록은 config/sources.json에서 관리합니다. SMTP 발송 설정은 환경변수로 읽으며, 사용하는 메일 서비스에 맞게 호스트, 포트, 인증정보, 발신자 및 수신자를 지정합니다.

API 키, SMTP 인증정보, 개인 환경설정 파일은 Git에 커밋하지 마세요.

## 결과물

각 실행 결과는 outputs/ 아래의 실행 시각별 폴더에 저장됩니다.

- PDF 기술 동향 리포트
- 수집 및 분석 항목이 포함된 XLSX 워크북
- 소스 상태, 파이프라인 지표, 경고, 분석 결과가 담긴 JSON 실행 로그
- 수동 발송을 준비한 경우 EML 파일

## 신뢰성과 데이터 처리

- URL 정규화와 중복 검사를 통해 중복 자료를 줄입니다.
- 필수 필드 검증을 통과하지 못한 자료는 분석 전에 제외합니다.
- 사용할 수 있는 원천 자료가 남아 있으면 LLM 호출 실패 시 규칙 기반 대체 분석으로 리포트 생성을 이어갑니다.
- 샘플 자료는 데모 데이터로 표시하며 실제 기사로 취급하지 않습니다.
- 생성된 요약과 제안은 실제 업무에 활용하기 전에 원문 링크와 대조해 확인해야 합니다.

## 저장소 구조

~~~text
app.py                  Streamlit 애플리케이션
config/                 자료 소스 설정
public/                 정적 자산
scripts/                데모 및 유틸리티 스크립트
src/                    수집, 전처리, LLM, 리포트, 발송 모듈
tests/                  자동화 테스트
~~~

## 라이선스

적용되는 라이선스가 있다면 저장소의 LICENSE 파일을 확인하세요.
