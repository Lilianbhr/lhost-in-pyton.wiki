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

### calcul des collisions
```python
def collision(self, walls: list, movement: pygame.Vector2, axis: str):
    for wall in walls:
        if self.rect.colliderect(wall):

            if axis == "x":
                if movement.x < 0:
                    self.rect.x = wall.right
                elif movement.x > 0:
                    self.rect.right = wall.x

            elif axis == "y":
                if movement.y < 0:
                    self.rect.y = wall.bottom
                elif movement.y > 0:
                    self.rect.bottom = wall.y
```
Cette méthode prends plusieurs paramètres, `walls` est donc une liste de rectangles `pygame` (`Rect`) qui représente les zones infranchissables sur la carte (murs, rivière, ...), `movement` est le déplacement réalisé par le joueur sous forme d'un vecteur, et `axis` est l'axe sur lequel on réalise la vérification ("x" ou "y").

Pour chaque rectangle dans la liste, on vérifie s'il est entré en collision avec le joueur à l'aide de `self.rect.colliderect(wall)`. Cette méthode se charge de vérifier l'éventuelle collision entre le rectangle sur lequel elle est appliqué et un autre rectangle passé en paramètre. S'il y a effectivement collision, on vérifie sur quel axe on doit rectifier la position. Cette logique de procéder sur un axe précis à la fois permet de lisser les déplacement le long des murs et de ne pas bloquer le joueur sur toutes les directions si on tente de rentrer dans le mur.

Pour l'axe `x`, on vérifie si le déplacement horizontal (`movement.x`) est négatif (dans ce cas le joueur se déplace vers la gauche) ou positif (dans ce cas le joueur se déplace vers la droite), si le déplacement est nul, on ne fait rien. On corrige ensuite la position, si le déplacement était dirigé vers la gauche (`movement.x < 0`) on colle `rect` (qui représente la position) à droite du rectangle, idem pour quand le joueur va vers la droite, mais en inversant les direction.

On procède de manière similaire pour l'axe `y`.

### mise à jour du joueur
Pour mettre à jour le joueur à chaque tour de boucle, on utilise sa méthode `update()`. Celle-ci est structurée comme suit :
```python
def update(self, active_inputs: set, screen_size: tuple, walls: list):
    pass

    # récupération de la direction
    # déplacement et collisions
    # empêcher le joueur de sortir de la carte
```

***

On commence par récupérer la direction du mouvement à appliquer. Le mouvement est basé sur une somme de vecteurs, cela permet une gestion efficace de déplacements multidirectionnels notamment sur les diagonales.
```python
final_direction = pygame.math.Vector2(0, 0)

# Récupération des forces actives
for key in self.directions.keys():
    if key in active_inputs:
        final_direction.x += self.directions[key].x
        final_direction.y += self.directions[key].y

# Normalisation
if final_direction.xy != (0, 0):
    final_direction = final_direction.normalize()
```
On commence par initialiser un vecteur nul avec `pygame.math.Vector2(0, 0)`, cela nous permettra d'ajouter tous les autres vecteurs de déplacement pour en obtenir un unique.
On cherche ensuite parmi toutes les touches actives si certaines correspondent aux directions déterminées dans le constructeur.
Si une touche respecte ces critères, on récupère le vecteur de déplacement associé et on l'ajoute au vecteur de déplacement global.

On normalise (ramener à une norme de taille 1) ensuite le vecteur de direction finale pour garder uniquement l'information de la direction, l'information associée à la norme étant stockée dans une variable à part (`self.speed`), pour cette opération, on s'assure que le vecteur direction n'est pas nul, pour éviter une division par 0.

***

On vérifie ensuite les éventuelles collisions avec les murs de la carte.
```python
self.rect.x += final_direction.x * self.speed
self.collision(walls, final_direction, "x")

self.rect.y += final_direction.y * self.speed
self.collision(walls, final_direction, "y")
```
Pour chaque axe, on réalise le déplacement, puis on vérifie la collision à l'aide de la méthode étudiée précédement.

***

Et pour finir, on empêche le joueur de sortir de la carte.
```python
# gauche
if self.rect.x < 0:
    self.rect.x = 0

# droite
elif self.rect.right > screen_size[0]:
    self.rect.right = screen_size[0]

# haut
if self.rect.y < 0:
    self.rect.y = 0

# bas
elif self.rect.bottom > screen_size[1]:
    self.rect.bottom = screen_size[1]
```
On réalise une simple comparaison entre la position du joueur et les limites de la carte, et on replace le joueur correctement si besoin.