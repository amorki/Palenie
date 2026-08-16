KOSMOS - MISJA BEZ DYMU / wdrozenie na GitHub Pages

1. github.com -> New repository (publiczne) -> Create.
2. Add file -> Upload files -> wrzuc CALA zawartosc tego zipa
   (index.html, sw.js, manifest.webmanifest, folder icons) -> Commit.
3. Settings -> Pages -> Source: Deploy from a branch -> Branch: main, folder: / (root) -> Save.
4. Po ok. 1 minucie apka jest pod: https://TWOJLOGIN.github.io/NAZWA-REPO/
5. Otworz link na telefonie i odpal RAZ online (service worker zapisze wszystko w cache).
   iPhone: Safari -> Udostepnij -> "Do ekranu poczatkowego".
   Android: Chrome -> menu (trzy kropki) -> "Zainstaluj aplikacje" / "Dodaj do ekranu glownego".
6. Od tego momentu dziala w 100% offline (fonty wbite w plik, zero zewnetrznych zaleznosci).

Aktualizacja: podmien pliki w repo i w sw.js zmien "kosmos-v1" na "kosmos-v2" -
apka podciagnie nowa wersje przy najblizszym otwarciu z internetem.
Dane licznika trzymane sa lokalnie na telefonie (localStorage) - przezywaja restart apki i telefonu.