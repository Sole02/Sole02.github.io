---
title: 스트림 toList()로 받은 목록에 add하면 생기는 문제
date: 2026-11-24 09:38:00 +0900
categories: [Java, Stream]
tags: [java, stream, tolist, unmodifiable-list]
---

## 1. 문제 상황
콘솔 쇼핑몰의 장바구니에서 특정 상품을 빼는 메서드를 for문 대신 스트림으로 바꿨다.
빼려는 상품과 이름이 같지 않은 것만 `filter`로 남기고, 그 결과로 장바구니 목록을 바꿔 끼우도록 설계했다.

```java
public void deleteCartItem(Product product) {
    cartItems = cartItems.stream()
            .filter(cartItem -> !cartItem.getProduct().getName().equals(product.getName()))
            .toList();
}
```

삭제는 잘 됐다. 그런데 삭제한 뒤 장바구니에 상품을 다시 담으면 아래 예외가 발생했다.
`ImmutableCollections`(바꿀 수 없는 컬렉션)의 `add`에서 터진 것을 봐야 한다.

```
Exception in thread "main" java.lang.UnsupportedOperationException
    at java.base/java.util.ImmutableCollections.uoe(ImmutableCollections.java:142)
    at java.base/java.util.ImmutableCollections$AbstractImmutableCollection.add(ImmutableCollections.java:147)
    at commerce.Cart.addCartItem(Cart.java:21)
```

같은 프로젝트의 가격대 필터에서도 `.toList()`를 썼는데, 그쪽에서는 아무 문제가 없었다.

## 2. 원인 — toList()가 돌려주는 목록은 읽기 전용
`.toList()`는 스트림 결과를 `List`에 담아 주지만, 그 `List`는 `add`, `remove`로 바꿀 수 없는 읽기 전용 목록이다.
스트림 결과를 받은 쪽이 실수로 목록을 바꾸지 못하게 하려고, 바꾸려는 순간 `UnsupportedOperationException`을 던진다.

같은 `.toList()`인데 결과가 달랐던 이유는 받은 목록으로 한 일이 달랐기 때문이다.

| 곳 | 받은 목록으로 한 일 | 결과 |
|---|---|---|
| 가격대 필터 | 출력, `get`으로 꺼내기 (읽기만) | 문제없음 |
| 장바구니 | 나중에 상품 담기 (`add`) | 예외 |

장바구니는 읽기 전용 목록으로 바꿔 끼워진 상태라, 다음 `add`에서 예외가 났다.

## 3. 해결 — new ArrayList로 옮겨 담기
스트림 결과를 `new ArrayList<>(…)`로 감싸서 장바구니에 넣는다.

```java
public void deleteCartItem(Product product) {
    cartItems = new ArrayList<>(cartItems.stream()
            .filter(cartItem -> !cartItem.getProduct().getName().equals(product.getName()))
            .toList());
}
```

`new ArrayList<>(…)`는 읽기 전용 목록 안에 있는 내용을 바꿀 수 있는 새 목록으로 복사한다.
상자 안에 상자를 넣는 것이 아니라, 내용물만 새 상자로 옮겨 담는 것이다.
`cartItems`에는 새 목록이 들어가고, 읽기 전용 목록은 더 이상 쓰이지 않는다.

고친 뒤에는 모니터, 마우스를 담고 모니터를 삭제한 다음 키보드를 다시 담아도 예외 없이 담긴다.

```
G PRO X2 SUPERSTRIKE | 259000원 | 게이밍 마우스 | 수량: 1개
G PRO X TKL RAPID | 249000원 | 게이밍 키보드 | 수량: 1개
```

## 4. 배운 점
- `.toList()`는 결과를 목록에 담아 주지만, 그 목록은 바꿀 수 없다.
- `.toList()`를 쓸 때는 받은 목록으로 무엇을 할지 먼저 확인한다.
  - 보기만 할 목록(출력, `get`)이면 `.toList()` 그대로 쓴다.
  - 나중에 바꿀 목록(`add`, `remove`)이면 `new ArrayList<>(…toList())`로 감싼다.
