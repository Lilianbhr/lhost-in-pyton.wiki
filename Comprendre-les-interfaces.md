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