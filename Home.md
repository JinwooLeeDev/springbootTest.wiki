# springBootTest 프로젝트 위키

Spring Boot와 JPA, Mustache를 사용한 학습용 블로그 게시판입니다. 회원가입과 세션 기반 로그인, 게시글 작성·조회·수정·삭제를 통해 서버 렌더링 웹 애플리케이션의 전체 흐름을 다룹니다.

이 위키는 2026-10-12에 확인한 프로젝트 소스 코드를 기준으로 작성했습니다. 버전은 설정 파일에 선언된 값이며, 실행 및 테스트 성공 여부를 의미하지 않습니다.

## 문서 안내

| 문서 | 내용 |
| --- | --- |
| [실행 가이드](Getting-Started) | 개발 환경, 실행 명령, H2 접속 |
| [프로젝트 구조](Architecture) | 패키지 구성, 요청 흐름, 트랜잭션 |
| [기능 및 요청 경로](Features-and-Routes) | 회원·게시글 기능, 폼 입력, 접근 권한 |
| [데이터베이스](Database) | 엔티티 관계, 컬럼, 초기 데이터 |
| [테스트 및 개선 사항](Testing-and-Notes) | 기존 테스트, 수동 확인, 구현 한계 |

## 기술 구성

| 구분 | 사용 기술 및 설정 |
| --- | --- |
| 언어 | Java 21 |
| 프레임워크 | Spring Boot 4.1.1 |
| 빌드 | Gradle Wrapper 9.7.1, Java·WAR 플러그인 |
| 웹 | Spring MVC, Mustache |
| 데이터 접근 | Spring Data JPA, JDBC 의존성 |
| 개발 DB | H2 인메모리 DB |
| 기타 DB 드라이버 | MySQL Connector/J 의존성 포함, 연결 설정은 없음 |
| 화면 | Bootstrap 5.3.3, Font Awesome 6.5.1, CDN 사용 |
| 개발 편의 | Lombok, Spring Boot DevTools |
| 테스트 | JUnit Jupiter, AssertJ, Spring Boot Test |

## 주요 기능

- 회원가입: 사용자명·이메일 중복 확인 및 필수 입력 검사
- 로그인·로그아웃: `HttpSession`에 로그인 사용자 저장 및 세션 무효화
- 회원정보: 사용자명·이메일 조회, 비밀번호 변경
- 게시글: ID 내림차순 목록, 상세 조회, 작성·수정·삭제
- 접근 제어: 로그인 여부 확인 및 게시글 작성자 권한 검사
- 오류 처리: 공통 예외 처리기와 오류 화면

댓글과 페이지네이션은 화면에 표시되지만 서버 기능은 구현되지 않았습니다. `admin` 초기 계정에도 별도 관리자 권한 모델은 없습니다.

## 빠른 시작

프로젝트 루트에서 다음 명령을 실행합니다.

```powershell
.\gradlew.bat bootRun
```

기본 접속 주소는 `http://localhost:8080`입니다. 개발용 초기 계정 `minsu` / `1234`로 로그인할 수 있습니다. 기본 DB는 메모리에 저장되며 재시작하면 초기 데이터로 돌아갑니다.

자세한 환경과 실행 절차는 [실행 가이드](Getting-Started)를 참고하세요.
