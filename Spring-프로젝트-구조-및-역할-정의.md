## 도메인 구조 개요

```
umc.product
├── domain
│   ├── member
│   └── notice
└── global
```

- `domain/`: 도메인 기반 관심사 분리. 도메인마다 독립된 비즈니스 계층을 구성
- `global/`: 전역 공통 요소 (예외 처리, 설정, 공통 응답 포맷 등)



## 도메인 구성 및 규칙

```
notice
├── adviser
├── controller
├── converter
│   └── response
├── dto
│   ├── request
│   └── response
├── entity
│   ├── enum
│   └── Notice.java
├── mapper
├── repository
├── service
│   ├── NoticeService.java
│   └── impl
│       └── NoticeServiceImpl.java
└── status

```



## 폴더 및 주요 클래스 역할 정의

### `controller`

- 역할: 클라이언트로부터 들어오는 HTTP 요청을 받아 `adviser`로 전달
- 특징:
    - 오직 `adviser`만 참조함
    - 비즈니스 로직은 절대 포함하지 않음
- 예: `NoticeController.java`



### `adviser`

- 역할: **비즈니스 흐름의 핵심 계층**
    - 여러 도메인의 `service`를 조합하거나, 여러 `mapper`, `converter`를 통해 복합 로직을 처리
- 특징:
    - `mapper`, `converter`, 여러 `service`를 자유롭게 사용 가능
    - `controller`와 `service` 사이의 **중간 조율자** 역할
- 예: `NoticeAdviser.java`



### `service`

- 역할: **단일 도메인 내의 비즈니스 로직을 담당**
- 구성:
    - `인터페이스`: `NoticeService.java`
    - `구현체`: `service/impl/NoticeServiceImpl.java`
        - 반드시 해당 도메인의 `entity`를 반환해야 함
- 특징:
    - 타 도메인에 대한 의존 불가
    - SRP (단일 책임 원칙) 기반 단순 로직 처리



### `converter`

- 역할: `Entity->DTO` 변환
- 특징:
    - `adviser` 계층에서 주로 사용
    - `converter/response`: 응답 변환 전용 분리
- 예: `NoticeConverter.java`, `NoticeResponseConverter.java`



### `dto/request`, `dto/response`

- 역할:
    - `request`: 외부에서 받은 입력값 정의
    - `response`: 클라이언트로 반환할 출력값 정의
- 특징:
    - 컨트롤러에 직접 바인딩됨
    - validation 어노테이션 포함 (`@NotNull`, `@Size` 등)



### `entity`

- 역할: DB 테이블 매핑 객체 (JPA 기준)
- 구성:
    - `Notice.java`: 메인 엔티티
    - `enum/`: Notice에서 사용하는 열거형 (예: 타입, 상태 등)
- 특징:
    - `NoticeServiceImpl`에서 직접 반환되어야 하는 객체



### `mapper`

- 역할: `DTO->Entity`  변환
- 사용처: `service` 계층에서 주로 사용
- 예: `NoticeMapper.java`



### `repository`

- 역할: DB CRUD 인터페이스 (`JpaRepository`, `QueryDSL`등)
- 특징: 도메인 내부의 영속성 계층
- 예: `NoticeRepository.java`



### `status`

- 역할: 도메인 특화된 에러코드 정의
- 예: `NoticeErrorStatus.java`



## global (전역 계층)

- 공통 예외, 응답, 설정 등을 담당
- 예:
    - `GlobalExceptionHandler`
    - `BaseResponse<T>`
    - `SwaggerConfig`
    - `GlobalEnum` 등


## 개발 규칙 요약 (팀 컨벤션)

1. `controller`는 반드시 **자신의 도메인 `adviser`만 참조**
2. 여러 도메인의 서비스 조합은 **반드시 `adviser`에서 수행**
3. 모든 `service`는 **인터페이스 + 구현체로 분리**, 다만 같은 `service` 폴더에 구현
4. 구현체는 `ServiceImpl`로 명명하고 **해당 도메인의 Entity 반환 필수**
5. DTO → Entity 변환은 모두 `mapper` 사용
6. Entity → DTO 변환은 `converter` 통해 `adviser`에서 수행