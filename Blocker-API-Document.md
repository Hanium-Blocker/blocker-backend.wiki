# Blocker API Document

## HOST

[http://54.180.41.144:3000/](http://54.180.41.144:3000/)

## API

name | method | uri
--- | --- | ---
[로그인](#로그인) | POST | /auth/login
[회원가입](#회원가입) | POST | /auth/register
[전체 선거유형 조회하기](#전체-선거유형-조회하기) | GET | /user/election
[단일 선거유형 추가하기](#단일-선거유형-추가하기) | POST | /user/election
[단일 선거유형 조회하기](#단일-선거유형-조회하기) | GET | /user/election/{electionId}
[단일 선거유형 수정하기](#단일-선거유형-수정하기) | PUT | /user/election/{electionId}
[단일 선거유형 삭제하기](#단일-선거유형-삭제하기) | DELETE | /user/election/{electionId}
[전체 후보자 조회하기](#전체-후보자-조회하기) | GET | /user/election/{electionId}/candidate
[단일 후보자 추가하기](#단일-후보자-추가하기) | POST | /user/election/{electionId}/candidate
[단일 후보자 조회하기](#단일-후보자-조회하기) | GET | /user/election/{electionId}/candidate/{candidateId}

---

### 로그인

**URI**

```
POST /auth/login
```

**REQUEST**

```json
{
   "auth_id": "jobata",
   "password": "1234"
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
   "name": "조바타",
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
name|string|이름
gender|string|성별
birth|string|생년월일
tel|string|전화번호
region|string|지역
---

### 선거유형 조회하기

**URI**
```
GET /user/election
```
**REQUEST**
```
body 없음
```
**RESPONSE**
```json
[
   {
      "id": 1,
      "name": "제16대 대통령선거"
   },
   {
      "id": 2,
      "name": "제17대 대통령선거"
   },
   {
      "id": 3,
      "name": "제18대 대통령선거"
   }
]
```

**DESCRIPTION OF THE FIELD** [To Top](#api)

key|type|description
---|---|---
id|int|선거유형 id
name|string|선거유형
---

### 후보자 조회하기

**URI**
```
GET /user/election/{electionId}/candidate
```
**REQUEST**
```
body 없음
```
**RESPONSE**
```json
[
   {
      "election_id": 1,
      "number": 1,
      "name": "문재인",
      "party": "더불어민주당",
      "birth": "1953-01-24",
      "gender": "남성",
      "campaign_link": "https://github.com/Hanium-Blocker/blocker-backend/wiki/Blocker-API-Document/_edit"
   },
   {
      "election_id": 1,
      "number": 2,
      "name": "홍준표",
      "party": "자유한국당",
      "birth": "1954-12-05",
      "gender": "남성",
      "campaign_link": "https://github.com/Hanium-Blocker/blocker-backend/wiki/Blocker-API-Document/_edit"
   },
   {
      "election_id": 1,
      "number": 3,
      "name": "안철수",
      "party": "국민의당",
      "birth": "1962-01-22",
      "gender": "남성",
      "campaign_link": "https://github.com/Hanium-Blocker/blocker-backend/wiki/Blocker-API-Document/_edit"
   }
]
```

**DESCRIPTION OF THE FIELD** [To Top](#api)

key|type|description
---|---|---
election_id|int|선거유형 id
number|int|기호
name|string|후보자명
party|string|정당명
birth|string|생년월일
gender|string|성별
campaign_link|string|유세정보 링크 url
---