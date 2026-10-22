# Prototype

Le patron de conception Prototype est un patron créationnel qui permet de copier des objets existants sans rendre le code dépendant de leurs classes exactes.

---

## 1. L'Intention

Dupliquer un objet (en créant une copie exacte à l'identique) directement à partir de cet objet lui-même, sans repasser par son constructeur et sans connaître la classe précise à laquelle il appartient.

---

## 2. Le Problème

Imaginons que vous ayez un objet et que vous vouliez en créer une copie exacte.
Si vous essayez de le faire de manière classique « à la main » depuis l'extérieur :

1. **Accès aux champs privés :** Certains attributs de l'objet peuvent être `private` ou masqués, ce qui rend impossible leur lecture depuis l'extérieur pour les recopier dans le nouvel objet.
2. **Dépendance forte (Couplage) :** Pour créer une copie avec `new`, vous devez connaître la classe exacte de l'objet (`new Carre()`, `new Cercle()`). Si votre code manipulant ne connaît que l'interface générale `Forme`, il est impossible d'instancier la classe concrète directement.
3. **Complexité d'initialisation :** L'objet d'origine a peut-être nécessité un long processus de calcul ou de configuration pour atteindre son état actuel. Reconstruire cet état à partir de zéro avec un constructeur est lent et inutilement complexe.

---

## 3. La Solution

Le patron Prototype délègue la responsabilité du clonage à l'objet lui-même.

1. **Une interface commune (`Prototype`) :** On définit une interface ou une classe abstraite qui contient une unique méthode : `clone()`.
2. **Implémentation interne :** Chaque classe concrète implémente la méthode `clone()`. Comme le code de `clone()` s'exécute à l'intérieur de la classe, il a accès à tous ses propres champs (même les champs privés) et crée un nouvel objet avec les mêmes valeurs.
3. **Appel client simplifié :** Le code client n'a plus qu'à appeler `objet.clone()` sans se soucier de savoir quelle est la classe exacte.

---

## 4. La Structure (les rôles)

| Participant | Dans notre exemple | Rôle |
|---|---|---|
| **Interface Prototype** | `Shape` (classe abstraite) | Déclare la méthode de clonage (généralement `clone()`) |
| **Prototypes concrets** | `Circle`, `Rectangle` (ou `Monstre`...) | Implémentent la méthode de clonage en créant une nouvelle instance de leur propre classe et en y copiant l'ensemble de leurs champs actuels |
| **Registre de prototypes** (optionnel) | `ShapeRegistry` | Un catalogue/cache d'objets prêts à l'emploi. Au lieu de configurer des objets complexes, on enregistre des « modèles » fréquents dans un dictionnaire/map (ex: `"GuerrierRouge" -> objetGuerrier`). Le client demande au registre la clé souhaitée et récupère un clone |
| **Client** | `Main` | Demande à n'importe quel objet qui implémente l'interface `Prototype` de se cloner |

---

## 5. Code complet (Java, dans l'ordre)

```java
import java.util.*;

// ============================================================
// ÉTAPE 1 : LE PROTOTYPE (classe abstraite commune)
// Elle déclare la méthode clone(). Le code client ne connaît que ce type, jamais Circle ni Rectangle.
// ============================================================
abstract class Shape {
    // Champs PRIVÉS : personne à l'extérieur de la classe ne peut
    // les lire. C'est le "problème n°1" du patron.
    private int x;
    private int y;
    private String color;

    Shape() { }

    // Constructeur de copie : il recopie les champs d'un autre Shape.
    // Il est écrit DANS la classe Shape, donc il a le droit de lire
    // les champs privés de la source.
    protected Shape(Shape source) {
        this.x = source.x;
        this.y = source.y;
        this.color = source.color;
    }

    void setPosition(int x, int y) { this.x = x; this.y = y; }
    void setColor(String color) { this.color = color; }

    // Petit utilitaire pour que les sous-classes affichent les champs privés du parent.
    protected String base() { return "(" + x + "," + y + ") " + color; }

    // LA méthode du patron : chaque classe concrète sait se cloner elle-même.
    // Le type de retour est Shape, donc le client n'a pas besoin de connaître la classe.
    public abstract Shape clone();

    abstract String describe();
}

// ============================================================
// ÉTAPE 2 : LES PROTOTYPES CONCRETS
// Chacun crée une nouvelle instance de SA PROPRE classe et copie ses propres champs.
// ============================================================
class Circle extends Shape {
    private int radius;

    Circle(int x, int y, String color, int radius) {
        setPosition(x, y);
        setColor(color);
        this.radius = radius;
    }

    // Constructeur de copie : le parent copie ses champs (super),
    // puis Circle copie les siens.
    private Circle(Circle source) {
        super(source);
        this.radius = source.radius;
    }

    @Override
    public Circle clone() {
        return new Circle(this);   // on se copie soi-même, sans que personne n'ait à connaître Circle
    }

    @Override
    String describe() { return "Cercle " + base() + " rayon=" + radius; }
}

class Rectangle extends Shape {
    private int width;
    private int height;

    Rectangle(int x, int y, String color, int width, int height) {
        setPosition(x, y);
        setColor(color);
        this.width = width;
        this.height = height;
    }

    private Rectangle(Rectangle source) {
        super(source);
        this.width = source.width;
        this.height = source.height;
    }

    @Override
    public Rectangle clone() {
        return new Rectangle(this);
    }

    @Override
    String describe() { return "Rectangle " + base() + " " + width + "x" + height; }
}

// ============================================================
// ÉTAPE 3 : LE REGISTRE DE PROTOTYPES (optionnel)
// Un catalogue de "modèles" préconfigurés. On ne les modifie jamais :
// on en demande toujours un CLONE.
// ============================================================
class ShapeRegistry {
    private final Map<String, Shape> models = new HashMap<>();

    void register(String key, Shape model) {
        models.put(key, model);
    }

    Shape create(String key) {
        Shape model = models.get(key);
        if (model == null) {
            throw new IllegalArgumentException("Modèle inconnu : " + key);
        }
        return model.clone();   // on renvoie une copie, jamais le modèle lui-même
    }
}

// ============================================================
// ÉTAPE 4 : LE CLIENT
// Il manipule uniquement le type Shape.
// ============================================================
public class Main {

    // Cette méthode copie n'importe quelle liste de formes, sans
    // jamais écrire "new Circle" ni "new Rectangle".
    static List<Shape> duplicateAll(List<Shape> shapes) {
        List<Shape> copies = new ArrayList<>();
        for (Shape s : shapes) {
            copies.add(s.clone());   // chaque objet sait se cloner lui-même
        }
        return copies;
    }

    public static void main(String[] args) {
        // Cas 1 : cloner un objet, puis modifier la copie.
        Shape original = new Circle(10, 20, "rouge", 15);
        Shape copy = original.clone();
        copy.setColor("bleu");   // ne change PAS l'original
        System.out.println(original.describe());
        System.out.println(copy.describe());

        // Cas 2 : cloner une liste d'objets dont on ignore les classes exactes.
        List<Shape> shapes = List.of(
                new Circle(0, 0, "vert", 5),
                new Rectangle(1, 1, "jaune", 4, 6));
        List<Shape> copies = duplicateAll(shapes);
        for (Shape s : copies) {
            System.out.println(s.describe());
        }
        System.out.println(copies.get(0) != shapes.get(0));   // true : ce sont bien deux objets différents

        // Cas 3 : le registre de prototypes.
        ShapeRegistry registry = new ShapeRegistry();
        registry.register("grandCercleRouge", new Circle(0, 0, "rouge", 100));

        Shape c1 = registry.create("grandCercleRouge");
        c1.setPosition(5, 5);   // on modifie le clone
        System.out.println(c1.describe());
        System.out.println(registry.create("grandCercleRouge").describe());   // le modèle est intact
    }
}
```

**Affichage obtenu :**

```
Cercle (10,20) rouge rayon=15
Cercle (10,20) bleu rayon=15
Cercle (0,0) vert rayon=5
Rectangle (1,1) jaune 4x6
true
Cercle (5,5) rouge rayon=100
Cercle (0,0) rouge rayon=100
```

### Suivre l'exécution (cas 1)

1. `original.clone()` est appelé sur une variable de type `Shape`. Java exécute la version de la classe réelle de l'objet : celle de `Circle`.
2. `Circle.clone()` appelle `new Circle(this)`, le constructeur de copie. Il copie d'abord les champs de `Shape` (position, couleur, même privés), puis le rayon.
3. `copy` est un **nouvel objet** avec les mêmes valeurs. Changer sa couleur ne touche pas `original`.
4. Le client n'a jamais écrit le mot `Circle` dans cette opération de clonage.

### Ajouter une variante

Pour un `Triangle`, on écrit la classe avec sa propre méthode `clone()`. `duplicateAll()`, `ShapeRegistry` et le reste du code client restent **inchangés**.

---

## 6. Applicabilité (quand l'utiliser)

1. **Le code ne doit pas dépendre des classes concrètes des objets à copier.** Typiquement, un code tiers te passe des objets via une interface, et tu ne connais pas leur classe exacte. Avec `clone()`, tu n'as pas besoin de la connaître.
2. **On veut réduire le nombre de sous-classes qui ne diffèrent que par la façon d'initialiser leurs objets.** Au lieu de créer `GuerrierRouge`, `GuerrierBleu`, `GuerrierGeant` comme classes séparées, on configure **un objet** de chaque sorte, on le range dans le registre, et on le clone quand on en a besoin.


**Quand ne pas l'utiliser :** si l'objet est simple et rapide à créer avec `new`, cloner ne gagne rien. Et si les objets contiennent beaucoup de références imbriquées ou circulaires, la copie profonde devient pénible : un constructeur ou un Builder sera plus clair.

---

## 7. Résumé des Avantages et Inconvénients

**Avantages**

* **Indépendance des classes :** Vous pouvez cloner des objets sans dépendre de leurs classes concrètes.
* **Gain de temps et de performance :** Évite de réexécuter de lourds calculs d'initialisation ou des requêtes réseau/base de données si l'objet est coûteux à créer.
* **Copie d'états complexes :** Permet de dupliquer facilement des objets préconfigurés (via le registre de prototypes).

**Inconvénients**

* **Problème des références circulaires :** Cloner des objets complexes qui contiennent des sous-objets imbriqués ou des références circulaires (l'objet A pointe sur B qui pointe sur A) peut s'avérer très délicat (nécessite de gérer la distinction entre copie superficielle / shallow copy et copie profonde / deep copy).
