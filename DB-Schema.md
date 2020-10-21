![스크린샷, 2020-09-08 14-16-00](https://user-images.githubusercontent.com/64069827/92435879-5b98dd80-f1de-11ea-9d64-eb4ed2b1437c.png)

```sql
Table "User" {
"id" INT [pk, not null, increment]
"email" VARCHAR [not null]
"password" VARCHAR [not null]
"nickName" VARCHAR [not null]
"age" INT [not null]
"city" VARCHAR [not null]
"salt" VARCHAR 
"created_At" timestamp
"updated_At" timestamp
}


Table "Content" {
"id" INT [pk, not null, increment]
"title" VARCHAR [not null]
"text" text [not null]
"covid_date" INT [not null]
"referenceFile" VARCHAR 
"q_temp" INT [not null]
"q_resp" INT [not null]
"q_cough" INT [not null]
"q_appet" INT [not null]
"q_sleep" INT [not null]
"q_fatigue" INT [not null]
"q_psy" INT [not null]
"like" INT 
"created_At" timestamp
"updated_At" timestamp
"userId" INT [not null] 
}

Ref:"User"."id" < "Content"."userId" [update: cascade, delete: cascade]

Table "Comment" {
"id" INT [pk, not null, increment]
"comment" text [not null]
"created_At" timestamp
"updated_At" timestamp
"userId" INT [not null]
"contentId" INT [not null]
}

Ref: "User"."id" < "Comment"."userId"
Ref: "Content"."id" < "Comment"."contentId"

Table "Like" {
"id" INT [pk, not null, increment]
"like" boolean
"created_At" timestamp
"updated_At" timestamp
"userId" INT [not null]
"contentId" INT [not null]
}

Ref: "User"."id" < "Like"."userId"
Ref: "Content"."id" < "Like"."contentId"

Table "Tag" {
"id" INT [pk, not null, increment]
"tag" VARCHAR [not null]
"created_At" timestamp
"updated_At" timestamp
}

Table "Content_tag" {
"id" INT [pk, not null, increment]
"created_At" timestamp
"updated_At" timestamp
"contentId" INT [not null]
"tagId" INT [not null]
}

Ref: "Content"."id" < "Content_tag"."contentId"
Ref: "Tag"."id" < "Content_tag"."tagId"

Table "User_tag" {
"id" INT [pk, not null, increment]
"created_At" timestamp
"updated_At" timestamp
"userId" INT [not null]
"tagId" INT [not null]
}

Ref: "User"."id" < "User_tag"."userId"
Ref: "Tag"."id" < "User_tag"."tagId"
```