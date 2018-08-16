# Blocker API Document

## HOST

[http://localhost:3000/](http://localhost:3000/)

## API

name | method | uri
--- | --- | ---
[로그인](#로그인) | POST | /auth/login
[회원가입](#회원가입) | POST | /auth/register
---

### 로그인

**URI**

```
POST /auth/login
```

**REQUEST**

```json
{
   "id": "jobata",
   "pw": "1234"
}
```

**RESPONSE**

로그인 성공 / 200 : OK
```json
{
   "code": 200,
   "message": "OK"
}
```
ID & PW 오류 / 403 : FORBIDDEN
```json
{
   "code": 403,
   "message": "FORBIDDEN"
}
```
서버 오류 / 500 : INTERNAL SERVER ERROR
```json
{
   "code": 500,
   "message": "INTERNAL SERVER ERROR"
}
```

**DESCRIPTION OF THE FIELD** [To Top](#api)

key|type|description
---|---|---
id|string|사용자 인증 id
pw|string|사용자 pw
---

### 회원가입

**URI**

```
POST /auth/register
```

**REQUEST**

```json
{
   "auth_id": "jobata",
   "password": "1234",
   "username": "조바타",
   "gender": "남성",
   "birth": "1993-07-13",
   "tel": "010-1234-5678",
   "region": "서울특별시"
}
```

**RESPONSE**

회원가입 성공 / 200 : OK
```json
{
   "code": 200,
   "message": "OK"
}
```
ID 중복 오류 / 409 : CONFLICT
```json
{
   "code": 409,
   "message": "CONFLICT"
}
```

서버 오류 / 500 : INTERNAL SERVER ERROR
```json
{
   "code": 500,
   "message": "INTERNAL SERVER ERROR"
}
```

**DESCRIPTION OF THE FIELD** [To Top](#api)

key|type|description
---|---|---
auth_id|string|인증 id
password|string|인증 pw
username|string|이름
gender|string|성별
birth|string|생년월일
tel|string|전화번호
region|string|지역
---