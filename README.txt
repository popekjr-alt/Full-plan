Trening Planner & Tracker - PWA
--------------------------------

Pliki w folderze:
- index.html         -> główna aplikacja PWA
- manifest.json      -> manifest PWA
- sw.js              -> service worker (precache)
- /icons/*           -> ikony aplikacji

Szybkie wdrożenie (Netlify):
1. Rozpakuj ten folder lokalnie.
2. Zarejestruj się na https://app.netlify.com (możesz użyć GitHub).
3. W panelu Netlify: Sites -> New site -> Deploy manually -> Drag & Drop.
4. Przeciągnij cały rozpakowany folder (zawartość) do okna Netlify.
5. Netlify opublikuje stronę i poda adres https://xxxx.netlify.app.
6. Na iPhonie otwórz adres w Safari -> Udostępnij -> Dodaj do ekranu początkowego.
7. Pierwsze załadowanie wymaga połączenia — potem aplikacja działa offline.

Alternatywa (GitHub Pages):
1. Stwórz repo na GitHub, wrzuć pliki do repo (w root).
2. W ustawieniach repo: Pages -> Branch: main, Folder: / (root) -> Save.
3. Otwórz stronę pod https://<user>.github.io/<repo>/

Eksport / import:
- Aplikacja ma wbudowane opcje eksportu/importu JSON (przycisk Eksportuj/Importuj).
- Możesz udostępniać plik JSON znajomym.

Potrzebujesz pomocy krok po kroku przy wdrożeniu na Netlify? Napisz 'Deploy krok po kroku'.
