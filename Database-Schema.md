USERS
|column name  |	 data type  | 	details  
|-------------|-------------|------------------
|id	      |   integer   |	not null
|username     |    string    |	indexed, unique, not null
|pw_digest     |	  string    |	not null
|session_token |	  string    |	unique, not null
|created_at    |   datetime  |	not null
|updated_at    |	  datetime  |	not null


