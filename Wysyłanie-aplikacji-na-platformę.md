Aplikacje na platformę wysyłamy za pomocą dedykowanego repozytorium. Każde takie repozytorium ma w nazwie „TEST” np. dla aplikacji „Plecak ewakuacyjny” będzie to „IX_5_TEST_Plecak_ewakuacyjny”.

> [!IMPORTANT]
Nie usuwamy folderu .github i nie grzebiemy w akcjach

W tym repozytorium należy umieszczać gotową do działania aplikację w formacie platformy (moduł AMD). Jeżeli do budowania aplikacji wykorzystywane jest rozwiązanie z pakietu ZPE-Port (dawniej "starter") to wystarczy zbudować taką aplikację za pomocą:

Jeżeli projekt wywodzi się z przykładu z ZPE-Port 2.0 i nowszych
```sh
npm run deploy
```

lub jeżeli projekt wywodzi się z pakietu "starter".
```
npm run dist
```

Następnie zawartość folderu "dist" trzeba "wypchnąć" do właściwego repozytorium.

> [!TIP]
> Dla ułatwienia pracy można takie repozytorium podpiąć jako „submodule”.

W repozytorium w pliku README.md jest adres URL pod którym znajduje się szkolenie z aplikacją na platformie.

Po wykonaniu „git push” na GitHub, szkolenie zostanie dostarczone automatycznie na platformę przez skrypt „action/transmit”. Odświeżenie na platformie w zależności od obciążenie serwera i ilości wysłanych danych może zająć **30sec - 5min**

> [!IMPORTANT]
> Jeżeli „push” wykonywany jest pierwszy raz to konieczne jest umieszczenie aplikacji na stronie szkolenia (dot. platformy) – tą czynność wykona osoba prowadząca projekt, proszę ją o tym poinformować. W szczególnych przypadkach może wystąpić konieczność usunięcia aplikacji i umieszczenia jej ponownie na stronie.

> [!TIP]
> Przy ponownym wysłaniu aplikacji na platformę najlepiej jest wyczyścić "cache" przeglądarki lub pracować w trybie dewelopera w celu uniknięcia ładowania nieaktualnych danych.

> [!NOTE]
> Warto jest numerować każdą kompilację i informację o wersji umieszczać na konsoli, żeby mieć 100% pewność, że to co ogląda się w podglądzie jest tym co się wysłało. Jeżeli platforma nie będzie wstanie poprawnie zinterpretować danych z pliku "engine.json" to aplikacja nie zostanie zaktualizowana.
