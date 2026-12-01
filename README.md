# Space Invaders — C++ / SFML

Clone simple de **Space Invaders** réalisé en C++17 avec SFML, dans le cadre du cours de Programmation Orientée Objet.

![Démo du jeu](docs/demo.gif)

## Fonctionnalités

- Le joueur se déplace à gauche et à droite et tire des projectiles
- 40 invaders qui avancent, descendent à chaque bord et changent de sens
- Un projectile qui touche un invader détruit les deux
- Les projectiles disparaissent en haut de l'écran

## Commandes

| Touche | Action |
|--------|--------|
| ← | Aller à gauche |
| → | Aller à droite |
| Espace | Tirer |

## Classes

- `objet` : classe abstraite (position, taille, déplacement)
- `projectile` : monte vers le haut
- `objet_actif` : objet avec une direction et des bornes
- `joueur` : taille variable (bonus / malus)
- `invader` : se déplace et descend aux bords
- `jeu` : gère le joueur, les invaders, les projectiles et les collisions

## Auteur

Sarah Cherifi
