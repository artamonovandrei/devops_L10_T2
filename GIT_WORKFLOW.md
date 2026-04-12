# GIT_WORKFLOW.md

## 1. Diagram Git Flow

```
main        ←── release/1.0.0 ←── develop ←── feature/monitoring
                                         ←── feature/logging
```

Kolejność pracy:
1. Nowa funkcja → gałąź feature
2. Gotowa funkcja → merge do develop
3. Gotowy release → merge do main + tag wersji

---

## 2. Procedury dla każdego typu gałęzi

### feature/* — nowa funkcja
```bash
git checkout -b feature/nazwa develop   # utwórz gałąź od develop
# ... praca, commity ...
git checkout develop
git merge --no-ff feature/nazwa         # scal do develop
git branch -d feature/nazwa             # usuń po merge
```

### release/* — przygotowanie wersji
```bash
git checkout -b release/1.0.0 develop
echo "1.0.0" > VERSION
git commit -am "Bump version to 1.0.0"
git checkout main
git merge --no-ff release/1.0.0 -m "Release 1.0.0"
git tag -a v1.0.0 -m "Version 1.0.0"
```

### hotfix/* — pilna poprawka na produkcji
```bash
git checkout -b hotfix/nazwa main       # startuje od main, nie develop!
# ... poprawka ...
git checkout main
git merge --no-ff hotfix/nazwa
git checkout develop
git merge hotfix/nazwa                  # synchronizacja z develop
```

---

## 3. Polecenia które użyłem

```bash
# Inicjalizacja
git init
git config user.name "Dev Student"
git config user.email "dev@learning.com"

# Tworzenie struktury
git checkout -b develop
git add README.md
git commit -m "Initial commit on develop"

# Gałęzie feature
git checkout -b feature/monitoring develop
git checkout -b feature/logging develop

# Scalanie
git checkout develop
git merge --no-ff feature/monitoring
git merge --no-ff feature/logging       # → wystąpił konflikt

# Release
git checkout -b release/1.0.0 develop
git checkout main
git merge --no-ff release/1.0.0 -m "Release 1.0.0"
git tag -a v1.0.0 -m "Version 1.0.0"

# Podgląd historii
git log --graph --all --decorate --oneline
```

---

## 4. Konflikt i rozwiązanie

**Co się stało:**
Dwie gałęzie (`feature/monitoring` i `feature/logging`) zmieniły
ten sam plik `README.md`. Git nie wiedział którą wersję wybrać.

**Jak wyglądał konflikt w pliku:**
```
# DevOps Project
<<<<<<< HEAD
=======
## Logging
>>>>>>> feature/logging
```

**Jak rozwiązałem:**
1. Otworzyłem plik: `nano README.md`
2. Usunąłem markery `<<<<<<<`, `=======`, `>>>>>>>`
3. Zostawiłem obie linie:
```
# DevOps Project
## Logging
```
4. Zapisałem i zatwierdziłem:
```bash
git add README.md
git commit -m "Resolve merge conflict in README.md"
```

