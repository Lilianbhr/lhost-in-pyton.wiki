# Le fichier `main.py`
L'ensemble des fichiers de code à proprement parler sont stockés dans le dossier `src`.
Ce dossier contient lui même deux sous dossiers (`graphics` et `interfaces`) ainsi que deux fichiers python.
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

## La boucle de jeu
Pour maintenir la fenêtre active, il est nécessaire que le programme n'ai pas encore terminé son exécution. Pour cela, on utilise une boucle `while` infinie (ou presque).

### La structure de la boucle
La boucle de jeu à besoin de plusieurs éléments pour fonctionner comme nous le souhaitons. Détaillons donc ces éléments et leur utilité :
```python
# Core loop
mode = Core(screen)
clock = pygame.time.Clock()
running = True

while running:

    ...

    pygame.display.flip()
    clock.tick(60)
```
Commençons par l'initialisations des diverses variables.
1. `mode` -> c'est une instance de la classe `Core`, elle prends la `Surface` relative à la fenêtre elle-même en paramètre.
2. `clock` -> C'est une instance de `Clock` issue du module `time` de `pygame`. Elle met à dispositions plusieurs outils en rapport avec le temps.
3. `running` -> Ce booléen est essentiel, il permet de gérer la fermeture du programme, c'est cette variable qui va nous permettre de terminer cette boucle infinie quand on l'a décidé.

Les deux instructions situées à la fin de la boucle sont caractéristiques d'un projet `pygame`.
```python
pygame.display.flip()
```
Ici, on met à jour la fenêtre de jeu, en effet, lorsqu'on a redessiné tous les éléments sur la `Surface` de la fenêtre, il faut à nouveau faire le rendu de la surface sur la fenêtre visible par le joueur.
```python
clock.tick(60)
```
Cette instruction permet de fixer le nombre d'images par secondes. En réalité elle contraint la boucle à respecter un rythme imposé, ce qui permet de s'assurer que tout le monde ai la même expérience peu importe la machine et d'évite que le programme ne soit trop énergivore pour l'ordinateur.
Ici, le taux de rafraichissement est fixé à 60 fps.

### Mise à jour du système et gestion des évènements
C'est ce bloc de code qui permet véritablement de gérer les instructions envoyées par le joueur ainsi que la mise à jour du système complet.
À noter que ce bout de code remplace les points de suspension dans la boucle présentée dans la partie précedente.
```python
mode.update()
mode.display()

for event in pygame.event.get():

    if event.type == pygame.QUIT:
        running = False

    elif event.type == pygame.KEYDOWN:
        key = pygame.key.name(event.key)
        mode.add_input(key)

        if key == "space":
            mode.change_mode()

    elif event.type == pygame.KEYUP:
        key = pygame.key.name(event.key)
        mode.rm_input(key)
```

Commençons par les instructions de mise à jour du système, elle sont très simples.
il y a uniquement deux appels à des méthodes de `Core`, la première pour mettre à jour la système, et la deuxième pour dessiner tous les éléments qui doivent l'être.
```python
mode.update()
mode.display()
```

***

Décryptons ensuite la boucle `for`.
```python
for event in pygame.event.get():
```
`pygame.event.get()` permet de récupérer tous les évènements (entrées clavier, souris, ...) sous forme d'une liste contenant des instances de `pygame.event.Event`. Les objets `Event` possèdent divers attributs très utiles qui permettent d'obtenir des informations exploitables en python.

***

Voyons le premier cas :
```python
if event.type == pygame.QUIT:
    running = False
```
Ici la comparaison se fait entre le type d'évènement `event.type` et la constante `pygame.QUIT` représentant l'action de fermer la fenêtre (crois rouge, alt + F4, ...). Dans ce cas là, on met `running` à `False`, ce qui va permettre de quitter la boucle de jeu et de terminer le programme.

***

Voyons ensuite la comparaison suivante :
```python
if event.type == pygame.KEYDOWN:
    key = pygame.key.name(event.key)
    mode.add_input(key)

    if key == "space":
        mode.change_mode()
```
On vérifie cette fois si le type d'évènement `event.type` est une touche du clavier enclenchée avec la constante `pygame.KEYDOWN`.
Si oui, on récupère le nom de la touche sous forme d'une chaîne de caractères avec `key = pygame.key.name(event.key)`, on finit par ajouter cette chaîne à l'ensemble des touche actives contenu dans `Core` avec `mode.add_input(key)`.

La condition imbriquée permet un changement de mode (menu, en jeu) primitif via la touche espace.

***

Et enfin, le dernier cas :
```python
if event.type == pygame.KEYUP:
     key = pygame.key.name(event.key)
     mode.rm_input(key)
```
Ici on vérifie si le type d'évènement `event.type` est une touche relâchée avec la constante `pygame.KEYUP`.
Dans ce cas on récupère le nom de la touche via la même instruction précédemment et on la retire de l'ensemble des touches actives contenues dans `Core`.

## Fermer proprement `pygame`
```python
pygame.quit()
```
Si `pygame.init()` permet de préparer tous les modules, `pygame.quit()` permet de libérer toutes les ressources et fermer correctement les modules liés à `pygame`. Cela permet d'éviter certains problèmes tels que la fenêtre fantôme, le gèle du terminal python, ...
C'est la manière la plus propre de terminer un programme utilisant `pygame`.


Suivant : [lier le joueur au système](https://github.com/Lilianbhr/lhost-in-pyton/wiki/Lier-le-joueur-au-syst%C3%A8me)