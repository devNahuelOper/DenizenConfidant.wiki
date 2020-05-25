users
column name	data type	details
id	        integer	        primary key, not null
username	string	        indexed, unique, not null
pw_digest	string	        not null
session_token	string	        indexed, unique, not null
contact info	text	        not null
created_at	datetime	not null
updated_at	datetime	not null