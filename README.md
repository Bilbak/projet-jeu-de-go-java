# Jeu de Go en console (Java)

> Projet universitaire : BUT Informatique, IUT Paris Rives de Seine (Université Paris Cité), réalisé en 3 sprints

Un jeu de Go qui se joue dans le terminal et dont les commandes s'inspirent du protocole **GTP** (Go Text Protocol). Deux joueurs s'affrontent : deux humains, un humain contre une IA aléatoire, ou deux IA.

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)

## Fonctionnalités

- Plateau de taille réglable (19×19 par défaut), affiché en ASCII
- **Capture** de pierres seules ou de groupes, sur les bords comme au centre (calcul **récursif** des libertés)
- **Suicide interdit**
- Joueurs interchangeables grâce à l'interface `IJoueur` : `ConsoleJoueur` (humain) et `RandomJoueur` (IA aléatoire)
- Numéro de commande facultatif, repris dans la réponse (`1 quit` → `= 1`)

## Commandes

| Commande | Effet |
|---|---|
| `boardsize <n>` | Définit la taille du plateau |
| `showboard` | Affiche le plateau |
| `player <black\|white> <console\|random>` | Choisit le type de joueur |
| `play <black\|white> <coord>` | Joue un coup (ex. `play black D4`) |
| `quit` | Quitte la partie |

## Architecture

```
src/
├── appli/      # Point d'entrée (Appli) et interface IJoueur
├── ihm/        # Lecture et interprétation des commandes
├── joueur/     # Joueur, ConsoleJoueur, RandomJoueur
└── structure/  # Terrain : plateau, règles, captures, libertés
```

## Lancer le projet

Il faut Java 16 ou plus récent (le code utilise les `record`).

```bash
javac -d out $(find src -name "*.java")
java -cp out appli.Appli
```

## Pistes d'amélioration

- Règle du **ko**
- Calcul du score en fin de partie
- Une IA plus intelligente qu'un joueur aléatoire
