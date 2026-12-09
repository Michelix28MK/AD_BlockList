# pihole-blocklist

Blocklist personale per [Pi-hole](https://pi-hole.net/): pubblicita', tracker e telemetria.

## Liste

| File | Contenuto | Rischio di rotture |
|------|-----------|--------------------|
| `blocklist.txt` | Ads, tracker, telemetria dei produttori | Basso |
| `blocklist-extra.txt` | Analytics Google, Meta, banner cookie, servizi di sistema | Medio |

## Uso

In Pi-hole vai su **Lists**, incolla l'URL e clicca **Add blocklist**:

```
https://raw.githubusercontent.com/TUOUTENTE/pihole-blocklist/main/blocklist.txt
https://raw.githubusercontent.com/TUOUTENTE/pihole-blocklist/main/blocklist-extra.txt
```

Poi aggiorna gravity: **Tools -> Update Gravity** oppure `pihole -g`.

## Note

- Un dominio per riga, solo match esatto (i sottodomini non vengono bloccati).
- Se un sito o un'app smette di funzionare, disattiva `blocklist-extra.txt`
  e verifica nel Query Log quale dominio e' stato bloccato.
- Ogni push controlla formato e duplicati (GitHub Actions).
