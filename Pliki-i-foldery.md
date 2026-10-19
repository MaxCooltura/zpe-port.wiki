## schema.json

Opisuje strukturę danych w pliku „engine.json” z sekcji „editor/defaultData”:

```json
{
    "types": {
        "difficulty": {
            "type": "string",
            "enum": {
                "easy": "łatwy",
                "medium": "średni",
                "hard": "trudny"
            }
        }
    },
    "properties": {
        "playTime": {
            "type": "number",
            "label": "Całkowity czas gry (w minutach)"
        },
        "rebuses": {
            "type": "object",
            "properties": {
                "numberOfRebusesToSolve": {
                    "type": "number",
                    "label": "Liczba rebusów do rozwiązania"
                },
                "mode": {
                    "type": "difficulty",
                    "label": "Tryb",
                    "help": "Wybierz tryb gry. 'łatwy' - podpowiedzi do rebusów, 'średni' - bez podpowiedzi, 'trudny' - bez podpowiedzi i z ograniczonym czasem na rozwiązanie każdego rebusu."
                },
                "timeLimitPerRebus": {
                    "type": "number",
                    "label": "Limit czasu na rozwiązanie każdego rebusu (w minutach)",
                    "help": "Dotyczy tylko trybu 'trudny'."
                },
                "rebuses": {
                    "type": "array",
                    "order": "manual",
                    "item": {
                        "type": "object",
                        "properties": {
                            "id": {
                                "type": "string",
                                "private": true
                            },
                            "enabled": {
                                "type": "boolean",
                                "label": "Włączony"
                            },
                            "answer": {
                                "type": "ref",
                                "path": "scenario.json#/rebuses/{item.id}/answer",
                                "label": "Odpowiedź"
                            }
                        }
                    }
                }
            }
        }
    }
}
```

## engine.json

Dane aplikacji z których korzysta platforma i aplikacja. Mamy tu:

    -   „entry”: wskazuje plik startowy aplikacji,
    -   „stateful”: czy aplikacja będzie chciała zapisywać stan,
    -   „useWebGL”: opis jest jasny, ale na tą chwilę nie mam informacji co tak naprawdę powoduje dane true/false
    -   „editor/entry”: wskazuje plik startowy dla edytora (edytor ogarnia online-skills)
    -   „editor/defaultData”: tu wpisujemy wszystkie dane które może edytować nauczyciel w edytorze. To co powinien edytować wynika z zamówienia.
    -   „editor/demoData”: są to dane demonstracyjne, na tą chwilę przyjmujemy, że to są te same dane co „editor/defaultData”
    -   „editor/editorIcon”: ikona widoczna w edytorze, powinien dostarczyć to online-skills

```json
{
    "entry": "runtime/entry.js",
    "stateful": true,
    "useWebGL": true,
    "editor": {
        "entry": "runtime/editor-entry.js",
        "defaultData": {
            "message": "Hello, ZPE!",
            "playTime": 120,
            "rebuses": {
                "numberOfRebusesToSolve": 5,
                "mode": "medium",
                "timeLimitPerRebus": 10,
                "rebuses": [
                    {
                        "id": "rebus001",
                        "enabled": true
                    },
                    {
                        "id": "rebus002",
                        "enabled": false
                    }
                ]
            }
        },
        "demoData": {
            "message": "Hello, ZPE!",
            "playTime": 120,
            "rebuses": {
                "numberOfRebusesToSolve": 5,
                "mode": "medium",
                "timeLimitPerRebus": 10,
                "rebuses": [
                    {
                        "id": "rebus001",
                        "enabled": true
                    },
                    {
                        "id": "rebus002",
                        "enabled": false
                    }
                ]
            }
        },
        "editorIcon": "editor-icon.svg"
    }
}
```



## scenario.json

Wszystkie dane zmienne których nie może zmieniać nauczyciel w edytorze, np. treść zadań, teksty dialogów itp. To które dane podlegają edycji w edytorze jest określone w zamówieniu.

```json
{
    "config": {
        "version": "1.0"
    },
    "rebuses": {
        "rebus001": {
            "imagePath": "images/rebus-001.jpg",
            "answer": "krokus",
            "hint": "To wiosenny kwiat."
        },
        "rebus002": {
            "imagePath": "images/rebus-002.jpg",
            "answer": "dostawa",
            "hint": "Coś, co przyjeżdża do sklepu."
        }
    }
}
```

## Folder data

Emulator zawsze podaje stan aplikacji korzystając z pliku „data/savedata.json”.
Jeżeli podczas pisania aplikacji trzeba ładować jakiś konkretny stan to dodaj nowy plik stanu do folderu „data” lub na szybko wpisz stan do pliku „data/savedata.json”. Zob. przykład w „data/savedata-state-1.json”.

> [!NOTE]
> Folder "data" nie jest częścią pakietu wynikowego i służy tylko do testowania aplikacji w trybie deweloperskim.

> [!NOTE]
> Pliki z różnymi ustawieniami (innymi niż domyślne) można umieszczać w folderze "data" i w trybie „developer” wymusić jego pobranie zamiast domyślnego - patrz. sekcja developer Należy unikać modyfikowania piku engine.json na potrzeby testowania aplikacji.

> [!NOTE]
> Jeżeli w pliku „data/savedata.json” znajduje się tylko słowo „null” lub "undefined" lub jest pusty to na wejściu "run(stateData, isFrozen)" w "stateData" dostaniemy "undefined" czyli sytuację z platformy, kiedy w systemie nie ma żadnego zapisanego stanu.

