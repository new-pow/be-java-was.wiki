# 4월 3일 월요일 학습일지

<details>

## 개인 학습 목표
- 오늘 블로깅 하기 반드시
- 오브젝트 읽기
- Http 요청에 대해 이해하기
- servlet 공부하기

## TODO
- [ ]  Http 요청 공부하기
- [x]  미션 1단계 구현
- [x]  미션 2단계 구현
- [x]  오브젝트 챕터 3 읽기 (점심시간)
- [ ]  알고리즘 문제 풀이

</details>

# 4월 4일 화요일 학습일지

<details>

## 개인 학습 목표
- 오늘 블로깅 하기 반드시
- 오브젝트 읽기
- Http 요청에 대해 이해하기
  - HTTP GET 프로토콜 학습
- servlet 공부하기

## TODO
- [x]  Http 요청 공부하기
- [x]  마스터 클래스
- [x]  미션2 리팩토링
- [ ]  미션3 수행
- [ ]  HTTP 완전정복 책읽기
- [x]  오브젝트 챕터 3 읽기 (점심시간)
- [ ]  알고리즘 문제 풀이

</details>

# 4월 5일 수요일 학습일지

<details>

## 개인 학습 목표
- 오브젝트에서 배운 것 미션에서 써먹어보기
- 미션 리팩토링 열심히 해보기

## TODO
- [x]  HTTP 완벽 가이드 읽기
- [x]  미션 3 수행  
- [ ]  오브젝트 읽기

</details>

# 4월 6일 목요일 학습일지

<details>
ㅡ## 개인 학습 목표
- HTTP 완벽 가이드 읽기
- ,

## TODO
- [x]  HTTP 완벽 가이드 읽기
- [x]  미션 3 수행  
- [ ]  오브젝트 읽기

</details>

---
# 🚀 Trouble shooting
## Editing http request 읽기
```java
BufferedReader br = new BufferedReader(new InputStreamReader(in));
StringBuilder sb = new StringBuilder();

String requestStr = br.readLine();

while (requestStr!=null) {
  sb.append(requestStr);
  requestStr = br.readLine();
}

logger.info(sb.toString());
```

- httprequest 는 마지막 문장이 공백으로 끝나기 때문에 null로 비교하면 좋지않다.
- 위의 코드는 에러를 일으킨다.

```text
12:00:21.815 [INFO ] [Thread-0] [webserver.RequestHandler] - GET / HTTP/1.1
Host: localhost:8080
Connection: keep-alive
...
Cookie: Idea-59b9f515=6fe6c103-162e-4f67-bfc4-cb7206bacf52; JSESSIONID=CBAD68A64E80351B00143E63C006359B


12:00:21.818 [ERROR] [Thread-0] [webserver.RequestHandler] - Broken pipe (Write failed)
12:00:21.818 [ERROR] [Thread-0] [webserver.RequestHandler] - Broken pipe (Write failed)
```

- while 조건문을 다음과 같이 수정하면 Broken pipe 에러가 나지 않는다.

```java
            while (!requestStr.equals("")) {
                sb.append(requestStr).append("\n");
                requestStr = br.readLine();
            }
```

---
## tests were Method or class mismatch
- `getPath` Exception 테스트할 때 로그에 이상한게 찍혔다.

```text

> Task :compileJava UP-TO-DATE
> Task :processResources UP-TO-DATE
> Task :classes UP-TO-DATE
> Task :compileTestJava
> Task :processTestResources NO-SOURCE
> Task :testClasses
> Task :test
Apr 03, 2023 12:27:58 PM org.junit.platform.launcher.core.EngineDiscoveryOrchestrator lambda$logTestDescriptorExclusionReasons$7
INFO: 0 containers and 1 tests were Method or class mismatch
BUILD SUCCESSFUL in 3s
4 actionable tasks: 2 executed, 2 up-to-date
12:27:59 PM: Execution finished ':test --tests "util.RequestParserTest.getPathExceptionTest"'.

```

- 해결 : [참고링크](https://www.inflearn.com/questions/157200/%EC%A7%88%EB%AC%B8%ED%95%98%EB%82%98%EB%A7%8C-%EB%93%9C%EB%A0%A4%EB%8F%84%EB%90%A0%EA%B9%8C%EC%9A%94)

- Settings -> Build, Execution, Deployment -> Build Tools -> Gradle 에서 Build and run using과 Run tests using의 속성을 Intellij IDEA로 변경


---

## file경로 읽기 오류
```java
// 시도1
byte[] body = Files.readAllBytes(new File("classpath:templates"+path).toPath());

// 시도2
byte[] body = Files.readAllBytes(new File("./templates"+path).toPath());

```
- 위의 코드로 바이트를 읽어오려고하니까 다음과같은 에러가 난다.
```text
13:44:49.065 [INFO ] [Thread-4] [webserver.RequestHandler] - Path = /index.html
13:44:49.067 [ERROR] [Thread-4] [webserver.RequestHandler] - classpath:/templates/index.html
```

- 루크의 도움으로 위와 같이 경로를 사용하니 해결되었다. 아마도 상대경로나 절대경로를 써야하는 모양.

```java
byte[] body = Files.readAllBytes(new File("./src/main/resources/templates"+path).toPath());
```


- GPT의 도음을 받아 다음과 같이 리팩토링했다.

```java
byte[] body = getClass().getResourceAsStream("/templates" + path).readAllBytes();
```
- `getClass()` 현재 클래스
- `getResourceAsStream()` 은 메소드는 클래스패스 상의 자원에 접근할 때 사용한다. 해당 자원의 InputStream 객체를 반환한다. readAllBytes() 메소드를 사용하여 파일의 내용을 읽어옴으로써 파일 경로를 직접 다루지 않고도 자원에 접근할 수 있게된다.- [[💬 04-04-Mon 학습일지 | 2023-04-04-학습일지]]

