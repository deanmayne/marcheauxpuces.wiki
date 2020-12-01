Actuellement sous construction !

**Users**

| Column | Column Type | Details |
| --- | --- | --- |
| id | integer | not null |
| name | string | not null |
| username | string | not null, unique |
| password_digest | string | not null |
| session_token | string | not null |

**Products**
| Column | Column Type | Details |
| --- | --- | --- |
| id | integer| not null, primary key|
| name | string | not null |
| description | string | not null |
| shipping_cost | string ? / integer? | not null |
| location | string | not null |
| owner_id | integer | not null, indexed, foreign key|