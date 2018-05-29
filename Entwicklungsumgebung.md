Hier möchte ich kurz umschreiben, wie meine Entwicklungsumgebung für heinerCMS aussieht damit falls jemand Interesse hat, möglichst "originalgetreu" nachbauen kann. 

Prinzipiell kann man jede IDE und Texteditor zum Erstellen und Verändern des Codes verwenden. Das gleiche gilt auch für die LAMP-Umgebung. Zum Entwickeln verwende ich Eclipse IDE mit PHP-Paketen und XAMPP als LAMP. Die Konfiguration möchte ich hier beschreiben.

## XAMPP
Zitat der Projektseite:
> XAMPP ist eine vollständig kostenlose, leicht zu installierende Apache-Distribution, die MariaDB, PHP und Perl enthält. Das XAMPP Open-Source-Paket wurde für eine extrem einfache Installation und Nutzung eingerichtet.

### Bezug
https://www.apachefriends.org/de/index.html
Ich verwende überwiegend die Windows Version, MacOS und Linux werden als Betriebssysteme zusätzlich unterstützt. Ich beziehe mich hier aber immer auf die Windows Version.

### Xdebug einrichten
Die Einrichtung von Xdebug wird im XAMPP Dashboard->How To Guides->Activate and Use Xdebug erklärt. XAMPP installieren und starten. Danach einen Browser starten und localhost eingeben.

### VirtualHost einrichten
Für die Entwicklung verwende ich eine VirtualHost-Umgebung, weil es den realen Bedingung viel näher kommt und auch weil gewisse Einstellungen (zb. der .htaccess) nur so funktionieren werden. Die Anleitung dazu findet man wieder in XAMPP-Dashboard->"HOW-TO Guides"->Configure VirtualHosts.

## Eclipse IDE
### Bezug und Installation
Der Eclipse-Installer kann hier bezogen werden: [eclipse-installer download](https://www.eclipse.org/downloads/)
### heinerCMS per Git holen
### PHP einrichten
### Xdebug einrichten

