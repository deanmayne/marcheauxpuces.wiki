Actuellement sous construction !

# **Users**

| Column | Column Type | Details |
| --- | --- | --- |
| id | integer | not null |
| name | string | not null |
| username | string | not null, indexed, unique|
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |

# **Products**
| Column | Column Type | Details |
| --- | --- | --- |
| id | integer| not null, primary key|
| name | string | not null |
| description | string | not null |
| shipping_cost | string ? / integer? | not null |
| location | string | not null |
| owner_id | integer | not null, indexed, foreign key|

# **Reviews**
| Column | Column Type | Details |
| --- | --- | --- |
| id | integer | not null, primary key|
| body | string | not null|
| rating | integer | not null|
| author_id | integer | not null, indexed, foreign key|
| product_id | integer | not null, indexed, foreign key|

# **Shopping Cart**
| Column | Column Type | Details |
| --- | --- | --- |
| id | integer | not null, primary key|
| product_id | integer | not null, indexed, foreign_key|
| cart_id | integer | not null, indexed, foreign_key|
| shopper_id | integer | not null, indexed, foreign_key|
| quantity | integer | not null |