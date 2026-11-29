# yt-stats

Aktuelle Aufrufe und Abonnenten meiner YouTube-Shorts-Kanäle für die Projektseite auf [nilsschmid.com](https://nilsschmid.com/yt-short-bots).

## So funktioniert es

Ein Raspberry Pi fragt einmal am Tag die YouTube Data API ab, zählt die Aufrufe aller Videos pro Kanal zusammen und lädt das Ergebnis als `stats.json` hierher. GitHub Pages stellt die Datei bereit, die Webseite liest sie beim Laden.

Der Pi baut dabei nur ausgehende Verbindungen auf. Er schreibt über einen Deploy Key, der nur für dieses Repo gilt. API-Schlüssel und Zugangsdaten bleiben auf dem Pi.

## Datei

```
https://nils557.github.io/yt-stats/stats.json
```

```json
{
  "updated": "2026-11-29T19:27:37+00:00",
  "total_views": 1895519,
  "total_subscribers": 980,
  "bots": {
    "nature": { "views": 723705, "subscribers": 332, "stale": false },
    "lookcloser": { "views": 420554, "subscribers": 114, "stale": false },
    "ball": { "views": 751260, "subscribers": 534, "stale": false }
  }
}
```

`stale: true` heisst, dass ein Kanal beim letzten Lauf nicht abrufbar war. Dann steht sein letzter bekannter Wert drin.

Alle Zahlen sind öffentlich auf YouTube sichtbar. Abonnenten gibt YouTube nur gerundet heraus.
