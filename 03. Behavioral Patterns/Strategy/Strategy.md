# Patron de conception : Strategy (Stratégie)

*Alias : Policy (Politique)*

Le patron de conception **Strategy** est un patron **comportemental** qui permet de définir une famille d'algorithmes, de mettre chacun d'eux dans une classe séparée et de rendre leurs objets **interchangeables** à l'exécution.

### 1. L'Intention

Encapsuler une famille d'algorithmes interchangeables derrière une interface commune afin de permettre au code client (via le **Contexte**) de changer dynamiquement de comportement/algorithme à l'exécution, sans modifier son propre code.

### 2. Le Problème

Imaginons une application de navigation GPS (`Navigator`). Au départ, elle ne calcule que des itinéraires en **voiture**. Plus tard, on ajoute les itinéraires à **pied**, à **vélo**, puis en **transport en commun**.

**Conséquences d'une approche naïve (tout dans la classe `Navigator` avec des `if/else`) :**

* **Classe monolithique :** La classe `Navigator` devient énorme et très difficile à maintenir.

* **Violation du Principe Ouvert/Fermé (OCP) :** Ajouter un nouveau mode de transport oblige à modifier la classe centrale, risquant de casser les algorithmes existants.

* **Travail en équipe difficile :** Plusieurs développeurs modifient constamment la même classe, provoquant des conflits Git fréquents.

### 3. La Solution

Extraire chaque algorithme dans sa propre classe dédiée appelée **Stratégie (`Strategy`)** :

1. La classe d'origine (le **Contexte**) conserve une référence vers l'interface `Strategy`.

2. Le Contexte ne choisit pas l'algorithme lui-même et ne contient aucune condition `if/else` ; il **délègue** l'exécution à l'objet stratégie qui lui est injecté.

3. Le **Client** peut remplacer la stratégie active à tout moment à l'exécution via un *setter* (`setStrategy(...)`).

> **Analogie :**
>
> Se rendre à l'**aéroport** : Vous avez plusieurs stratégies possibles (bus, taxi, voiture personnelle, vélo). Le but est le même (arriver à l'aéroport), mais l'algorithme change selon vos contraintes (budget, temps, météo). Vous choisissez la stratégie au moment du départ.

### 4. La Structure (Les Rôles)

* **Strategy (Interface) :** Déclare l'opération commune à tous les algorithmes interchangeables (ex : `buildRoute(A, B)`).

* **BaseStrategy (Classe abstraite) :** Factorise les paramètres, validations ou méthodes utilitaires partagés par les stratégies concrètes.

* **ConcreteStrategies (Stratégies concrètes) :** Implémentent chacune une variante spécifique de l'algorithme.

* **Context (Contexte) :** Conserve une référence vers une `Strategy`, expose `setStrategy(Strategy)` et délègue l'exécution à la stratégie courante.

* **Client :** Instancie la stratégie souhaitée et la transmet au `Context`.

### 5. Exemple de Code Java (Calculateur d'Itinéraire GPS)

```java
// ===================================================
// 1. INTERFACE STRATEGY (Contrat des algorithmes)
// ===================================================
interface RouteStrategy {
    String buildRoute(String origin, String destination);
}

// ===================================================
// 2. CLASSE ABSTRAITE BASESTRATEGY (Logique commune)
// ===================================================
// Factorise la validation commune des paramètres avant le calcul.
abstract class BaseRouteStrategy implements RouteStrategy {
    protected void validatePoints(String origin, String destination) {
        if (origin == null || destination == null || origin.isBlank() || destination.isBlank()) {
            throw new IllegalArgumentException("Origine et destination obligatoires.");
        }
    }
}

// ===================================================
// 3. CONCRETE STRATEGIES (Algorithmes interchangeables)
// ===================================================
class DrivingStrategy extends BaseRouteStrategy {
    @Override
    public String buildRoute(String origin, String destination) {
        validatePoints(origin, destination);
        return "[Voiture] Autoroute rapide de " + origin + " vers " + destination + " (25 min)";
    }
}

class WalkingStrategy extends BaseRouteStrategy {
    @Override
    public String buildRoute(String origin, String destination) {
        validatePoints(origin, destination);
        return "[À pied] Sentier piéton de " + origin + " vers " + destination + " (1h 45min)";
    }
}

class PublicTransportStrategy extends BaseRouteStrategy {
    @Override
    public String buildRoute(String origin, String destination) {
        validatePoints(origin, destination);
        return "[Transport] Métro + Bus de " + origin + " vers " + destination + " (40 min)";
    }
}

// ===================================================
// 4. CONTEXT (Le navigateur GPS)
// ===================================================
// Délègue le calcul à la stratégie active sans connaître son implémentation.
class NavigatorContext {
    private RouteStrategy strategy;

    public NavigatorContext(RouteStrategy initialStrategy) {
        this.strategy = initialStrategy;
    }

    public void setStrategy(RouteStrategy strategy) {
        this.strategy = strategy;
    }

    public void calculate(String origin, String destination) {
        System.out.println(strategy.buildRoute(origin, destination));
    }
}

// ===================================================
// 5. CLIENT
// ===================================================
public class MainStrategy {
    public static void main(String[] args) {
        NavigatorContext gps = new NavigatorContext(new DrivingStrategy());
        gps.calculate("INSAT", "Aéroport Tunis-Carthage");

        // Changement dynamique de stratégie à l'exécution
        gps.setStrategy(new PublicTransportStrategy());
        gps.calculate("INSAT", "Aéroport Tunis-Carthage");

        gps.setStrategy(new WalkingStrategy());
        gps.calculate("INSAT", "Aéroport Tunis-Carthage");
    }
}
```

### 6. Mots Déclencheurs pour les QCM

Repérez ces indices dans les énoncés d'examen :

* *« Famille d'algorithmes interchangeables à l'exécution »*
* *« Choisir / changer dynamiquement un algorithme ou un mode de calcul (paiement, tri, compression, livraison) »*
* *« Remplacer un `if/else` ou `switch` qui sélectionne une variante de calcul »*
* *« Les algorithmes sont indépendants les uns des autres et ne connaissent pas le Contexte (contrairement à State) »*

### 7. Résumé des Avantages et Inconvénients

**Avantages**

* **Interchangeabilité à chaud :** Remplacement facile de l'algorithme pendant l'exécution du programme.
* **Principe Ouvert/Fermé (OCP) :** Ajout de nouvelles stratégies sans modifier le contexte ni les stratégies existantes.
* **Composition plutôt qu'héritage :** Évite de créer des sous-classes de `Context` pour chaque variante d'algorithme.

**Inconvénients**

* **Multiplication des classes :** Peut être excessif si vous n'avez que deux algorithmes qui ne changent jamais.
* **Responsabilité du client :** Le client doit connaître les différences entre les stratégies pour sélectionner la bonne.
