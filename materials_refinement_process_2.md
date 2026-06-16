# AI Build Lab Materials

비개발자 학습자를 대상으로 DB, Backend, Frontend 기반 웹 애플리케이션 제작 흐름을 설명하는 교안 프로젝트입니다.

이 저장소는 1일차 개념 학습 자료와 2일차 실습 자료를 포함하며, 각 도메인 교안은 참고 목차와 기존 교안을 비교해 중복을 줄이고 이론과 실습의 역할을 분리하는 방식으로 정제되었습니다.

## Project Structure

```text
.
├── day1/        # 1일차 개념 중심 교안
├── day2/        # 2일차 실습 중심 교안
├── complete/    # day1 이론과 day2 실습을 통합한 완성 교안
├── references/  # DB, Backend, Frontend 참고 목차 및 서적 기반 분석 자료
└── Prompts/     # 교안 정제 과정에서 사용한 프롬프트 로그와 프로세스 명세
```

## Main Materials

### Day 1: Concept Lessons

- `day1/session02.md`: 현대 웹 애플리케이션 구조
- `day1/session05.md`: Frontend 화면 구조, React, Component, State, Event
- `day1/session06.md`: Frontend 도구 체인, Node.js, npm, Vite, Tailwind CSS

### Day 2: Hands-on Lessons

- `day2/03.start_data_modeling.md`: 엑셀 데이터를 DB 구조로 변환
- `day2/04.implement_backend.md`: DB를 읽는 Backend API 구현
- `day2/05.implement_frontend.md`: Backend API 데이터를 Frontend 화면에 표시
- `day2/06.feature_add_backend_step.md`: 추가 Backend API 기능 구현
- `day2/07.feature_add_frontend_step.md`: 추가 Frontend 화면 기능 구현

### Complete Lessons

- `complete/session03.md`: DB 이론 + 엑셀-DB 변환 실습 통합 교안
- `complete/session04.md`: Backend 이론 + API 구현 실습 통합 교안

## Refinement Process

교안 정제는 다음 절차를 기준으로 진행되었습니다.

1. 도메인별 기준 목차 확인
2. 기존 교안의 목차와 내용 흐름 비교
3. 중복 내용과 고유 내용 분리
4. day1 이론과 day2 실습의 역할 재정의
5. 기준 목차 흐름에 맞춘 목차 재배열
6. 중복 설명, 과도한 예시, 실습 방해 요소 제거
7. 실습 단계와 AI 프롬프트 형식 표준화
8. 완성본 통합 및 프롬프트 로그 기록

자세한 프로세스 명세는 `Prompts/06_domain_refinement_process_spec.md`에 정리되어 있습니다.

## Domain Guidelines

| Domain | Day 1 Focus | Day 2 Focus |
|---|---|---|
| DB | 모델링, 키, 관계, 정규화, SQLite 기본 개념 | 엑셀 분석, 테이블 설계, DB 생성, 데이터 로드 |
| Backend | Server Application, API, HTTP, JSON, FastAPI 개념 | ORM 모델, API 명세, API 구현, curl/Swagger 검증 |
| Frontend | React, Component, State, Event, 개발 도구 체인 | API 호출, TypeScript 타입, State, Component, 화면 상태 검증 |

## Prompt Logs

`Prompts/` 디렉터리에는 교안 정제 과정에서 사용한 요청 흐름이 기록되어 있습니다.

- `01_session03_db_example_refactor.md`
- `02_session03_day2_integration_prompt_log.md`
- `03_session04_backend_flow_refactor_prompt_log.md`
- `04_session04_backend_practice_prompt_log.md`
- `05_session04_session07_http_merge_prompt_log.md`
- `06_domain_refinement_process_spec.md`

## Teaching Design Principles

- day1은 개념, 용어, 구조, 큰 흐름을 설명하는 자료로 유지합니다.
- day2는 실제 프로젝트 작업, AI 프롬프트, 검증 기준 중심으로 구성합니다.
- 같은 설명이 반복될 경우 개념 설명은 day1에, 실습 절차는 day2에 남깁니다.
- 실습 프롬프트는 완성 코드를 요구하기보다 작업 목표, 키워드, 확인 기준을 제공하는 방식으로 정리합니다.
- DB, Backend, Frontend가 API와 JSON을 중심으로 자연스럽게 연결되도록 구성합니다.

## AI Practice Flow

실습 자료는 AI 코딩 도구와 함께 작업하는 흐름을 전제로 합니다.

```text
계획 확인 -> 구현 요청 -> 실행 및 검증 -> 결과 정리
```

일반적인 실습 단계는 다음 구조를 따릅니다.

1. 단계 목적
2. 작업 내용
3. 프롬프팅에 필요한 키워드
4. AI에게 요청할 프롬프트
5. 결과에서 확인할 항목
6. 통과 기준

## Notes

- 이 프로젝트의 실제 프롬프트 로그 디렉터리 이름은 `Prompts/`입니다.
- `Propts/` 디렉터리는 사용하지 않습니다.
- Markdown 교안은 Mermaid 다이어그램과 admonition 문법을 일부 포함합니다.
