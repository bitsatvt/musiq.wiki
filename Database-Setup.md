## Downloading MySQL:

In WSL, run the command: `sudo apt install mysql-server`

## Creating the database:

To enter the mysql terminal, enter the command: `sudo mysql -u root`
Then, run the following SQL commands:
```
CREATE DATABASE music_app_db;
USE music_app_db;
CREATE TABLE users (
    user_id BIGINT UNSIGNED AUTO_INCREMENT NOT NULL PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    password_hash CHAR(255) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    creation_date DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```
## Getting the SQL File
To get the SQL file of the table creation, run the command: `sudo mysqldump -u root music_app_db > music_app_db.sql`
