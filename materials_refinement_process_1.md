# 교안 정제 작업 진행 과정

## 1. 출발점: 방대한 교안과 반복 설명 문제

현재 디렉터리의 작업은 단순히 Markdown 교안을 짧게 줄이는 작업이 아니라, 웹 개발 교육 교안 전체에서 반복 설명과 흐름 단절을 찾아 학습 부담을 낮추는 정제 작업으로 구성되어 있다.

교육의 중심 맥락은 AI Assistant를 활용한 바이브코딩 웹 개발 수업이다. 1일차 교안은 FastAPI, SQLite, React, Vite, TailwindCSS, API, DB, Frontend, Backend 같은 웹 개발 구성 요소를 개념적으로 설명하고, 2일차 교안은 이를 실제 프로젝트 구현 흐름으로 연결한다.

문제의식은 다음과 같다.

- 같은 개념이 여러 교시에서 반복 등장한다.
- 반복이 모두 나쁜 것은 아니지만, 같은 수준과 같은 목적의 설명이 길게 반복되면 학습자가 부담을 느낀다.
- 일부 recap은 필요하지만, recap이 새로운 정의처럼 길어지면 흐름을 해친다.
- AI에게 개발을 지시하는 역량을 키우려면 개념 설명, 예시, 실습 연결의 역할이 분명해야 한다.

따라서 정제의 목표는 단순 삭제가 아니라, 각 설명의 역할을 분명히 하고 앞뒤 교시가 자연스럽게 이어지도록 재배치하거나 축약하는 것이다.

## 2. 분석 기준 수립: 키워드가 아니라 설명 역할 보기

초기 기준은 `Material_Organization_Strategies.md`, `materials_analysis.format.md`, `AGENTS.md`에 정리되어 있다. 핵심 아이디어는 키워드 빈도만으로 중복을 판단하지 않는 것이다.

예를 들어 `API`, `DB`, `React`, `JSON` 같은 단어가 여러 번 등장하는 것은 교육 구조상 자연스럽다. 중요한 것은 같은 topic이 어느 위치에서 어떤 역할로 등장하는지다.

분석에서 사용한 주요 role은 다음과 같다.

- `first_introduction`: 개념을 처음 소개한다.
- `definition`: 개념의 의미와 구성 요소를 정의한다.
- `example`: 예시나 사례로 보여준다.
- `practice_link`: 이후 실습이나 다른 교시로 연결한다.
- `recap`: 앞 내용을 짧게 다시 정리한다.
- `repeat`: 같은 수준과 같은 목적의 반복 설명 후보로 본다.
- `warning`, `comparison`, `transition`: 주의점, 비교, 전환 역할을 구분한다.

이 기준 때문에 같은 topic이 반복되어도 무조건 삭제하지 않는다. 소개, 정의, 예시, 실습 연결, recap처럼 역할이 다르면 유지 후보가 된다. 반대로 표현만 바뀌었지만 설명 목적과 수준이 같으면 중복 후보로 본다.

## 3. 자료 구조화: source manifest와 topic base

정제 작업은 원본 Markdown을 바로 수정하는 방식이 아니라, 먼저 분석 산출물을 만드는 방식으로 진행되었다.

`설명서.md`와 `.agents/skills/`의 스킬 구성을 보면 전체 분석 파이프라인은 다음 순서로 설계되어 있다.

1. `plan-materials-workflow`: 전체 작업 순서와 가드 정책을 `analysis/_workflow/materials_workflow.json`에 기록한다.
2. `prepare-materials-sources`: 분석 대상 Markdown을 찾고, 파일 순서와 해시, heading tree를 `analysis/_workflow/source_manifest.json`에 저장한다.
3. `build-topic-base`: 전체 교안에서 공통 topic 사전을 만들어 `analysis/_global/topic_base.json`에 저장한다.
4. `analyze-materials`: 파일별로 topic occurrence, role, line range를 분석해 `analysis/<encoded-path>/materials_analysis.json`을 만든다.
5. `apply-topic-base-updates`: 파일별 분석 결과를 바탕으로 topic base 보정 사항을 기록한다.
6. `analyze-cross-file-relations`: 파일 간 topic 흐름, 반복 그룹, 관계 그래프를 `analysis/_global/cross_file_relations.json`으로 만든다.
7. `finalize-materials-workflow`: JSON 정합성, source hash, 참조 무결성을 검증한다.

현행 `analysis/_workflow/materials_workflow.json`의 source scope는 `day1/**/*.md`이며, 분석 대상은 다음 8개 파일이다.

- `day1/session01.md`
- `day1/session02.md`
- `day1/session03.md`
- `day1/session04.md`
- `day1/session05.md`
- `day1/session06.md`
- `day1/session07.md`
- `day1/session08.md`

`source_manifest.json`은 각 파일의 `source_path`, `encoded_path`, `source_order`, `sha256`, heading별 line range와 section ID를 기록한다. 이 구조 덕분에 이후 분석 결과가 원문 어느 위치를 가리키는지 추적할 수 있다.

## 4. 파일별 분석: occurrence와 role 기록

파일별 분석 결과는 `analysis/day1__sessionXX/materials_analysis.json`에 저장되어 있다. 각 파일에서 topic이 어느 section과 line range에 등장하는지, 그리고 그 위치의 설명 역할이 무엇인지 기록하는 방식이다.

세션별 분석 규모는 다음과 같다.

| 세션 | 중심 내용 | sections | occurrences |
| --- | --- | ---: | ---: |
| `day1/session01.md` | AI Build LAB의 목표, AX/DX 구분, 웹 기반 업무도구 학습 흐름 | 21 | 199 |
| `day1/session02.md` | 웹 애플리케이션 구조, Frontend/Backend/API/DB의 역할 | 40 | 314 |
| `day1/session03.md` | Backend와 Server Application, FastAPI, API 요청/응답 흐름 | 27 | 416 |
| `day1/session04.md` | 엑셀식 사고에서 DB/ERD 중심 사고로 전환 | 43 | 178 |
| `day1/session05.md` | 사용자가 보는 화면, React/UI, 화면 구성 요소 | 23 | 167 |
| `day1/session06.md` | 화면 개발 도구 체인, Vite/CSS/Tailwind/Frontend 개발 흐름 | 25 | 243 |
| `day1/session07.md` | 화면과 서버의 대화, API/JSON/HTTP 요청 응답 | 43 | 570 |
| `day1/session08.md` | 1-7교시 웹앱 구조 재연결과 전체 흐름 요약 | 32 | 470 |

이 단계의 핵심은 `repeat`를 곧바로 삭제 대상으로 보지 않는 것이다. `repeat`는 “원문을 확인해야 할 후보”이다. 실제 중복 여부는 해당 line range 주변 문맥을 읽고, 그 설명이 정의인지, 예시인지, 실습 연결인지, recap인지 다시 판단해야 한다.

## 5. 세션·파일 간 관계 분석: flow와 duplicate group

파일별 분석만으로는 교시 간 흐름을 판단하기 어렵다. 그래서 `analysis/_global/cross_file_relations.json`에서 전체 관계 그래프를 만들었다.

현재 확인된 주요 수치는 다음과 같다.

- topic: 162개
- graph node: 424개
- graph edge: 5439개
- duplicate group: 74개
- topic flow: 115개

이 관계 그래프의 목적은 다음 세 가지다.

- 같은 topic이 교시 순서상 어떻게 이동하는지 본다.
- 같은 role의 반복 occurrence가 여러 파일에 흩어져 있는지 본다.
- 중복 후보를 사람이 검토할 수 있는 line range 목록으로 묶는다.

예를 들어 `API`, `Frontend`, `DB`, `React`, `AI` 같은 topic은 여러 교시에 걸쳐 많이 반복된다. 하지만 이 반복은 웹앱 구조 학습상 필요한 scaffold일 수도 있다. 따라서 `duplicate_groups`는 자동 판정 결과가 아니라 원문 리뷰 대상 목록이다.

관계 그래프에서 중요한 판단 원칙은 다음과 같다.

- 처음 소개와 상세 정의가 분리되어 있으면 유지 후보다.
- 개념 설명과 예시가 분리되어 있으면 유지 후보다.
- 이론 설명과 실습 연결이 분리되어 있으면 유지 후보다.
- 뒤 섹션에서 앞 내용을 짧게 상기시키는 것은 recap으로 유지할 수 있다.
- 같은 수준의 정의가 여러 번 길게 반복되면 축약 또는 통합 후보다.
- 뒤에서 다시 설명하지만 앞 설명과 연결되지 않으면 연결 강화 후보다.

## 6. 검토 우선순위화: keyword relevance report와 시각화

분석 결과를 사람이 바로 검토할 수 있도록 `analysis/session_reports/` 아래에 세션별 키워드 연관도 보고서가 만들어졌다.

대표적으로 `analysis/session_reports/index.md`는 각 세션의 중심 내용과 상위 토픽을 요약한다. 여기서 검토 우선순위가 높은 세션으로 `session07`, `session08`, `session03`이 제시된다. occurrence 수가 많고, API/JSON/HTTP/React/Backend 같은 핵심 개념이 반복해서 등장하기 때문이다.

`session02`는 repeat role이 많은 구조 설명 세션으로 분류되어 있다. 웹앱 구조의 정의와 반복 복습을 분리해서 검토해야 한다.

`session08`은 1-7교시를 재연결하는 recap 세션이다. 따라서 반복 자체가 의도된 성격을 갖는다. 이 세션은 삭제보다 요약화와 연결 문장 개선을 우선해야 한다.

추가로 `ANALYSIS_VISUALIZATION_APP_GUIDE.md`, `analysis_app.html`, `scripts/build_analysis_app.py`가 존재한다. 이는 분석 JSON을 사람이 탐색하기 쉬운 단일 HTML 앱으로 묶기 위한 장치다. 즉, 이 작업은 단순 텍스트 리뷰가 아니라 그래프, role 분포, topic flow, duplicate group을 시각적으로 검토하는 방식까지 염두에 두고 진행되었다.

## 7. 청킹 기반 정제 후보 도출

파일별 section 단위 분석 이후에는 더 작은 의미 단위로 교안을 나누는 `chunk-prune-candidates` 단계가 추가되었다.

각 `analysis/day1__sessionXX/chunk_prune_candidates.json`은 section보다 작은 chunk를 만들고, 다음 기준으로 제거 또는 축약 후보를 평가한다.

- `core_relevance`: 해당 세션의 중심 topic과 얼마나 관련 있는가
- `instructional_value`: 학습 흐름상 가치가 있는가
- `redundancy`: 같은 수준의 설명이 다른 곳에 반복되는가
- `cut_safety`: 제거했을 때 앞뒤 chunk가 자연스럽게 이어지는가
- `dependent_chunks`: 뒤에서 참조하는 내용이 있어 제거하면 안 되는가
- `suggested_bridge`: 줄이거나 제거할 때 필요한 연결 문장 아이디어

현재 확인된 chunk 후보 수는 다음과 같다.

| 세션 | chunks | prune candidates |
| --- | ---: | ---: |
| `day1/session01.md` | 30 | 5 |
| `day1/session02.md` | 42 | 13 |
| `day1/session03.md` | 30 | 6 |
| `day1/session04.md` | 43 | 7 |
| `day1/session05.md` | 24 | 4 |
| `day1/session06.md` | 29 | 7 |
| `day1/session07.md` | 36 | 5 |
| `day1/session08.md` | 32 | 10 |

이 단계의 핵심은 section 전체를 잘라내는 것이 아니라, 의미 단위로 줄일 수 있는 부분을 찾는 것이다. 예를 들어 학습 목표 표가 뒤의 설명 흐름을 거의 그대로 다시 나열한다면 축약 후보가 된다. 장비 소개나 배경 설명이 세션 핵심과 멀고 앞뒤 연결이 안전하다면 제거 후보가 된다.

## 8. 실제 정제 원칙: 삭제보다 역할 재분리

`.agents/skills/dedupe-materials/SKILL.md`와 `.agents/skills/apply-prune-candidates/SKILL.md`를 보면 실제 정제는 매우 보수적으로 설계되어 있다.

절차는 다음과 같다.

1. 세션별 keyword relevance report에서 중심 내용과 반복 우선 토픽을 확인한다.
2. `materials_analysis.json`에서 `repeat` occurrence와 section line range를 찾는다.
3. `cross_file_relations.json`에서 같은 topic의 flow와 duplicate group을 확인한다.
4. `chunk_prune_candidates.json`에서 세부 chunk의 core relevance, redundancy, cut safety를 본다.
5. 원본 Markdown의 해당 line range와 주변 문맥을 직접 읽는다.
6. 같은 섹션 내부의 문단, 목록, 표, 예시, admonition 단위 반복도 별도로 확인한다.
7. 설명의 현재 role을 다시 판단한다.
8. 유지, 축약, 통합, 이동, 연결 강화, 역할 재분리 중 하나 이상의 조치를 적용한다.

권장 조치의 방향은 다음과 같다.

- `유지`: 역할이 다르거나 짧은 recap으로 필요하다.
- `축약`: 핵심만 남기고 반복 정의나 장황한 예시를 줄인다.
- `통합`: 같은 역할의 설명을 한 섹션으로 모은다.
- `이동`: 현재 위치보다 뒤 교시나 관련 섹션에서 설명하는 것이 자연스럽다.
- `연결 강화`: 반복 설명을 줄이고 앞서 다룬 내용과의 관계를 안내한다.
- `역할 재분리`: 소개, 정의, 예시, 실습 연결, recap의 책임을 분명히 나눈다.

이 원칙 때문에 정제 작업은 “많이 줄이는 것”보다 “같은 수준의 설명을 반복해서 읽지 않게 하는 것”에 초점이 있다.

## 9. 현재 디렉터리에서 보이는 산출물별 의미

현재 디렉터리의 주요 산출물은 다음과 같이 해석할 수 있다.

| 경로 | 의미 |
| --- | --- |
| `day1/` | 현재 정제 대상 또는 현행 1일차 교안 |
| `day2/` | 2일차 실습 중심 교안 |
| `day1_dedup_copy/` | 비교, 백업, 또는 중간본 성격의 교안 복사본 |
| `analysis_0601_ignored/` | 2026-06-01경의 초기 파일별 분석 실험 산출물 |
| `analysis/` | 현행 분석 산출물과 청킹 후보가 모인 주 작업 디렉터리 |
| `analysis_after_chunking/` | 청킹 후보 생성 이후 상태를 보존한 스냅샷 성격의 디렉터리 |
| `.agents/skills/` | 분석, 관계 생성, 청킹, 정제 적용을 위한 로컬 스킬 정의 |
| `Material_Organization_Strategies.md` | 교안 분석과 정리 전략의 원칙 문서 |
| `materials_analysis.format.md` | 분석 JSON 포맷 설계 문서 |
| `ANALYSIS_VISUALIZATION_APP_GUIDE.md` | 분석 결과 시각화 앱을 위한 데이터 가이드 |
| `analysis_app.html` | 분석 JSON을 내장한 단일 HTML 시각화 앱 |
| `Feedback.md` | 이전 실행에서 사용자 의도와 맞지 않았던 점과 다음 실행 주의사항 |
| `설명서.md` | 분석 워크플로 스킬 순서 요약 |

주의할 점도 있다. 이 디렉터리는 현재 git 저장소가 아니므로 커밋 이력으로 작업 순서를 확정할 수 없다. 여기서 정리한 흐름은 파일 구조, 수정 시각, 워크플로 JSON, 산출물의 내용으로 복원한 것이다.

또한 `day1_dedup_copy/`는 이름만 보면 최종 정제본처럼 보이지만, 현재 줄 수 비교에서는 `day1/`보다 더 긴 파일들이 많다. 따라서 최종 축약본으로 단정하기보다, 비교본이나 중간 백업으로 보는 것이 안전하다.

## 10. 전체 절차 요약

이 교안 정제 작업은 다음 흐름으로 진행되었다고 정리할 수 있다.

1. 교안의 반복 설명과 과도한 분량 문제를 인식했다.
2. 단순 키워드 빈도 대신 topic group과 설명 role을 기준으로 분석하기로 했다.
3. Markdown heading 구조를 기준으로 source manifest를 만들고, 파일 순서와 line range를 고정했다.
4. 전체 교안에서 공통 topic base를 만들었다.
5. 각 파일에서 topic occurrence를 기록하고, section별 role을 분류했다.
6. 세션별 keyword relevance report로 중심 topic과 리뷰 우선 섹션을 뽑았다.
7. cross-file relation graph로 topic flow, repeat edge, duplicate group을 만들었다.
8. 자동 분석 결과를 바로 편집 근거로 쓰지 않고, 원문 line range 검토를 필수 단계로 두었다.
9. section보다 작은 chunk 단위로 core relevance, redundancy, cut safety를 평가했다.
10. 최종 정제는 삭제보다 축약, 통합, 이동, 연결 강화, 역할 재분리를 우선하도록 설계했다.

결론적으로 이 작업의 핵심은 “중복 키워드 제거”가 아니라 “설명의 역할 재배치”이다. 같은 개념이 여러 번 등장하더라도 학습 흐름상 역할이 다르면 유지하고, 같은 수준의 설명이 반복될 때만 줄이거나 연결 문장으로 대체한다. 이를 위해 분석 산출물은 후보를 찾는 도구로 사용하고, 최종 판단은 원문 문맥과 교시 간 흐름을 기준으로 수행하는 구조를 만들었다.
