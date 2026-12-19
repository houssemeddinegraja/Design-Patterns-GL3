# Patron de conception : Visitor (Visiteur)

*Alias : Double Dispatch (Double aiguillage)*

Le patron de conception **Visitor** est un patron **comportemental** qui permet de séparer les algorithmes (opérations) des objets sur lesquels ils opèrent. Il permet d'ajouter de nouvelles opérations à une hiérarchie de classes existante **sans modifier ces classes**.

### 1. L'Intention

Représenter une opération à effectuer sur les éléments d'une structure d'objets. **Visitor** vous permet de définir une nouvelle opération sans changer les classes des éléments sur lesquels elle opère.

### 2. Le Problème

Imaginons une application de cartographie représentant une ville sous forme d'un graphe composé de nœuds différents : **Bâtiments résidentiels (`ResidentialBuilding`)**, **Banques (`Bank`)** et **Usines (`Factory`)**.

Votre équipe vous demande soudainement d'ajouter une fonctionnalité d'**export XML** pour chaque type de nœud.

**Conséquences d'une approche naïve (ajouter `exportXML()` dans chaque classe) :**
* **Violation du Principe Ouvert/Fermé (OCP) :** Vous devez ouvrir et modifier toutes les classes de nœuds déjà testées et stables en production.
* **Violation du Principe de Responsabilité Unique (SRP) :** Des classes métier comme `Bank` finissent par contenir de la logique d'export XML, d'export JSON, de calcul d'assurance, de génération de rapports PDF, etc.

### 3. La Solution

Déplacer le nouveau comportement dans une classe séparée appelée **Visiteur (`Visitor`)** en utilisant la technique du **Double Dispatch (Double aiguillage)** :

1. Chaque classe d'élément (`Bank`, `Factory`, etc.) accepte un visiteur via une unique méthode **`accept(Visitor v)`**.
2. À l'intérieur de `accept(Visitor v)`, l'élément appelle la méthode correspondante du visiteur en se passant lui-même en paramètre : `v.visitBank(this)`.
3. C'est ainsi que le **double aiguillage** fonctionne : la méthode exécutée dépend à la fois du type concret de l'**Élément** (`Bank`) et du type concret du **Visiteur** (`XmlExportVisitor`).

> **Analogie :**
>
> Un **agent d'assurance** qui fait du porte-à-porte dans un quartier : Il visite différents types de bâtiments (maisons, banques, usines). Il adapte son offre selon le type de bâtiment qu'il visite (assurance vol pour une banque, assurance incendie pour une usine, assurance médicale pour une maison), sans jamais modifier l'architecture des bâtiments eux-mêmes.

### 4. La Structure (Les Rôles)

* **Visitor (Interface) :** Déclare un ensemble de méthodes de visite (`visitElementA`, `visitElementB`, ...), une pour chaque classe d'élément concret de la structure.
* **BaseVisitor (Classe abstraite) :** Factorise les comportements par défaut ou utilitaires communs à plusieurs visiteurs concrets.
* **ConcreteVisitors (Visiteurs concrets) :** Implémentent plusieurs versions de la même opération (ex : `XmlExportVisitor`, `InsuranceVisitor`), adaptées à chaque classe d'élément concret.
* **Element (Interface) :** Déclare la méthode **`accept(Visitor)`** qui permet d'accepter n'importe quel visiteur.
* **BaseElement (Classe abstraite) :** Factorise les attributs communs des éléments de la structure (ex : nom, adresse, coordonnées).
* **ConcreteElements (Éléments concrets) :** Implémentent `accept(Visitor v)` en redirigeant l'appel vers la méthode spécifique du visiteur (`v.visitConcreteElementX(this)`).

### 5. Exemple de Code Java (Export XML d'une Carte Urbaine)

```java
import java.util.List;

// ===================================================
// 1. INTERFACE VISITOR (Contrat des opérations)
// ===================================================
// Déclare une méthode de visite spécifique pour chaque type d'élément concret.
interface BuildingVisitor {
    void visitBank(Bank bank);
    void visitFactory(Factory factory);
}

// ===================================================
// 2. CLASSE ABSTRAITE BASEVISITOR (Logique commune)
// ===================================================
// Factorise des utilitaires partagés (ex: formatage ou journalisation).
abstract class BaseBuildingVisitor implements BuildingVisitor {
    protected void logVisit(String buildingName) {
        System.out.println("  [Log Visiteur] Inspection de : " + buildingName);
    }
}

// ===================================================
// 3. INTERFACE ELEMENT (Contrat des objets visitables)
// ===================================================
interface BuildingElement {
    void accept(BuildingVisitor visitor);
}

// ===================================================
// 4. CLASSE ABSTRAITE BASEELEMENT (Attributs communs)
// ===================================================
abstract class BaseBuilding implements BuildingElement {
    protected final String name;

    public BaseBuilding(String name) {
        this.name = name;
    }

    public String getName() {
        return name;
    }
}

// ===================================================
// 5. CONCRETE ELEMENTS (Redirigent via Double Dispatch)
// ===================================================
class Bank extends BaseBuilding {
    private final int vaultCount;

    public Bank(String name, int vaultCount) {
        super(name);
        this.vaultCount = vaultCount;
    }

    public int getVaultCount() { return vaultCount; }

    @Override
    public void accept(BuildingVisitor visitor) {
        // Double dispatch : appelle explicitement la méthode dédiée à Bank
        visitor.visitBank(this);
    }
}

class Factory extends BaseBuilding {
    private final int machineCount;

    public Factory(String name, int machineCount) {
        super(name);
        this.machineCount = machineCount;
    }

    public int getMachineCount() { return machineCount; }

    @Override
    public void accept(BuildingVisitor visitor) {
        // Double dispatch : appelle explicitement la méthode dédiée à Factory
        visitor.visitFactory(this);
    }
}

// ===================================================
// 6. CONCRETE VISITORS (Nouvelles opérations isolées)
// ===================================================
class XmlExportVisitor extends BaseBuildingVisitor {
    @Override
    public void visitBank(Bank bank) {
        logVisit(bank.getName());
        System.out.println("    <bank name=\"" + bank.getName() + "\" vaults=\"" + bank.getVaultCount() + "\" />");
    }

    @Override
    public void visitFactory(Factory factory) {
        logVisit(factory.getName());
        System.out.println("    <factory name=\"" + factory.getName() + "\" machines=\"" + factory.getMachineCount() + "\" />");
    }
}

class InsuranceOfferVisitor extends BaseBuildingVisitor {
    @Override
    public void visitBank(Bank bank) {
        System.out.println("  [Assurance] Offre vol & braquage pour la banque " + bank.getName());
    }

    @Override
    public void visitFactory(Factory factory) {
        System.out.println("  [Assurance] Offre incendie & machines pour l'usine " + factory.getName());
    }
}

// ===================================================
// 7. CLIENT
// ===================================================
public class MainVisitor {
    public static void main(String[] args) {
        List<BuildingElement> city = List.of(
            new Bank("BIAT Centre", 4),
            new Factory("Usine Textile Sfax", 25)
        );

        System.out.println("--- Exécution du Visiteur d'Export XML ---");
        BuildingVisitor xmlVisitor = new XmlExportVisitor();
        for (BuildingElement b : city) {
            b.accept(xmlVisitor);
        }

        System.out.println("\n--- Exécution du Visiteur d'Assurance ---");
        BuildingVisitor insuranceVisitor = new InsuranceOfferVisitor();
        for (BuildingElement b : city) {
            b.accept(insuranceVisitor);
        }
    }
}
```

### 6. Mots Déclencheurs pour les QCM

Repérez ces indices dans les énoncés d'examen :

* *« Ajouter de nouvelles opérations à une hiérarchie de classes existante sans les modifier »*
* *« Séparer les algorithmes de la structure d'objets sur laquelle ils opèrent »*
* *« Double Dispatch (double aiguillage) via les méthodes `accept(Visitor)` et `visitX(X)` »*
* *« Parcours d'une structure complexe (ex : arbre syntaxique abstrait AST, formes géométriques, panier d'articles) pour y appliquer différents traitements (export, calcul, validation) »*

### 7. Résumé des Avantages et Inconvénients

**Avantages**

* **Principe Ouvert/Fermé (OCP) :** Très facile d'ajouter de nouvelles opérations (nouveaux visiteurs) sans modifier les classes des éléments.
* **Principe de Responsabilité Unique (SRP) :** Regroupe les opérations liées à un même thème (ex : tout l'export XML) dans une seule classe visiteur.

**Inconvénients**

* **Difficile d'ajouter un nouvel Élément :** Si la hiérarchie d'éléments change souvent, il faut ajouter une méthode `visitNouvelElement()` dans l'interface `Visitor` et dans **tous** les visiteurs concrets existants.
* **Accès restreint :** Les visiteurs peuvent manquer d'accès aux attributs privés des éléments qu'ils visitent.
