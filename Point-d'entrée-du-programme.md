# Le fichier `main.py`
L'ensemble des fichiers de code à proprement parler sont stockés dans le dossier `src`.
Ce dossier contient lui même deux sous dossiers (`graphics `et `interfaces`) ainsi que deux fichiers python.
Ici, nous détaillerons l'ensemble du fichier `src/main.py` qui constitue le point d'entrée du programme. Il est le seul à produire un résultat lorsqu'on l'exécute, tous les autres fichiers ne sont que des définitions de classes ou des répertoires de constantes.

## Importations et initialisation des modules
Le but de cette section et de rapidement comprendre le rôle des différentes ressources externes au fichier dans son exécution.
Voici le bout de code :
```python
import pygame
from core import Core
pygame.init()
```
Dans ce fichier, le module `pygame` nous servira à gérer la fenêtre du jeu ainsi que récupérer les évènements envoyés par le joueur (comme les entrée clavier par exemple.
Pour pouvoir accéder à l'ensemble des ressources distribuées par `pygame`, il est nécessaire de les initialiser, c'est la raison pour laquelle on inclut `pygame.init()` aux importations.
À noter que cette ligne permet l'initialisation de tous les modules de `pygame`, même ceux dont on ne se sert pas. On pourrait initialiser uniquement les modules qui nous intéressent un à un, mais ici il a été décidé d'alléger le code et de permettre une compréhension rapide.

Le deuxième import effectué, est celui de la classe `Core` issue de `src/core.py`.
Cette classe administre toute la logique de l'application, elle fait le lien entre le joueur et le système.
Son fonctionnement sera détaillé dans le chapitre lui étant consacré.

## La fenêtre du jeu - Comprendre les surfaces
Le but de cette section est de comprendre base de la gestion d'interfaces graphiques avec `pygame`. Elle aborde des notions indispensables pour le reste du projet.
Voici le bout de code :
```python
# Window
screen = pygame.display.set_mode((500, 500))
pygame.display.set_caption("Lhost in Pyton")
```
Pour comprendre ces deux instructions, il faut d'abord revenir sur la structure de `pygame`.
Cette bibliothèque se décompose en 20 à 25 modules qui ont tous un objectif différent.
Ici, nous utilisons le module `pygame.display` qui sert à gérer la fenêtre et l'écran.

Dans la première instruction, nous appelons la fonction `set_mode()` qui permet d'instancier la fenêtre du jeu à proprement parler.
Elle prend en paramètre un doublet de valeurs entières représentant la taille de la surface selon cette forme : `(largeur, hauteur)`, ici la taille est fixée à un carré de 500 pixels de coté (toute les distances sont exprimées en pixels).

Dans la deuxième instruction, nous appelons cette fois la fonction `set_caption()` qui permet de donner un nom à notre fenêtre grâce à une chaîne de caractères passée en paramètre. Ici nous avons définit le nom comme "Lhost in python" qui est le nom du jeu. Vous verrez donc apparaître le nom du jeu sur le bandeau supérieur de la fenêtre.

Et enfin, dernier point important, la sortie de `set_mode()` est stockée dans la variable `screen`. Mais alors, quelle information stocke `screen` ?
Il est temps de s'attarder sur le fonctionnement des `Surfaces`.

Une `Surface pygame` est en réalité un objet dont on ne spécifie que la largeur et la hauteur sous forme d'un tuple identique à celui vu précédemment.
Ce ne sont pas des éléments graphiques à part entière, elles permettent aux éléments graphiques d'être représentés à l'écran. On peut donc utiliser la méthode `blit(object, pos)` pour représenter un élément sur la surface désirée, à noter qu'il est possible d'afficher une `Surface` dans une autre `Surface`, mais aussi qu'une `Surface` ne contient que l'apparence d'un objet et non l'objet lui même.
Il est aussi important de préciser qu'une Surface possède son propre repère orthonormé dont l'origine est toujours en haut à gauche, avec l'axe des abscisses (noté "x") croissant vers la **droite**, et l'axe des ordonnées (noté "y") croissant vers le **bas**.

`screen` stocke donc la `Surface` particulière associée à la fenêtre.