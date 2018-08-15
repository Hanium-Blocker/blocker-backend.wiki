# checkmate Database Structure

## tables

name | description
--- | ---
[users](#users) | 사용자 계정 정보

---
### users
column|datatype|description|PK|FK|NN
---|---|---|---|---|---
auth_id|VARCHAR(255)|사용자의 로그인 id|ㅇ| |ㅇ
password|VARCHAR(255)|암호화된 사용자의 로그인 pw| | |ㅇ
salt|VARCHAR(255)|pw 암호화를 위한 salt 값| | |ㅇ
username|VARCHAR(255)|유저 이름| | |ㅇ
gender_id|TINYINT(1)|성별 id| |ㅇ|ㅇ
birth|DATE|생년월일| | |ㅇ
tel|VARCHAR(255)|전화번호| | |ㅇ
region_id|INT(2)|지역 id| |ㅇ|ㅇ
admin_state|TINYINT(1)|관리자 상태| | |ㅇ