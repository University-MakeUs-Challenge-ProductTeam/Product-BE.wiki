# Flyway란?

> Flyway는 데이터베이스 스키마와 초기 데이터를 버전별로 관리해주는 마이그레이션 도구입니다.
> 

프로그래머는 늘 말합니다.

“코드는 git으로 버전 관리해야지!”

그런데…

데이터베이스는?

테이블 구조가 언제 어떻게 바뀌었는지, 누가 무슨 데이터를 넣었는지… 전혀 추적이 안 됩니다.

→ 이걸 해결하는 게 **Flyway**입니다.

---

## 왜 Flyway가 꼭 필요한가?

### 1. 손으로 테이블 만들고 seed data 넣는 건 이제 그만합시다.

| 전통 방식 (비추천) | 문제점 |
| --- | --- |
| 로컬에서 테이블 직접 생성 | 환경마다 스키마 불일치 |
| seed data 쿼리 파일 수동 실행 | 누락, 중복, 순서 꼬임 |
| git에는 소스만 있고, DB 상태는 모름 | 코드와 DB 불일치로 버그 발생 |

### 2. Flyway 도입 후

| 변화 | 설명 |
| --- | --- |
| 모든 DB 변경을 `.sql` 파일로 관리 | 코드와 DB 완벽 동기화 |
| 버전별 마이그레이션 (`V1__`, `V2__`) | 언제, 누가, 무슨 변경을 했는지 추적 가능 |
| dev/prod 환경에서도 재현 가능 | 운영 DB에 수동 작업 필요 없음 |
| seed data도 안전하게 관리 가능 | 운영진 계정, 학교, 기수 등 |

---

## 이 프로젝트에서 Flyway를 어떻게 쓸까?

- `ddl-auto: none` 으로 설정 → Hibernate가 자동으로 테이블 만들지 않음
- `Flyway`가 모든 테이블/컬럼/데이터를 직접 생성 및 삽입함
- 마이그레이션 SQL 파일은 모두 `src/main/resources/db/migration` 아래에 위치
- 환경별 마이그레이션도 분리 가능:
    
    `common`, `local`, `dev`, `prod` 폴더
    

---

## 예시 구조

```
db/
└─ migration/
   ├─ common/
   │   ├─ V1__create_tables.sql
   │   └─ V2__insert_common_seed.sql
   ├─ local/
   │   └─ V3__local_admin_seed.sql
   └─ dev/
       └─ V4__dev_admin_seed.sql

```

---

## V1__create_tables.sql은 왜 중요한가?

- 이 파일 하나로 **모든 테이블과 제약 조건이 생성됨**
- Hibernate 대신 이 파일이 DB 구조의 기준이 됨
- **초기 환경을 재현하거나 테스트할 때 핵심 파일**
- 이 파일은 절대 수정하지 않고, 변경은 `V2`, `V3` 등 다음 파일에서 관리

---

## V1 파일을 쉽게 만드는 법 (DataGrip 기준)

1. DB에 Hibernate로 테이블 먼저 생성 (한 번만)
2. DataGrip에서 테이블들 선택 → 우클릭 → `SQL Scripts > SQL Generator`
3. Type: `DDL`, include FK ✔ 체크
4. 복사해서 `V1__create_tables.sql`에 붙여넣기

→ 이후부터 `ddl-auto: none`으로 바꾸고 Flyway로만 스키마 관리

---

### 기존 테이블 컬럼이 바뀌면 어떻게 처리할까요?

예: `member` 테이블에 `nickname` 컬럼을 `NOT NULL`로 바꾸고 싶다면?

답: **기존 마이그레이션을 수정하는 게 아니라, 새로운 마이그레이션 파일을 추가해야 합니다!**

📌 예시:

```bash
V5__alter_member_make_nickname_not_null.sql
```

내용:

```sql
ALTER TABLE member
MODIFY COLUMN nick_name VARCHAR(255) NOT NULL;
```

### 왜 새로운 마이그레이션으로 해야 할까요?

| 이유 | 설명 |
| --- | --- |
| Flyway는 이미 실행된 `V1~V3`의 **파일 내용까지 기록**함 | 수정하면 validation 에러 발생 |
| **데이터 이력 보존**이 핵심 | 어떤 변경이 언제 일어났는지 추적 가능해야 함 |
| 협업/배포/운영 환경에서 안전함 | 실수 방지, 되돌리기 쉬움 |

## 마이그레이션 파일 작성 규칙

| 상황 | 해야 할 파일 |
| --- | --- |
| 새로운 테이블 추가 | `Vn__create_XXX.sql` |
| 컬럼 추가 | `Vn__add_column_to_XXX.sql` |
| 컬럼 삭제 | `Vn__drop_column_from_XXX.sql` |
| 제약 조건 변경 | `Vn__alter_constraint_XXX.sql` |
| seed 데이터 추가 | `Vn__insert_seed_XXX.sql` |

---

### **이미 `V1~V3`까지 있는데, 새로운 테이블 추가하면 `V몇`으로 해야 할까요?**

답: **`V4`로!**

Flyway는 파일 이름의 **버전 번호를 기준으로 순서를 정해서 실행**합니다.

현재 `V1`, `V2`, `V3`가 있다면, 다음은 반드시 **`V4__`** 이어야 합니다.

예시:

```bash
V4__create_new_table_member_score.sql
```

> ✅ Flyway는 V4를 V3 다음에 자동 실행해줌
> 
> 
> ❌ `V2_1`, `V3a` 같은 건 안 됨 (문법에 안 맞음)
> 

## 버전 관리 규칙

- 파일명은 반드시 `V<숫자>__설명.sql` 형식
    - `__`(언더스코어 2개) 꼭 붙여야 함!
- 숫자는 순차 증가 (`V1`, `V2`, `V3`, …)
- 충돌 방지를 위해 팀원끼리 협의해서 영역 분배 가능
    - 예: `V100~V199`은 백엔드 팀 전용 등

---

## Flyway 사용 시 주의점

| ❌ 하지 말 것 | 이유 |
| --- | --- |
| 이미 실행된 `V1` 파일 수정 | Flyway validation 에러 발생 |
| 같은 버전 번호로 새 파일 추가 | 충돌 발생 |
| 환경별 디렉토리 없이 모든 seed를 `common`에 몰아넣기 | 운영에 민감한 데이터가 들어갈 수 있음 |

---

## 환경 분리 전략

- `common/`: 모든 환경 공통
- `local/`: 개발자 로컬용
- `dev/`: 개발 서버용
- `prod/`: 운영 서버용 (민감한 계정 정보 포함 가능)

→ Spring의 `flyway.locations`에 프로필 따라 동적으로 지정

```yaml
spring:
  profiles:
    active: local

  flyway:
    locations: classpath:db/migration/common,classpath:db/migration/local
```

---

## 마이그레이션 테스트 방법

- 처음부터 DB 초기화 후 테스트:

```bash
./gradlew flywayClean flywayMigrate
```

- 실패한 마이그레이션 복구:

```bash
./gradlew flywayRepair
```

- 실행 이력 확인:

```sql
SELECT * FROM flyway_schema_history;
```

---

## PR 체크리스트 (Flyway)

- [ ]  테이블/컬럼 변경이 있다면 새 `.sql` 파일을 만들었는가?
- [ ]  파일명은 `Vn__설명.sql` 형식인가?
- [ ]  `V1__create_tables.sql`을 직접 수정하지 않았는가?
- [ ]  환경별 데이터는 각 폴더(`local/`, `prod/`)에 맞게 넣었는가?
- [ ]  마이그레이션 실행 시 정상 동작하는가?

---

## 팀 Flyway 정책 요약

| 항목 | 규칙 |
| --- | --- |
| DDL 자동 생성 | ❌ `ddl-auto: none` 고정 |
| 테이블/컬럼 추가 | ➕ 새 마이그레이션 작성 |
| 환경별 계정 분리 | `local`, `prod` 디렉토리 분리 |
| 실패한 마이그레이션 | `repair` 명령으로 복구 |
| 협업 시 충돌 방지 | 버전 영역 나눔 or 사전 공유 필수 |

---