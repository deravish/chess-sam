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
| `peerjs.min.js` | łączy graczy w grze online (biblioteka PeerJS, licencja MIT w `peerjs-LICENSE.txt`) |
| `icon-192.png`, `icon-512.png` | ikona |
| `.nojekyll` | GitHub publikuje pliki bez przerabiania |

## Gra ze znajomym

1. Wejdź w zakładkę **Online**, wybierz tempo i kliknij **Stwórz zaproszenie**.
2. Wyślij link znajomemu i zostaw grę otwartą.
3. Znajomy otwiera link i klika **Dołącz**.

Jeśli ktoś odświeży stronę, wraca do partii przyciskiem **Kontynuuj**. Możesz też zagrać z losową osobą przez **Szukaj przeciwnika**.

## Jak działa gra online

Nie ma bazy danych, kont ani opłat. Przeglądarki graczy łączą się ze sobą bezpośrednio, a darmowy serwer PeerJS tylko pomaga im się znaleźć.

- Znajomy widzi Twoje imię, zdjęcie i Elo. Przy bezpośrednim połączeniu jego urządzenie poznaje też Twój adres IP, więc zapraszaj osoby, które znasz.
- Losowy przeciwnik nie widzi imienia, zdjęcia ani adresu IP. Czatu nie ma.
- Ranking pokazuje znajomych, z którymi grasz, z ich Elo z ostatniej wspólnej partii.

Postęp zapisuje się w przeglądarce na danym urządzeniu. Na inne urządzenie przeniesiesz go kodem zapisu z ustawień.
