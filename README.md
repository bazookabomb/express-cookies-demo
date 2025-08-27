# Dies ist eine einfache Anwendung, die zeigt wie ein Cookie beim Client gesetzt und abgefragt werden kann

## Server starten

Im Projektverzeichnis mit folgendem Befehl starten:

```
npm start
```

Alternativ:
```
node index.js
```

## Was speichert der Cookie?

Der Server legt einen Cookie an, der den Namen des eingeloggten users speichert als httpOnly und mit einer Zeitdauer von 1 Minute

## Wo sieht man den Cookie in den DevTools?

Im Browser die DevTools öffnen (F12), dann unter **Application** (Chrome) oder **Speicher** (Firefox) → **Cookies** den Cookie für die aktuelle Seite einsehen.
