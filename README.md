# Space Invaders — C++ / SFML

Clone simple de **Space Invaders** réalisé en C++17 avec SFML, dans le cadre du cours de Programmation Orientée Objet.

<img width="882" height="576" alt="tp3_spaceinvaders" src="https://github.com/user-attachments/assets/f620dc82-5dc5-476e-9899-054a282dbab7" />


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

## Lancer le jeu

Nécessite SFML 2. Ouvrir `CMakeLists.txt` dans Qt Creator, compiler puis exécuter.

Le fichier `sprites.png` doit être dans le dossier de build (là où le jeu est exécuté), sinon le jeu ne se lance pas.
