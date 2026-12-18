---
title: PATCH 응답의 수정 시간만 이전 값으로 나온 이유
date: 2026-11-30 01:52:58 +0900
categories: [Spring, JPA]
tags: [spring, jpa, jpa-auditing, dirty-checking, flush]
---

## 1. 문제 상황
CRUD를 만든 뒤, JPA Auditing으로 회원의 생성 시간 `createdAt`과 수정 시간 `modifiedAt`이 자동으로 기록되도록 설계했다.
그런데 `PATCH`로 회원을 수정해 보니, 응답의 `modifiedAt`이 수정한 시간이 아니라 `createdAt`과 같은 값으로 나왔다.

PATCH 응답의 `createdAt`과 `modifiedAt`을 보면 두 값이 같다.

```json
{
    "id": 1,
    "name": "sol",
    "email": "ljaeseok02@gmail.com",
    "age": 25,
    "createdAt": "2026-11-30T00:53:48.364127",
    "modifiedAt": "2026-11-30T00:53:48.364127"
}
```

그런데 바로 `GET`으로 조회하면 `modifiedAt`은 수정한 시간으로 바뀌어 있다.

```json
{
    "id": 1,
    "name": "sol",
    "email": "ljaeseok02@gmail.com",
    "age": 25,
    "createdAt": "2026-11-30T00:53:48.364127",
    "modifiedAt": "2026-11-30T00:54:03.267012"
}
```

## 2. 원인 — 수정 시간이 갱신되기 전에 응답 DTO를 만듦
수정 메서드는 아래 순서로 실행된다.

```java
@Transactional
public UpdateUserResponseDto updateUser(Long userId, UpdateUserRequestDto requestDto) {
    User user = userRepository.findById(userId).orElseThrow(...);
    user.updateUser(requestDto.getName(), requestDto.getEmail(), requestDto.getAge());   // 값만 바뀜
    return new UpdateUserResponseDto(..., user.getCreatedAt(), user.getModifiedAt());    // 이때 modifiedAt은 아직 갱신 전 값
}   // 여기서 트랜잭션이 끝나면 자동으로 flush → 변경 내용을 DB로 보냄
```

더티 체킹은 flush 될 때 변경 내용을 DB로 보낸다. `flush()`를 따로 부르지 않으면, flush는 트랜잭션이 끝날 때 자동으로 일어난다.
`@LastModifiedDate`가 붙은 `modifiedAt`은 변경 내용을 DB로 보내기 직전에 갱신된다.
응답 DTO는 그보다 먼저 만들어지므로, 갱신 전 값이 담긴다. 처음 수정한 회원이라 갱신 전 값이 생성 시간과 같았다.

GET은 트랜잭션이 끝나고 저장된 DB 값을 읽기 때문에 바뀐 시간이 나온다.

## 3. 해결 — DTO를 만들기 전에 flush()
`flush()`는 영속성 컨텍스트의 변경 내용을 트랜잭션이 끝나기 전에, 커밋 없이 DB로 보낸다.
DTO를 만들기 전에 `flush()`를 부르면, `modifiedAt`이 먼저 수정한 시간으로 갱신되고 그다음에 DTO가 만들어진다.

```java
user.updateUser(requestDto.getName(), requestDto.getEmail(), requestDto.getAge());
userRepository.flush();   // modifiedAt 갱신 → 변경 내용을 DB로 보냄
return new UpdateUserResponseDto(..., user.getCreatedAt(), user.getModifiedAt());
```

고친 뒤 서버를 재시작하고, 새로 만든 회원에 PATCH를 보내면 응답의 `modifiedAt`이 수정한 시간으로 나온다.

```json
{
    "id": 1,
    "name": "sol",
    "email": "ljaeseok02@gmail.com",
    "age": 25,
    "createdAt": "2026-11-30T00:56:08.475861",
    "modifiedAt": "2026-11-30T00:57:01.5432307"
}
```

이때 응답의 `modifiedAt`은 DB에서 다시 읽어 온 값이 아니라, flush 중에 자바 객체 `user`에 갱신된 값이다.

## 4. 배운 점
- 더티 체킹은 flush 될 때 변경 내용을 DB로 보내고, `@LastModifiedDate`는 그 직전에 갱신된다.
- 그 전에 응답 DTO를 만들면, DB와 다른 값이 응답에 담긴다.
- `flush()`는 DB로 보내기만 하고 커밋하지 않는다. 확정은 여전히 트랜잭션이 끝날 때 된다.
- 수정 응답 값이 이상하면, DTO를 만들기 전에 `flush()` 했는지 먼저 확인한다.
