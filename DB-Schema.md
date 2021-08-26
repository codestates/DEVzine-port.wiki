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

## Example
Seed 작업 이후 수정 예정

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

## Mongoose Schema Example
```js
const mongoose = require("mongoose");
let autoIncrement = require('mongoose-auto-increment');
autoIncrement.initialize(mongoose.connection);

const articleSchema = mongoose.Schema({
    article_id : {
        type: Number
    },
    article_title : {
        type: String,
        required: true,
        unique: true,
        trim: true
    },
    article_content : {
        type: String,
        required: true,
        trim: true
    },
    article_date : {
        type: Date,
        required: true,
        default: Date.now()
    },
    article_keyword : {
        type: String,
        required: true
    },
    article_url : {
        type: String,
        required: true,
        unique: true
    },
    hit : {
        type: Number,
        default: 0
    }
    
});

articleSchema.plugin(
    autoIncrement.plugin,
    {
        model : 'articles',
        field : 'article_id',
        startAt: 1,
        increment : 1 
    });
const Article = mongoose.model("articles", articleSchema);

module.exports = { Article };
```