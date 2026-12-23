# Lebenslauf

Docker Desktop starten und im Projektordner `docker compose up -d` ausführen.
Die Seite ist unter http://127.0.0.1:8080 und pgAdmin unter http://127.0.0.1:5050 erreichbar.

Mit admin@example.com und dem Wert von ADMIN_PASSWORD aus .env anmelden.
Unter Servers den Eintrag Lebenslauf öffnen und DB_PASSWORD aus .env eingeben.
Der Datenbankbenutzer heißt resume. Beide Passwörter werden bei der ersten Einrichtung übernommen.
Bei einem frischen Klon ohne .env zuerst zwei verschiedene zufällige Passwörter in .env als DB_PASSWORD und ADMIN_PASSWORD hinterlegen.

Die Beispieldaten stehen direkt in web/index.html. Änderungen erscheinen nach dem Neuladen.
Die statische Seite funktioniert auch ohne Datenbank. PostgreSQL ist intern unter postgres:5432 erreichbar.

Mit `docker compose down` stoppen. Die Daten bleiben in Docker-Volumes gespeichert.
