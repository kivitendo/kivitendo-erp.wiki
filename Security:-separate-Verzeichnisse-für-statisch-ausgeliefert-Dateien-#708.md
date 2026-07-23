Ich hab mal Niklas Kommentar zum Updaten hier ins Wiki gestellt

es geht um diesen PR: https://github.com/kivitendo/kivitendo-erp/pull/708

Weshalb das nötig ist

unter config/ liegen sensible Daten.
Die Konfiguration von Apache für Authentifikationsmechanismen und zusätzliche Einschränkungen der lesbaren Verzeichnisse führt schnell zu Logikfehlen. (Oder- statt Und-Verknüpfungen, etc.)

Ziel: Wir machen gerade die sicherheitsrelevante Konfig möglichst einfach für Admins.

# Was wir nicht mehr sehen wollen

`<DirectoryMatch /path/to/kivitendo-erp/users>`

`Require all denied`

`</DirectoryMatch>`

`cat config/.htaccess`

`<IfModule mod_authz_core.c>`

  `# Apache 2.4`

  `Require all denied`

`</IfModule>`

`<IfModule !mod_authz_core.c>`

  `# Apache 2.2`

  `Order deny,allow`

  `Deny from all`

`</IfModule>`

**Bessere Lösung**
Alle statischen Dateien nach public/ verschieben und nur dieses Verzeichnis ausliefern.

`ls public/`

`css  doc  image  js`

Probiert mal, ob das etwas kaputt macht.
Webserver-Konfig ist wie dokumentiert anzupassen.

Darauf, den Code in ein Unterverzeichnis zu verschieben, habe ich bisher absichtlich verzichtet, denn dies würde einen Rebase sämtlicher auf der vorherigen Version basierenden Branches erschweren.

Der Dispatcher wurde in ein separates Verzeichnis fcgi/ verschoben. Damit sämtliche Dateipfade (VERSION, spool, users, ...) weiterhin stimmen, rufe ich ein chdir('..') im Dispatcher auf. Damit stimmen dann auch die Includes-Pfade wieder, die ansonsten angepasst werden müssten.

# Tipp zum Rebase von Branches auf den master-Branch nach dieser Änderung
Eben erfolgreich getestet mit https://github.com/kivitendo/kivitendo-erp/pull/819. Lediglich als Idee, um das zu automatisieren, nicht als perfekte Anleitung:

Rebase auf den master-Branch durchführen, und zwar vor Commit https://github.com/kivitendo/kivitendo-erp/commit/5025059aec88dcaf1e2cefc41dccaa3faed0d245 Separate public files: statische Dateien verschoben nach public/
alle Commit auf dem Branch (hier explarisch 31 Stück) als Patches exportieren: git format-patch -31
die Dateipfade in den Patches ändern:

`sed -e 's|^--- a/css/design40|--- a/public/css/design40|g' -i 0*`

`sed -e 's|^+++ b/css/design40|+++ b/public/css/design40|g' -i 0*`

`sed -e 's|^--- a/js|--- a/public/js|g' -i 0*`

`sed -e 's|^+++ b/js|+++ b/public/js|g' -i 0*`

`sed -e 's|^--- a/image|--- a/public/image|g' -i 0*`

`sed -e 's|^+++ b/image|+++ b/public/image|g' -i 0*;`

alle Commits droppen: `git rebase -i HEAD~31`

rebase auf den aktuellen master-Branch

die Patches wieder anwenden: `git am 00*`

Damit musste ich nichts händisch editieren beim Rebase.