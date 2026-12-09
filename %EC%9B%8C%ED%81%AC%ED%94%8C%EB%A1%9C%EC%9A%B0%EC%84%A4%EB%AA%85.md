# AI Radar — 워크플로우 설명

## 1. 개요

Make.com을 이용해 TechCrunch의 AI 기술 뉴스를 수집하고, OpenRouter를 통해 한국어로 최대 3줄 이내로 요약한 뒤 Notion 데이터베이스에 자동 저장한다.

- RSS: https://techcrunch.com/category/artificial-intelligence/feed/
- 실행 주기: 매일 오전 9시 (Asia/Seoul, UTC+9)
- 처리량: 실행당 기사 1건, 정상 요약 호출 1회(재시도 제외)

## 2. 워크플로우 구조

![Make.com 워크플로우 구조](./워크플로우구조.png)

```mermaid
flowchart TD
    A[RSS 1] --> B{AI Technology Filter}
    B -->|조건 충족| C[Array aggregator 2]
    C -->|기사 존재| D[Tools 3]
    C -->|빈 집계| X[처리 종료]
    D --> E[HTTP 5 - OpenRouter]
    E -->|정상 응답| F{Valid AI Summary Filter}
    F -->|유효한 요약| G[Notion 6]
    F -->|빈 요약| X
    E -->|요청 오류| H[Retry 9]
    H -->|최대 2회 재시도| E
    H -->|최종 실패| I[미완료 실행 기록 보존]
```

## 3. 단계별 역할

| 단계 | 역할 |
|---|---|
| RSS 1 — Retrieve RSS feed items | TechCrunch AI RSS에서 제목, 링크, 발췌문, 발행일시, 기사 ID 및 태그를 수집한다. |
| AI Technology Filter | 사전에 설정한 AI 기술 뉴스 조건을 충족하는 기사만 통과시킨다. |
| Array aggregator 2 | 필터를 통과한 기사를 배열로 집계한다. 빈 집계 결과는 후속 단계로 전달하지 않는다. |
| Tools 3 — Set variable | 집계된 기사 중 1건을 선택하여 `selected_article` 변수에 저장한다. |
| HTTP 5 — Make a request | 기사 제목과 RSS 발췌문을 OpenRouter API에 전달하여 한국어 최대 3줄 요약을 요청한다. |
| Valid AI Summary Filter | AI 응답의 공백을 제거한 문자열 길이가 0보다 클 때만 저장 단계로 전달한다. |
| Notion 6 — Create a Data Source Item | 기사 정보와 AI 요약을 Notion 데이터베이스에 저장한다. |
| Retry 9 | HTTP 요청 실패 시 5분 간격으로 최대 2회 자동 재시도한다. |

## 4. AI 요약 및 데이터 저장

HTTP 모듈은 `POST https://openrouter.ai/api/v1/chat/completions`를 사용하며, 모델은 `openrouter/free`, temperature는 0.2, max_tokens는 4096으로 설정한다. 요약 결과는 JSON이나 마크다운이 아닌 일반 텍스트로 요청한다.

저장 대상: **AI Radar — News Database**

| Notion 속성 | 매핑 데이터 |
|---|---|
| 제목 | `selected_article.title` |
| AI 요약 | HTTP 응답의 `choices[1].message.content` |
| 원문 링크 | `selected_article.url` |
| 발행일 | `selected_article.dateCreated` |
| 수집일 | `now` |
| 중복 방지 키 | `selected_article.id` |

발행일과 수집일은 시간 정보를 포함하여 저장한다.

## 5. 예외 및 오류 처리

| 상황 | 처리 방식 및 이유 |
|---|---|
| 뉴스 미수집 또는 빈 집계 | 후속 처리를 중단하여 불필요한 AI 호출을 방지한다. |
| AI 요약문 누락 또는 공백 | 필터에서 차단하여 빈 데이터 저장을 방지한다. |
| HTTP 요청 오류 | 5분 간격으로 최대 2회 재시도하여 일시적인 오류에 대응한다. |
| 모든 재시도 실패 | 미완료 실행 기록을 보존하여 사후 검토할 수 있도록 한다. |

## 6. 실행 결과 및 한계

- 수동 실행 테스트에서 RSS 수집, 기사 선택, AI 3줄 요약, 정상 응답 필터 통과 및 Notion 저장을 확인했다.
- 매일 오전 9시 자동 실행을 활성화했다. 실제 예약 실행 및 예외 상황별 동작은 추가 검증이 필요하다.
- RSS가 제공하는 기사 발췌문을 요약하며, 기사 전문 추출은 구현하지 않았다. 본문 추출 요구사항 충족 여부는 추가 확인이 필요하다.
- 기사 고유 ID는 저장하지만 실제 중복 저장 차단은 구현하지 않았다.
- 무료 AI 모델은 요청 제한 및 응답 품질 변동이 발생할 수 있다. 3줄 제한은 프롬프트로 요청하며 별도의 줄 수 검증은 하지 않는다.
- API 키와 토큰은 비공개 인증 설정에 보관하고 제출 문서와 스크린샷에 노출하지 않는다.

## 참고 자료

- `seminar2.pdf`, 2~4페이지: 최종 결과물, 기능 요구사항 및 제약 사항.
- Make.com 시나리오 설정 및 실행 결과, Notion 데이터베이스 저장 결과.
