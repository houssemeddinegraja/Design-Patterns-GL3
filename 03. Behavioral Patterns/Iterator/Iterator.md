# Patron de conception : Iterator (Itérateur)

*Alias : Curseur (Cursor)*

Le patron de conception **Iterator** est un patron **comportemental** qui permet de parcourir séquentiellement les éléments d'une collection complexe (liste, pile, arbre, graphe) sans exposer sa représentation interne sous-jacente.

### 1. L'Intention

Fournir un moyen d'accéder séquentiellement aux éléments d'un objet agrégat (collection) sans exposer sa structure interne, tout en permettant de supporter plusieurs algorithmes de parcours différents sur la même collection.

> **Que signifie « sans exposer sa structure/représentation interne » ?**
> Cela signifie que le code client n'a pas besoin de savoir comment les données sont physiquement stockées en mémoire derrière la collection (un tableau statique `T[]`, une liste chaînée `LinkedList`, une table de hachage `HashMap`, un arbre binaire ou même une base de données distante). Le client utilise toujours les mêmes méthodes simples (`hasNext()` et `getNext()`). Ainsi, si vous remplacez la structure interne de la collection (par exemple passer d'un tableau à un arbre), le code client reste **100 % inchangé**.

### 2. Le Problème

Les collections sont parmi les structures de données les plus utilisées en programmation. Si une simple liste est facile à parcourir avec une boucle classique (`for`), d'autres structures complexes comme les **arbres** ou les **graphes** offrent plusieurs stratégies de parcours possibles (parcours en profondeur *DFS*, parcours en largeur *BFS*, ordre aléatoire, etc.).

**Conséquences d'une approche naïve (placer le code de parcours directement dans la collection) :**

* **Violation du Principe de Responsabilité Unique (SRP) :** La responsabilité première d'une collection est de stocker efficacement des données, pas de gérer des dizaines d'algorithmes de parcours.

* **Couplage fort avec la structure interne :** Si le code client parcourt directement une collection en accédant à ses nœuds ou tableaux internes, changer la structure interne de la collection (passer d'un tableau à une liste chaînée) casse tout le code client.

* **Parcours simultanés impossibles :** Stocker un index de parcours unique directement dans la collection empêche deux clients de parcourir la même collection indépendamment en même temps.

### 3. La Solution

Extraire le comportement de parcours d'une collection dans un objet séparé appelé **Itérateur (*Iterator*)**.

* L'itérateur encapsule tous les détails du parcours : la position actuelle, le nombre d'éléments restants et la logique pour passer à l'élément suivant.

* Chaque itérateur implémente une interface commune offrant généralement deux méthodes fondamentales : `hasNext()` (vérifier s'il reste un élément) et `getNext()` / `next()` (récupérer l'élément suivant et avancer le curseur).

* Puisque chaque instance d'itérateur maintient son propre état de parcours, plusieurs itérateurs peuvent parcourir la même collection simultanément et indépendamment les uns des autres.

> **Analogie :**
>
> Visiter **Rome** : Vous pouvez explorer les monuments de la ville de trois manières différentes :
>
> 1. Errer au hasard dans les rues par vous-même.
>
> 2. Utiliser une application GPS sur votre smartphone.
>
> 3. Engager un guide touristique local.
>
> La ville de Rome est la **Collection**, tandis que votre cerveau, le GPS et le guide sont trois **Itérateurs** distincts permettant de parcourir la même collection selon des stratégies différentes.

### 4. La Structure (Les Rôles)

* **Iterator (Interface) :** Déclare les opérations requises pour parcourir une collection : récupérer l'élément suivant (`next()`), vérifier la fin du parcours (`hasNext()`), réinitialiser le curseur, etc.

* **ConcreteIterator :** Implémente l'interface `Iterator` avec un algorithme de parcours spécifique (ex : parcours en largeur, parcours inversé, parcours filtré). Il conserve une référence vers la collection et maintient la position courante de manière autonome.

* **IterableCollection / Aggregate (Interface) :** Déclare une ou plusieurs méthodes de fabrique (Factory Method) permettant d'obtenir un itérateur compatible avec la collection (ex : `createIterator()`).

* **ConcreteCollection :** Implémente `IterableCollection` et retourne une nouvelle instance d'un `ConcreteIterator` particulier à chaque appel.

* **Client :** Interagit uniquement avec les collections et les itérateurs via leurs interfaces abstraites, sans jamais connaître les détails d'implémentation de la structure de données.

### 5. Exemple de Code Java (Parcours d'un Réseau Social : Amis vs Collègues)

```java
import java.util.ArrayList;
import java.util.List;

// ===================================================
// OBJET MÉTIER (L'élément stocké dans la collection)
// ===================================================
// Représente un profil utilisateur simple manipulé lors du parcours.
class Profile {
    private final String email;
    private final String type; // Ex: "friends" ou "coworkers"

    public Profile(String email, String type) {
        this.email = email;
        this.type = type;
    }

    public String getEmail() { return email; }
    public String getType() { return type; }
}

// ===================================================
// 1. INTERFACE ITERATOR (Contrat de parcours)
// ===================================================
// Définit les opérations standards que tout itérateur doit fournir au client,
// masquant totalement la structure interne de la collection.
interface ProfileIterator {
    boolean hasNext();   // Vérifie s'il reste encore au moins un élément à parcourir
    Profile getNext();   // Retourne l'élément courant et avance le curseur
    void reset();        // Remet le curseur au début de la collection
}

// ===================================================
// 2. INTERFACE ITERABLE COLLECTION / AGGREGATE
// ===================================================
// Déclare des méthodes de fabrique (Factory Methods) permettant de créer
// différents types d'itérateurs compatibles avec cette collection.
interface SocialNetwork {
    ProfileIterator createFriendsIterator(String profileEmail);
    ProfileIterator createCoworkersIterator(String profileEmail);
}

// ===================================================
// 3. CONCRETE ITERATOR (Logique et état du parcours)
// ===================================================
// Implémente l'algorithme de parcours et maintient son propre curseur.
// Plusieurs instances peuvent parcourir la même collection simultanément.
class LinkedInIterator implements ProfileIterator {
    private final LinkedIn network;          // Référence vers la collection à parcourir
    private final String type;               // Critère de filtrage ("friends" ou "coworkers")
    private int currentPosition = 0;         // État interne : position actuelle du curseur
    private List<Profile> filteredProfiles = null; // Cache local des éléments filtrés

    public LinkedInIterator(LinkedIn network, String type) {
        this.network = network;
        this.type = type;
    }

    // Chargement paresseux (Lazy Loading) : ne récupère les données qu'au premier besoin
    private void lazyLoad() {
        if (filteredProfiles == null) {
            filteredProfiles = network.requestProfilesFromServer(this.type);
        }
    }

    @Override
    public boolean hasNext() {
        lazyLoad();
        return currentPosition < filteredProfiles.size();
    }

    @Override
    public Profile getNext() {
        if (!hasNext()) {
            return null;
        }
        Profile profile = filteredProfiles.get(currentPosition);
        currentPosition++; // Avance le curseur uniquement pour cet itérateur
        return profile;
    }

    @Override
    public void reset() {
        currentPosition = 0;
    }
}

// ===================================================
// 4. CONCRETE COLLECTION (Conteneur des données)
// ===================================================
// Stocke les données réelles (ici une List, mais pourrait être un arbre ou une BD)
// et instancie les itérateurs appropriés à la demande.
class LinkedIn implements SocialNetwork {
    private final List<Profile> profiles; // Représentation interne cachée au client

    public LinkedIn(List<Profile> profiles) {
        this.profiles = profiles;
    }

    // Méthode interne utilisée par l'itérateur pour extraire les données ciblées
    public List<Profile> requestProfilesFromServer(String contactType) {
        List<Profile> result = new ArrayList<>();
        for (Profile p : profiles) {
            if (p.getType().equals(contactType)) {
                result.add(p);
            }
        }
        return result;
    }

    // Retourne un itérateur configuré uniquement pour les amis
    @Override
    public ProfileIterator createFriendsIterator(String profileEmail) {
        return new LinkedInIterator(this, "friends");
    }

    // Retourne un itérateur configuré uniquement pour les collègues
    @Override
    public ProfileIterator createCoworkersIterator(String profileEmail) {
        return new LinkedInIterator(this, "coworkers");
    }
}

// ===================================================
// 5. CLIENT (Utilise uniquement les interfaces)
// ===================================================
// Parcourt les profils sans jamais savoir si LinkedIn utilise une List, un tableau ou un graphe.
public class SocialSpammer {
    // Cette méthode accepte n'importe quel ProfileIterator : découplage total !
    public static void sendMessage(ProfileIterator iterator, String message) {
        while (iterator.hasNext()) {
            Profile profile = iterator.getNext();
            System.out.println("Envoi à [" + profile.getEmail() + "] : " + message);
        }
    }

    public static void main(String[] args) {
        List<Profile> data = List.of(
            new Profile("alice@insat.tn", "friends"),
            new Profile("bob@entreprise.tn", "coworkers"),
            new Profile("charlie@insat.tn", "friends")
        );

        // Création de la collection concrète via son interface
        SocialNetwork network = new LinkedIn(data);

        System.out.println("--- Parcours des Amis ---");
        // Récupération d'un 1er itérateur indépendant
        ProfileIterator friendsIt = network.createFriendsIterator("me@insat.tn");
        sendMessage(friendsIt, "Salut, on révise les Design Patterns ?");

        System.out.println("\n--- Parcours des Collègues ---");
        // Récupération d'un 2ème itérateur indépendant sur la même collection
        ProfileIterator coworkersIt = network.createCoworkersIterator("me@insat.tn");
        sendMessage(coworkersIt, "Réunion d'architecture à 14h.");
    }
}

```

### 6. Mots Déclencheurs pour les QCM

Repérez ces indices dans les énoncés d'examen :

* *« Parcourir séquentiellement les éléments d'une collection sans exposer sa représentation interne »*

* *« Fournir une interface uniforme pour traverser différentes structures de données (liste, arbre, graphe) »*

* *« Supporter plusieurs parcours simultanés et indépendants sur la même collection »*

* *« Extraire la logique de parcours (curseur, position courante) hors de la classe collection »*

* *« Implémenter différents algorithmes de traversée (en largeur BFS, en profondeur DFS, ordre inverse) »*

### 7. Résumé des Avantages et Inconvénients

**Avantages**

* **Principe de Responsabilité Unique (SRP) :** Nettoie le code client et les collections en isolant les algorithmes de parcours complexes dans des classes dédiées.

* **Principe Ouvert/Fermé (OCP) :** Vous pouvez implémenter de nouveaux types de collections et de nouveaux itérateurs sans casser le code existant.

* **Parcours parallèles :** Chaque objet itérateur possède son propre état d'itération ; vous pouvez donc lancer plusieurs parcours en parallèle ou mettre un parcours en pause et le reprendre plus tard.

**Inconvénients**

* **Surcharge inutile pour des collections simples :** Appliquer ce patron sur une application qui ne manipule que de simples listes linéaires peut alourdir inutilement le code.

* **Moins performant dans certains cas :** Utiliser un itérateur peut être légèrement moins efficace que d'accéder directement aux éléments d'une collection spécialisée par index.
