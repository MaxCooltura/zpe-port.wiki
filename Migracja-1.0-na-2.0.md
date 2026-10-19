W wersji 2.0 ```zpe-editor``` i ```zpe-emulator``` są składnikiem ```zpe-port```.

Jeżeli w swoim projekcie korzystasz z pliku ```webpack.config.js``` z projektu **starter** to zalecana jest adaptacja/podmiana tego pliku na ten z ```zpe-port/example/webpack.config.js``` oraz skopiowanie do swojego projektu folderu ```scripts``` z ```zpe-port/example/scripts```

> [!TIP]
> Jeżeli nie chcesz skryptu, to usuń odwołanie do niego ```webpack.config.js```
> ```
> const ZpePortUpdatePlugin = require("./scripts/zpe-port-update-check-plugin");
> ...
> plugins: [
>   new ZpePortUpdatePlugin(),
> ```

Jeżeli w swoim projekcie korzystasz z innego rozwiązania do budowania projektu to pliki z ```zpe-emulator``` są teraz w ```zpe-port/emulator```, a pliki z ```zpe-editor``` są teraz w ```zpe-port/editor```.

Opcjonalnie możesz skorzystać z pluginu znajdującego się w ```zpe-port/example/script``` który sprawdza raz na 24h czy masz aktualną wersję ```zpe-port```.

## Jak pozbyć się z repo niepotrzebnych modułów

Usuń niepotrzebne moduły

```bash
git submodule deinit -f -- packages/zpe-emulator
git submodule deinit -f -- packages/zpe-editor
```

Usuń niepotrzebne foldery

```bash
rm -rf packages/zpe-emulator
rm -rf packages/zpe-editor
```

Usuń z ```.gitmodules``` niepotrzebne wpisy

```
[submodule "packages/zpe-emulator"]
    path = packages/zpe-emulator
    url = https://github.com/zpe-projekty/zpe-emulator
[submodule "packages/zpe-editor"]
    path = packages/zpe-editor
    url = https://github.com/zpe-projekty/zpe-editor
```

Zaktualizuj ```.git/config```

```bash
git config -f .git/config --remove-section submodule.packages/zpe-emulator
git config -f .git/config --remove-section submodule.packages/zpe-editor
```

Zrób ```git commit``` 

```bash
git add .gitmodules
git add -u
git commit -m "rm packages/zpe-emulator & packages/zpe-editor"
```

Posprzątaj w repo
```bash
git rm -r --cached packages/zpe-emulator
git rm -r --cached packages/zpe-editor
```

