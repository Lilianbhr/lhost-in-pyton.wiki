# Gérer le Joueur (`sprite.py`)
Détaillons ici le fonctionnement de la classe `Player` qui met à disposition un `sprite` contrôlable par le joueur.
La classe est stockée dans `src/graphics/sprite.py`.
On importe `pygame` pour accéder à ses modules mathématiques et de rendu en général.

## `Player`
Notre classe à la structure suivante :

```python
class Player(pygame.sprite.Sprite):
    def __init__(self):
        pass

    def draw(self):
        pass

    def collision(self):
        pass

    def update(self):
        pass
```