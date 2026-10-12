# 실행 가이드

## 준비 사항

- JDK 21: `build.gradle`의 Java toolchain 기준
- 프로젝트에 포함된 Gradle Wrapper
- 최초 Gradle 배포 파일·의존성 다운로드를 위한 네트워크 연결

화면의 Bootstrap과 Font Awesome도 CDN에서 불러옵니다. 별도 Node.js 빌드 과정이나 MySQL 설치는 기본 실행에 필요하지 않습니다.

## Windows PowerShell 실행

```powershell
Set-Location 'C:\Users\10203\OneDrive\Desktop\국비수업\work_space\spring_class\springBootTest'
java -version
.\gradlew.bat --version
.\gradlew.bat bootRun
```

시작 로그를 확인한 후 `http://localhost:8080`에 접속합니다. 터미널에서 `Ctrl+C`로 종료합니다.

macOS/Linux에서는 프로젝트 루트에서 `./gradlew bootRun`을 사용합니다.

## 기본 설정

| 항목 | 값 | 설정 파일 |
| --- | --- | --- |
| 포트 | `8080` | `src/main/resources/application.yaml` |
| 활성 프로필 | `dev` | `application.yaml` |
| 세션 속성의 Mustache 노출 | `true` | `application.yaml` |
| DB URL | `jdbc:h2:mem:blogdb` | `application-dev.yaml` |
| DB 사용자 | `sa` | `application-dev.yaml` |
| DB 비밀번호 | 빈 값 | `application-dev.yaml` |
| 테이블 생성 | `ddl-auto: create` | `application-dev.yaml` |
| 초기 데이터 | `classpath:db/data.sql` | `application-dev.yaml` |

`spring.config.import`는 실행 작업 디렉터리의 `.env` 파일을 선택적으로 읽도록 설정되어 있습니다. 파일은 properties 형식으로 해석되며, 기본 H2 실행에는 필요하지 않습니다. 실제 비밀값을 위키나 저장소에 기록하지 않습니다.

기본 프로필은 H2 인메모리 DB와 테이블 재생성을 사용하므로 서버 재시작 시 직접 작성한 회원·게시글 데이터가 유지되지 않습니다.

## H2 콘솔

1. 애플리케이션 실행 후 `http://localhost:8080/h2-console`에 접속합니다.
2. JDBC URL에 `jdbc:h2:mem:blogdb`를 입력합니다.
3. 사용자명 `sa`, 비밀번호 빈 값으로 연결합니다.
4. 다음 쿼리로 초기 데이터를 확인합니다.

```sql
SELECT id, username, email FROM user_tb;
SELECT id, title, user_id FROM board_tb ORDER BY id DESC;
```

## 개발용 계정

`db/data.sql`은 회원 4명과 게시글 8개를 등록합니다.

| 사용자명 | 비밀번호 |
| --- | --- |
| admin | 1234 |
| minsu | 1234 |
| jihun | 1234 |
| seoyeon | 1234 |

위 값은 소스에 포함된 학습용 초기 데이터입니다. 로그인 화면에도 `minsu` / `1234`가 기본 입력되어 있습니다.

## 테스트 및 패키징

프로젝트 루트에서 실행합니다.

```powershell
.\gradlew.bat test
.\gradlew.bat bootWar
```

테스트 보고서는 `build/reports/tests/test/index.html`, WAR 산출물은 `build/libs/`에서 확인합니다. `ServletInitializer`가 포함되어 있으며, 외부 서블릿 컨테이너 배포 환경은 별도 검증이 필요합니다.

포트가 사용 중이면 다음과 같이 변경할 수 있습니다.

```powershell
.\gradlew.bat bootRun --args="--server.port=8081"
```

이 문서의 명령은 소스 설정에 따른 실행 안내입니다. 이번 위키 작성 과정에서는 애플리케이션 실행·빌드·테스트를 수행하지 않았습니다.
