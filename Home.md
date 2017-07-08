# What's UP Home

What's UP Home ist eine Überwachungssoftware, die über Rest, eine Kommunikation zu seinen Endgeräten aufbaut.
Als Client wird hier ein ESP8266 verwendet, der seine Sensoren abfragt und dann einen Rest Aufruf an den Server tätigt.

Der Server benötigt eine JRE, da es sich um einen Wildfly Server handelt. Des Weiteren wird Maven benötigt.

## Projekt bauen via Maven

1. Wechseln in das Verzeichnis: "whatsuphome_server"
2. Folgenden Befehl ausführen: "mvn package wildfly-swarm:run"
4. Browser öffnen und die Seite "http://localhost:8081/" aufrufen.
