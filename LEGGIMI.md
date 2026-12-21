# FitTimer - come ottenere l'APK

1. Su github.com crea un account (gratis) e poi "New repository". Nome: fittimer. Scegli Private. Crea.
2. Nella pagina del repository clicca "uploading an existing file" e trascina TUTTO il contenuto di questa cartella: www, assets, package.json, capacitor.config.json, debug.keystore. Clicca "Commit changes".
3. Il workflow: clicca "Add file" > "Create new file". Nel nome scrivi esattamente `.github/workflows/build.yml`, incolla il contenuto del file build.yml e clicca "Commit changes". (Nello zip e' nella cartella nascosta .github)
4. Vai nella scheda Actions: parte la compilazione (circa 5-8 minuti). Se non parte, aprila e premi "Run workflow".
5. Finita, vai in Releases (colonna destra della pagina principale) e scarica FitTimer-x.x.x.apk.
6. Sul telefono apri l'APK e consenti l'installazione da fonti sconosciute.

## Aggiornare
- Sostituisci su GitHub il file www/index.html (apri il file, matita, incolla, Commit changes).
- Il numero di versione e' nella riga `const VER="..."` dentro www/index.html. Compare nell'app (Impostazioni) e nel nome dell'APK.
- Se cambia anche .github/workflows/build.yml, sostituisci per ultimo quello.
- Scarica il nuovo APK da Releases e installalo sopra al vecchio. Non cancellare mai debug.keystore: serve per poter aggiornare.
- Prima di disinstallare l'app usa Esporta (file o testo) in Impostazioni.

## Icona
Sostituisci assets/icon-only.png con un PNG quadrato 1024x1024 (cartella assets > Add file > Upload files).
