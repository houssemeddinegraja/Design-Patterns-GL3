# Guide Complet des Principes SOLID

Les principes **SOLID** sont cinq règles fondamentales de la conception orientée objet (POO), popularisées par **Robert C. Martin** ("Uncle Bob"). Ils visent à créer des systèmes logiciels robustes, évolutifs, faciles à maintenir et à tester.

---

## 1. Pourquoi utiliser les principes SOLID ?

Sans une architecture réfléchie, le code tend à se dégrader au fil des évolutions. On parle alors de **code spaghetti** ou de dégradation logicielle (*Code Rot*).

### Les 5 symptômes du mauvais code (*Code Smells*)

| Symptôme | Description | Analogie |
| :--- | :--- | :--- |
| **Rigidité** | Le code est difficile à modifier. Changer un composant nécessite de toucher à de multiples endroits. | Un château de cartes. |
| **Fragilité** | Une modification à un endroit provoque des bugs inattendus dans des modules sans rapport direct. | Un vase fissuré. |
| **Immobilité** | Impossible de réutiliser un module dans un autre projet car il est trop couplé au reste. | Un meuble collé au mur. |
| **Viscosité** | Appliquer une bonne architecture demande plus d'effort que de faire un correctif rapide et sale (*hack*). | Avancer dans la boue. |
| **Opacité** | Le code est cryptique, verbeux et difficile à lire. L'intention n'est pas claire. | Un roman écrit dans une langue inconnue. |

### Les deux piliers d'une bonne conception

Pour éviter ces symptômes, SOLID s'appuie sur deux principes fondamentaux :
1. **Faible Couplage (*Low Coupling*) :** Réduire au strict minimum les interdépendances entre les modules. Un changement dans le module A ne doit pas casser le module B.
2. **Forte Cohésion (*High Cohesion*) :** Regrouper dans un même module uniquement des éléments qui partagent un objectif métier commun et bien défini.

---

## 2. Décomposition et Exemples des Principes SOLID

---

### S — Single Responsibility Principle (SRP)
> *"Une classe ne devrait avoir qu'une seule et unique raison de changer."*

Chaque classe doit répondre d'un seul axe de responsabilité métier.

#### ❌ Problème (Violation du SRP)
La classe `Invoice` gère à la fois la logique de calcul métier, le formatage d'impression et la persistance en base de données.

```java
// VIOLATION DU SRP : Cette classe a 3 raisons de changer
public class Invoice {
    private double amount;

    public Invoice(double amount) {
        this.amount = amount;
    }

    // Responsabilité 1 : Calcul métier
    public double calculateTotalWithTax() {
        return this.amount * 1.20;
    }

    // Responsabilité 2 : Affichage / Impression
    public void printInvoice() {
        System.out.println("Facture d'un montant de : " + calculateTotalWithTax() + " €");
    }

    // Responsabilité 3 : Persistance en base de données
    public void saveToDatabase() {
        System.out.println("Sauvegarde de la facture en base SQL...");
    }
}
```

#### ✅ Solution (Application du SRP)
On découpe la classe en trois composants spécialisés et hautement cohésifs.

```java
// 1. Modèle Métier uniquement
public class Invoice {
    private double amount;

    public Invoice(double amount) {
        this.amount = amount;
    }

    public double calculateTotalWithTax() {
        return this.amount * 1.20;
    }
}

// 2. Responsabilité de présentation
public class InvoicePrinter {
    public void print(Invoice invoice) {
        System.out.println("Facture d'un montant de : " + invoice.calculateTotalWithTax() + " €");
    }
}

// 3. Responsabilité de persistance
public class InvoiceRepository {
    public void save(Invoice invoice) {
        System.out.println("Sauvegarde de la facture en base SQL...");
    }
}
```

---

### O — Open/Closed Principle (OCP)
> *"Les entités logicielles doivent être ouvertes à l'extension, mais fermées à la modification."*

Il doit être possible d'ajouter de nouvelles fonctionnalités sans modifier le code existant déjà testé et validé.

#### ❌ Problème (Violation de l'OCP)
Si l'on souhaite ajouter une nouvelle forme (ex: `Triangle`), il faut impérativement **modifier** la méthode `calculateArea()` de la classe `AreaCalculator` en y ajoutant un nouveau bloc `else if`.

```java
// VIOLATION DE L'OCP
class Circle { public double radius; }
class Rectangle { public double width, height; }

public class AreaCalculator {
    public double calculateArea(Object shape) {
        if (shape instanceof Circle) {
            Circle c = (Circle) shape;
            return Math.PI * c.radius * c.radius;
        } else if (shape instanceof Rectangle) {
            Rectangle r = (Rectangle) shape;
            return r.width * r.height;
        }
        // Ajouter une forme oblige à MODIFIER ce code !
        throw new IllegalArgumentException("Forme inconnue");
    }
}
```

#### ✅ Solution (Application de l'OCP)
On utilise l'abstraction et le polymorphisme. Pour ajouter une forme `Triangle`, il suffit de créer une nouvelle classe sans toucher au calculateur.

```java
// Abstraction commune
public interface Shape {
    double calculateArea();
}

public class Circle implements Shape {
    private double radius;

    public Circle(double radius) { this.radius = radius; }

    @Override
    public double calculateArea() {
        return Math.PI * radius * radius;
    }
}

public class Rectangle implements Shape {
    private double width, height;

    public Rectangle(double width, double height) {
        this.width = width;
        this.height = height;
    }

    @Override
    public double calculateArea() {
        return width * height;
    }
}

// Fermé à la modification : cette classe ne changera jamais lors de l'ajout de nouvelles formes
public class AreaCalculator {
    public double calculateTotalArea(List<Shape> shapes) {
        double total = 0;
        for (Shape shape : shapes) {
            total += shape.calculateArea();
        }
        return total;
    }
}
```

---

### L — Liskov Substitution Principle (LSP)
> *"Les objets d'un programme doivent pouvoir être remplacés par des instances de leurs sous-types sans altérer le fonctionnement du programme."*

Une sous-classe doit respecter le contrat de sa classe mère sans casser les attentes des clients.

#### ❌ Problème (Violation du LSP)
En géométrie, un carré est un rectangle. Mais en POO, forcer cet héritage pose problème : modifier la largeur du carré modifie aussi sa hauteur, ce qui viole le contrat du `Rectangle`.

```java
// VIOLATION DU LSP
public class Rectangle {
    protected int width;
    protected int height;

    public void setWidth(int width) { this.width = width; }
    public void setHeight(int height) { this.height = height; }
    public int getArea() { return width * height; }
}

public class Square extends Rectangle {
    @Override
    public void setWidth(int width) {
        this.width = width;
        this.height = width; // Altère la hauteur de manière inattendue
    }

    @Override
    public void setHeight(int height) {
        this.width = height;
        this.height = height; // Altère la largeur de manière inattendue
    }
}

// Code client posant problème
public class TestLSP {
    public static void verifyArea(Rectangle r) {
        r.setWidth(5);
        r.setHeight(4);
        // Pour un Rectangle, l'aire devrait être 20.
        // Si 'r' est un Square, l'aire sera de 16 ! Le contrat du Rectangle est rompu.
        assert r.getArea() == 20 : "Erreur : Aire incorrecte !";
    }
}
```

#### ✅ Solution (Application du LSP)
Éliminer la relation d'héritage inappropriée et faire implémenter une interface commune aux deux figures.

```java
public interface Quadrilateral {
    int getArea();
}

public class Rectangle implements Quadrilateral {
    private int width, height;

    public Rectangle(int width, int height) {
        this.width = width;
        this.height = height;
    }

    @Override
    public int getArea() { return width * height; }
}

public class Square implements Quadrilateral {
    private int side;

    public Square(int side) {
        this.side = side;
    }

    @Override
    public int getArea() { return side * side; }
}
```

---

### I — Interface Segregation Principle (ISP)
> *"Aucun client ne devrait être forcé de dépendre de méthodes qu'il n'utilise pas."*

Il vaut mieux créer plusieurs petites interfaces spécifiques plutôt qu'une seule interface monolithique "fourre-tout".

#### ❌ Problème (Violation de l'ISP)
L'interface `MultiFunctionDevice` force une imprimante basique à implémenter le fax et le scanner, déclenchant des exceptions d'opérations non supportées.

```java
// VIOLATION DE L'ISP : Interface trop grosse ("Fat Interface")
public interface MultiFunctionDevice {
    void print();
    void scan();
    void fax();
}

public class OldPrinter implements MultiFunctionDevice {
    @Override
    public void print() {
        System.out.println("Impression du document...");
    }

    @Override
    public void scan() {
        // Forcée d'implémenter une méthode inutile
        throw new UnsupportedOperationException("Cette imprimante ne peut pas scanner !");
    }

    @Override
    public void fax() {
        // Forcée d'implémenter une méthode inutile
        throw new UnsupportedOperationException("Cette imprimante ne peut pas faxer !");
    }
}
```

#### ✅ Solution (Application de l'ISP)
Découper la grosse interface en interfaces modulaires et ciblées.

```java
public interface Printer {
    void print();
}

public interface Scanner {
    void scan();
}

public interface Fax {
    void fax();
}

// Imprimante simple
public class OldPrinter implements Printer {
    @Override
    public void print() {
        System.out.println("Impression simple du document...");
    }
}

// Imprimante multifonction moderne
public class ModernCopier implements Printer, Scanner, Fax {
    @Override public void print() { System.out.println("Impression HD..."); }
    @Override public void scan() { System.out.println("Numérisation PDF..."); }
    @Override public void fax() { System.out.println("Envoi du Fax..."); }
}
```

---

### D — Dependency Inversion Principle (DIP)
> *"Les modules de haut niveau ne doivent pas dépendre des modules de bas niveau. Les deux doivent dépendre d'abstractions."*

Le code métier principal ne doit pas instancier directement ses dépendances techniques via l'opérateur `new`. Les dépendances doivent être injectées sous forme d'interfaces.

#### ❌ Problème (Violation du DIP)
La classe de haut niveau `CustomerService` dépend directement d'une implémentation concrète de bas niveau `MySQLDatabase`. Il est impossible de remplacer MySQL par PostgreSQL ou un Mock de test sans modifier le code de `CustomerService`.

```java
// Module de bas niveau
class MySQLDatabase {
    public void save(String data) {
        System.out.println("Enregistrement dans MySQL : " + data);
    }
}

// VIOLATION DU DIP : Le haut niveau dépend d'une classe concrète de bas niveau
public class CustomerService {
    private MySQLDatabase database; // Couplage fort

    public CustomerService() {
        this.database = new MySQLDatabase(); // Instanciation directe
    }

    public void registerCustomer(String name) {
        database.save(name);
    }
}
```

#### ✅ Solution (Application du DIP)
Créer une interface abstraite `Database` et injecter l'implémentation désirée par le constructeur (*Dependency Injection*).

```java
// Abstraction
public interface Database {
    void save(String data);
}

// Implémentation concrète 1
public class MySQLDatabase implements Database {
    @Override
    public void save(String data) {
        System.out.println("Enregistrement dans MySQL : " + data);
    }
}

// Implémentation concrète 2 (Ajoutée facilement pour le cloud ou les tests)
public class PostgreSQLDatabase implements Database {
    @Override
    public void save(String data) {
        System.out.println("Enregistrement dans PostgreSQL : " + data);
    }
}

// Module de haut niveau découplé
public class CustomerService {
    private Database database; // Dépend d'une abstraction

    // Injection de dépendance via le constructeur
    public CustomerService(Database database) {
        this.database = database;
    }

    public void registerCustomer(String name) {
        database.save(name);
    }
}
```

---

## Tableau de Synthèse Récapitulatif

| Principe | Acronyme | Règle d'or | Bénéfice principal |
| :--- | :---: | :--- | :--- |
| **Single Responsibility** | **S** | Une seule responsabilité par classe. | Code modulaire et lisible. |
| **Open/Closed** | **O** | Étendre par sous-classsement ou interfaces sans modifier le code existant. | Évite d'introduire des régressions. |
| **Liskov Substitution** | **L** | Une sous-classe doit pouvoir remplacer sa classe parent en toute sécurité. | Polymorphisme fiable et robuste. |
| **Interface Segregation** | **I** | Privilégier plusieurs petites interfaces ciblées. | Évite d'obliger des classes à implémenter du code inutile. |
| **Dependency Inversion** | **D** | Dépendre des abstractions (interfaces), pas des implémentations. | Tests unitaires faciles et interchangement de composants. |
