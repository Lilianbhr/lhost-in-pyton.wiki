# Lier le joueur au système (`core.py`)
Nous détaillerons ici le fichier `src/core.py`.
Ce fichier contient une unique classe `Core` qui s'occupe de transmettre les entrées clavier du joueur au système, il s'occupe aussi de mettre tout le système à jour et d'afficher le résultat final sur la fenêtre.

## Importation des ressources externes
Le but de cette section et de rapidement comprendre le rôle des différentes ressources externes au fichier dans son exécution.$
Voici le bout de code :
``` python
import pygame
from interfaces.game import Game
from interfaces.menu import Menu
```
Ici, `pygame` ne sert qu'à spécifier le type attendu pour une variable, il n'y a aucune notion à retenir par rapport à la bibliothèque pour ce fichier, sinon le fonctionnement des `Surfaces`, expliqué dans **Le point d'entré du programme**.

Les classes `Game` et `Menu` sont des `Interfaces` ou plus simplement les différents états globaux que peut prendre le système.
`Game` représente le mode "en jeu", il affiche une carte, permet de se déplacer, etc...
`Menu` représente l'ensemble des interfaces extérieurs au jeu, comme le menu principal par exemple.