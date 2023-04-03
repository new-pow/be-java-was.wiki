## 문제상황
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

## 해결
```java
byte[] body = Files.readAllBytes(new File("./src/main/resources/templates"+path).toPath());
```

- 루크의 도움으로 위와 같이 경로를 사용하니 해결되었다. 아마도 상대경로나 절대경로를 써야하는 모양.
- GPT의 도음을 받아 다음과 같이 리팩토링했다.

```java
byte[] body = getClass().getResourceAsStream("/templates" + path).readAllBytes();
```
- `getClass()` 현재 클래스
- `getResourceAsStream()` 은 메소드는 클래스패스 상의 자원에 접근할 때 사용한다. 해당 자원의 InputStream 객체를 반환한다. readAllBytes() 메소드를 사용하여 파일의 내용을 읽어옴으로써 파일 경로를 직접 다루지 않고도 자원에 접근할 수 있게된다.