## Zalecenia dotyczące tworzenia aplikacji

-   Oddzielamy logikę aplikacji od treści. Wszystkie treści, dane, linki itp. mają znajdować się w pliku scenario.json. Jeżeli w przyszłości trzeba będzie poprawić literówkę w zadaniu, dodać zadanie, dodać nową treść lub skasować istniejącą to edycji będzie podlegać tylko plik scenario.js, schema.json, engine.json i pliki w folderze static.
-   Utworzenie pliku scenario.json jest obowiązkowe.
-   Uzupełnienie pliku engine.json jest obowiązkowe.
-   Utworzenie pliku schema.json który opisuje strukturę danych w pliku engine.json sekcja editor/defaultData jest obowiązkowe jeżeli aplikacja ma mieć edytor dla nauczyciela.
-   Struktura pliku schema.json jest ściśle określona
-   Struktura engine.json jest określana przez autora platformy
-   Wszystkie dane który może zmieniać nauczyciel za pomocą edytora maja znajdować się w engine.json (sekcja editor/defaultData i editor/demoData), oraz opisane w pliku schema.json. Dane te są potrzebne do zbudowania edytora.
-   Dane które nie mogą być zmieniane przez nauczyciela (np. treść zadań, teksty dialogów itp.) mają znajdować się w pliku scenario.json
-   Struktura pliku scenario.json ma być logiczna i samo opisująca się. Ma być łatwo zrozumiała dla osoby, która będzie później edytować ten plik.
-   Aplikacja ma działać jako moduł AMD. Plik webpack.config.js jest już przygotowany.
-   Edytor dla nauczyciela będzie dostarczony jako gotowy pakiet. Trzeba go tylko dodać do swojej aplikacji. Plik webpack.config.js jest już przygotowany.
-   Style CSS kompilujemy jako moduł/moduły w trybie local. Niedozwolone jest stosowanie globalnych styli CSS lub nadpisywanie styli globalnych (np. body, div, h1 itp.)
-   Dane w editor/defaultData i editor/demoData muszą być tymi samymi danymi.
-   **NIE** mieszamy kodu z treścią. Treść ma być w pliku scenario.json
-   **NIE** wkładamy pliku scenario.json do pliku wynikowego, ma zostać jako osobny plik. To samo dotyczy schema.json i engine.json oraz innych zasobów tj. images, glb, fbx itd.
-   W pliku scenario.json nie mogą znajdować się dane binarne (np. obrazy w formacie base64). Wszystkie zasoby binarne mają być w folderze static i do nich ma być odwołanie w pliku scenario.json
-   Jeżeli projekt da się zrobić w oparciu HTML+SVG DOM bez bibliotek 2D/3D to takie rozwiązanie jest mocno rekomendowane, uprości to implementację WCAG.
-   Jeżeli aplikacja działa na engine 2D/3D to najlepiej UI zrobić na HTML+SVG DOM (DOM elementy nad canvas 2d/3d), uprości to implementację WCAG (np. focus, tabIndex, role itp. działają od razu).
-   W przypadku aplikacji z 3D należy kompresować tekstury do KTX2, również te ukryte w plikach GLB. Desktopy wytrzymają dużo, ale smartphone można wykończyć bardzo szybko prostymi grafikami bez kompresji (PNG czy JPG to nie jest kompresja z punktu widzenia GPU)

## Zalecenia dotyczące stylów i układu aplikacji

-   Szerokość kontenera aplikacji definiuje platforma. Wysokość kontenera jest dostosowywana dynamicznie w zależności od zawartości aplikacji. Pierwszy element bezpośrednio wewnątrz kontenera aplikacji (dziecko kontenera) powinien mieć zdefiniowaną wysokość.
-   Nie przykrywamy elementów platformy przez ustawianie z-index powyżej 1. Niektóre elementy platformy nakładane są dynamicznie i mają z-index 2 lub wyższy.
-   Zabronione jest zmienianie styli platformy ZPE poprzez nadpisywanie CSS.
-   Zabronione jest usuwanie elementów DOM platformy ZPE.
-   Zabronione jest resetowanie styli globalnych (np. `* { margin: 0; padding: 0; }`).
-   Zabronione jest wychodzenie poza obszar kontenera aplikacji
-   Nie stosujemy @media (max-width/min-width) do zmiany układu aplikacji. Układ aplikacji ma być responsywny i dostosowywać się do szerokości kontenera aplikacji bez konieczności stosowania media queries - kontener aplikacji może mieć różną szerokość w zależności od formatu osadzenia aplikacji na stronie, urządzenia i okna przeglądarki.
- Jeśli wklejony bezpośrednio do CSS kod SVG nie renderuje się (np. jako niestandardowy kursor lub tło), przyczyną jest zazwyczaj obecność surowych znaków specjalnych, które łamią składnię adresu URL. Przeglądarki najczęściej blokują grafikę przez niezakodowane znaki ostrokątne (`<`, `>`) oraz znak kratki (`#`) używany w definicjach kolorów HEX, który CSS interpretuje jako koniec adresu. Aby to naprawić, należy zamienić te znaki na bezpieczne odpowiedniki procentowe (np. `<` na `%3C`, `>` na `%3E`, `# `na `%23`) za pomocą konwertera online typu SVG to CSS Data URI, bądź przekonwertować cały plik SVG do formatu Base64.
