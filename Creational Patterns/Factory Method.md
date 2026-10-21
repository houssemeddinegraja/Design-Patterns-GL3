# Factory Method

## 1. Intention

Définir une **méthode de création d'objets** dans une classe parente, et laisser les **sous-classes décider quelle classe instancier**. Le code qui *utilise* l'objet ne décide plus de sa classe.

**Vocabulaire**
- **Produit** : l'objet créé (`Transport`, `Truck`, `Ship`...).
- **Créateur** (*creator*) : la classe qui contient la méthode de fabrique (`Logistics` et ses enfants).
- **Méthode de fabrique** (*factory method*) : la méthode dont le seul rôle est de créer et de renvoyer un produit.
- **Couplage** : quand une partie du programme dépend directement d'une classe précise, si bien que modifier cette classe oblige à modifier de nombreux endroits.

---

## 2. Le problème

**Scénario :** une application de logistique. La version 1 ne livre que par **camion**, donc le code est construit autour de `Truck`. Plus tard, des compagnies maritimes veulent des **bateaux**, puis des compagnies aériennes veulent des **avions**.

```java
Truck t = new Truck();   // codé en dur : "je ne connais que les camions"
t.deliver();
```

Ajouter `Ship` oblige à modifier chaque endroit qui nomme `Truck`, et chacun de ces endroits a besoin d'un `if/else` pour choisir le transport :

```java
if (type.equals("road")) {
    Truck t = new Truck();
    t.deliver();
} else if (type.equals("sea")) {
    Ship s = new Ship();
    s.deliver();
}
```

Chaque nouveau type de transport oblige à refaire ces modifications dans toute l'application.

**Problème central :** deux responsabilités sont mélangées.
- **Utiliser** un transport (`deliver()`).
- **Choisir et créer** la classe à utiliser (`new Truck()`).

---

## 3. La solution

1. Donner à tous les produits une **interface commune** (`Transport`). Le code qui utilise les transports ne parle qu'à ce type.
2. Déplacer le `new` dans une **méthode de fabrique** d'une classe créatrice.
3. Rendre le créateur **abstrait**, et laisser chaque **sous-classe redéfinir** (*override*) la méthode de fabrique pour renvoyer son propre produit.
4. La logique partagée appelle la méthode de fabrique mais ne nomme jamais de classe concrète.

**Principe de substitution de Liskov (l'idée derrière l'étape 1) :** le code écrit pour le type parent doit continuer à fonctionner correctement quand on lui donne un enfant. `Truck` et `Ship` ne se comportent pas de la même façon (terre contre mer), mais tous deux respectent la promesse « `deliver()` amène la marchandise à destination ».

### Deux familles

```
Produits (ce qui est créé)         Créateurs (qui décide quoi créer)
        Transport  <interface>             Logistics  <classe abstraite>
         /    |    \                          /      |       \
     Truck  Ship  Plane          RoadLogistics SeaLogistics AirLogistics
```

Celui qui décide est un enfant du **créateur** (`Logistics`), et non du produit.

---

## 4. Structure

| Participant | Dans notre exemple | Rôle |
|---|---|---|
| **Produit** (interface) | `Transport` | Interface commune à tout ce que la méthode de fabrique peut créer |
| **Produits concrets** | `Truck`, `Ship`, `Plane` | Différentes implémentations de l'interface |
| **Créateur** (classe abstraite) | `Logistics` | Déclare la méthode de fabrique, contient la logique partagée qui utilise les produits |
| **Créateurs concrets** | `RoadLogistics`, `SeaLogistics`, `AirLogistics` | Redéfinissent la méthode de fabrique pour renvoyer un produit précis |

Remarque : malgré son nom, le rôle principal du créateur n'est **pas** de créer des produits. Il contient la logique métier qui dépend des produits, et la méthode de fabrique permet aux sous-classes de changer le produit utilisé par cette logique.

---

## 5. Code complet (Java, dans l'ordre)

```java
// ÉTAPE 1 : l'interface produit. Le reste du programme ne parle qu'à elle.
interface Transport {
    void deliver();
}

// ÉTAPE 2 : les produits concrets. Chacun implémente l'interface.
class Truck implements Transport {
    public void deliver() { System.out.println("Livraison par la route, dans une caisse"); }
}

class Ship implements Transport {
    public void deliver() { System.out.println("Livraison par la mer, dans un conteneur"); }
}

class Plane implements Transport {
    public void deliver() { System.out.println("Livraison par les airs, dans un colis"); }
}

// ÉTAPE 3 : le créateur. Méthode de fabrique (sans corps) + logique partagée.
abstract class Logistics {

    // La méthode de fabrique. Son type de retour est l'INTERFACE.
    abstract Transport createTransport();

    // Logique partagée : utilise un transport, ne nomme jamais de classe concrète.
    void planDelivery() {
        Transport t = createTransport();  // demande à l'enfant quel transport
        t.deliver();
    }
}

// ÉTAPE 4 : les créateurs concrets. Chacun décide seulement QUEL produit.
class RoadLogistics extends Logistics {
    @Override
    Transport createTransport() { return new Truck(); }
}

class SeaLogistics extends Logistics {
    @Override
    Transport createTransport() { return new Ship(); }
}

class AirLogistics extends Logistics {
    @Override
    Transport createTransport() { return new Plane(); }
}

// ÉTAPE 5 : le client. La décision route / mer / air est prise une seule fois, ici.
public class Main {
    public static void main(String[] args) {
        String config = "sea";   // imaginons que ça vienne d'un fichier de configuration

        Logistics logistics;
        if (config.equals("road")) {
            logistics = new RoadLogistics();
        } else if (config.equals("sea")) {
            logistics = new SeaLogistics();
        } else if (config.equals("plane")) {
            logistics = new AirLogistics();
        } else {
            throw new IllegalArgumentException("Transport inconnu : " + config);
        }

        logistics.planDelivery();   // appel identique pour tous les transports
    }
}
```

`@Override` est facultatif mais recommandé : si on se trompe dans le nom de la méthode, on obtient une erreur de compilation au lieu de créer silencieusement une nouvelle méthode.

### Suivre l'exécution (`config = "sea"`)

1. `logistics.planDelivery()` s'exécute. `SeaLogistics` ne la définit pas, donc Java utilise la version héritée de `Logistics`.
2. À l'intérieur, `createTransport()` s'exécute. L'objet est un `SeaLogistics`, donc **sa** version s'exécute : `return new Ship()`.
3. `t` contient un `Ship`, mais le code ne voit qu'un `Transport`.
4. `t.deliver()` affiche **« Livraison par la mer, dans un conteneur »**.

Le code partagé appelle une méthode définie dans le parent, mais c'est **la version de l'enfant qui s'exécute**.

---

## 6. Applicabilité (quand l'utiliser)

1. **On ne sait pas à l'avance quels types exacts le code devra manipuler.** Dans la version 1, personne ne savait que les bateaux et les avions allaient arriver. Les nouveaux types s'ajoutent sous forme de nouvelles sous-classes, sans modifier du code qui fonctionne déjà.
2. **On veut que les utilisateurs d'une bibliothèque ou d'un framework puissent brancher leurs propres classes.** La bibliothèque donne un corps par défaut à la méthode de fabrique, et les utilisateurs étendent la classe et la redéfinissent.
3. **On veut réutiliser des objets existants** au lieu de les reconstruire à chaque fois (objets coûteux comme une connexion ou un gros fichier). La méthode de fabrique peut mettre en cache ce qu'elle a construit.

### Exemple pour la situation 2 : le `Dialog` d'une bibliothèque

```java
interface Button { void draw(); }

class PlainButton implements Button {
    public void draw() { System.out.println("Dessin d'un bouton simple"); }
}

// Code de la bibliothèque, qu'on ne peut pas modifier
class Dialog {
    Button createButton() { return new PlainButton(); }   // corps par défaut

    void render() {
        Button b = createButton();
        b.draw();
    }
}

// Votre code : étendre la classe de la bibliothèque et redéfinir seulement la méthode de fabrique
class FancyButton implements Button {
    public void draw() { System.out.println("Dessin d'un bouton stylé"); }
}

class FancyDialog extends Dialog {
    @Override
    Button createButton() { return new FancyButton(); }
}

// new Dialog().render();       -> "Dessin d'un bouton simple"
// new FancyDialog().render();  -> "Dessin d'un bouton stylé"
```

### Exemple pour la situation 3 : réutiliser des objets

```java
Button createButton() {
    if (cachedButton == null) {
        cachedButton = new FancyButton();   // construit seulement la première fois
    }
    return cachedButton;                    // tous les appels suivants le réutilisent
}
```

C'est la même astuce de l'emplacement que dans le `getInstance()` du Singleton, mais ce n'est **pas** un Singleton : rien n'empêche un autre code d'appeler directement `new FancyButton()`.

---

## 7. Comment l'implémenter (petites étapes de refactoring)

L'application continue de fonctionner après chaque étape.

1. **Donner une interface unique à tous les produits** (`Truck implements Transport`, etc.).
2. **Ajouter une méthode de fabrique au créateur**, qui renvoie toujours un camion. Elle enveloppe l'ancien `new` :
   ```java
   class Logistics {
       Transport createTransport() { return new Truck(); }
   }
   ```
3. **Remplacer les appels de création** par la méthode de fabrique, et typer la variable avec l'**interface** :
   ```java
   Transport t = createTransport();   // avant : Truck t = new Truck();
   ```
4. **Ajouter une sous-classe créatrice par type de produit** (`RoadLogistics`, `SeaLogistics`). Chacune redéfinit la méthode de fabrique et récupère le `new` correspondant.
5. *(Facultatif)* S'il y a trop de types de produits pour justifier une sous-classe chacun, on peut garder temporairement un paramètre dans la méthode de base (comme `"road"` ou `"sea"`) et laisser les sous-classes le réutiliser.
6. **Nettoyer la méthode de base.** Si chaque sous-classe fournit sa propre version, la rendre **abstraite**. Si elle a un comportement par défaut utile (comme `Dialog`), garder le corps.

---

## 8. Avantages et inconvénients

**Avantages**
- **Couplage faible :** le créateur et les produits concrets ne dépendent pas les uns des autres. `planDelivery()` ne mentionne jamais `Truck`.
- **Principe de responsabilité unique (SRP) :** le code de création est regroupé en un seul endroit au lieu d'être dispersé.
- **Principe ouvert/fermé (OCP) :** on ajoute de nouveaux types de produits sans modifier du code qui fonctionne déjà.

**Inconvénients**
- **Plus de classes.** Chaque nouveau transport en coûte deux : le produit (`Plane`) et son créateur (`AirLogistics`). Le code peut devenir plus compliqué, et le patron fonctionne mieux quand on l'ajoute à une hiérarchie de créateurs déjà existante.

**Ne pas l'utiliser quand il n'y a aucune variation à gérer.** Un script de 50 lignes qui ne livre jamais que par camion paie le coût sans obtenir les avantages. On introduit le patron quand le problème apparaît (critique n°3 de l'introduction : ne pas sortir le marteau pour chaque clou).

---

## 9. Relations avec les autres patrons

- Beaucoup de conceptions **commencent par Factory Method** (plus simple, personnalisable par sous-classes) puis évoluent vers **Abstract Factory, Prototype ou Builder** (plus flexibles, mais plus complexes).
- Les classes d'**Abstract Factory** sont souvent construites à partir d'un ensemble de méthodes de fabrique.
- Factory Method peut être une étape à l'intérieur d'un **Template Method**. Notre `planDelivery()` en est exactement un : une logique fixe avec une étape (`createTransport()`) laissée aux enfants.
- Factory Method repose sur l'**héritage** (les sous-classes décident). **Prototype** n'en dépend pas, et fonctionne en clonant des objets.

---

## 10. Confusions fréquentes

- **Tous les créateurs redéfinissent la même méthode.** `RoadLogistics`, `SeaLogistics` et `AirLogistics` n'ont pas des méthodes de noms différents ; elles redéfinissent toutes `createTransport()`.
- **Interface contre classe parente :** `Truck` et `Ship` ne sont pas des enfants au sens strict de `Transport`, ils l'*implémentent*. Les classes de logistique, elles, *étendent* `Logistics`. Le patron fonctionne de la même façon dans les deux cas.
- **Factory Method n'est pas Adapter.** Adapter une chose pour qu'elle s'adapte à une autre est un autre patron (groupe structurel). Factory Method déplace la décision « quelle classe créer ? » vers les sous-classes.
- **Ce n'est pas un Singleton.** Le Singleton interdit les autres instances ; une méthode de fabrique qui met en cache n'est qu'une facilité.

---

## 11. Résumé

- **Intention :** laisser les sous-classes décider quelle classe instancier, grâce à une méthode de fabrique redéfinissable.
- **Problème :** le code qui utilise un objet décide aussi de sa classe, donc chaque nouveau type propage des modifications partout.
- **Solution :** une interface produit commune, plus un créateur dont les sous-classes redéfinissent la méthode de fabrique.
- **À utiliser quand :** les types futurs sont inconnus, une bibliothèque doit pouvoir être étendue, ou des objets doivent être réutilisés.
- **Compromis :** plus de classes en échange d'un couplage faible, de la responsabilité unique et du principe ouvert/fermé.
