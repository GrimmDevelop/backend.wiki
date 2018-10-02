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

SSH auschecken und eigenen Entwicklungsbranch erstellen (my-new-feature entsprechend ersetzen)
```
git clone git@github.com:GrimmDevelop/backend.git
git checkout origin/dev
git branch dev-my-new-feature
```

In der Datei .env.example befindet sich ein Beispielsetup für die Grimm-App. Der Inhalt muss in eine neue Datei mit dem Namen .env im selben Verzeichnis kopiert werden. Die neue Datei kann nun je nach Entwicklungsumgebung angepasst werden.

Nach dem Erstellen der .env Datei muss ein neuer App-Key generiert und die Datenbank migriert werden.

```
php artisan key:generate
php artisan migrate
php artisan grimm:permissions-update
```

Anschließend wird ein Testbenutzer erstellt.
```
php artisan tinker

$u = new \Grimm\User();
$u->name = 'Developer';
$u->email = 'admin@admin.com';
$u->password = bcryept('secret');
$u->save();
exit
```

In einem Datenbankprogramm (Sequel Pro, HeidiSQL, ...) muss eine Gruppe angelegt und anschließend der Testbenutzer der Gruppe hinzugefügt werden.