# 프로젝트 구조

## 디렉터리 구성

```text
src/
├─ main/
│  ├─ java/com/tenco/springboottest/
│  │  ├─ SpringBootTestApplication.java
│  │  ├─ ServletInitializer.java
│  │  ├─ board/
│  │  │  ├─ Board.java
│  │  │  ├─ BoardController.java
│  │  │  ├─ BoardService.java
│  │  │  ├─ BoardJpaRepository.java
│  │  │  └─ BoardRequest.java
│  │  ├─ user/
│  │  │  ├─ User.java
│  │  │  ├─ UserController.java
│  │  │  ├─ UserService.java
│  │  │  ├─ UserJpaRepository.java
│  │  │  └─ UserRequest.java
│  │  └─ _core/
│  │     ├─ config/WebMvcConfig.java
│  │     ├─ interceptor/LoginInterceptor.java
│  │     ├─ error/                  # 공통 처리기, Exception400~500
│  │     └─ util/Define.java
│  └─ resources/
│     ├─ application.yaml
│     ├─ application-dev.yaml
│     ├─ db/data.sql
│     └─ templates/
│        ├─ board/                 # 목록, 상세, 작성, 수정
│        ├─ user/                  # 가입, 로그인, 정보 수정
│        ├─ layout/                # 공통 header, footer
│        └─ err/                   # 오류 화면, 공통 스타일
└─ test/java/com/tenco/springboottest/
   ├─ SpringBootTestApplicationTests.java
   ├─ board/BoardJpaRepositoryTest.java
   └─ user/UserJpaRepositoryTest.java
```

## 요청 처리 흐름

```mermaid
flowchart LR
    Browser[브라우저] --> Interceptor[LoginInterceptor: 보호 경로]
    Interceptor --> Controller[Controller]
    Controller --> Service[Service]
    Service --> Repository[JpaRepository]
    Repository --> DB[(H2)]
    Controller --> View[Mustache 또는 리다이렉트]
    View --> Browser
```

공개 경로는 로그인 검사 없이 컨트롤러로 전달됩니다. 컨트롤러는 HTML 폼 입력을 DTO로 받고 검증한 뒤 서비스를 호출합니다. 조회 결과는 `Model`에 담아 Mustache로 렌더링하고, 저장·수정·삭제 성공 후에는 해당 화면으로 리다이렉트합니다.

| 계층 | 역할 |
| --- | --- |
| Controller | 경로 매핑, DTO 검증 호출, 세션 조회, 화면·리다이렉트 선택 |
| Request DTO | 폼 입력 전달, `validate()`를 통한 필수값 검사 |
| Service | 회원 중복 검사, 작성자 권한 검사, 트랜잭션 처리 |
| JpaRepository | 엔티티 CRUD 및 JPQL 조회 |
| Entity | DB 매핑과 비밀번호·게시글 내용 변경, 작성자 판별 |
| `_core` | 인터셉터 등록, 세션 키 상수, 공통 예외 처리 |

## 조회와 트랜잭션

`UserService`, `BoardService`는 클래스 수준에서 `@Transactional(readOnly = true)`를 사용합니다. 회원가입·비밀번호 변경과 게시글 작성·수정·삭제 메서드는 쓰기용 `@Transactional`을 별도로 선언합니다.

게시글 수정은 조회한 엔티티의 `update()`를 호출하고, 비밀번호 변경은 `User.update()`를 호출합니다. 서비스 내 별도 `save()` 호출 없이 트랜잭션의 변경 감지로 수정 내용을 반영하는 구조입니다.

`Board.user`의 기본 조회 전략은 `LAZY`입니다. 목록과 상세 조회 쿼리는 `JOIN FETCH`로 작성자도 함께 읽습니다.

```java
@Query("SELECT b FROM Board b JOIN FETCH b.user ORDER BY b.id DESC")
List<Board> findAllList();

@Query("SELECT b FROM Board b JOIN FETCH b.user u WHERE b.id = :id")
Optional<Board> boardDetail(@Param("id") Long id);
```

## 로그인과 권한 검사

로그인 성공 시 컨트롤러가 사용자 객체의 비밀번호 필드를 `null`로 바꾸고, `Define.SESSION_USER`에 정의된 `sessionUser` 키로 세션에 저장합니다. 비밀번호 변경 후에도 세션 객체를 갱신합니다. 로그아웃은 `session.invalidate()`를 호출합니다.

`WebMvcConfig`는 `/user/**`, `/board/**`에 `LoginInterceptor`를 적용하고 `/board/list`, 숫자 ID 형태의 `/board/{id}`는 제외합니다. `/`는 적용 패턴 밖의 공개 경로입니다.

작성자 검사는 로그인 검사와 별개입니다. 게시글 수정 화면은 컨트롤러에서, 수정·삭제 처리는 서비스에서 `Board.isOwner()`를 호출해 현재 사용자 ID와 작성자 ID를 비교합니다.

Mustache 공통 헤더는 `sessionUser` 유무에 따라 메뉴를 바꿉니다. 게시글 상세 화면의 수정·삭제 버튼은 현재 작성자 여부와 무관하게 표시되지만, 서버에서 권한을 검사합니다.
