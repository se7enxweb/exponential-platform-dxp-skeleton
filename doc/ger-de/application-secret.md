# Das Geheimnis der Anwendung für den Produktivbetrieb

Im Produktivbetrieb gibt es kein `APP_SECRET`, bis Sie eines setzen. Führen Sie das einmal im Projektordner aus, bevor
Sie die Website zum ersten Mal produktiv starten:

```bash
php -r 'echo PHP_EOL, "APP_SECRET=", bin2hex(random_bytes(16)), PHP_EOL;' >> .env.local
php bin/console cache:clear --env=prod
```

Der erste Befehl erzeugt einen neuen Zufallswert und hängt ihn an `.env.local` an. Steht dort schon eine Zeile
`APP_SECRET`, gilt die letzte.

Der Wert gehört nicht ins Repository. Bei mehreren Webservern setzen Sie auf allen denselben Wert. Ändern Sie ihn später
nur mit Absicht: Wer „Angemeldet bleiben“ gewählt hat, muss sich dann neu anmelden, und Links, die mit dem alten Wert
signiert sind, gelten nicht mehr.
