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
