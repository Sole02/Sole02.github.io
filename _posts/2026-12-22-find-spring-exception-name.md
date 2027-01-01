---
title: 콘솔에 찍히지 않는 Spring 예외, 이름은 어떻게 찾을까
date: 2026-12-22 21:43:13 +0900
categories: [Spring, Exception]
tags: [spring, exception, exception-handler, logging]
---

## 1. 문제 상황
일정 관리 앱은 에러가 나면 `timestamp`, `status`, `error`, `message`, `path` 다섯 칸의 공통 에러 응답을 돌려주도록 `GlobalExceptionHandler`를 만들었다.
그런데 없는 주소 `/abc`로 요청을 보내 보니, 아래처럼 공통 에러 응답이 아닌 Spring 기본 응답이 왔다.

```json
{
  "timestamp": "2026-12-22T10:07:12.207Z",
  "status": 404,
  "error": "Not Found",
  "path": "/abc"
}
```

`message` 칸이 없고, 시간도 공통 에러 응답과 달리 한국보다 9시간 느린 UTC로 나왔다.

이 응답을 공통 에러 응답으로 바꾸려면 `@ExceptionHandler`에 처리할 예외 클래스를 적어야 한다.
그래서 `/abc`에서 어떤 예외가 났는지 확인하려고 IntelliJ 콘솔을 열었는데, 아무것도 찍혀 있지 않았다.

500 에러가 났을 때는 콘솔에 빨간 에러가 길게 찍혀서 예외 이름을 바로 찾을 수 있었는데, 이번에는 이름을 찾을 곳이 없었다.

## 2. 원인 — Spring은 없는 주소 예외만 콘솔에 남기지 않는다
지원하지 않는 요청 방식(405)이나 JSON이 아닌 본문(415)으로 요청해도 `/abc`처럼 Spring 기본 응답이 온다. 하지만 콘솔에는 아래처럼 요청마다 `WARN` 한 줄이 남는다.

```
2026-12-22T22:34:35.537+09:00  WARN 36556 --- [schedule-app-v2] [nio-8080-exec-2] .w.s.m.s.DefaultHandlerExceptionResolver : Resolved [org.springframework.web.HttpRequestMethodNotSupportedException: Request method 'PUT' is not supported]
2026-12-22T22:34:35.546+09:00  WARN 36556 --- [schedule-app-v2] [nio-8080-exec-4] .w.s.m.s.DefaultHandlerExceptionResolver : Resolved [org.springframework.web.HttpMediaTypeNotSupportedException: Content-Type 'text/plain;charset=UTF-8' is not supported]
```

한 줄이지만 예외 이름이 그대로 있다. 아무것도 남지 않는 건 없는 주소인 `/abc`뿐이다.

404, 405, 415는 모두 Spring의 기본 예외 처리기인 `DefaultHandlerExceptionResolver`가 처리한다.
이 처리기는 예외를 상태 코드로 바꿔 응답하고, 콘솔에는 `WARN` 한 줄을 남긴다.
그런데 Spring Boot 4.2.0 기준으로, 이 처리기의 코드에는 없는 주소 예외만 DEBUG로 남기도록 정해져 있다.

기본 로그 수준은 INFO라서 DEBUG 로그는 보이지 않는다.
그래서 `/abc`는 콘솔에 아무것도 남지 않았다.

## 3. 해결 — 모든 예외를 잡아 이름만 찍어 보기
콘솔에 이름이 안 나오면, 이름을 직접 찍게 만들면 된다.
`GlobalExceptionHandler`에 아래처럼 이름 찍는 메서드를 잠깐 넣는다.

```java
@ExceptionHandler(Exception.class)
public void printException(Exception exception) {
    System.out.println(exception.getClass().getName());
}
```

`Exception`은 모든 예외의 부모라서, 따로 처리하지 않은 예외가 전부 이 메서드로 온다.
Spring은 맞는 `@ExceptionHandler`가 있으면 기본 예외 처리기보다 그 메서드를 먼저 쓰기 때문에, `/abc`의 예외도 404로 바뀌기 전에 여기로 온다.

이 메서드를 넣고 `/abc`를 다시 보내니, 콘솔에 예외 이름이 찍혔다.

```
org.springframework.web.servlet.resource.NoResourceFoundException
```

이름 찍는 메서드를 넣어 둔 동안에는 처리하지 않은 예외가 모두 200으로 응답된다.
실제로 `text/plain` 본문을 보내 보니, 응답이 415가 아니라 본문 없는 200으로 왔다.
메서드가 예외를 잡고 아무것도 돌려주지 않아서, Spring이 정상 처리로 보기 때문이다.
그래서 이름을 확인하면 이 메서드는 바로 지워야 한다.

찍힌 이름으로 404 처리 메서드를 만들었더니, `/abc`의 응답이 공통 에러 응답으로 바뀌었다.

이름 찍는 메서드를 지운 자리에는 500 처리 메서드를 만들었다.
처리하지 않은 예외를 모두 500으로 응답하고, 응답하기 전에 `log.error`로 예외를 콘솔에 남기는 메서드다.

```java
@ExceptionHandler(Exception.class)
public ResponseEntity<ErrorResponseDto> handleException(Exception ex, HttpServletRequest request) {
    log.error("처리하지 않은 예외", ex);
    return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(...); // "서버 내부 오류가 발생했습니다."
}
```

이 메서드가 있으면 이름 찍는 메서드를 따로 넣지 않아도 된다. 처리하지 않은 예외가 모두 이 메서드로 오기 때문이다.
404 처리 메서드를 잠깐 주석 처리하고 `/abc`를 다시 보내 보니, 응답이 500으로 바뀌고 콘솔에 아래 로그가 찍혔다.
둘째 줄에서 `:` 앞부분이 예외 이름이다.

```
2026-12-22T21:48:42.546+09:00 ERROR 34184 --- [schedule-app-v2] [nio-8080-exec-1] c.e.s.c.e.GlobalExceptionHandler         : 처리하지 않은 예외
org.springframework.web.servlet.resource.NoResourceFoundException: No static resource abc for request '/abc'.
```

500 처리 메서드에도 주의할 점이 있다.
따로 처리하지 않은 4xx 예외도 모두 500으로 응답된다.
위 실험에서 404 처리 메서드를 주석 처리하자 `/abc`가 404가 아니라 500으로 응답된 것도 그래서다.

## 4. 배운 점
콘솔에서 `ERROR`만 찾으면 예외 이름을 놓칠 수 있다.
Spring이 처리한 예외는 `WARN` 한 줄로 남으니, `Resolved [`를 검색하면 된다.
없는 주소 예외는 그 한 줄도 남지 않으니, 콘솔에 아무것도 없다고 예외가 없는 것은 아니다.

처리할 예외의 이름을 모르면, `Exception`을 잡아 `getClass().getName()`으로 찍어 보면 된다.
확인이 끝나면 이름 찍는 메서드는 바로 지워야 한다. 그대로 두면 에러가 나야 할 요청이 200으로 나간다.

500 처리 메서드에 `log.error`가 있으면, 이름 찍는 메서드 없이 요청만 보내고 콘솔의 예외 이름을 보면 된다.
