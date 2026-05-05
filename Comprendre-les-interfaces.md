# Comprendre les `interfaces`
La base du système repose sur une machine à états.
Chaque état est en réalité une `Interface`.
On peut par exemple retrouver deux états principaux, `Menu` (qui gère l'ensemble des menus hors jeu) et `Game` (qui gère le jeu en lui même).
Il est important de comprendre que nous ne développons pas uniquement un jeu mais aussi tout le système autour de celui-ci.

## Structure d'une `Interface`
Touts les fichiers relatifs aux interfaces se trouvent dans `src/interfaces`.
Nous disposons de la classe `Interface` dans `src/interfaces/interface.py`.

On importe `pygame` pour accéder au type `Surface`.
```python
import pygame
```

La classe a donc cette structure :
```python
class Interface:
    def __init__(self):
        pass

    def update(self, inputs: set):
        raise NotImplementedError(
            "Cette méthode doit être implémentée dans la classe fille."
        )

    def display(self, surface: pygame.Surface):
        raise NotImplementedError(
            "Cette méthode doit être implémentée dans la classe fille."
        )
```
Il est important de noter que cette classe est 'abstraite', c'est à dire qu'elle ne sert que de structure de référence pour d'autres classes.
`Menu` et `Game` héritent donc de cette classe.
Ses deux méthodes servent respectivement à la mettre à jour et à afficher ses éléments graphiques sur une surface donnée.
Comme cette classe n'a pas vocation à devenir un objet manipulable, on soulève une erreur si on tente de s'en servir comme ça.

## Le `Menu`
La classe n'ayant pas encore été implémentée, elle est pour le moment très simple et ne fait qu'indiquer que nous sommes sur l'interface `Menu` une fois le jeu lancé.

On importe `pygame` pour accéder au type `Surface` et le type `Interface` depuis `src/interfaces/interface.py`.
```python
import pygame
from interfaces.interface import Interface
```

La classe a la structure suivante :
```python
class Menu(Interface):
    """
    Interface de base du jeu
    """
    def __init__(self):
        super().__init__()
        self.nom = "menu"
        self.font = pygame.font.SysFont("Arial", 24)
        self.screen_text = self.font.render(self.nom, True, (0, 0, 0))

    def display(self, surface: pygame.Surface):
        surface.blit(self.screen_text, (0, 0))
```
Elle hérite donc du type `Interface`.

**attributs :**
`self.nom` -> contient le nom de l'interface sous forme de chaîne de caractère.

`self.font` -> contient la police utilisée pour afficher le texte à l'écran (ici on utilise 'Arial' en taille 24). C'est un objet `pygame`.

`self.screen_text` -> contient un texte manipulable par `pygame` et donc affichable sur une `Surface`.
`self.font.render()` permet de transformer une `string` en objet graphique avec une police donnée.
On lui spécifie plusieurs informations, le texte (ici le nom de l'interface), l'anti-aliasing (ici à `True`, il permet d'éviter les bords rugueux sur les texte et de rendre les courbes sur les lettres moins abruptes), et enfin le couleur sous forme d'un tuple de trois valeurs selon le modèle rgb (ici du noir).

Pour le moment, elle ne possède que la méthode `display()`, n'ayant pas besoin de se mettre à jour.
cette méthode est très simple, elle affiche le nom de l'`Interface` en haut à gauche sur une `Surface` donnée en paramètre.

## `Game`
C'est ici que nous allons détailler la structure des différents éléments du jeu et comment ils interagissent entre eux.
Voilà donc la classe `Game` issue de `src/interfaces/game.py`.

### importations
on réalise quatre importations différentes.

`pygame` -> pour accéder au type `Surface`.

`Interface` -> pour la structure de la classe

`MapManager` -> qui s'occupe de gérer la map

`Player` -> qui est un objet directement contrôlé par le joueur, il gère les déplacements, le collisions, l'affichage sur une `Surface` etc...

```python
import pygame
from interfaces.interface import Interface
from graphics.mapManager import MapManager
from graphics.sprite import Player
```

### Le constructeur
La classe respecte à la lettre la structure donnée par `Interface`.
```python
class Game(Interface):
    """
    Le gestionnaire de jeu, il contient la map, le joueur etc...
    """
    def __init__(self, screen_size: tuple[int, int]):
        super().__init__()
        self.nom = "game"
        self.screen_size = screen_size

        # Map + Joueur
        self.map_manager = MapManager(self.screen_size)
        self.player = Player()

        # Ajout du joueur aux éléments visibles par l'utilisateur
        self.player.rect.topleft = self.map_manager.get_spawn_point()
        self.map_manager.group.add(self.player)
        self.map_manager.focus(self.player.rect.center)

    def update(self, inputs: set):
        pass

    def display(self, surface: pygame.Surface):
        pass
```

**détail des attributs :**
`self.nom` -> contient le nom de l'interface, permet de simplifier le travail à `Core`.

`self.screen_size` -> la taille de la fenêtre, c'est un tuple de deux entiers naturels.

`self.map_manager` -> gestionnaire de map (détaillé sur une autre page de ce wiki)

`self.player` -> le personnage controllé par le joueur (détaillé sur une autre page de ce wiki)

Les opérations qui suivent sont indispensables.
En premier, on reset la position du joueur sur le point d'apparition de la carte.
Ensuite, on ajoute le joueur au groupe des éléments qui seront affichés (détaille sur une autre page de ce wiki)
Et pour finir, on recentre la caméra sur le joueur.

### `update()`
C'est cette méthode qui permet de mettre à jour tous les éléments du jeu à chaque tour de boucle.
On commence par mettre le joueur à jour en appelant sa propre méthode `update()`.
Il se chargera de réaliser le déplacement à l'aide des touches actives ainsi que de vérifier les collisions éventuelles.
```python
self.player.update(
        inputs,
        self.map_manager.get_map_size(),
        self.map_manager.walls
)
```

On vérifie ensuite la nécessité de changer de carte.
On parcours tous les portails de la carte active, et si le joueur est rentré en contact avec l'un d'eux, on change la carte active. et comme on a reset le groupe des éléments visibles, on réajoute le joueur.
On place ensuite le joueur sur le nouveau point d'apparition de la carte
Et comme on a reset le groupe des éléments visibles, on y réajoute le joueur.
```python
# Vérification qu'un portail à été franchi
for portal in self.map_manager.portals:
    if self.player.rect.colliderect(portal[0]):
        self.map_manager.change_map(portal[1])
        self.player.rect.topleft = self.map_manager.get_spawn_point()
        self.map_manager.group.add(self.player)
```
Et on finit par recentrer la caméra sur le joueur.
```python
self.map_manager.focus(self.player.rect.center)
```

### `display()`
La méthode se contente de demander au gestionnaire de carte d'afficher le contenu sur une surface donnée.
```python
def display(self, surface: pygame.Surface):
    self.map_manager.display(surface)
```

suivant : [gérer le joueur](https://github.com/Lilianbhr/lhost-in-pyton/wiki/Gérer-le-joueur)