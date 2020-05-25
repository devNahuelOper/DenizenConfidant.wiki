Users
|column name  |	 data type  | 	details  
|-------------|-------------|------------------
|id	      |   integer   |	not null
|email     |    string    |	indexed, unique, not null
|pw_digest     |	  string    |	not null
|session_token |	  string    |	unique, not null
|created_at    |   datetime  |	not null
|updated_at    |	  datetime  |	not null


Artists
|column name  |	 data type  | 	details  
|-------------|-------------|------------------
|id	      |   integer   |	not null
|name     |    string    |	indexed, not null
|bio     |	  text    |	
|genre |	  string    |	not null
|performance |	  string    |	
|created_at    |   datetime  |	not null
|updated_at    |	  datetime  |	not null