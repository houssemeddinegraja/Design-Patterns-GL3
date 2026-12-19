# Bridge / Pont

Le patron de conception Bridge (ou Pont) est un patron structurel qui permet de séparer une grande classe (ou un ensemble de classes très proches) en deux hiérarchies distinctes — l'Abstraction et l'Implémentation — afin qu'elles puissent évoluer indépendamment l'une de l'autre.

---

## 1. L'Intention

Remplacer l'héritage par la composition pour découpler la logique métier haut niveau des détails techniques bas niveau, évitant ainsi une prolifération de classes sous forme de produit cartésien.

---

## 2. Le Problème

Imaginons que vous développiez un système gérant des Formes (Cercle, Carré) pouvant avoir différentes Couleurs (Rouge, Bleu).
Si vous utilisez l'héritage classique, vous devez créer une classe pour chaque combinaison :

* `CercleRouge`
* `CercleBleu`
* `CarreRouge`
* `CarreBleu`

Si vous souhaitez ajouter une forme (Triangle) et deux couleurs (Vert, Jaune), vous passez à 3 × 4 = 12 classes.

**L'explosion combinatoire :** Chaque nouvelle sous-classe sur un axe (forme) multiplie le nombre de classes nécessaires sur l'autre axe (couleur). La hiérarchie devient incontrôlable et duplique énormément de code.

| Formes | Couleurs | Avec l'héritage (produit) | Avec Bridge (somme) |
|---|---|---|---|
| 2 | 2 | 4 classes | 4 classes |
| 3 | 4 | 12 classes | 7 classes |
| 5 | 5 | 25 classes | 10 classes |

---

## 3. La Solution

Le patron Bridge résout ce problème en basculant de l'héritage vers la composition.

1. **Identifier les deux axes indépendants :** L'Abstraction (ce que manipule l'utilisateur, ex: la Forme) et l'Implémentation (le détail sous-jacent, ex: la Couleur).
2. **Créer une référence (le Pont) :** La classe Forme ne dérive plus par couleur. Elle contient désormais une référence (un attribut) vers une interface Couleur.
3. **Déléguer le travail :** Pour afficher la forme, la classe Forme effectue son travail de tracé et délègue l'application de la teinte à l'objet Couleur qu'elle contient.

---

## 4. La Structure (les rôles)

| Participant | Définition | Notre exemple (formes) | Exemple de la page (télécommande) |
|---|---|---|---|
| **Abstraction** | Définit l'interface haut niveau. Elle conserve une référence vers l'objet d'implémentation | `Shape` | `Télécommande` |
| **Abstraction Raffinée** (Refined Abstraction) | Variantes de la logique haut niveau | `Circle`, `Square`, `Triangle` | `TélécommandeAvancée` (avec touche Mute) |
| **Implémentation** | Interface commune à toutes les implémentations concrètes. Elle déclare des opérations élémentaires | `Color` | `Appareil` |
| **Implémentation Concrète** | Contient le code spécifique à une plateforme ou une technologie | `Red`, `Blue`, `Green`, `Yellow` | `TV`, `Radio` |

```
Shape  ------------ référence (LE PONT) ------------>  Color
  ^                                                       ^
  |                                                       |
Circle, Square, Triangle                    Red, Blue, Green, Yellow
(deux hiérarchies séparées, qui évoluent chacune de leur côté)
```

---

## 5. Code complet (Java, dans l'ordre)

```java
// ============================================================
// ÉTAPE 1 : L'IMPLÉMENTATION (interface)
// Le deuxième axe: la couleur. Elle déclare l'opération élémentaire que toute couleur sait faire.
// ============================================================
interface Color {
    void fill();
}
// ============================================================
// ÉTAPE 2 : LES IMPLÉMENTATIONS CONCRÈTES
// Chaque couleur est une classe, indépendante des formes.
// ============================================================
class Red implements Color {
    public void fill() { System.out.println("  -> remplissage en rouge"); }
}
class Blue implements Color {
    public void fill() { System.out.println("  -> remplissage en bleu"); }
}
// ============================================================
// ÉTAPE 3 : L'ABSTRACTION
// Le premier axe : la forme. Elle ne dérive PAS par couleur :
// elle contient une référence vers une Color. C'est ça, le PONT.
// ============================================================
abstract class Shape {
    // Le pont : n'importe quelle implémentation de Color peut être branchée ici.
    protected Color color;
    protected Shape(Color color) {
        this.color = color;
    }
    // Avantage de la composition : on peut changer de couleur en cours d'exécution.
    void setColor(Color color) {
        this.color = color;
    }
    abstract void draw();
}
// ============================================================
// ÉTAPE 4 : LES ABSTRACTIONS RAFFINÉES
// Chaque forme fait SON tracé, puis DÉLÈGUE la teinte à la couleur.
// ============================================================
class Circle extends Shape {
    private final int radius;
    Circle(Color color, int radius) {
        super(color);
        this.radius = radius;
    }
    @Override
    void draw() {
        System.out.println("Tracé d'un cercle de rayon " + radius);
        color.fill();   // délégation : le cercle ne sait pas de quelle couleur il s'agit
    }
}
class Square extends Shape {
    private final int side;
    Square(Color color, int side) {
        super(color);
        this.side = side;
    }
    @Override
    void draw() {
        System.out.println("Tracé d'un carré de côté " + side);
        color.fill();
    }
}
// ============================================================
// ÉTAPE 5 : ON ÉTEND SANS RIEN MODIFIER
// Une nouvelle forme et deux nouvelles couleurs, ajoutées plus tard.
// 3 classes en plus, au lieu de 8 avec l'héritage (12 - 4).
// Aucune classe existante n'est touchée.
// ============================================================
class Triangle extends Shape {
    private final int side;
    Triangle(Color color, int side) {
        super(color);
        this.side = side;
    }
    @Override
    void draw() {
        System.out.println("Tracé d'un triangle de côté " + side);
        color.fill();
    }
}
class Green implements Color {
    public void fill() { System.out.println("  -> remplissage en vert"); }
}
class Yellow implements Color {
    public void fill() { System.out.println("  -> remplissage en jaune"); }
}
// ============================================================
// ÉTAPE 6 : LE CLIENT
// Il combine librement une forme et une couleur, sans classe
// "CercleRouge" ni "TriangleVert".
// ============================================================
public class Main {
    public static void main(String[] args) {
        Shape a = new Circle(new Red(), 5);
        Shape b = new Square(new Blue(), 4);
        Shape c = new Triangle(new Green(), 3);
        a.draw();
        b.draw();
        c.draw();
        // Même forme, autre couleur : aucune nouvelle classe nécessaire.
        new Circle(new Yellow(), 5).draw();
        // Changer la couleur d'un objet existant, en cours d'exécution.
        a.setColor(new Blue());
        a.draw();
    }
}
```

### Le gain, en chiffres

- **Avec l'héritage :** `CercleRouge`, `CercleBleu`, `CarreRouge`... soit formes × couleurs (12 classes pour 3 formes et 4 couleurs).
- **Avec Bridge :** 3 formes + 4 couleurs = **7 classes**. Ajouter une couleur coûte **1 classe**, pas une par forme.

### Retour sur l'exemple de la page : la télécommande

Le même schéma, avec des objets réels : `Télécommande` (abstraction) contient une référence vers un `Appareil` (implémentation : `TV`, `Radio`). On peut ajouter un nouvel appareil sans toucher aux télécommandes, et une télécommande avancée (touche Mute) sans toucher aux appareils.

---

## 6. Applicabilité (quand l'utiliser)

1. **Tu as une classe monolithique avec plusieurs variantes d'une même fonctionnalité.** Par exemple, une classe qui doit fonctionner avec plusieurs serveurs de base de données. Bridge la découpe en deux hiérarchies.
2. **Tu dois étendre une classe selon plusieurs dimensions indépendantes.** C'est le cas forme × couleur : deux axes qui varient séparément.
3. **Tu dois pouvoir changer d'implémentation en cours d'exécution.** Il suffit de brancher un autre objet dans la référence (`setColor()` dans le code ci-dessus).

**Ne pas confondre avec Adapter :**
- **Adapter** se met en place sur du code **déjà existant** pour faire coopérer deux interfaces incompatibles.
- **Bridge** se **conçoit dès le départ** pour que deux parties du programme puissent évoluer séparément.

**Quand ne pas l'utiliser :** si la classe ne varie que selon un seul axe, Bridge alourdit le code pour rien (critique n°3, le marteau). Un simple héritage ou une interface suffit.

---

## 7. Résumé des Avantages et Inconvénients

**Avantages**

* **Code indépendant des plateformes :** Les clients manipulent des abstractions haut niveau sans se soucier des détails d'exécution.
* **Principe de responsabilité unique (SRP) :** L'abstraction gère la logique métier, l'implémentation gère les détails techniques.
* **Principe Ouvert/Fermé (OCP) :** On peut ajouter de nouvelles abstractions ou de nouvelles implémentations de manière totalement indépendante.

**Inconvénients**

* **Complexité d'architecture :** Appliquer le patron sur des classes très simples qui n'évoluent que selon un seul axe alourdit inutilement le code.
