# Roadtrip: Åndalsnes → Søgne

Liten statisk nettside med reiseplan for en roadtrip gjennom Jotunheimen,
Valdres og Setesdal. Én fil — `index.html` — uten byggesteg.

## Funksjoner
- Nedtrekksmeny per dag med hovedforslag + alternativer
- Knapper til turbeskrivelser (ut.no), kjøreruter (Google Maps) og booking
- Sjekkliste som huskes mellom besøk (localStorage) med fremdriftsmåler
- Mobiloptimalisert (store trykkflater, touch-vennlige nedtrekk)

## Kjøre lokalt
```bash
python3 -m http.server 8123 --directory .
# åpne http://localhost:8123
```

## Publisere på GitHub Pages

### Alternativ A — med `gh` (raskest, krever innlogging)
```bash
gh auth login                      # logg inn én gang
gh repo create roadtrip-andalsnes-sogne --public --source=. --remote=origin --push
gh api -X POST repos/:owner/roadtrip-andalsnes-sogne/pages \
  -f source.branch=main -f source.path=/        # slå på Pages
```
URL blir: `https://<brukernavn>.github.io/roadtrip-andalsnes-sogne/`

### Alternativ B — uten `gh` (kun nettleser + git)
1. Lag et nytt, tomt **public** repo på https://github.com/new
   (navn f.eks. `roadtrip-andalsnes-sogne`, ikke huk av for README).
2. Koble til og push:
   ```bash
   git remote add origin https://github.com/<brukernavn>/roadtrip-andalsnes-sogne.git
   git push -u origin main
   ```
3. På GitHub: **Settings → Pages → Build and deployment**
   → Source: *Deploy from a branch* → Branch: `main` / `/ (root)` → **Save**.
4. Etter ~1 min ligger siden på
   `https://<brukernavn>.github.io/roadtrip-andalsnes-sogne/`.
