## Przykład użycia

Aplikacja działa jako moduł AMD który platforma ZPE ładuje, uruchamia i zatrzymuje na żądanie.

```JS
import * as ZPE from "@/zpe-port";
import { init, run, unload, destroy } from "./app";

export default ZPE.create(init, run, unload, destroy);
```

ZPE.create przyjmuje na wejściu 4 funkcje: init, run, unload i destroy, które definiują cykl życia aplikacji. Wszystkie ww. funkcje będą wywoływane w odpowiednich momentach cyklu życia aplikacji.

Plik app.ts trzeba napisać samodzielnie, wystawiając wyżej opisane metody.

```JS
init(container: HTMLElement) => Promise<void>;
run(stateData: Record<string, any> | null, isFrozen: boolean) => Promise<void>;
unload() => Promise<void>;
destroy() => Promise<void>;
```

**init** - funkcja inicjalizująca aplikację. Na wejściu przyjmuje kontener HTML, w którym aplikacja będzie działać (umieszczać element DOM). Zwraca Promise<void>, który sygnalizuje zakończenie inicjalizacji. Najlepiej jest tutaj załadować dane z plików zewnętrznych (np. scenario.json). Na tym etapie dostępne są dane z DB (te skopiowane z engine.json/editor/defaultData lub te już zmodyfikowane przez edytor), ale nie ma jeszcze stanu aplikacji (savedata). W najprostszym przypadku można zapamiętać kontener i zakończyć Promise czekając na run.

**run** - funkcja uruchamiająca aplikację. Na wejściu przyjmuje dane stanu aplikacji (lub null, jeśli brak stanu). Tutaj aplikacja powinna zbudować interfejs użytkownika w kontenerze przekazanym w init oraz zainicjalizować stan aplikacji na podstawie przekazanych danych stanu. Dane stanu mogą być puste (null) jeśli aplikacja jest uruchamiana po raz pierwszy.

> **UWAGA!!!**
>
> 1. Funkcja run może być wywoływana wielokrotnie w trakcie życia aplikacji (np. przy przywracaniu innego stanu). Tak będzie kiedy nauczyciel będzie przeglądał postępy ucznia i przywracał jego stan w swojej aplikacji.
> 2. Funkcja run przyjmuje drugi argument isFrozen (boolean), który informuje czy aplikacja powinna być uruchomiona w trybie "zamrożonym" (tylko do odczytu). W tym trybie aplikacja nie powinna pozwalać na zmiany stanu przez użytkownika (np. blokować pola formularzy, przyciski itp.). Ten tryb jest stosowany przy przeglądaniu postępów ucznia przez nauczyciela.
> 3. Dane stanu trzeba traktować jako niepewne - mogą być uszkodzone, w innej wersji lub niekompletne. Jeżeli tak jest, aplikacja powinna sobie z tym poradzić (np. uzupełnić brakujące dane domyślnymi wartościami) lub zignorować dane i zainicjalizować stan domyślny (jeśli dane są całkowicie nie do użytku).

**unload** - funkcja przygotowująca aplikację do ponownego uruchomienia lub zniszczenia.

**destroy** - funkcja niszcząca aplikację. Musi usunąć wszystkie elementy z DOM i powinna zwolnić zasoby.

## Pobieranie danych z platformy

Do pobierania danych z platformy przez ZPE-Port, należy skorzystać z metody ```getData``` z biblioteki ZPE-Port. Przykładowy kod do pobierania danych wygląda następująco:

```typescript
import { getData } from '@/zpe-port';

function init(container: HTMLElement): Promise<void> {
    return new Promise((resolve) => {
        // Pobieranie danych z platformy (sekcja defaultData z pliku engine.json)
        const data = getData();
        console.log(data);
        // Inicjalizacja gry z pobranymi danymi
        // ...
        resolve();
    });
}
```

Pobrane dane będą obiektem JS, pochodzącym z pliku ```engine.json``` z sekcji ```defaultData``` które mogą być zmodyfikowane przez nauczyciela za pomocą edytora danych.

## Ładowanie zasobów

Zasoby należy ładować z użyciem metody ```path``` z ZPE-Port.

> [!WARNING]
> Ta funkcja działa tylko po zainicjowaniu silnika. Zacznie działać w momencie wywołania funkcji ```init(container: HTMLElement) => Promise<void>``` aplikacji.

Przykładowe użycie – VanillaTS

```ts
import { path } from "@/zpe-port";
…
const img = = document.createElement("img");
img.src = path("images/foo.jpg");
```

Dla odwołań ```url``` z CSS-a który jest generowany na etapie budowania gry ze źródeł można zastosować wpis w ```style```

```ts
div.style.backgroundImage = `url(${path("images/foo.jpg")})`;
```
Jeżeli CSS budowany jest już po uruchomieniu gry na platformie można pokusić się o pobranie ścieżki z ```path``` i odpowiednio zmodyfikować ```url```.

Posługiwanie się metodą ```path``` jest spowodowane tym, że serwer na której znajdują się pliki gry to zupełnie inny URL niż serwer platformy. Kiedy gra ma się uruchomić zostaje pobrany plik ```entry.js``` z wybranego serwera zasobów i zostaje wstrzyknięty w stronę platformy. Tylko platforma wie z jakiego serwera i z jakiej lokalizacji na tym serwerze pobiera grę.

Przykład zawsze można znaleść w folderze [```example```](https://github.com/zpe-projekty/zpe-port/tree/main/example) w [ZPE-Port](https://github.com/zpe-projekty/zpe-port/tree/main) - dawny Starter.

## Cykle życia aplikacji

Następujące metody definiują cykl życia aplikacji.

-   init(container) – inicjalizacja aplikacji
-   run(stateData, isFrozen=false) – uruchomienie aplikacji z danymi stanu (lub null)
-   unload() – przygotowanie do ponownego uruchomienia lub zniszczenia
-   destroy() – zniszczenie aplikacji

Możliwe są następujące scenariusze cyklu życia aplikacji:

1. Aplikacja uruchamiana na rzecz ucznia - metody init i run zostaną wywołane raz na sesję ucznia. Metody unload i destroy mogą być wywołane raz lub wcale (jeśli uczeń zamknie aplikację bezpośrednio).

2. Aplikacja uruchamiana na rzecz nauczyciela (przeglądanie postępów ucznia) - metody init, run, unload mogą być wywołane wielokrotnie w trakcie sesji nauczyciela (np. przy przeglądaniu różnych uczniów lub różnych stanów tego samego ucznia). Metoda destroy może być wywołana raz lub wcale (jeśli nauczyciel zamknie aplikację bezpośrednio). Kiedy aplikacja jest uruchamiana w trybie przeglądania postępów ucznia to metoda run otrzymuje drugi argument isFrozen ustawiony na true.

3. Aplikacja uruchamiana w trybie edytora (jeśli dotyczy) - metody init, run, unload mogą być wywołane wielokrotnie w trakcie sesji edytora (np. edycja danych zmiennych przez nauczyciela w edytorze aplikacji). Metoda destroy może być wywołana raz lub wcale (jeśli edytor zostanie zamknięty bezpośrednio).

## Przydatne wskazówki

Najlepiej w „init” załadować podstawowe zasoby, uruchomić serwisy (jeżeli są), zrobić inicjalizację "canvas" i ustawić jego tryb pracy 2D/3D itd. Teraz czekamy na „run”, sprawdzamy „stateData” i tworzymy lub odtwarzamy co trzeba np. jeżeli uczeń już gdzieś był w grze to można pokazać „main menu” z opcja „kontynuuj” dając mu możliwość grania dalej. Oczywiście można też od razu przekierować ucznia do miejsca, gdzie był, z tym że wtedy naprawdę trzeba się dobrze przyglądnąć danym z „saveData” czy są kompletne i poprawne. Staramy się unikać sytuacji, że uczeń dostaje błąd bo dane są uszkodzone lub niekompletne i nie jest wstanie nic zrobić, nawet zacząć od nowa.

W trybie „frozen” odtwarzamy stan w którym był uczeń. Jeżeli aplikacja działa na zasadzie startu od main menu to nie pokazujemy go i od razu ładujemy odtwarzamy stan z „stateData”.

Jak przyjdzie „unload” zwijamy treść z kontenera i czekamy na nowy „run” lub na „destroy”. Jak będzie „run” to budujemy treść, a jak „destroy” to zwijamy pozostałe DOM elementy (np. canvas) i koniec.

Jeżeli dane z „stateData” są uszkodzone, niekompletne lub w starej wersji, to najlepiej jest zignorować je i pokazać „main menu” z możliwością rozpoczęcia gry od nowa. Drugą opcją jest próba naprawy danych i odtworzenie stanu, ale to może być trudne i czasochłonne.

## Zapis stanu aplikacji

Dane ucznia zapisuje za pomocą funkcji setState podając na wejściu obiekt JS.

```JS
function setState(stateData: Record<string, any>): Promise<void>
```

Przykład zapisywanych danych

```JS
{ "rebus001": "krokus", "rebus002": "" }
```

Zapis danych w scenariusz prawie zawsze jest zdefiniowany jako automatyczny. Platforma zawsze nadpisuje ostatni zapamiętany zapis.

Nie należy przesadzać z częstotliwością zapisów. Zapisujemy tylko jak stan się zmienił w stosunku do poprzedniego stanu. Przy szybko zmieniających się danych (np. pozycja gracza) najlepiej zastosować zapis w interwałach połączony z interakcjami np. jeżeli gracz przemieszcza się po planszy to zapis pozycji gracza robimy np. co 30s, ale jeżeli podejdzie i podniesie przedmiot to zapis o podniesionym przedmiocie i pozycję gracza zapisujemy od razu.

Jeżeli stan wysyłany jest interwałowo to stan powinien być wysłany też podczas „unload”.

> Gdy aplikacja jest uruchomiana w emulatorze to „setState” nie powoduje trwałego zapisania stanu. Stan jest przechowywany tylko w kodzie „zpe-port”, oraz wyświetlany jest na konsoli. Jeżeli ten stan chcesz wczytać to trzeba skopiować dane z konsoli i zapisać je w postaci pliku w folderze „data” (jak to wczytać patrz. sekcja Developer) lub wklej skopiowane dane do pliku „data/savedata.json”.

> **Zapis stanu obowiązuje tylko dla trybu "singleplayer", nie stosujemy go do trybu "multiplayer".**
