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

### Le constructeur
Détaillons les différents éléments du constructeur :
```python
def __init__(self):
    super().__init__()

    # Visuel + collisions
    self.image = pygame.Surface((32, 64))
    self.image.fill((255, 255, 0))
    self.rect = self.image.get_rect()

    # Position + Déplacements
    self.directions = {
        "z": pygame.math.Vector2(0, -1),
        "s": pygame.math.Vector2(0, 1),
        "q": pygame.math.Vector2(-1, 0),
        "d": pygame.math.Vector2(1, 0)
    }
    self.speed = 5
```

Un `Player` possède un attribut `image` qui stocke la représentation graphique du personnage. Pour le moment, c'est une simple `Surface` dont la taille est spécifiée à la création (ici (32, 64)). On la rempli de jaune à l'aide de `fill()` à qui on passe un tuple représentant les valeurs `rgb` de la couleur désirée.

Il possède aussi un attribut `rect` qui représente à la fois sa position et sa zone de collision. Il est de type `Rect` fournit par `pygame` et permet la simplification de calcul et de code pour la gestion de collision notamment, Il ressemble à une surface mais ajoute la notion de position. Ici, on récupère le rectangle associée à `image` (soit sa taille).

le dictionnaire `directions` stock toutes les directions possible empruntable par le joueur. On associe une touche (ici sous forme du nom de la touche en minuscule, récupéré avec `pygame.key.name()` directement dans la boucle de jeu) a un vecteur en deux dimensions, représentant la direction associé à chaque touche sous forme de vecteurs. Les vecteurs sont donc des objets de type `Vector2` issus de `pygame.math`, on leur spécifie leur coordonnées x et y à la création. Par exemple, à la touche `z` (la touche pour aller vers le haut) on associe un vecteur (0, -1) soit une translation de 1 vers le haut (l'origine du repère est en haut à gauche et l'axe des ordonnées croit vers le bas).

Et enfin, `speed` permet de fixer le nombre de pixels parcourus en 1 frame. (avec 60 frames par secondes).

### rendu graphique
```python
def draw(self, screen: pygame.Surface):
    screen.blit(self.image, self.rect)
```

Cette méthode se charge uniquement de rendre une image sur une `Surface` passée en paramètre. On utilise `blit()` qui prend normalement l'objet et sa position sous forme de tuple en paramètre. Ici, on lui fournit `image` (la `Surface` jaune) et `rect`, qui est pourtant un rectangle. Et oui, il est possible de donner un rectangle en paramètre, `blit()` se charge de le reconnaître et d'accéder à la position.