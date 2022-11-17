
![Screenshot 2022-11-14 at 9 55 30 PM](https://user-images.githubusercontent.com/92420431/201837655-5cd203b3-f371-4b54-801a-38ae0c952f6a.png)


### users
|column name    | data type          | constraints  |
| ------------- |:-------------:| -----:|
| id    | int | primary key, auto increment|
| first_name | varchar(50) | not null |
| last_name | varchar(50) | not null |
| username | varchar(50) | not null, unique |
| biography    | varchar(256)    |   |
| email | varchar(50) | not null, unique|
| hashed_password | varbinary   |   not null |
| preview_image | varchar(256)| not null |
|created_at| datetime| now(), not null|
|updated_at| datetime| now(), not null|

### posts
|column name    | data type          | constraints  |
| ------------- |:-------------:| -----:|
| id    | int | primary key, auto increment|
| user_id   | int | not null <br /> FK(references: > users.id) |
| caption   | varchar(256) | |
| location   | varchar(100) | |
|created_at| datetime| now(), not null|
|updated_at| datetime| now(), not null|

### followers
|column name    | data type          | constraints  |
| ------------- |:-------------:| -----:|
| id    | int | primary key, auto increment|
| user_id    | int | not null <br /> FK(references: > users.id)|
| follows_user_id   | int | not null <br /> FK(references: > users.id)|
| following_status   | boolean | not null, default true|
|created_at| datetime| now(), not null|
|updated_at| datetime| now(), not null|

### media
|column name    | data type          | constraints  |
| ------------- |:-------------:| -----:|
| id    | int | primary key, auto increment|
| user_id    | int | not null <br /> FK(references: > users.id)|
| post_id    | int | not null <br /> FK(references: > posts.id)|
| media_file    | varchar(256) | not null|
| type    | enum | not null|
|created_at| datetime| now(), not null|
|updated_at| datetime| now(), not null|

### comments
|column name    | data type          | constraints  |
| ------------- |:-------------:| -----:|
| id    | int | primary key, auto increment|
| user_id    | int | not null <br /> FK(references: > users.id)|
| post_id    | int | not null <br /> FK(references: > posts.id)|
| comment    | varchar(256) | not null|
|created_at| datetime| now(), not null|
|updated_at| datetime| now(), not null|

### replies
|column name    | data type          | constraints  |
| ------------- |:-------------:| -----:|
| id    | int | primary key, auto increment|
| user_id    | int | not null <br /> FK(references: > users.id)|
| comment_id    | int | not null <br /> FK(references: > comments.id)|
| reply    | varchar(256) | not null|
|created_at| datetime| now(), not null|
|updated_at| datetime| now(), not null|

### like
|column name    | data type          | constraints  |
| ------------- |:-------------:| -----:|
| id    | int | primary key, auto increment|
| user_id    | int | not null <br /> FK(references: > users.id)|
| likeable_id    | int | not null <br /> FK(references: > posts.id) <br /> FK(references: > comments.id) <br /> FK(references: > replies.id)|
| likeable_type    | varchar(50) | not null|
| like_status    | boolean | not null, default true|
|created_at| datetime| now(), not null|
|updated_at| datetime| now(), not null|



