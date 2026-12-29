# HP Bilservice AB – publicering

Webbplatsen är en statisk sida. GitHub Actions publicerar `index.html` och `robots.txt` till GitHub Pages. Den äldre arbetsfilen `index.2.html` publiceras inte.

## Publicera på GitHub Pages

1. Skapa ett tomt repository på GitHub. Kopiera repositoryts HTTPS-adress.
2. I repositoryt, öppna **Settings → Pages** och välj **GitHub Actions** som publiceringskälla.
3. I VS Code-terminalen, kör:

   ```powershell
   cd "C:\Users\ipsdgm01\Downloads\AutoExperten"
   git init -b main
   git add index.html robots.txt .github/workflows/pages.yml README.md
   git commit -m "Prepare HP Bilservice website for publishing"
   git remote add origin https://github.com/DITT-KONTO/DITT-REPOSITORY.git
   git push -u origin main
   ```

   Byt ut adressen i `git remote add` mot adressen du kopierade från ditt repository.
4. Öppna fliken **Actions** och kontrollera att arbetsflödet **Publish static site to GitHub Pages** blir klart.
5. Hämta webbplatsens adress från **Settings → Pages** eller från arbetsflödets deployment.

Om du använder ett annat grennamn än `main` behöver `branches` i `.github/workflows/pages.yml` ändras så att det matchar.

## Bra att veta

- Egen domän och canonical-länk är inte inställda eftersom ingen domän har angetts. Lägg till dem när du vet den slutliga adressen.
- Bokningsformuläret förbereder ett mejl till verkstaden; det skickar inte automatiskt från webbplatsen.
- Typsnitten hämtas från Google Fonts. Om besökaren saknar anslutning används reservtypsnitt.
