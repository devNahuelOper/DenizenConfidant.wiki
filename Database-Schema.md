**Users**
|column name  |	 data type  | 	details  
|-------------|-------------|------------------
|id	      |   integer   |	not null
|username   |    string    |	indexed, unique, not null
|pw_digest     |	  string    |	not null
|session_token |	  string    |	unique, not null
|first_name     |	  string    |	not null
|last_name     |	  string    |	not null
|default_region     |	  string    |	not null
|language    |	  string    |	not null
|birthday     |	  date    |	not null
|gender    |	  string    |	not null
|events    |    text    |	default: [], array: true
|created_at    |   datetime  |	not null
|updated_at    |	  datetime  |	not null

**DJs**
|column name  |	 data type  | 	details  
|-------------|-------------|------------------
|id	      |   integer   |	not null
|name     |    string    |	 not null
|nationality	      |   string   |
|bio     |	  text    |	
|genre |	  string    |	not null
|created_at    |   datetime  |	not null
|updated_at    |	  datetime  |	not null

**Events**
|column name  |	 data type  | 	details  
|-------------|-------------|------------------
|id	      |   integer   |	not null
|name     |    string    |	not null
|date |	  date   |	 not null
|venue |	  string    |	 not null
|location |	  string   |	 not null
|headliners |	  text   |	 not null
|description |	  text   |	
|user_id	      |   integer   |	indexed 
|created_at    |   datetime  |	not null
|updated_at    |	  datetime  |	not null

**Genres**
|column name  |	 data type  | 	details  
|-------------|-------------|------------------
|id	      |   integer   |	not null
|name     |    string    |	not null
|description |	  text    |	not null
|artists |	  text    |	default: [], array: true
|created_at    |   datetime  |	not null
|updated_at    |	  datetime  |	not null

**News**
|column name  |	 data type  | 	details  
|-------------|-------------|------------------
|title	      |   string   |	not null
|blurb    |    string    |	
|author    |    string    |	
|category    |    string    |	
|body    |    text    |	not null
|created_at    |   datetime  |	not null
|updated_at    |	  datetime  |	not null

----------------
**BONUS**
----------------

**Albums**
|column name  |	 data type  | 	details  
|-------------|-------------|------------------
|id	      |   integer   |	not null
|name     |    string    |	not null
|artist_id |	  integer    |	indexed, not null
|genre_id |	  integer    |	indexed, not null
|year |	  integer   |	 not null
|created_at    |   datetime  |	not null
|updated_at    |	  datetime  |	not null

**Tracks**
|column name  |	 data type  | 	details  
|-------------|-------------|------------------
|id	      |   integer   |	not null
|name     |    string    |	not null
|album_id     |	  integer    |	indexed, not null
|ord |	  integer   |	indexed, not null
|created_at    |   datetime  |	not null
|updated_at    |	  datetime  |	not null

**Venues**
|column name  |	 data type  | 	details  
|-------------|-------------|------------------
|id	      |   integer   |	not null
|name     |    string    |	not null
|address |	  string  |	 not null
|door_policy |	  string    |	 
|description |	  text   |	 
|created_at    |   datetime  |	not null
|updated_at    |	  datetime  |	not null