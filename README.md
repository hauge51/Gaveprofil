# Gaveprofil 2.2 – udgivelse

## Privatliv

**Læg aldrig `index.html` fra den private pakke på et offentligt GitHub-repository.** Den indeholder Max’ indbyggede profil og vurderinger i kildekoden.

Den delbare pakke indeholder en tom startprofil og samme katalog. Brug den som offentlig version. Alle nye brugerdata gemmes lokalt i brugerens egen browser. Der er ikke login, cloudsync eller profilbeskyttelse på tværs af enheder.

## GitHub Pages

1. Opret et nyt public repository på GitHub, f.eks. `gaveprofil`.
2. Upload filerne **fra den delbare ZIP**, hvor `venner.html` er omdøbt til `index.html`, til repository-roden.
3. Under Settings → Pages: vælg Deploy from a branch, branch `main`, folder `/ (root)`.
4. Åbn adressen `https://BRUGERNAVN.github.io/gaveprofil/`.
5. Test på Android via Chrome → menu → Føj til startskærm / Installér app.

## Fotos og kilder

Kataloget indeholder 30 henvisninger til virkelige fotos/screenshot på eksterne websteder, med krediterende links til kilden. 20 af opslagene viser konkrete produkter; de øvrige er eksempel-/oplevelsesfotos. Nogle fotos kan blive blokeret af billedserverens hotlink-politik, og deres copyright/licens er ikke afklaret. **Verificér billedrettigheder før bred offentliggørelse** eller udskift med egne/licenserede fotos. Appen kopierer ikke fotografierne til repository.

## Opdateringer

Redigér filerne på GitHub, og commit. GitHub Pages udgiver de seneste ændringer. Den lokale profil i browseren bevares, så længe den samme origin og localStorage-nøgle bruges. Service worker er opdateret.
