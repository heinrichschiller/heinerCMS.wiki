## Installation

### Warnung! Diese Software ist noch unter entwicklung. Alpha Version. Nicht zum produktivem Einsatz empfohlen.

1. heinerCMS downloader
2. Enpacken sie heinerCMS in ihren Webspace (zum Beispiel in XAMPP htdocs-directory)
3. Installieren sie die Datenbank. Zum Beispiel im terminal mysql -u root -pPassword < Path/to/heinerCMS/_install_/project_db.sql
4. Erstellen Sie einen Benutzer in SQL. Zum Beispiel:
`INSERT INTO users (firstname,lastname,email,username,password,active)
VALUES ('test','user','test@test.de','test','$2y$10$qCgb4MKzbMKAqUU2LOFBQ.wGoAD6yBElFA7V7EPwK.QGCViJjx4mu',true);`
5. Versuchen sie sich einzuloggen

email: test@test.de
password: test

Viel Spaß!