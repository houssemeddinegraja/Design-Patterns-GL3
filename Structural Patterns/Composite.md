# Composite 

---

## 1. L'Intention

Traiter les objets simples (les **feuilles**) et les conteneurs d'objets (les **branches / composites**) exactement de la même manière à travers une **interface commune**, en exploitant la **récursivité**.

---

## 2. Le Problème

Imaginons une application de commande où l'on manipule deux types d'éléments :

- Des **Produits** simples (ex : un livre, un marteau).
- Des **Boîtes** qui contiennent des produits simples... ou d'autres boîtes plus petites.

Si vous voulez calculer le **prix total** d'une grande boîte d'expédition :

**Sans le Composite :** vous devez ouvrir la boîte, boucler sur tout son contenu, vérifier la classe de chaque élément (`if (item instanceof Boite)`), déballer les sous-boîtes, et additionner les prix.

**Inconvénients :** le code client devient extrêmement complexe, truffé de conditions sur les types d'objets, et doit être modifié chaque fois qu'un nouveau type de conteneur ou de produit est ajouté.

---

## 3. La Solution

Le patron Composite propose d'utiliser **une interface commune** pour les objets simples et les conteneurs.

- **Une interface unique (Composant) :** déclare une méthode commune, par exemple `calculerPrix()`.
- **La Feuille (Produit simple) :** implémente `calculerPrix()` en renvoyant simplement son prix.
- **Le Composite (Boîte) :** implémente `calculerPrix()` en parcourant la liste de tous ses éléments enfants (qu'ils soient des feuilles ou d'autres boîtes) et en appelant leur méthode `calculerPrix()`, puis en retournant la somme.

Le client appelle simplement `grandeBoite.calculerPrix()` sans se soucier de la profondeur de l'arbre ni du type exact des éléments à l'intérieur.

---

## 4. La Structure (Les Rôles)

- **Interface Composant :** définit les opérations communes aux objets simples et complexes de l'arbre (ex : `afficher()`, `getSize()`, `calculerPrix()`).
- **Feuille (Leaf) :** élément de base de l'arbre qui n'a pas d'enfants. C'est elle qui effectue réellement le travail métier de base.
- **Composite (Conteneur) :** élément qui contient des sous-éléments (Feuilles ou autres Composites). Il stocke ses enfants et leur délègue le travail de manière récursive.
- **Client :** manipule l'ensemble des éléments de l'arbre à travers l'interface Composant.

---

## 5. Applicabilité (quand l'utiliser)

- **Quand vous devez représenter une structure d'objets en arbre** (une hiérarchie « partie-tout »). Dans notre exemple : une boîte contient des produits et d'autres boîtes, qui peuvent elles-mêmes contenir des produits et d'autres boîtes, et ainsi de suite. Le patron permet de construire et de parcourir cet arbre grâce à une interface commune.
- **Quand le code client doit traiter de la même façon les objets simples et les objets composés.** Tous les éléments partagent la même interface, donc le client n'a pas besoin de savoir s'il manipule une feuille ou un conteneur, et n'a plus besoin de `if` / `instanceof`.

**Quand ne pas l'utiliser :** s'il n'y a pas de structure en arbre (pas d'éléments qui en contiennent d'autres), le Composite n'apporte rien et complique le code pour rien (utilisation injustifiée d'un patron).

---

## 6. Code complet (Java)

L'exemple suit le scénario du chapitre : un grand carton d'expédition qui contient un livre, un marteau et une petite boîte contenant elle-même un casque et un chargeur.

```java
import java.util.ArrayList;
import java.util.List;
// =====================================================================
// 1. LE COMPOSANT : l'interface commune
// Les feuilles ET les conteneurs l'implémentent. C'est grâce à elle que
// le client les traite tous de la même manière.
// =====================================================================
interface Composant {
    // Renvoie le prix de l'élément (pour une boîte : le prix de tout son contenu).
    double calculerPrix();
    // Affiche l'élément ; l'indentation permet de visualiser l'arbre.
    void afficher(String indentation);
}
// =====================================================================
// 2. LA FEUILLE : un produit simple
// Elle n'a pas d'enfants : elle fait elle-même le travail de base.
// =====================================================================
class Produit implements Composant {
    private final String nom;
    private final double prix;
    public Produit(String nom, double prix) {
        this.nom = nom;
        this.prix = prix;
    }
    // Cas de base de la récursivité : on renvoie simplement son propre prix.
    @Override
    public double calculerPrix() {
        return prix;
    }
    @Override
    public void afficher(String indentation) {
        System.out.println(indentation + "- " + nom + " : " + prix + " DT");
    }
}
// =====================================================================
// 3. LE COMPOSITE : une boîte, qui peut contenir des produits ET d'autres boîtes
// =====================================================================
class Boite implements Composant {
    private final String nom;
    // Les enfants sont de type Composant (l'interface), PAS Produit ni Boite :
    // la liste peut donc mélanger feuilles et boîtes sans aucun test de type.
    private final List<Composant> enfants = new ArrayList<>();

    public Boite(String nom) {
        this.nom = nom;
    }
    // Opérations de gestion des enfants : propres au conteneur.
    // (Une feuille n'a pas d'enfants, donc ces méthodes ne sont pas dans l'interface.)
    public void ajouter(Composant composant) {
        enfants.add(composant);
    }
    public void retirer(Composant composant) {
        enfants.remove(composant);
    }
    // Cas récursif : on délègue à chaque enfant et on additionne.
    // Si un enfant est une boîte, il fera exactement la même chose à son tour,
    // et ainsi de suite jusqu'aux feuilles, quelle que soit la profondeur.
    @Override
    public double calculerPrix() {
        double total = 0;
        for (Composant enfant : enfants) {
            total += enfant.calculerPrix();   // aucun instanceof, aucun if !
        }
        return total;
    }
    @Override
    public void afficher(String indentation) {
        System.out.println(indentation + "[Boîte] " + nom
                + " (total : " + calculerPrix() + " DT)");
        for (Composant enfant : enfants) {
            enfant.afficher(indentation + "   ");   // on décale d'un niveau
        }
    }
}
// =====================================================================
// 4. LE CLIENT : il ne manipule que l'interface Composant
// =====================================================================
public class Application {
    public static void main(String[] args) {

        // Des feuilles (produits simples)
        Produit livre    = new Produit("Livre", 20);
        Produit marteau  = new Produit("Marteau", 35);
        Produit casque   = new Produit("Casque", 120);
        Produit chargeur = new Produit("Chargeur", 30);
        // Une petite boîte, qui contient deux produits
        Boite petiteBoite = new Boite("Petite boîte (électronique)");
        petiteBoite.ajouter(casque);
        petiteBoite.ajouter(chargeur);
        // Une grande boîte, qui contient des produits ET la petite boîte
        Boite grandeBoite = new Boite("Grande boîte d'expédition");
        grandeBoite.ajouter(livre);
        grandeBoite.ajouter(marteau);
        grandeBoite.ajouter(petiteBoite);
        // Le client appelle la même méthode, sans se soucier de la profondeur
        // de l'arbre ni du type exact des éléments à l'intérieur.
        System.out.println("Prix total : " + grandeBoite.calculerPrix() + " DT");
        // 20 + 35 + (120 + 30) = 205.0
        // Et on peut aussi traiter un produit seul de la même manière :
        Composant element = marteau;                       // vu comme un Composant
        System.out.println("Prix du marteau : " + element.calculerPrix() + " DT");
        // Affichage de l'arbre complet
        grandeBoite.afficher("");
    }
}
```

---

## 7. Résumé des Avantages et Inconvénients

**Avantages**
- **Polymorphisme et récursivité simples :** manipule des structures arborescentes complexes sans se soucier du type précis des objets.
- **Principe Ouvert/Fermé (OCP) :** on peut introduire de nouveaux types d'éléments (nouvelles feuilles ou nouveaux conteneurs) sans casser le code existant.
- **Simplification du code client :** élimine les vérifications de types manuelles (`instanceof`, `if/else`).

**Inconvénients**
- **Interface trop générale :** il peut être difficile de restreindre les types de composants autorisés dans un conteneur (ex : si une `Boite` spécifique ne doit accepter que certains types d'objets, la vérification doit se faire à l'exécution).
