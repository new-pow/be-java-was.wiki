## trouble
- `getPath` Exception 테스트시 로그에 이상한게 찍혔다.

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

## 해결
- [참고링크](https://www.inflearn.com/questions/157200/%EC%A7%88%EB%AC%B8%ED%95%98%EB%82%98%EB%A7%8C-%EB%93%9C%EB%A0%A4%EB%8F%84%EB%90%A0%EA%B9%8C%EC%9A%94)

- Settings -> Build, Execution, Deployment -> Build Tools -> Gradle 에서 Build and run using과 Run tests using의 속성을 Intellij IDEA로 변경