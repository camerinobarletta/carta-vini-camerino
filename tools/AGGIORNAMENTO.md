# Aggiornamento automatico della carta

Procedura eseguita dall'attività pianificata (e utilizzabile a mano).

1. Leggere `index.html` dell'app "Carta vini – Camerino" (https://claude.ai/artifact/PdEPa2Lh4mrDKcCjVWchta) con lo strumento Artifact, action `read`, path `index.html`. Il file viene salvato su disco: passare quel percorso allo script.
2. Dalla cartella del repo: `python3 tools/build_site.py <file_salvato> .`
3. `git status --short`: se nulla è cambiato, fine. Se è cambiato, commit ("Aggiorna carta dalla pubblicazione del GG/MM") e push su `main`.

Regole: non modificare a mano index.html, img/ o fonts/. Se lo script fallisce o i vini risultano 0, non fare commit e segnalarlo.
