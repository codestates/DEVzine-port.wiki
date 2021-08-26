# MongoDB
## Models
```shell
collection : articles
document 구조 : 
{
    "_id": < ObjectId > ,
    "article_id": <Integer>,
    "article_title": < String > ,
    "article_content": < String > ,
    "article_date": < Date > ,
    "article_keyword": < String > ,
    "article_url": < String > ,
    "article_publisher": < String >
    "hit": < Integer >
}

collection : users
document 구조 :
{
    "_id": < ObjectId > ,
    "user_email": < String > ,
    "user_password": < String > ,
    "user_name": < String > ,
    "user_gender": < String > ,
    "user_age": < String > ,
    "user_position": <String>,
    "user_language": <Array>,
    "subscribed": < Boolean >,
    "contribution_id": < Array > # contribution_id 참조
}

collection : contributions
document 구조 :
{
    "_id": < ObjectId > ,
    "contibution_id": < Integer >,
    "contibution_keyword": < String >,
    "contribution_title": < String >,
    "contribution_url": < String > , # devzine-port.com 으로 라우팅 되는 url
    "contribution_content" : <String>,
    "temp_keyword": < String >
    "temp_title": < String >,
    "temp_content" : <String>,
    "status": <Integer> # 상태 코드
    "user_email": < String >, # user_email 참조
    "hit": < Integer >,
    "subscribed": <Boolean> 
}

collection : subscribers
document 구조 : 
{
    "_id": < ObjectId > ,
    "subscriber_email": < String > 
}

collection : newsletters 
document 구조 : 
{
    "_id": < ObjectId > ,
    "newsletter_date": < Date >,
    "newsletter_content": < String >
    "newsletter_total_recipients": < Integer >
}

collection : subscribers
document 구조 : 
{
    "_id": < ObjectId > ,
    "subscriber_email": < String > 
}

collection : verifiedemails
document 구조 : 
{
    "_id": < ObjectId > ,
    "temp_email": < String > 
}

collection : admins
document 구조 : 
{
    "_id": < ObjectId > ,
    "admin_id": < String >,
    "admin_password": < String >,
}

collection : stats
document 구조 : 
{
    "_id": < ObjectId > ,
    "stat_datetime": < Date >,
    "stat_content": < Object >,
}
```

## DB Options
### Articles

- `article_keyword`
    - 보안
    - AI/로봇
    - 게임
    - 블록체인
    - 코딩
    - 머신러닝
    - 빅 데이터
    - 클라우드
    - 모바일
    - 퍼스널 컴퓨팅
    - 기타

### Users

- `user_gender`
    - 여자
    - 남자
    - 선택안함
- `user_position`
    - 서버/백엔드
    - 프론트엔드
    - 풀스택
    - 머신러닝/인공지능
    - 학생
    - 데이터분석
    - Android
    - IOS
    - 기타
- `user_language`
    - C
    - C++
    - C#
    - Java
    - JavaScript
    - Python
    - SQL
    - PHP
    - 기타
- `user_age`
    - 10대
    - 20대
    - 30대
    - 40대
    - 50대
    - 60대 이상

### Contributions
- `status`
    - 승인 대기 (00~09)
        - `100` : 게시 승인 대기
        - `101` : 수정 승인 대기
        - `102` : 삭제 승인 대기
    - 승인 완료 (10~19)
        - `110` : 게시 승인 완료
        - `111` : 수정 승인 완료
        - `112` : 삭제 승인 완료
    - 승인 거부 (20~29)
        - `120` : 게시 승인 거부
        - `121` : 수정 승인 거부
        - `122` : 삭제 승인 거부
    - 기타 (30~39)
        - `130` : 기타

## MongoDB Data Types
- string
- integer
- double (float)
- boolean
- null
- array
- object
- object id
- undefined
- binary
- date

## Mongoose Data Types
- [String](https://mongoosejs.com/docs/schematypes.html#strings)
- [Number](https://mongoosejs.com/docs/schematypes.html#numbers)
- [Date](https://mongoosejs.com/docs/schematypes.html#dates)
- [Buffer](https://mongoosejs.com/docs/schematypes.html#buffers)
- [Boolean](https://mongoosejs.com/docs/schematypes.html#booleans)
- [Mixed](https://mongoosejs.com/docs/schematypes.html#mixed)
- [ObjectId](https://mongoosejs.com/docs/schematypes.html#objectids)
- [Array](https://mongoosejs.com/docs/schematypes.html#arrays)
- [Decimal128](https://mongoosejs.com/docs/api.html#mongoose_Mongoose-Decimal128)
- [Map](https://mongoosejs.com/docs/schematypes.html#maps)