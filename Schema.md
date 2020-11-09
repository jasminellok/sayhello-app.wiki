
# **users**
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| username | string | not null, indexed, unique |
| email | string | not null, indexed, unique |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |
- index on username, unique: true 
- index on email, unique: true 
- index on session_token, unique: true

# **boards**
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| title | string | not null |
| author_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
- index on author_id 

# **lists**
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| title | string | not null |
| author_id | integer | not null, indexed, foreign key |
| board_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
- index on author_id 
- index on board_id 

# **cards**
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| title | string | not null |
| description | text |  |
| due_date | datetime |  |
| author_id | integer | not null, indexed, foreign key |
| board_id | integer | not null, indexed, foreign key |
| list_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
- index on author_id 
- index on board_id 
- index on list_id 

# **comments**
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| body | text | not null |
| author_id | integer | not null, indexed, foreign key |
| card_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
- index on author_id 
- index on card_id 

# **board_members**
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| board_id | integer | not null, indexed, foreign key |
| user_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
- index on board_id 
- index on user_id 

# **card_members**
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| card_id | integer | not null, indexed, foreign key |
| user_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
- index on card_id 
- index on user_id 
