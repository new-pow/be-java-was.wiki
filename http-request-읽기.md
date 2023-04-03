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