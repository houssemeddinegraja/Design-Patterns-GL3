# Cas d'utilisation réels du Design Pattern : Composite

Ce document présente 3 cas d'utilisation réels du patron **Composite** (ou *Objet Récursif*) dans le développement logiciel.

## Cas 1 : Arborescence de Fichiers et Dossiers (File System Hierarchy)

### 1. Situation / Contexte
Dans un système d'exploitation ou un gestionnaire de fichiers (comme l'Explorateur Windows ou le Finder macOS), les éléments sont organisés sous forme d'arbre. Un dossier contient des fichiers individuels ainsi que d'autres sous-dossiers.

### 2. Le Problème
Lorsqu'on calcule la taille d'un répertoire ou qu'on affiche son arborescence, devoir faire la distinction manuelle entre un fichier simple et un dossier (`if item instanceof Folder`) oblige à écrire des boucles complexes et imbriquées. Cela rend le code rigide et difficile à maintenir.

### 3. La Solution
Le patron Composite définit une interface commune `FileSystemItem`. Un fichier simple (`File`) est une **feuille** qui retourne sa propre taille. Un dossier (`Folder`) est un **composite** qui contient une liste de `FileSystemItem` et calcule sa taille totale en interrogeant récursivement tous ses enfants.

### 4. Code d'illustration (Java)

```java
import java.util.ArrayList;
import java.util.List;

// 1. Interface Composant commune
interface FileSystemItem {
    int getSize();
    void print(String indent);
}

// 2. Feuille (Leaf) : Fichier simple
class File implements FileSystemItem {
    private String name;
    private int size; // en Ko

    public File(String name, int size) {
        this.name = name;
        this.size = size;
    }

    @Override
    public int getSize() {
        return this.size;
    }

    @Override
    public void print(String indent) {
        System.out.println(indent + "- Fichier : " + name + " (" + size + " Ko)");
    }
}

// 3. Composite : Dossier pouvant contenir des fichiers et d'autres dossiers
class Folder implements FileSystemItem {
    private String name;
    private List<FileSystemItem> children = new ArrayList<>();

    public Folder(String name) {
        this.name = name;
    }

    public void add(FileSystemItem item) {
        children.add(item);
    }

    public void remove(FileSystemItem item) {
        children.remove(item);
    }

    @Override
    public int getSize() {
        int totalSize = 0;
        // Calcul récursif de la taille totale
        for (FileSystemItem item : children) {
            totalSize += item.getSize();
        }
        return totalSize;
    }

    @Override
    public void print(String indent) {
        System.out.println(indent + "+ Dossier : " + name);
        for (FileSystemItem item : children) {
            item.print(indent + "  ");
        }
    }
}

// 4. Code Client
public class MainFileSystem {
    public static void main(String[] args) {
        // Fichiers individuels
        FileSystemItem doc1 = new File("CV.pdf", 500);
        FileSystemItem doc2 = new File("LettreMotivation.pdf", 300);
        FileSystemItem photo1 = new File("Vacances.png", 2048);

        // Sous-dossier "Documents"
        Folder docsFolder = new Folder("Mes Documents");
        docsFolder.add(doc1);
        docsFolder.add(doc2);

        // Dossier racine "Home"
        Folder homeFolder = new Folder("Home");
        homeFolder.add(docsFolder);
        homeFolder.add(photo1);

        // Le client traite les éléments de manière transparente
        homeFolder.print("");
        System.out.println("Taille totale du dossier racine : " + homeFolder.getSize() + " Ko");
    }
}
```

---

## Cas 2 : Calcul du Prix d'un Panier E-commerce (Produits et Coffrets Cadeaux)

### 1. Situation / Contexte
Sur un site d'e-commerce, un client peut acheter des produits individuels (un livre, un téléphone) ou des coffrets cadeaux/packs promotionnels qui regroupent plusieurs produits ou même d'autres petits coffrets.

### 2. Le Problème
Si le panier traite différemment un article simple d'un coffret, chaque calcul de prix ou de frais de livraison nécessitera de vérifier le type précis de chaque élément dans le panier. L'ajout d'un nouveau type de bundle ou de pack obligerait à modifier le module de paiement.

### 3. La Solution
Traiter tous les articles du panier via une interface commune `OrderItem`. Un produit individuel renvoie directement son prix, tandis qu'un coffret cadeau (`GiftBox`) calcule son prix total en additionnant les prix de tous les articles qu'il contient, de façon transparente pour le panier.

### 4. Code d'illustration (Java)

```java
import java.util.ArrayList;
import java.util.List;

// 1. Interface Composant commune
interface OrderItem {
    double getPrice();
}

// 2. Feuille (Leaf) : Produit individuel
class Product implements OrderItem {
    private String name;
    private double price;

    public Product(String name, double price) {
        this.name = name;
        this.price = price;
    }

    @Override
    public double getPrice() {
        return this.price;
    }
}

// 3. Composite : Coffret / Boîte contenant d'autres éléments
class GiftBox implements OrderItem {
    private String boxName;
    private double packagingFee;
    private List<OrderItem> items = new ArrayList<>();

    public GiftBox(String boxName, double packagingFee) {
        this.boxName = boxName;
        this.packagingFee = packagingFee;
    }

    public void addItem(OrderItem item) {
        items.add(item);
    }

    @Override
    public double getPrice() {
        double total = packagingFee;
        // Délégation récursive du calcul du prix
        for (OrderItem item : items) {
            total += item.getPrice();
        }
        return total;
    }
}

// 4. Code Client
public class MainCart {
    public static void main(String[] args) {
        // Produits individuels
        OrderItem livre = new Product("Livre Java", 29.99);
        OrderItem stylo = new Product("Stylo Plume", 12.50);
        OrderItem carnet = new Product("Carnet de notes", 8.00);

        // Un coffret papeterie contenant le stylo et le carnet
        GiftBox coffretPapeterie = new GiftBox("Coffret Écriture", 3.00);
        coffretPapeterie.addItem(stylo);
        coffretPapeterie.addItem(carnet);

        // Un grand coffret de luxe regroupant le livre + le coffret papeterie
        GiftBox grandCoffret = new GiftBox("Pack Luxe Rentrée", 5.00);
        grandCoffret.addItem(livre);
        grandCoffret.addItem(coffretPapeterie);

        // Calcul transparent du prix total
        System.out.println("Prix du coffret papeterie : " + coffretPapeterie.getPrice() + " €");
        System.out.println("Prix total du Grand Pack Luxe : " + grandCoffret.getPrice() + " €");
    }
}
```

---

## Cas 3 : Structure Organisationnelle RH (Entreprise, Départements et Employés)

### 1. Situation / Contexte
Dans un logiciel ERP ou RH d'entreprise, la structure organisationnelle est représentée sous forme d'arbre : la direction générale contient des départements (R&D, Marketing), qui eux-mêmes contiennent des équipes ou des filiales, jusqu'aux employés individuels.

### 2. Le Problème
L'application doit exécuter des opérations globales sur n'importe quel niveau de la hiérarchie. Par exemple, calculer le budget salarial total d'une équipe, d'un département ou de toute l'entreprise, ou envoyer une notification urgente à une division entière. Sans le patron Composite, le système devrait maintenir des listes séparées pour les employés et les départements, avec des vérifications manuelles à chaque niveau.

### 3. La Solution (sans code)
Toutes les entités de l'organisation implémentent une interface `OrganizationalUnit` déclarant des méthodes comme `getSalaryBudget()` ou `sendNotification()`.

- **Feuille (`Employee`) :** Renvoie son propre salaire ou reçoit le message.
- **Composite (`Department` / `Team`) :** Contient une liste d'unités organisationnelles (employés ou sous-départements). Son budget salarial est la somme du budget de tous ses membres, et les notifications sont propagées récursivement.

Le système peut ainsi exécuter des opérations de gestion aussi bien sur un développeur individuel que sur l'ensemble de la filiale internationale de l'entreprise.