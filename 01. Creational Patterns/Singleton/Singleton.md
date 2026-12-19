# Singleton
### *Est-ce qu’il y a, par nature, exactement un seul objet de ce type dans tout le programme, que tout le monde doit partager ?*
---
## 1. Intention

S'assurer qu'une classe n'a **qu'une seule instance**, et fournir à tout le programme **un seul point d'accès** à cette instance.

**Vocabulaire**
- **Classe** : un modèle (un gabarit).
- **Instance** : un objet créé à partir de ce modèle.
- **Constructeur** : la fonction spéciale qui s'exécute à l'appel de `new`, pour initialiser un nouvel objet.

---

## 2. Le problème (deux problèmes à la fois)

1. **Une seule instance.** Certaines choses ne doivent exister qu'une fois, comme une connexion à une base de données ou un fichier partagé par tout le programme. Mais un constructeur normal renvoie *toujours* un nouvel objet, donc `new` seul ne permet pas d'obtenir ce comportement.
```java
class Database {
    // Constructeur normal et public : n'importe qui peut écrire `new Database()`
    public Database() {
        System.out.println("Connexion à la base de données...");
    }
    public void query(String sql) {
        System.out.println("Exécution : " + sql);
    }
}
class Probleme1 {
    public static void main(String[] args) {
        // Partie "login" du programme
        Database a = new Database();   // affiche "Connexion..."
        // Partie "recherche" du programme
        Database b = new Database();   // affiche "Connexion..." encore une fois
        // Deux connexions différentes vers la même base : gaspillage et conflits possibles
        System.out.println(a == b);    // false : deux objets distincts
    }
}
```
`new` crée toujours un nouvel objet. Rien dans le code n’empêche chaque partie du programme d’ouvrir sa propre connexion.

2. **Accessible de partout.** Chaque partie du programme doit pouvoir obtenir cet unique objet. Une variable globale ferait l'affaire, mais n'importe quel code pourrait l'écraser et casser l'application. On veut un accès de type global, *mais protégé*.

```java
class AppGlobals {
    // "Variable globale" : créée une fois, accessible de partout
    public static Database db = new Database();
}
class PartieA {
    static void travailler() {
        AppGlobals.db.query("SELECT * FROM users");   // fonctionne
    }
}
class PartieB {
    static void bug() {
        // Un code fautif (ou malveillant) peut écraser la variable globale !
        AppGlobals.db = null;
    }
}
class Probleme2 {
    public static void main(String[] args) {
        PartieA.travailler();   // OK
        PartieB.bug();          // écrase db
        PartieA.travailler();   // NullPointerException : l'application plante
        // Et rien n'empêche non plus ceci : le problème 1 est toujours là
        Database autre = new Database();   // une deuxième instance malgré la variable globale
    }
}
```
La variable globale donne bien un accès de partout, mais elle a deux défauts :

* **Elle n’est pas protégée** : n’importe quel code peut la remplacer (db = null).
* **Elle n’empêche pas new Database()** : on peut toujours créer d’autres instances.

---

## 3. La solution (étapes dans l'ordre)

1. **Ajouter un emplacement de stockage** : un attribut statique privé qui démarre vide (`null`) et qui contiendra l'unique instance.
2. **Ajouter une méthode de création statique et publique**, généralement appelée `getInstance()`. Elle appartient à la classe (pas à un objet) et c'est la seule porte d'accès à l'instance.
3. **Initialisation paresseuse (lazy initialization) dans cette méthode** : si l'emplacement est vide, on crée l'objet et on le sauvegarde. Dans tous les cas, on renvoie ce qui se trouve dans l'emplacement.
4. **Rendre le constructeur privé**, pour que seul le code à l'intérieur de la classe puisse écrire `new`. Le code extérieur est bloqué.
5. **Mettre à jour le code client** : remplacer chaque `new Database()` par `Database.getInstance()`.

Deux actions fonctionnent ensemble :
- **Fermer la porte latérale** (constructeur privé).
- **Ouvrir une seule porte officielle** (`getInstance()`).

Si l'une des deux manque, le patron fuit : sans constructeur privé, n'importe qui peut créer une deuxième instance, et sans `getInstance()`, personne ne peut obtenir l'instance.

---

## 4. Structure

Le patron comporte un seul participant : la **classe Singleton**.

- Elle déclare une méthode statique, `getInstance()`, qui renvoie à chaque fois la même instance de sa propre classe.
- Son constructeur est caché du code client. Appeler `getInstance()` est le seul moyen d'obtenir l'objet Singleton.

Un schéma approximatif de la classe (fait par moi, d'après la description de la page, et non le diagramme de la page) :

```
+----------------------------------+
| Singleton                        |
+----------------------------------+
| - instance: Singleton            |   <- l'emplacement de stockage (statique)
+----------------------------------+
| - Singleton()                    |   <- constructeur privé
| + getInstance(): Singleton       |   <- statique, la seule porte d'accès
+----------------------------------+
            ^
            |  le code client appelle Singleton.getInstance()
         Client
```

---

## 5. Applicabilité (quand l'utiliser)

- Quand une classe de votre programme doit avoir **une seule instance disponible pour tous les clients**, par exemple un unique objet de base de données partagé par différentes parties du programme. Le patron désactive tous les moyens de créer des objets de la classe, sauf la méthode de création spéciale, qui soit crée l'objet, soit renvoie celui qui existe déjà.
- Quand vous avez besoin d'un **contrôle plus strict des variables globales**. Contrairement à une simple variable globale, le Singleton garantit qu'il y a exactement une instance, et rien d'autre que la classe Singleton elle-même ne peut remplacer l'instance mise en cache.

**Bon à savoir :** vous pouvez changer cette limite plus tard et autoriser n'importe quel nombre d'instances. Le seul code à modifier est le corps de `getInstance()`.

---

## 6. Code complet (Java)

```java
public class Database {

    // ÉTAPE 1 : l'emplacement de stockage.
    // "static"  = appartient à la classe elle-même, pas à un objet.
    // "private" = le code extérieur ne peut ni le lire ni l'écraser.
    // Il démarre à null (vide) car rien n'a encore été créé.
    private static Database instance = null;

    // ÉTAPE 4 : le constructeur privé.
    // Seul le code À L'INTÉRIEUR de cette classe peut écrire `new Database()`.
    private Database() {
        // Code d'initialisation, par ex. se connecter réellement au serveur de base de données.
        System.out.println("Connexion à la base de données...");
    }

    // ÉTAPES 2 + 3 : l'unique porte publique, avec initialisation paresseuse.
    public static Database getInstance() {
        // Premier appel : l'emplacement est vide, donc on crée l'objet et on le sauvegarde.
        if (instance == null) {
            instance = new Database();   // autorisé : on est à l'intérieur de la classe
        }
        // Chaque appel (premier ou suivant) renvoie ce qui est dans l'emplacement.
        return instance;
    }

    // La "logique métier" : ce que l'objet fait réellement.
    public void query(String sql) {
        System.out.println("Exécution : " + sql);
    }
}

// ÉTAPE 5 : le code client passe toujours par getInstance().
class Application {
    public static void main(String[] args) {
        Database a = Database.getInstance();  // affiche "Connexion..." une seule fois
        Database b = Database.getInstance();  // pas de nouvelle connexion

        // En Java, == sur des objets vérifie "est-ce le même objet ?"
        System.out.println(a == b);           // true : une seule instance

        a.query("SELECT * FROM users");

        // Database c = new Database();       // erreur de compilation : le constructeur est privé
    }
}
```

---

## 7. Points qui m'ont posé problème

- **Pas de copies.** `getInstance()` donne à tout le monde une *référence vers le même objet*. Une modification faite via une référence est visible via toutes les autres.
- **« N'importe qui » signifie n'importe quelle partie du code**, pas des utilisateurs humains. Rien n'est « emprunté » : tous les appelants peuvent utiliser l'objet en même temps. Savoir si c'est sûr dépend de la façon dont la classe est écrite.
- **`getInstance()` n'est pas un getter normal.** Un getter lit une propriété d'un objet qui existe déjà. `getInstance()` sert à obtenir l'objet en premier lieu, donc elle doit être **statique** (appelée sur la classe).
- **Le singleton peut être modifiable (mutable).** Le patron garantit *un seul* objet, pas que cet objet ne peut pas changer. Le protéger contre les modifications est un choix de conception distinct.
- **`==` / `===` sur des objets** demande « est-ce le même objet ? », pas « le contenu est-il identique ? ». `Database.getInstance() == Database.getInstance()` vaut `true`, alors que deux appels à `new` donnent `false`.
- **Initialisation paresseuse (lazy initialization)** : l'objet n'est créé que la première fois que quelqu'un le demande.

---

## 8. Avantages et inconvénients

**Avantages**
- On est sûr que la classe n'a qu'une seule instance.
- On obtient un point d'accès global unique.
- L'objet n'est créé que lorsqu'on le demande pour la première fois.

**Inconvénients**
- Résout deux problèmes à la fois (viole le principe de responsabilité unique, Single Responsibility Principle).
- Peut **masquer une mauvaise conception**, par exemple quand des parties du programme en savent trop les unes sur les autres.
- Demande une attention particulière avec **plusieurs threads**, pour que deux threads ne créent pas chacun une instance.
- **Difficile à tester unitairement**, car le constructeur privé rend compliqué le remplacement par une fausse version (mock).

---

## 9. Patrons liés

- Une **Façade (Facade)** peut souvent être transformée en Singleton, puisqu'un seul objet façade suffit généralement.
- **Abstract Factory, Builder et Prototype** peuvent tous être implémentés comme des Singletons.
