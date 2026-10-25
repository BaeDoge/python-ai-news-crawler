# AI News Crawler

공개 기술 뉴스와 개발 자료를 수집하고, LLM 기반 분석을 거쳐 PDF 및 XLSX 기술 동향 리포트로 만드는 Python 프로젝트입니다. 수집, 정제, 분석, 리포트 생성, 전달 단계를 분리해 반복 가능한 파이프라인으로 구성했습니다.

## 데모

[데모 영상 보기](https://github.com/user-attachments/assets/89b7d284-a93e-4390-adac-8e9c6647b418)

## 해결하려는 문제

여러 기술 뉴스와 공개 자료를 일일이 확인하고 요약하는 반복 작업을 줄이는 것이 목적입니다. 공개 자료를 수집하고 중복과 불필요한 내용을 정리한 뒤, 핵심 요약과 실무 적용 포인트를 포함한 리포트로 변환합니다.

## 주요 기능

- RSS 및 GitHub API 기반 공개 자료 수집
- URL 정규화, 중복 제거, 필수 필드 검증
- LLM을 활용한 요약, 분류, 키워드 및 실무 적용 포인트 생성
- 중요도 기반 자료 선별
- PDF 및 XLSX 리포트와 실행 로그 JSON 생성
- SMTP 발송 또는 EML 파일 생성
- AI 응답 오류나 호출 한도 초과 시 백업 분석 규칙으로 처리 지속
- 샘플 데이터 기반 데모 실행

## 아키텍처

```mermaid
flowchart LR
    A[RSS / GitHub API / Sample Data] --> B[Collector]
    B --> C[Preprocess]
    C --> D[LLM Insight]
    D --> E[Report Generator]
    D -. failure .-> F[Fallback Rules]
    F --> E
    E --> G[PDF]
    E --> H[XLSX]
    E --> I[Run Logs]
    G --> J[Email / EML]
    H --> J
```

| 구성 요소 | 책임 |
| --- | --- |
| Collector | 설정된 소스에서 공개 자료를 수집하고 실행 로그를 기록 |
| Preprocess | URL 정규화, 필수 필드 검증 및 중복 제거 |
| Insight | 요약, 분류, 키워드와 실무 적용 포인트 생성 |
| Report | 중요도에 따라 자료를 선별해 PDF, XLSX 및 JSON 결과 생성 |
| Delivery | 설정에 따라 이메일 발송 또는 EML 파일 생성 |
| Fallback | 모델 호출 또는 출력 형식 오류 시 대체 분석 수행 |

## 기술 스택

- Python
- Playwright, BeautifulSoup
- Pandas
- ReportLab
- Streamlit
- OpenRouter API
- GitHub Actions / cron 기반 실행 환경

## 실행 환경

- Python 3.10 이상
- 외부 공개 자료 수집을 위한 네트워크 접근 권한
- LLM 분석을 사용할 경우 OpenRouter API 키

## 실행 방법

프로젝트 루트에서 데모 스크립트를 실행합니다.

```bash
chmod +x scripts/run_demo.sh
./scripts/run_demo.sh
```

스크립트는 실행 환경을 준비하고 Streamlit 앱을 시작합니다. 앱에서 API 키를 입력한 뒤 전체 파이프라인을 실행할 수 있습니다. 외부 연결 없이 UI와 결과 형식을 확인하려면 샘플 데이터를 선택합니다.

환경 변수 파일을 사용하는 경우 프로젝트 루트의 `.env`에 아래 설정을 추가합니다.

```dotenv
OPENROUTER_API_KEY=your_api_key
OPENROUTER_MODEL=openrouter/free
```

실제 이메일 발송은 조직 또는 메일 제공자가 허용한 SMTP 설정이 필요합니다. 발신 주소, 수신 주소, SMTP 호스트와 인증 정보는 환경 변수로 관리하고 실제 자격 증명은 저장소에 커밋하지 않습니다.

## 결과물

실행 결과는 실행 시각별 디렉터리에 저장됩니다.

- PDF 기술 동향 리포트
- XLSX 데이터 및 분석 결과
- JSON 실행 로그
- 선택적으로 이메일 발송용 EML 파일

샘플 데이터는 파이프라인 검증용이며 실제 기사로 오인하지 않도록 구분합니다.

## 신뢰성과 보안 고려사항

- API 키와 메일 인증 정보를 환경 변수로 관리합니다.
- 외부 LLM에는 공개 자료만 전송하고 개인정보나 비공개 문서를 입력하지 않습니다.
- AI가 생성한 요약은 원문 링크와 대조해 사실을 확인해야 합니다.
- 외부 소스 및 무료 모델의 가용성, 요청 한도, 응답 형식에 따라 실행 결과가 달라질 수 있습니다.
- PDF 생성 및 메일 발송은 실제 환경에 맞는 설정과 권한을 필요로 합니다.

## 라이선스

저장소의 `LICENSE` 파일을 참고하세요.
