# 데이터베이스

기본 개발 DB는 H2 인메모리 `blogdb`입니다. JPA가 엔티티를 기준으로 테이블을 만들고, 이후 `src/main/resources/db/data.sql`을 실행합니다.

## 엔티티 관계

```mermaid
erDiagram
    USER_TB ||--o{ BOARD_TB : writes
    USER_TB {
        Long id PK
        String username UK
        String password
        String email UK
        Timestamp created_at
    }
    BOARD_TB {
        Long id PK
        String title
        String content
        Timestamp created_at
        Long user_id FK
    }
```

회원 한 명이 여러 게시글을 작성하는 논리적 관계입니다. 코드에서는 `Board.user`에만 `@ManyToOne(fetch = FetchType.LAZY)`을 선언한 단방향 관계이며, 조인 컬럼은 `user_id`입니다. `user_id`에 명시적인 `nullable = false` 설정은 없습니다.

## `user_tb`

| 필드 | Java 타입 | 명시된 매핑 및 용도 |
| --- | --- | --- |
| `id` | `Long` | 기본키, `GenerationType.IDENTITY` |
| `username` | `String` | 사용자명, `unique = true` |
| `password` | `String` | 로그인 비밀번호 |
| `email` | `String` | 이메일, `unique = true` |
| `created_at` | `Timestamp` | `@CreationTimestamp` 생성 시각 |

## `board_tb`

| 필드/컬럼 | Java 타입 | 명시된 매핑 및 용도 |
| --- | --- | --- |
| `id` | `Long` | 기본키, `GenerationType.IDENTITY` |
| `title` | `String` | 게시글 제목 |
| `content` | `String` | 게시글 본문 |
| `created_at` | `Timestamp` | `@CreationTimestamp` 생성 시각 |
| `user_id` (`user`) | `User` | 작성자 참조, `@JoinColumn(name = "user_id")` |

문자열 컬럼에 별도의 길이나 `@Lob` 선언은 없습니다. 긴 본문 지원이 필요하면 DB 컬럼 정의와 입력 길이 검증을 함께 검토해야 합니다. DTO의 필수값 검사는 DB의 `NOT NULL` 제약과 별개이며, 엔티티에는 해당 제약이 명시되어 있지 않습니다.

## 초기 데이터와 설정

`data.sql`은 먼저 회원 4명을 저장한 뒤 해당 회원을 참조하는 게시글 8개를 저장합니다.

| 작성자 | 초기 게시글 수 |
| --- | --- |
| admin | 2 |
| minsu | 3 |
| jihun | 2 |
| seoyeon | 1 |

초기 SQL은 회원 ID가 1~4로 생성되는 새 DB를 전제로 작성되어 있습니다. 개발 설정은 `ddl-auto: create`, `defer-datasource-initialization: true`로 테이블 생성 후 데이터를 넣습니다.

SQL 출력(`show-sql`, `format_sql`)과 `default_batch_fetch_size: 10`이 설정되어 있습니다. MySQL 드라이버는 의존성에 있지만 별도 MySQL 연결 프로필이나 마이그레이션 파일은 확인되지 않았습니다.
