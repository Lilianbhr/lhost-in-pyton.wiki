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