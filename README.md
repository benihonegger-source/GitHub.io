# App-Starter

Web-App für das iPad, um eigene HTML-Lern-Apps zu sammeln und mit einem Tipp im Vollbild zu öffnen.

## Installation auf dem iPad
1. Die GitHub-Pages-Adresse dieses Repositorys in Safari öffnen.
2. Teilen › „Zum Home-Bildschirm“ › Hinzufügen.
3. Ab jetzt App-Starter immer über das Symbol auf dem Home-Bildschirm öffnen.

## Funktionen
- HTML-Dateien aus „Dateien“ importieren (mehrere auf einmal) oder per Drag & Drop
- Vollbild, „Neue Version einspielen“
- Kindermodus (unsichtbarer Schliessen-Knopf, Ecke 1,5 s gedrückt halten)

## Datenschutz
- Lernstände werden nie gespeichert: Apps erhalten nur einen flüchtigen Speicher im Arbeitsspeicher.
- Beim Schliessen einer App werden localStorage, sessionStorage, Cookies, IndexedDB und Caches gelöscht – die App startet beim nächsten Öffnen komplett neu.
- Keine Web-Adressen: Websites lassen sich weder hinzufügen noch aus einer App heraus öffnen (Links, Formulare, window.open werden blockiert).
- Kein Export, keine Sicherung, keine Datenübertragung. Gespeichert wird nur die App-Bibliothek (die HTML-Dateien selbst).
