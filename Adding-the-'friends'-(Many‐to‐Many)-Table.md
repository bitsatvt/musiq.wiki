### (1) Open MySQL and select the database
Run the following line in a BASH terminal to log in:  

`mysql -u <your-username> -p`  

Then run the following line in the MySQL terminal to select the database:  
```sql
USE music_app_db
```  
___

### (2) Create the Friends Table (Junction Table)
This table models friendships as a two-column composite primary key, with both columns referencing users.user_id.  Run the following lines to create the table locally:  
```sql
CREATE TABLE friends (
    user_id BIGINT UNSIGNED NOT NULL,
    friend_id BIGINT UNSIGNED NOT NULL,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (user_id, friend_id),
    KEY fk_friends_friend (friend_id),
    CONSTRAINT fk_friends_friend FOREIGN KEY (friend_id)
        REFERENCES users (user_id) ON DELETE CASCADE,
    CONSTRAINT fk_friends_user FOREIGN KEY (user_id)
        REFERENCES users (user_id) ON DELETE CASCADE
);
```
___

### (3) QUICK EXPLANATIONS:

PRIMARY KEY (user_id, friend_id):
- Prevents duplicate friendships (e.g. user 7 -> user 12; cannot happen twice)

FOREIGN KEY (...) REFERENCES users(user_id):
- Ensures both IDs exist in the users table

ON DELETE CASCADE:
- If a user is deleted --> all friendship links are automatically terminated
