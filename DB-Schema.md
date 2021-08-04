# MonggoDB
## Model
```shell
database (instance) : devzin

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
    "publishment": < String > , 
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
    "user_age": < Integer > ,
		"user_position": <String>,
		"user_language": <Array>,
    "subscribed": < Boolean >
}

collection : contributions
document 구조 :
{
    "_id": < ObjectId > ,
    "user_id": < ObjectId > , # db.users.user_id 참조,
		"contibution_keyword": < String >
		"contribution_title": < String >,
    "contribution_url": < String > ,
		"contribution_content" : <String>,
		"status": <String> 
# ['pending' (심사중), 'accepted' (심사 완료) , 'rejected' (반려, 실패) ] 
}

collection : subscribers
document 구조 : 
{
		"_id": < ObjectId > ,
		"subscriber_email": < String > 
}
```

## Example(초안)
```shell
database (instance) : devzin

collection : magazines
document 구조 : 
{
    "_id": ObjectId('a1s2d3f4') ,
    "magazine_id": 1 ,
    "release_date": 2021-08-03 ,
    "articles": [{
        "category": "개발자" ,
        "title": "코딩 잘하면 모여, 토스, 경력 3년 이하 개발자 공개채용"
        "thumbnail_url": "https://search.pstatic.net/common/?src=https%3A%2F%2Fimgnews.pstatic.net%2Fimage%2Forigin%2F014%2F2021%2F08%2F03%2F4685808.jpg&type=ff264_180&expire=2&refresh=true" ,
        "content": "토스를 운영하는 비바리퍼블리카는 경력 3년 이하 개발자 를 채용하는 ‘2021 토스 NEXT 개발자 챌린지'를 시작한다고 3일 밝혔다. 토스 코어와 토스뱅크, 토스증권, 토스페이먼츠 등 총 4개 계열사에서 동시 모집하며..." ,
        "article_date": 2021-08-02 10:00:00 ,
        "publishment": "파이낸셜뉴스" , 
				"article_url": "http://www.fnnews.com/"
    },
		{
        "category": "자바스크립트" ,
        "title": "원격 근무 체제 자리 잡기 시작하자 다시 부활하는 HTML 스머글링"
        "thumbnail_url": "https://search.pstatic.net/common/?src=https%3A%2F%2Fimgnews.pstatic.net%2Fimage%2Forigin%2F5016%2F2021%2F08%2F02%2F91566.jpg&type=ofullfill264_180_gray&expire=2&refresh=true" ,
        "content": "HTML 스머글링의 장점은 HTML5의 합법적 기능들과 자바스크립트 코드를 사용해 파일을 유포하기 때문에 네트워크 보안 도구들을 회피하기가 쉽다는 것이다. 대부분의 보안 도구들은 트래픽을 지켜보다가 수상한..." ,
        "article_date": 2021-08-02 10:00:00 ,
        "publishment": "보안뉴스" , 
				"article_url": "https://www.boannews.com/media/view.asp?idx=99513&kind="
    }
],
    "hit": 0
}

collection : users
document 구조 :
{
    "_id": ObjectId('a1s2d3f4') ,
    "user_id": 1 ,
    "email": "test@test.com" ,
    "username": "testing" ,
    "password": "hashedpassword" ,
    "sex": "F" ,
    "age": 20 ,
    "subscribed": false
}

collection : contributions
document 구조 :
{
    "_id": ObjectId('a1s2d3f4') ,
    "user_id": ObjectId('a1s2d3f4') ,
    "contribution_url": "https://haeunyah.tistory.com/78" ,
}
```

## MongoDB Daty Types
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