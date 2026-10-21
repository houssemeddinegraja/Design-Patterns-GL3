# Abstract Factory

---

## 1. L'Intention

S'assurer que l'on crée des familles d'objets qui vont obligatoirement ensemble (compatibles entre eux), sans que le code principal n'ait à connaître leurs classes exactes.

---

## 2. Le Problème

Imaginez que vous développez une application desktop qui doit fonctionner sur Windows et sur macOS (ou avec un Thème Sombre et un Thème Clair).
Votre interface a besoin de plusieurs composants : des Boutons et des Cases à cocher (Checkboxes).

* **Le risque d'incohérence :** Si le code crée un bouton Windows (`new WinButton()`) et, par erreur, une case à cocher Mac (`new MacCheckbox()`), l'application devient un désastre visuel et fonctionnel.
* **Le risque de couplage :** Si votre code est truffé de `if (os == "Windows") new WinButton() else new MacButton()`, chaque fois que vous ajouterez un composant ou un nouvel OS (ex: Linux), vous devrez repasser sur tout le projet pour modifier ces conditions.

---

## 3. La Solution

Le patron Abstract Factory résout cela en 3 étapes :

1. **Définir des interfaces pour chaque type de produit :**
   * Une interface `Button` (que `WinButton` et `MacButton` implémentent).
   * Une interface `Checkbox` (que `WinCheckbox` et `MacCheckbox` implémentent).
2. **Créer une interface d'Usine globale (Abstract Factory) :**
   * Une interface `UIFactory` qui déclare les méthodes : `createButton()` et `createCheckbox()`.
3. **Créer des Usines concrètes par famille :**
   * `WinFactory` : sa méthode `createButton()` renvoie toujours un `WinButton`, et `createCheckbox()` renvoie un `WinCheckbox`.
   * `MacFactory` : sa méthode `createButton()` renvoie toujours un `MacButton`, et `createCheckbox()` renvoie un `MacCheckbox`.

**Résultat pour le code principal :** Au démarrage de l'application, on détecte l'OS une seule fois et on instancie la bonne usine (ex: `UIFactory factory = new WinFactory()`). Ensuite, dans tout le reste du programme, on demande simplement à l'usine : `factory.createButton()`. Il est impossible de mélanger un composant Windows et un composant Mac.

---

## 4. Code complet (Java, dans l'ordre)


**Étape 1 : les interfaces produit.** Le reste du programme ne parle qu'à elles.

```java
interface Button {
    void render();
}

interface Checkbox {
    void render();
}
```

**Étape 2 : les produits concrets.** Deux familles (Windows et Mac), chacune implémente **toutes** les interfaces.

```java
class WinButton implements Button {
    public void render() { System.out.println("Bouton Windows dessiné"); }
}

class WinCheckbox implements Checkbox {
    public void render() { System.out.println("Case à cocher Windows dessinée"); }
}

class MacButton implements Button {
    public void render() { System.out.println("Bouton macOS dessiné"); }
}

class MacCheckbox implements Checkbox {
    public void render() { System.out.println("Case à cocher macOS dessinée"); }
}
```

**Étape 3 : l'interface d'usine globale (Abstract Factory).** Une méthode de création par type de produit. Les types de retour sont les **interfaces**, jamais `WinButton` ou `MacCheckbox`.

```java
interface UIFactory {
    Button createButton();
    Checkbox createCheckbox();
}
```

**Étape 4 : les usines concrètes, une par famille.** Chacune ne fabrique que des produits de sa propre famille.

```java
class WinFactory implements UIFactory {
    @Override
    public Button createButton() { return new WinButton(); }

    @Override
    public Checkbox createCheckbox() { return new WinCheckbox(); }
}

class MacFactory implements UIFactory {
    @Override
    public Button createButton() { return new MacButton(); }

    @Override
    public Checkbox createCheckbox() { return new MacCheckbox(); }
}
```

**Étape 5 : le code principal (le client).** `Application` reçoit une usine et ne nomme jamais `Win` ni `Mac`. La décision de famille est prise **une seule fois**, dans `main`.

```java
class Application {
    private final Button button;
    private final Checkbox checkbox;

    Application(UIFactory factory) {
        this.button = factory.createButton();
        this.checkbox = factory.createCheckbox();
    }

    void paint() {
        button.render();
        checkbox.render();
    }
}

public class Main {
    public static void main(String[] args) {
        String os = System.getProperty("os.name").toLowerCase();

        UIFactory factory;
        if (os.contains("win")) {
            factory = new WinFactory();
        } else if (os.contains("mac")) {
            factory = new MacFactory();
        } else {
            throw new IllegalStateException("OS non supporté : " + os);
        }

        new Application(factory).paint();
    }
}
```

### Suivre l'exécution (sur macOS)

1. `main` détecte l'OS **une seule fois** et crée une `MacFactory`.
2. `Application` reçoit une `UIFactory` : elle ne voit que l'interface, pas la classe concrète.
3. `factory.createButton()` renvoie un `MacButton`, et `factory.createCheckbox()` renvoie un `MacCheckbox`. Les deux viennent de la même usine, donc de la même famille.
4. `paint()` affiche « Bouton macOS dessiné » puis « Case à cocher macOS dessinée ».

### Ajouter Linux

Il faut ajouter trois classes (`LinuxButton`, `LinuxCheckbox`, `LinuxFactory`) et une branche dans `main`. `Application`, `UIFactory`, `Button`, `Checkbox` et toutes les classes Windows et Mac restent **inchangés**.

---

## 5. Applicabilité (quand l'utiliser)

1. **Le code doit travailler avec plusieurs familles de produits liés, sans dépendre de leurs classes concrètes.** Ces classes peuvent être inconnues à l'avance, ou on veut pouvoir ajouter des familles plus tard (un nouvel OS, un nouveau thème).
2. **Une classe contient plusieurs méthodes de fabrique qui brouillent sa responsabilité principale.** Si une classe fabrique plusieurs types de produits en plus de faire son vrai travail, on peut extraire ces méthodes dans une usine à part, voire une Abstract Factory complète.

**Situations réelles :**
- Une interface graphique multiplateforme ou avec thèmes (clair, sombre) : boutons, cases à cocher et menus du même style.
- Un accès à plusieurs bases de données (MySQL, PostgreSQL) : la connexion et les requêtes doivent venir du même pilote (cas typique).
- Un déploiement multi-cloud (AWS, Google Cloud, Azure) : stockage, file de messages et base de données du même fournisseur (cas typique).

**Quand ne pas l'utiliser :** s'il n'y a qu'un seul type de produit, Factory Method suffit. S'il n'y a qu'une seule famille et aucune autre prévue, le patron ajoute des classes pour rien.

---

## 6. Avantages et inconvénients

**Avantages**
- **Compatibilité garantie :** les produits qui sortent d'une même usine vont forcément ensemble. Il n'y a plus de `WinButton` avec un `MacCheckbox`.
- **Couplage faible :** le code client ne dépend ni des produits concrets ni des usines concrètes, seulement des interfaces.
- **Principe de responsabilité unique (SRP) :** le code de création des produits est regroupé en un seul endroit.
- **Principe ouvert/fermé (OCP) :** on introduit une nouvelle famille (Linux) sans modifier le code client existant.

**Inconvénients**
- **Beaucoup de classes et d'interfaces :** chaque famille ajoute une usine plus un produit par type, donc le code peut devenir plus compliqué que nécessaire.
- **Ajouter un nouveau type de produit est coûteux :** si on ajoute un `Menu`, il faut modifier `UIFactory` **et chacune** des usines concrètes (`WinFactory`, `MacFactory`...). Le patron est facile à étendre par **famille**, mais rigide par **type de produit**.

---

## 7. Résumé rapide de la différence : Factory Method vs Abstract Factory

* **Factory Method :** Se concentre sur la création d'UN seul produit à la fois (ex: fabriquer un type de `Transport` : camion ou bateau).
* **Abstract Factory :** Se concentre sur la création d'une FAMILLE d'objets interdépendants (ex: fabriquer à la fois le `Button` + la `Checkbox` + le `Menu` du même thème).
