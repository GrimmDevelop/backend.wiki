# Git

Für die Entwicklung am Backend wird Git benötigt. Lade für dein Betriebssystem die aktuelle Version von einem [offiziellem Kanal](https://git-scm.com/downloads) herunter.

# PHPStorm

Als IDE wird PHPStrom verwendet. Dazu am besten die [Toolbox von Jetbrains](https://www.jetbrains.com/toolbox/app/) installieren und darüber die aktuellste Version von PHPStrom. PHPStorm ist für Studenten kostenlos nutzbar.

# Lokaler Server

Unter **macOS** wird am besten [Laravel Valet](https://laravel.com/docs/5.7/valet#installation) verwendet.

Für die Entwicklung unter Windows empfiehlt sich [Docker](https://www.docker.com/get-started). Ein entsprechendes Packet (docker-compose) wird demnächst zur Verfügung gestellt.

# SSL

Für die Entwicklung sollte ein selbst erstelltes SSL-Zertifikat verwendet werden.

# Hosts

Unter Windows muss der entsprechende Host für die Entwicklung (z.B. grimm.test) in die Datei `C:\Windows\System32\drivers\etc\hosts` eingetragen werden. Dazu werden Administratorrechte benötigt.

# Sonstiges

In der Datei .env.example befindet sich ein Beispielsetup für die Grimm-App. Der Inhalt muss in eine neue Datei mit dem Namen .env im selben Verzeichnis kopiert werden. Die neue Datei kann nun je nach Entwicklungsumgebung angepasst werden.

Nach dem Erstellen der .env Datei muss ein neuer App-Key generiert und die Datenbank migriert werden.

1. `php artisan key:generate`
2. `php artisan migrate`
3. `php artisan grimm:permissions-update`
3. `php artisan tinker`
4. In Tinker: `$u = new \Grimm\User();`
5. `$u->name = 'Developer';`
6. `$u->email = 'admin@admin.com';`
7. `$u->password = bcryept('secret');`
8. `$u->save();`
9. `exit`