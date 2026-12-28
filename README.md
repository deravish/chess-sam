# Szachowa Passa

Szachy w przeglądarce: boty, zadania dnia, passa, otwarcia, trenerzy, zegar i motywy z bossami (2D i 3D).

**Zagraj: https://deravish.github.io/chess-sam/**

## Pierwsze uruchomienie strony

W repozytorium wejdź w **Settings → Pages**. W polu **Source** wybierz **Deploy from a branch**, w polu **Branch** wybierz `main` i `/ (root)`, a potem kliknij **Save**. Po chwili gra pojawi się pod adresem powyżej.

## Jak zmienić grę

Cała gra jest w pliku `index.html`. Otwórz go na GitHubie, kliknij ołówek, wprowadź zmianę i kliknij **Commit changes**. Możesz też wgrać nowy plik przez **Add file → Upload files**. Strona odświeży się sama po chwili.

## Pliki

| Plik | Do czego służy |
|---|---|
| `index.html` | cała gra |
| `manifest.webmanifest` | nazwa i ikona po dodaniu do ekranu telefonu |
| `sw.js` | gra działa bez internetu |
| `icon-192.png`, `icon-512.png` | ikona |
| `.nojekyll` | GitHub publikuje pliki bez przerabiania |

## Co działa na GitHubie

Boty, zadania, otwarcia, trenerzy, test Elo, zegar, statystyki i motywy. Postęp zapisuje się w przeglądarce na danym urządzeniu. Na inne urządzenie przeniesiesz go kodem zapisu z ustawień.

Gra online i ranking potrzebują bazy danych, więc działają tylko w wersji opublikowanej w Claude.
