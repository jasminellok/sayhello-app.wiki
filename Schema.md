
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
| `git status` | List all *new or modified* files | `git status` |
| `git diff` | Show file differences that **haven't been** staged | `git status` |

# **board_members**
| column name | data type | details |
| --- | --- | --- |
| `git status` | List all *new or modified* files | `git status` |
| `git diff` | Show file differences that **haven't been** staged | `git status` |

# **board_members**
| column name | data type | details |
| --- | --- | --- |
| `git status` | List all *new or modified* files | `git status` |
| `git diff` | Show file differences that **haven't been** staged | `git status` |

# **card_members**
| column name | data type | details |
| --- | --- | --- |
| `git status` | List all *new or modified* files | `git status` |
| `git diff` | Show file differences that **haven't been** staged | `git status` |
