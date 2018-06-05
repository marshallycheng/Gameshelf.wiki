## Games 

| column | data | details |
|--------|-------|---------|
| id | integer | not null, primary key|
| title | string | not null, indexed unique|
| genre | string | not null, indexed |
| description | text | not null |
| image_url | string | not null |

## Users

| column | data | details |
|--------|-------|---------|
| id | integer | not null, primary key|
| username | string | not null, indexed unique|
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| image_url | string | |

## Reviews

| column | data | details |
|--------|-------|---------|
| id | integer | not null, primary key|
| user_id | integer | not null, foreign key(references users), unique combo index|
| game_id | integer | not null, foreign key(references games), unique combo index |
| body | text | not null |
| rating | integer | not null, between 1 and 10 |

## Favorites(BONUS)

| column | data | details |
|--------|-------|---------|
| id | integer | not null, primary key|
| user_id | integer | not null, foreign key(references users), unique combo index |
| game_id | integer | not null, foreign key(references games), unique combo index|

## Collections(BONUS)

| column | data | details |
|--------|-------|---------|
| id | integer | not null, primary key|
| user_id | integer | not null, foreign key(references users), indexed|
| title | string | not null|

## Collection Listing(BONUS)

| column | data | details |
|--------|-------|---------|
| id | integer | not null, primary key|
| collection_id | integer | not null, foreign key(references collections), indexed|
| game_id | string | not null, foreign key(references games), indexed|





