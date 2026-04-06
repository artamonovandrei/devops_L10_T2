# Git Flow Workflow

## Diagram gałęzi
main <- release/1.0.0 <- develop <- feature/monitoring
                                 <- feature/logging

## Typy gałęzi
- main: stabilny kod produkcyjny, tylko merge z release
- develop: baza dla wszystkich feature, integracja
- feature/*: nowe funkcje, tworzone z develop
- release/*: przygotowanie wydania, merge do main i develop
- hotfix/*: naprawa błędów w produkcji, merge do main i develop

## Użyte polecenia
git checkout -b feature/X develop   # nowy feature
git merge --no-ff feature/X         # scalanie feature
git checkout -b release/X develop   # nowy release
git tag -a vX.Y.Z -m "Version X"    # tagowanie wersji

## Konflikty
Konflikt pojawia się gdy dwie gałęzie zmieniają ten sam fragment pliku.
Rozwiązanie: edycja ręczna pliku, usunięcie markerów <<<<, ====, >>>>,
następnie git add i git commit.
