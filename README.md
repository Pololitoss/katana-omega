# LAME D'AUBE — Katana Omega

Jeu d'action **top-down « un coup = mort »** en Java ([libGDX](https://libgdx.com/)), inspiré de *Katana Zero* :
on esquive (dash), on dévie les tirs (parry), on tranche, et on ralentit le temps.

> Une lame. Un dash. Un seul coup.

Projet d'école (Epitech, 2e année) réalisé en équipe, élu « jeu préféré du campus » à Montpellier.

> **Sprites, sons et musiques absents.** Ils viennent de packs tiers dont la licence interdit ou ne garantit pas la redistribution. Le code compile et les tests passent, mais **le jeu ne se lance pas sans ces fichiers**. Restent dans `assets/` : les cartes, la police DejaVu Sans et le pack libre *RF Catacombs* (Szadi art).

**Ma part** : ennemis (tir, orientation, déplacements, attaques), collisions, cartes, ombres, sons du boss et de fin de partie.

## Compiler, tester, lancer

Java 21 recommandé.

```bash
./gradlew core:test      # tests unitaires
./gradlew lwjgl3:run     # lance le jeu (nécessite les fichiers absents, voir plus haut)
```

| Action | Entrée |
|---|---|
| Déplacement | `Z` `Q` `S` `D` |
| Coup de sabre | clic gauche |
| Parry (renvoie les lasers, assomme au contact) | clic droit |
| Esquive (invincible) | `Espace` |
| Ralenti | `Maj` gauche (maintenu) |
| Pause / menu | `Échap` |
| Recommencer | `R` ou `Entrée` (écran Game Over) |
| Hitbox de debug | `F1` |
| Mode dieu (test) | `F2` |

## Documentation

| Document | Contenu |
|---|---|
| [`docs/GDD.md`](docs/GDD.md) | Game Design Document : concept, contrôles, joueur, ennemis, niveau |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | modules, cycle de vie, ressources, données de niveau, dette technique |
| [`docs/UML.md`](docs/UML.md) | diagrammes de classes, d'états et de séquence (Mermaid) |
| [`docs/PATTERNS.md`](docs/PATTERNS.md) | principes OOP / SOLID et design patterns, avec renvois au code |
| [`docs/FONCTIONS.md`](docs/FONCTIONS.md) | arbres d'appels de fonctions |
| [`docs/BOSS.md`](docs/BOSS.md) | préparation du boss final (conception, pas encore codé) |
| [`docs/TESTS.md`](docs/TESTS.md) | tests unitaires, couverture, écarts, liste de contrôle manuelle |
| Javadoc | `./gradlew core:javadoc` → `core/build/docs/javadoc/index.html` |

## Contenu

Deux étages et une arène de boss reliés par des portes, plusieurs types d'ennemis, un boss final, trois capacités et un ralenti, une IA de poursuite avec A\*.
