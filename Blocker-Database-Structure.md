# checkmate Database Structure

## tables

name | description
--- | ---
[sessions](#sessions) | 세션 정보
[users](#users) | 사용자 계정 정보
[regions](#regions) | 지역 정보
[candidates](#candidates) | 후보자 정보
[elections](#elections) | 선거유형 정보
[parties](#parties) | 정당 정보
---

### sessions

column|datatype|description|PK|FK|NN
---|---|---|---|---|---
session_id|VARCHAR(255)|세션 id|ㅇ| |ㅇ
expires|VARCHAR(255)|세션 만료 시간| | |ㅇ
data|TEXT|세션 데이터| | |
---

### users

column|datatype|description|PK|FK|NN
---|---|---|---|---|---
auth_id|VARCHAR(255)|사용자의 로그인 id|ㅇ| |ㅇ
password|VARCHAR(255)|암호화된 사용자의 로그인 pw| | |ㅇ
salt|VARCHAR(255)|pw 암호화를 위한 salt 값| | |ㅇ
name|VARCHAR(255)|유저 이름| | |ㅇ
gender|VARCHAR(255)|성별| | |ㅇ
birth|DATE|생년월일| | |ㅇ
tel|VARCHAR(255)|전화번호| | |ㅇ
region_id|INT(2)|지역 id| |ㅇ|ㅇ
---

### regions

column|datatype|description|PK|FK|NN|AI
---|---|---|---|---|---|---
id|INT(2)|지역 id|ㅇ| |ㅇ|ㅇ|
name|VARCHAR(255)|지역 이름| | |ㅇ| |
---

### candidates

column|datatype|description|PK|FK|NN
---|---|---|---|---|---
election_id|INT(2)|선거유형 id|ㅇ|ㅇ|ㅇ
number|INT(2)|기호|ㅇ| |ㅇ
name|VARCHAR(255)|이름| | |ㅇ
party_id|INT(2)|정당 id| |ㅇ|ㅇ
birth|DATE|생년월일| | |ㅇ
gender|VARCHAR(255)|성별| | |ㅇ
campaign_link|VARCHAR(255)|유세 정보 링크| | |ㅇ
---

### elections

column|datatype|description|PK|FK|NN|AI
---|---|---|---|---|---|---
id|INT(2)|선거유형 id|ㅇ| |ㅇ|ㅇ|
name|VARCHAR(255)|선거유형| | |ㅇ| |
---

### parties

column|datatype|description|PK|FK|NN|AI
---|---|---|---|---|---|---
id|INT(2)|정당 id|ㅇ| |ㅇ|ㅇ|
name|VARCHAR(255)|정당명| | |ㅇ| |
---