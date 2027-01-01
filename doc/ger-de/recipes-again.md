# Die Rezepte neu installieren

Kopieren Sie die Zeile `APP_SECRET` aus `.env.dev` nach `.env.local`, bevor Sie die Rezepte mit
`composer recipes:install --force` neu installieren. Sonst wird die Zeile entfernt und die Entwicklungsumgebung verwendet
ein neues Geheimnis: Dort früher ausgestellte Web-Tokens gelten nicht mehr.
