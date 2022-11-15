### users
|column name    | data type          | constraints  |
| ------------- |:-------------:| -----:|
| id    | int | primary key, auto increment|
| first name | varchar(30) | not null |
| profile_name | varchar(30) | not null |
| username     | varchar(30)    |  not null, unique |
| hashedPassword | varbinary   |   not null |
| email | varchar(320) | not null, unique|
| previewImage | varchar(256)| |
|createdAt| datetime| now(), not null|
|updatedAt| datetime| now(), not null|



Table Users {
  id int [pk, increment] 
  first_name varchar
  last_name varchar
  profile_name varchar
  biography varchar
  email varchar
  password varchar
  previewImage varchar
  createdAt timestamp
  updatedAt timestamp
}


Table Posts {
  id int [PK, increment]
  user_id int
  caption varchar
  location varchar
  createdAt timestamp
  updatedAt timestamp
  }


Table Followers {
  id int [PK, increment]
  user_id int
  follows_user_id int
  following_status_status boolean
  createdAt timestamp
  updatedAt timestamp
}


Table Media {
  id int [pk, increment]
  user_id int
  post_id int
  media_file varchar
  type enum
  createdAt timestamp
  updatedAt timestamp
}


Table Comments {
  id int [pk, increment]
  user_id int
  post_id int
  comment varchar
  createdAt timestamp
  updatedAt timestamp
}


Table Replies {
  id int [pk, increment]
  comment_id int
  user_id int
  reply varchar
  createdAt timestamp
  updatedAt timestamp
}


Table Likes {
  id int [pk, increment]
  user_id int
  likeable_id int
  likeable_type varchar
  like_status boolean
  createdAt timestamp
  updatedAt timestamp
}

Ref: "Users"."id" < "Comments"."user_id"

Ref: "Posts"."id" < "Comments"."post_id"

Ref: "Users"."id" < "Posts"."user_id"

Ref: "Users"."id" < "Followers"."user_id"

Ref: "Users"."id" < "Followers"."follows_user_id"

Ref: "Users"."id" < "Likes"."user_id"

Ref: "Replies"."comment_id" > "Comments"."id"

Ref: "Users"."id" < "Media"."user_id"

Ref: "Users"."id" < "Replies"."user_id"

Ref: "Likes"."likeable_id" < "Replies"."id"

Ref: "Likes"."likeable_id" < "Posts"."id"

Ref: "Likes"."likeable_id" < "Comments"."id"

Ref: "Posts"."id" < "Media"."post_id"



