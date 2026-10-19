## Folder data

Folder "data" służy do przechowywania plików używanych w trybie deweloperskim. Pliki te nadpisują domyślne pliki z folderu "static".

-   "engine-data.json" - alternatywny plik "engine.json"
-   "savedata.json" - domyślny plik stanu aplikacji. Jeśli plik jest pusty lub zawiera "null" lub "undefined", aplikacja otrzyma "null" jako stan (brak stanu). Symuluje to sytuację, gdy w prawidziwym systemie nie ma zapisanego stanu ucznia. Pliki z różnymi stanami można przechowywać w tym folderze i w razie potrzeby zmieniać nazwę pliku na "savedata.json" lub wskazywać inny plik za pomocą opcji wiersza poleceń.

## Folder "build" a "deploy"

Folder "build" służy do generowania kodu na potrzeby testowania - ```npm run build```.

Folder "deploy" służy generowania gotowego kodu dla platformy - ```npm run deploy```.

> [!TIP]
> Możesz podłączyć folder ```deploy``` bezpośrednio do repo od dystrybucji (to te repo z ```TEST``` w nazwie)

> [!NOTE]
> Skrypt wysłania danych na platformę działa tylko dla brancha ```main```.

> [!WARNING]
> Jeżeli podłączysz folder "deploy" jako submoduł GIT to nie usuwaj folderów ```.git``` i ```.github``` z folderu ```deploy```.

Przykładowa konfiguracja w webpack.config.js do czyszczenia folderu ```build``` lub ```deploy``` przy każdej budowie aplikacji, z zachowaniem plików GIT, GITHUB i README.md:

```js
output: {
    ...
    clean: {
        keep: /.git|.github|.gitignore|README.md/;
    }
    ...
}
```