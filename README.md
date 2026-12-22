# Moja Drukarnia — aplikacja na Androida

Planer i magazyn do druku 3D (Bambu Lab A1 i nie tylko):
- **Plany** – pomysły, kolejka do druku, „w trakcie”, priorytety, terminy, czas i gramy z Bambu Studio
- **Historia** – udane i nieudane wydruki ze zdjęciem, ustawieniami, zużyciem i kosztem filamentu
- **Magazyn** – filamenty (gramy, szpule w zapasie, AMS), części (dysze, magnesy, śruby, opakowania),
  produkty do sprzedaży, **braki** (lista do kupienia / dodrukowania) i **sprzedaż** z podsumowaniem miesięcy
- **Notatki** – tekstowe i **odręczne rysikiem** (nacisk rysika, gumka, linie/kratka, palec nie rysuje)
- **Kody QR** – etykiety do druku (A4, 3 rozmiary) dla filamentów, części i produktów; skaner w aplikacji pokazuje, co to jest
- **Chmura** (darmowy Firebase) – te same dane na tablecie i telefonie, działa też bez internetu
- **Kopia zapasowa** do pliku

W MakerWorld kliknij **Udostępnij → Moja Drukarnia**, a link trafi do nowego planu.

## Jak zbudować APK na GitHubie

1. Na github.com kliknij **+ → New repository**, nazwa np. `moja-drukarnia`, **Create repository**.
2. Kliknij **uploading an existing file** i przeciągnij **całą zawartość** rozpakowanego folderu
   (foldery `.github`, `app` oraz pliki `build.gradle`, `settings.gradle`, `gradle.properties`, `README.md`, `.gitignore`). **Commit changes**.
3. Zakładka **Actions** – budowanie startuje samo (ok. 3–5 min).
4. Po prawej **Releases** → najnowsza wersja → pobierz **MojaDrukarnia.apk** na tablet i zainstaluj.

### Gdy w zakładce Actions nic się nie dzieje
Ukryty folder `.github` czasem się nie wgrywa. Wtedy **Add file → Create new file**, nazwa `.github/workflows/build.yml`,
wklej zawartość tego pliku z paczki, **Commit changes**.

## Ważne
- Włącz **Chmura → Utwórz chmurę** na tablecie, a na telefonie **Mam już kod** i wpisz ten sam kod. Kod działa jak hasło.
- Dodatkowo co jakiś czas rób **Zapisz kopię** do pliku.
- Nowe wersje instalują się jako aktualizacja (stały klucz w `app/debug.keystore`) – dane zostają.
- Android 8.0 lub nowszy.

## Biblioteki
- `lib/qrcode.js` – QR Code Generator, Kazuhiko Arase (licencja MIT)
- `lib/jsQR.js` – jsQR, Cosmo Wolfe (licencja Apache 2.0)
