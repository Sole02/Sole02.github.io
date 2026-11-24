---
title: nextInt() 다음 nextLine()이 입력을 기다리지 않는 문제
date: 2026-11-20 08:52:00 +0900
categories: [Java, Basic]
tags: [java, scanner, nextint, nextline]
---

## 1. 문제 상황
콘솔 쇼핑몰의 메인 메뉴에서 `6`을 입력하면 관리자 비밀번호를 묻도록 설계했다.
메뉴 번호는 `nextInt()`로, 비밀번호는 `nextLine()`으로 받았다.

```java
int categoryInput = scanner.nextInt();          // 6
...
System.out.print("관리자 비밀번호를 입력해 주세요: ");
String inputPassword = scanner.nextLine();
```

그런데 실행해 보니 비밀번호를 입력하기도 전에 틀렸다는 안내가 출력됐다.

```
관리자 비밀번호를 입력해 주세요: 일치하지 않는 비밀번호입니다.
```

관리자 상품 추가에서 카테고리 번호(`nextInt()`) 다음에 상품명(`nextLine()`)을 받을 때도 같은 일이 생겼다.

## 2. 원인 — nextInt()가 남겨 둔 엔터를 nextLine()이 가져감
`6`을 입력하고 엔터를 누르면 입력에는 `6`과 엔터(줄바꿈)가 들어간다.

- `nextInt()`는 숫자 `6`만 가져가고, 뒤의 엔터는 남겨 둔다.
- `nextLine()`은 엔터가 나올 때까지를 한 줄로 가져간다.

그래서 `nextLine()`은 남아 있던 엔터를 보고 바로 줄이 끝났다고 판단해, 빈 문자열 `""`을 가져간다.
사용자가 아무것도 입력하지 않았는데 빈 비밀번호로 비교가 일어난 것이다.

## 3. 해결 — 남은 엔터를 nextLine()으로 버리기
`nextInt()` 다음, 새 `nextLine()` 앞에 `scanner.nextLine();`을 한 줄 넣어 남은 엔터를 버린다.

```java
int categoryInput = scanner.nextInt();
...
scanner.nextLine();                              // 남은 엔터 버리기
System.out.print("관리자 비밀번호를 입력해 주세요: ");
String inputPassword = scanner.nextLine();
```

처음에는 엔터를 `next()`로 버리려고 했다. 하지만 `next()`는 남은 엔터를 빈칸으로 보고 건너뛴 뒤, 진짜 단어가 들어올 때까지 기다린다.
그래서 엔터가 아니라 사용자가 입력한 비밀번호 `1234`를 가져가 버리고, 그 뒤의 엔터가 다시 남는다.
엔터를 버리려면 엔터를 한 줄의 끝으로 보고 가져가는 `nextLine()`을 써야 한다.

반대로 버릴 엔터가 없는데 `nextLine()`을 넣으면 사용자의 입력을 버리게 된다.
예를 들어 프로그램 맨 처음 이메일을 받기 전에 `scanner.nextLine();`을 넣었더니, 안내 문구 없이 입력을 기다렸다가 처음 입력한 이메일을 버렸다.

## 4. 배운 점
- `nextInt()`, `next()`는 뒤의 엔터를 남기고, `nextLine()`은 엔터까지 가져간다.
- 그래서 `nextInt()` 다음에 `nextLine()`을 쓰면 남은 엔터 때문에 빈 줄을 받는다.
- 엔터를 버려야 하는지는 바로 앞에 엔터를 남기는 입력(`nextInt()`, `next()`)이 있었는지에 달려 있다.
- 규칙은 알아도, 코드가 커져서 중간에 메서드와 다른 코드가 끼어들면 바로 앞의 입력이 `nextInt()`였는지 `nextLine()`이었는지 따라가기 어려웠다.
- 모든 입력을 `nextLine()`으로 받고 숫자가 필요하면 `Integer.parseInt(scanner.nextLine())`으로 바꾸는 방법도 있다. 엔터가 남지 않아서 앞의 입력이 무엇이었는지 따라갈 필요가 없어진다. 다만 숫자가 아닌 값을 넣으면 `InputMismatchException` 대신 `NumberFormatException`이 발생한다.
