# Takuzu 05D

Projet de jeu Takuzu (Binairo) realise en C.
Le depot contient :
- un mode texte (`game_text`)
- un solveur (`game_solve`)
- une interface SDL (`game_sdl`, optionnelle)
- une suite de tests unitaires (`ctest`)

## Prerequis

- CMake >= 3.16
- Compilateur C compatible C99 (gcc/clang)
- `libm` (standard sur Linux)
- SDL2 + SDL2_image (uniquement pour `game_sdl`)

## Compilation

### 1) Build standard (sans SDL)

```bash
cmake -S . -B build
cmake --build build -j
```

Executables generes :
- `build/game_text`
- `build/game_solve`
- `build/game_test_anaggaz`
- `build/game_test_mlalaouirhal`
- `build/game_test_yfadl`

### 2) Build avec interface SDL

```bash
cmake -S . -B build -DBUILD_SDL=ON
cmake --build build -j
```

Si SDL2/SDL2_image ne sont pas installes, la configuration CMake echouera.

## Execution

### Mode texte

```bash
./build/game_text default.txt
```

Commandes principales dans le jeu :
- `w i j` : place un zero (blanc)
- `b i j` : place un un (noir)
- `e i j` : vide une case
- `z` : undo
- `y` : redo
- `r` : restart
- `q` : quitter

### Solveur

Resoudre une grille :
```bash
./build/game_solve -s default.txt
```

Compter le nombre de solutions :
```bash
./build/game_solve -c default.txt
```

## Tests

```bash
cd build
ctest --output-on-failure
```

## Structure

- `game*.c/.h` : logique du jeu
- `game_tools.c/.h` : chargement/sauvegarde + solveur
- `game_sdl.c`, `model.c/.h`, `images/` : interface graphique SDL
- `game_test_*.c` : tests

## Auteurs

Projet universitaire (L2 Informatique, Universite de Bordeaux) enrichi et nettoye pour portfolio.
