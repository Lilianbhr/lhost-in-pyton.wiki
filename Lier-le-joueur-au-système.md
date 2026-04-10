# Lier le joueur au système (`core.py`)
Nous détaillerons ici le fichier `src/core.py`.
Ce fichier contient une unique classe `Core` qui s'occupe de transmettre les entrées clavier du joueur au système, il s'occupe aussi de mettre tout le système à jour et d'afficher le résultat final sur la fenêtre.

## Importation des ressources externes
Le but de cette section et de rapidement comprendre le rôle des différentes ressources externes au fichier dans son exécution.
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

## La classe `Core`
Cette classe constitue la seconde couche du système (la première étant la boucle de jeu et les interactions directes du joueur).
voici sa structure :
```python
class Core:
    """
    Le noyaux du jeu, c'est lui qui gère les changements
    de modes et les touches
    """
    def __init__(self, screen: pygame.Surface):

    def add_input(self, new_input: str):

    def rm_input(self, old_input: str):

    def change_mode(self):

    def update(self):

    def display(self):
```

### Le constructeur
```python
def __init__(self, screen: pygame.Surface):
    self.screen = screen
    self.inputs = set()
    self.current_mode = Menu()
```
`self.screen` -> c'est la Surface liée à la fenêtre du jeu.

`self.inputs` -> c'est l'ensemble des touches pressées actuellement

`self.current_mode` -> permet d'identifier l'état courant du système

***

### Gérer les entrées
Il existe pour cela deux méthodes, `add_input()` et `rm_input()`.
Elles ont un fonctionnement très basique, la première permet d'ajouter une référence dans `self.inputs`, et la deuxième de supprimer proprement une référence dans `self.inputs`.
```python
def add_input(self, new_input: str):
    self.inputs.add(new_input)

def rm_input(self, old_input: str):
    self.inputs.remove(old_input)
```
On utilise les méthodes `add()` et `remove()`.

***

### Changer de mode
C'est ici que la logique de machine à état est la plus visible (le résultat dépend de l'état dans lequel on est actuellement).
On réalise le test à l'aide du `nom` de l'état courant, et on inverse le mode.
```python
def change_mode(self):
    if self.current_mode.nom == "menu":
        self.current_mode = Game(self.screen.get_size())
    elif self.current_mode.nom == "game":
        self.current_mode = Menu()
```

***

### Mettre à jour et afficher le système
La méthode `update()` permet uniquement de demander à la couche suivante de se mettre à jour.
À noter que pour le moment seul `Game` peut se mettre à jour, c'est la raison pour laquelle on réalise un test d'identification.
```python
def update(self):
    if self.current_mode.nom == "game":
        self.current_mode.update(self.inputs)
```

La méthode `display()` fait sensiblement la même chose mais pour l'affichage sur l'écran.
`self.screen.fill((255, 255, 255))` permet de remplir la fenêtre de blanc pour réinitialiser l'affichage.
(Les couleurs sont représentées sous forme de tuples de trois valeurs comprises entre 0 et 255, c'est un code rgb)
```python
def display(self):
    self.screen.fill((255, 255, 255))
    self.current_mode.display(self.screen)
```


Suivant : [comprendre les interfaces](https://github.com/Lilianbhr/lhost-in-pyton/wiki/Comprendre-les-interfaces)