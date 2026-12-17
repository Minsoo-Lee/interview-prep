# interview-prep

신입 Java/Spring Boot 백엔드 면접 준비를 위한 9주 학습 저장소입니다.
매일 Java, CS, DB, AI 백엔드 복습을 공부하고, 직접 작성한 실험 코드와 실습 SQL, 코딩테스트 풀이를 이곳에 쌓습니다.

## 하루 구성

- Java 1시간
- CS, DB, AI 백엔드 복습 중 하나 1시간 (돌아가며 진행)
- 마무리 퀴즈 20~30분
- 코딩테스트 1문제 40분 (프로그래머스, Java)

## 폴더 구조

```
interview-prep/
├─ README.md
├─ .gitignore
├─ java-study/                 Gradle 프로젝트
│   └─ src/main/java/
│       ├─ lab/week1/day1/     Java 실험
│       └─ codingtest/week1/   프로그래머스 풀이
├─ sql/week1/day1.sql          DB 실습 SQL
└─ ai-review/                  RAG, Agent 다시 구현 (Spring Boot 프로젝트)
```

- Java 실험: `java-study/src/main/java/lab/week1/day1/CollectionLab.java`
- 코딩테스트: `java-study/src/main/java/codingtest/week1/Phoneketmon.java`
  - 파일 이름은 영어로 쓰고, 문제 이름과 접근 방식은 파일 맨 위 주석에 적습니다
- DB 실습: `sql/week1/day1.sql`
- ai-review: 1주차 5일차(RAG 처음 다시 구현하는 날)에 Spring Initializr로 생성합니다

CS는 코드보다 개념 정리가 중심이라 노션에 정리합니다.

## 9주 진도

| 주차 | Java | CS | DB | AI 백엔드 복습 | 코딩테스트 |
| --- | --- | --- | --- | --- | --- |
| 1주차 | 컬렉션 | HTTP 복습 | 인덱스 개념 | RAG 문서 로딩, 청킹 | 해시 |
| 2주차 | 제네릭 | TCP 연결 | 실행 계획 | 임베딩, 벡터 저장 | 스택과 큐 |
| 3주차 | 람다, 스트림 시작 | TCP 신뢰성 | 트랜잭션, 격리 수준 | 검색, 프롬프트 조립 | BFS와 DFS |
| 4주차 | 스트림 | 운영체제 시작 | 격리 수준 실습 | RAG 전체 구현 | 정렬 |
| 5주차 | 예외, 불변 객체 | 프로세스와 스레드 | 락, MVCC | Agent 앞부분 | 그리디 |
| 6주차 | 동시성 1 | 스케줄링, 동기화 | (CS로 전환) | Agent 중간 부분 | 해시 |
| 7주차 | 동시성 2 | 동기화, 데드락 | | Agent 뒷부분 | 스택과 큐 |
| 8주차 | JVM 메모리 | 메모리 관리, 가상 메모리 | | Agent 전체 구현 | BFS와 DFS |
| 9주차 | GC, 전체 복습 | 페이지 교체, 전체 복습 | | RAG와 Agent 종합 | 정렬 |

## 실행 환경

- JDK 21
- Gradle (Groovy DSL)
- IntelliJ IDEA
- MySQL: Docker 컨테이너, 실습용 데이터베이스는 `study`
- ai-review: Spring Boot, Spring AI

## 커밋 규칙

하루 공부를 마치면 한 번 커밋합니다. 메시지는 `접두사(범위): 내용` 형식으로 씁니다.

| 접두사 | 쓰는 때 | 예시 |
| --- | --- | --- |
| `chore` | 초기 설정, 빌드 설정, .gitignore | `chore: 프로젝트 초기 설정` |
| `docs` | README, 문서 수정 | `docs: README 폴더 구조 수정` |
| `study` | 그날 실험 코드와 SQL | `study(1주차 1일차): 컬렉션 실험, 인덱스 실습` |
| `solve` | 코딩테스트 풀이 | `solve(해시): 폰켓몬` |
| `fix` | 잘못 짠 코드 수정 | `fix(1주차 1일차): 실험 2 출력 순서 수정` |
| `refactor` | 같은 문제를 더 나은 방법으로 다시 풀기 | `refactor(해시): 완주하지 못한 선수 개선` |

- 범위는 공부면 `N주차 N일차`, 코딩테스트면 유형으로 씁니다
- 실험 코드에는 실행 결과를 주석으로 남깁니다
- API 키는 커밋하지 않습니다. 환경 변수로 넣고, 로컬 설정 파일은 `.gitignore`에 넣습니다

## .gitignore

- 루트 `.gitignore`: IDE 설정(`.idea/`), Mac 파일(`.DS_Store`), API 키가 든 로컬 설정 파일만 제외합니다
- `java-study/.gitignore`, `ai-review/.gitignore`: 각 프로젝트의 빌드 파일(`build/`, `.gradle` 등)을 제외합니다. 프로젝트를 만들 때 자동으로 생깁니다

## 참고 자료

| 과목 | 자료 |
| --- | --- |
| Java | 이펙티브 자바, 모던 자바 인 액션, JDK 공식 문서 |
| CS | 김영한 HTTP 웹 기본 지식, KOCW 이석복 컴퓨터네트워크, KOCW 반효경 운영체제 |
| DB | 쉬운코드 유튜브, 혼자 공부하는 MySQL, MySQL 공식 문서 |
| 코딩테스트 | 프로그래머스 |