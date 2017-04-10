## Installation

### Warning! This Software is under construction. Alpha Version. Not recommended for productivity.

1. Download heinerCMS
2. Unzip heinerCMS in your Webspace (for example in XAMPP htdocs-directory)
3. Install the Database. For example in terminal mysql -u root -pPassword < Path/to/heinerCMS/_install_/project_db.sql
4. Create a user in SQL. For example:
`INSERT INTO users (firstname,lastname,email,username,password,active)
VALUES ('test','user','test@test.de','test','$2y$10$qCgb4MKzbMKAqUU2LOFBQ.wGoAD6yBElFA7V7EPwK.QGCViJjx4mu',true);`
5. Try login

email: test@test.de
password: test

Please enjoy!