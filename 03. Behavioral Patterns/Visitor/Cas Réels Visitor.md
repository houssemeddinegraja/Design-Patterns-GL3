# Cas d'Utilisation Réels : Visitor (Visiteur)

Voici 3 scénarios d'architecture logicielle couramment rencontrés en entreprise (et dans les sujets d'examen) illustrant l'application concrète du patron **Visitor** avec la hiérarchie stricte (`interface Visitor` + `abstract class BaseVisitor`, `interface Element` + `abstract class BaseElement`).

## Cas 1 : Calculateur de Taxes et de Frais de Livraison sur un Panier E-Commerce

### Contexte Métier

Un panier e-commerce contient différents types d'articles aux règles fiscales et logistiques distinctes : des **Livres (`Book`)** (taxe réduite, poids modéré) et des **Appareils Électroniques (`Electronics`)** (taxe standard, assurance transport obligatoire). L'application doit pouvoir exécuter plusieurs calculs indépendants sur le panier : calcul du **prix total TTC**, estimation des **frais de port**, ou **export de la facture**.

### Implémentation Java

```java
import java.util.List;

// ===================================================
// 1. INTERFACE VISITOR
// ===================================================
interface CartVisitor {
    void visitBook(BookItem book);
    void visitElectronics(ElectronicsItem item);
}

// ===================================================
// 2. CLASSE ABSTRAITE BASEVISITOR
// ===================================================
abstract class BaseCartVisitor implements CartVisitor {
    protected double total = 0.0;

    public double getTotal() {
        return total;
    }
}

// ===================================================
// 3. INTERFACE & CLASSE ABSTRAITE ELEMENT
// ===================================================
interface CartItemElement {
    void accept(CartVisitor visitor);
}

abstract class BaseCartItem implements CartItemElement {
    protected final String title;
    protected final double basePrice;

    public BaseCartItem(String title, double basePrice) {
        this.title = title;
        this.basePrice = basePrice;
    }

    public String getTitle() { return title; }
    public double getBasePrice() { return basePrice; }
}

// ===================================================
// 4. CONCRETE ELEMENTS
// ===================================================
class BookItem extends BaseCartItem {
    public BookItem(String title, double basePrice) {
        super(title, basePrice);
    }

    @Override
    public void accept(CartVisitor visitor) {
        visitor.visitBook(this);
    }
}

class ElectronicsItem extends BaseCartItem {
    private final double weightKg;

    public ElectronicsItem(String title, double basePrice, double weightKg) {
        super(title, basePrice);
        this.weightKg = weightKg;
    }

    public double getWeightKg() { return weightKg; }

    @Override
    public void accept(CartVisitor visitor) {
        visitor.visitElectronics(this);
    }
}

// ===================================================
// 5. CONCRETE VISITORS
// ===================================================
class TaxCalculatorVisitor extends BaseCartVisitor {
    @Override
    public void visitBook(BookItem book) {
        // TVA réduite de 5% pour les livres
        total += book.getBasePrice() * 1.05;
    }

    @Override
    public void visitElectronics(ElectronicsItem item) {
        // TVA standard de 19% pour l'électronique
        total += item.getBasePrice() * 1.19;
    }
}

class ShippingCostVisitor extends BaseCartVisitor {
    @Override
    public void visitBook(BookItem book) {
        total += 3.0; // Tarif fixe pour un livre
    }

    @Override
    public void visitElectronics(ElectronicsItem item) {
        total += 5.0 + (item.getWeightKg() * 2.0);
    }
}

// ===================================================
// 6. CLIENT
// ===================================================
public class EcommerceCartVisitorApp {
    public static void main(String[] args) {
        List<CartItemElement> cart = List.of(
            new BookItem("Design Patterns - GoF", 40.0),
            new ElectronicsItem("Écran 27 pouces", 500.0, 4.5)
        );

        TaxCalculatorVisitor taxVisitor = new TaxCalculatorVisitor();
        ShippingCostVisitor shippingVisitor = new ShippingCostVisitor();

        for (CartItemElement item : cart) {
            item.accept(taxVisitor);
            item.accept(shippingVisitor);
        }

        System.out.println("Total TTC : " + taxVisitor.getTotal() + " DT");
        System.out.println("Frais de livraison : " + shippingVisitor.getTotal() + " DT");
    }
}
```

## Cas 2 : Éditeur Graphique Vectoriel (Calcul d'Aire et Export SVG)

### Contexte Métier

Un logiciel de dessin manipule des formes géométriques stables (`Circle`, `Rectangle`). Plutôt que d'ajouter des méthodes d'export SVG, PDF ou de calcul de surface dans chaque classe de forme, chaque traitement est isolé dans un visiteur dédié.

### Implémentation Java

```java
import java.util.List;

// ===================================================
// 1. INTERFACE & CLASSE ABSTRAITE VISITOR
// ===================================================
interface ShapeVisitor {
    void visitCircle(CircleShape circle);
    void visitRectangle(RectangleShape rectangle);
}

abstract class BaseShapeVisitor implements ShapeVisitor {
    protected StringBuilder output = new StringBuilder();

    public String getOutput() {
        return output.toString();
    }
}

// ===================================================
// 2. INTERFACE & CLASSE ABSTRAITE ELEMENT
// ===================================================
interface ShapeElement {
    void accept(ShapeVisitor visitor);
}

abstract class BaseShape implements ShapeElement {
    protected final String id;

    public BaseShape(String id) {
        this.id = id;
    }

    public String getId() { return id; }
}

// ===================================================
// 3. CONCRETE ELEMENTS
// ===================================================
class CircleShape extends BaseShape {
    private final double radius;

    public CircleShape(String id, double radius) {
        super(id);
        this.radius = radius;
    }

    public double getRadius() { return radius; }

    @Override
    public void accept(ShapeVisitor visitor) {
        visitor.visitCircle(this);
    }
}

class RectangleShape extends BaseShape {
    private final double width;
    private final double height;

    public RectangleShape(String id, double width, double height) {
        super(id);
        this.width = width;
        this.height = height;
    }

    public double getWidth() { return width; }
    public double getHeight() { return height; }

    @Override
    public void accept(ShapeVisitor visitor) {
        visitor.visitRectangle(this);
    }
}

// ===================================================
// 4. CONCRETE VISITORS
// ===================================================
class SvgExportVisitor extends BaseShapeVisitor {
    @Override
    public void visitCircle(CircleShape circle) {
        output.append("<circle id=\"").append(circle.getId())
              .append("\" r=\"").append(circle.getRadius()).append("\" />\n");
    }

    @Override
    public void visitRectangle(RectangleShape rect) {
        output.append("<rect id=\"").append(rect.getId())
              .append("\" width=\"").append(rect.getWidth())
              .append("\" height=\"").append(rect.getHeight()).append("\" />\n");
    }
}

// ===================================================
// 5. CLIENT
// ===================================================
public class VectorSvgApp {
    public static void main(String[] args) {
        List<ShapeElement> shapes = List.of(
            new CircleShape("c1", 15.0),
            new RectangleShape("r1", 40.0, 20.0)
        );

        SvgExportVisitor svgVisitor = new SvgExportVisitor();
        for (ShapeElement s : shapes) {
            s.accept(svgVisitor);
        }

        System.out.println("Export SVG :\n" + svgVisitor.getOutput());
    }
}
```

## Cas 3 : Compilateur / Arbre Syntaxique Abstrait (AST)

### Contexte Métier

Un compilateur représente une expression mathématique (ex : `3 + 5`) sous forme d'un arbre composé de nœuds (`NumberNode`, `AdditionNode`). Il doit pouvoir **évaluer** le résultat numérique de l'arbre, mais aussi **l'afficher** en notation texte ou vérifier son typage.

### Implémentation Java

```java
// ===================================================
// 1. INTERFACE & CLASSE ABSTRAITE VISITOR
// ===================================================
interface ExprVisitor {
    void visitNumber(NumberNode node);
    void visitAddition(AdditionNode node);
}

abstract class BaseExprVisitor implements ExprVisitor {
    protected int evaluatedValue = 0;

    public int getEvaluatedValue() {
        return evaluatedValue;
    }
}

// ===================================================
// 2. INTERFACE & CLASSE ABSTRAITE ELEMENT
// ===================================================
interface ExprNode {
    void accept(ExprVisitor visitor);
}

abstract class BaseExprNode implements ExprNode {
    // Base commune pour tous les nœuds de l'AST
}

// ===================================================
// 3. CONCRETE ELEMENTS
// ===================================================
class NumberNode extends BaseExprNode {
    private final int value;

    public NumberNode(int value) {
        this.value = value;
    }

    public int getValue() { return value; }

    @Override
    public void accept(ExprVisitor visitor) {
        visitor.visitNumber(this);
    }
}

class AdditionNode extends BaseExprNode {
    private final ExprNode left;
    private final ExprNode right;

    public AdditionNode(ExprNode left, ExprNode right) {
        this.left = left;
        this.right = right;
    }

    public ExprNode getLeft() { return left; }
    public ExprNode getRight() { return right; }

    @Override
    public void accept(ExprVisitor visitor) {
        visitor.visitAddition(this);
    }
}

// ===================================================
// 4. CONCRETE VISITORS
// ===================================================
class EvaluationVisitor extends BaseExprVisitor {
    @Override
    public void visitNumber(NumberNode node) {
        evaluatedValue = node.getValue();
    }

    @Override
    public void visitAddition(AdditionNode node) {
        node.getLeft().accept(this);
        int leftVal = evaluatedValue;
        node.getRight().accept(this);
        int rightVal = evaluatedValue;
        evaluatedValue = leftVal + rightVal;
    }
}

// ===================================================
// 5. CLIENT
// ===================================================
public class CompilerAstApp {
    public static void main(String[] args) {
        // Représente l'expression : (3 + 5)
        ExprNode expression = new AdditionNode(new NumberNode(3), new NumberNode(5));

        EvaluationVisitor evaluator = new EvaluationVisitor();
        expression.accept(evaluator);

        System.out.println("Résultat de l'expression AST : " + evaluator.getEvaluatedValue());
    }
}
```
