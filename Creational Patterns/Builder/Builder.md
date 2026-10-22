# Builder

Le patron de conception Builder (ou Monteur) est un patron créationnel conçu pour construire des objets complexes étape par étape, tout en permettant d'obtenir différentes représentations d'un même objet avec le même code de construction.

---

## 1. L'Intention

Séparer la construction d'un objet complexe de sa représentation, afin que le même processus de construction puisse créer des objets aux configurations totalement différentes.

---

## 2. Le Problème

Imaginons la création d'un objet complexe comme une Maison (`House`). Une maison peut comporter des murs, des portes, des fenêtres, un toit, et des options comme une piscine, un garage, un jardin ou un système de chauffage.

Sans le patron Builder, deux pièges classiques apparaissent :

1. **L'explosion de sous-classes :** Créer une classe pour chaque combinaison possible (`MaisonAvecPiscine`, `MaisonAvecPiscineEtGarage`, `MaisonSansPiscineAvecJardin`...). La hiérarchie devient rapidement incontrôlable.
2. **Le constructeur monstrueux (constructeur télescopique) :** Avoir un seul constructeur avec des dizaines de paramètres : `new House(4, 2, 6, true, false, true, null, true, ...)`
   * **Inconvénients :** La plupart des paramètres restent non utilisés (`null` ou `false`), le code devient illisible et propice aux erreurs d'inattention (inverser deux booléens par exemple).

---

## 3. La Solution

Le Builder extrait le code de construction de la classe de l'objet lui-même pour le placer dans des objets séparés appelés **Builders**.

1. **Construction étape par étape :** Au lieu d'un gros constructeur, le Builder fournit des méthodes explicites pour chaque composant : `buildWalls()`, `buildDoors()`, `buildRoof()`, `buildPool()`, etc.
2. **Étapes à la carte :** Le code client n'appelle que les étapes nécessaires. Pour une maison simple, on n'appelle jamais `buildPool()`.
3. **Le Directeur (Director), optionnel :** On peut créer une classe intermédiaire appelée Directeur qui définit des « recettes de cuisine » prédéfinies (ex: `constructLuxuryHouse()`, `constructSimpleHouse()`). Le Directeur sait dans quel ordre exécuter les étapes du Builder.

---

## 4. La Structure (les rôles)

| Participant | Dans notre exemple | Rôle |
|---|---|---|
| **Interface Builder** | `HouseBuilder` | Déclare toutes les étapes de construction communes à tous les types de builders (ex: `buildWalls()`, `buildDoors()`) |
| **Builders concrets** | `StoneHouseBuilder`, `WoodHouseBuilder` | Implémentent l'interface Builder et produisent des objets spécifiques |
| **Produit** | `House` | L'objet final complexe en cours de construction. Les produits créés par des builders différents n'ont pas obligatoirement besoin d'hériter de la même interface s'ils n'ont rien en commun |
| **Directeur** (optionnel) | `Director` | Pilote l'ordre d'exécution des étapes de construction. Le client peut aussi interagir directement avec le Builder |
| **Client** | `Main` | Associe un Builder au Directeur (ou utilise le Builder directement), lance la construction et récupère le produit final |

---

## 5. Code complet (Java, dans l'ordre)

```java
// ÉTAPE 1 : LE PRODUIT
// L'objet complexe qu'on veut construire. Ses champs sont remplis étape par étape par un builder.
class House {
    // Valeurs par défaut : tant qu'une étape n'est pas appelée, la pièce correspondante n'existe pas.
    String walls = "aucun";
    String doors = "aucune";
    String roof = "aucun";
    boolean pool = false;

    void show() {
        System.out.println("Maison -> murs : " + walls
                + ", portes : " + doors
                + ", toit : " + roof
                + ", piscine : " + (pool ? "oui" : "non"));
    }
}
// ÉTAPE 2 : L'INTERFACE BUILDER
// La liste des étapes que TOUS les builders savent faire.
// Le Directeur et le client ne parlent qu'à cette interface.
interface HouseBuilder {
    void buildWalls();
    void buildDoors();
    void buildRoof();
    void buildPool();
    House getResult();   // récupérer le produit terminé
}

// ÉTAPE 3 : LES BUILDERS CONCRETS
// Chacun réalise les mêmes étapes, mais avec ses propres
// matériaux. C'est ça, "différentes représentations".
class StoneHouseBuilder implements HouseBuilder {
    // Le produit en cours de construction.
    private House house = new House();

    @Override
    public void buildWalls() { house.walls = "pierre"; }

    @Override
    public void buildDoors() { house.doors = "acier"; }

    @Override
    public void buildRoof() { house.roof = "ardoise"; }

    @Override
    public void buildPool() { house.pool = true; }

    @Override
    public House getResult() {
        House result = house;
        house = new House();
        return result;
    }
}

class WoodHouseBuilder implements HouseBuilder {
    private House house = new House();

    @Override
    public void buildWalls() { house.walls = "bois"; }

    @Override
    public void buildDoors() { house.doors = "bois"; }

    @Override
    public void buildRoof() { house.roof = "bardeaux"; }

    @Override
    public void buildPool() { house.pool = true; }

    @Override
    public House getResult() {
        House result = house;
        house = new House();
        return result;
    }
}

// ÉTAPE 4 : LE DIRECTEUR (optionnel)
// Il connaît des "recettes" : quelles étapes appeler, et dans quel ordre. Il travaille avec N'IMPORTE QUEL builder,
// car il ne voit que l'interface HouseBuilder.
class Director {
    void constructSimpleHouse(HouseBuilder builder) {
        builder.buildWalls();
        builder.buildDoors();
        builder.buildRoof();
        // pas de piscine : on n'appelle simplement pas cette étape
    }

    void constructLuxuryHouse(HouseBuilder builder) {
        builder.buildWalls();
        builder.buildDoors();
        builder.buildRoof();
        builder.buildPool();
    }
}
// ÉTAPE 5 : LE CLIENT
// Il choisit un builder, lance la construction, puis récupère le produit.
// Trois façons de faire, avec le même code.
public class Main {
    public static void main(String[] args) {
        Director director = new Director();
        // Cas 1 : recette "luxe" avec le builder pierre.
        StoneHouseBuilder stoneBuilder = new StoneHouseBuilder();
        director.constructLuxuryHouse(stoneBuilder);
        House luxuryStone = stoneBuilder.getResult();   // c'est le BUILDER qui rend le produit
        luxuryStone.show();
        // Cas 2 : la MÊME recette type "simple", mais avec le builder bois.
        WoodHouseBuilder woodBuilder = new WoodHouseBuilder();
        director.constructSimpleHouse(woodBuilder);
        woodBuilder.getResult().show();
        // Cas 3 : sans Directeur, le client appelle lui-même les étapes
        // dont il a besoin (ici : murs et piscine seulement).
        WoodHouseBuilder customBuilder = new WoodHouseBuilder();
        customBuilder.buildWalls();
        customBuilder.buildPool();
        customBuilder.getResult().show();
    }
}
```

**Affichage obtenu :**

```
Maison -> murs : pierre, portes : acier, toit : ardoise, piscine : oui
Maison -> murs : bois, portes : bois, toit : bardeaux, piscine : non
Maison -> murs : bois, portes : aucune, toit : aucun, piscine : oui
```

### Suivre l'exécution (cas 1)

1. Le client crée un `StoneHouseBuilder`, qui contient une `House` vide.
2. `director.constructLuxuryHouse(stoneBuilder)` appelle les étapes dans l'ordre : `buildWalls()`, `buildDoors()`, `buildRoof()`, `buildPool()`. Chaque appel remplit un champ de la maison.
3. `stoneBuilder.getResult()` rend la maison terminée, et le builder repart d'une maison vierge.
4. Le Directeur n'a jamais su que c'était de la pierre : il ne voit que l'interface `HouseBuilder`.

### Comparaison avec le constructeur télescopique

```java
// Avant : que signifie chaque valeur ? Lequel est la piscine ?
House h = new House(4, 2, 6, true, false, true, null, true);

// Après : chaque ligne se lit toute seule.
builder.buildWalls();
builder.buildDoors();
builder.buildPool();
```

### Ajouter une variante

Pour une maison en brique, on ajoute **une seule classe**, `BrickHouseBuilder`. Le `Director`, `HouseBuilder`, `House` et les autres builders restent **inchangés**, et le Directeur sait déjà la piloter.

---

## 6. Applicabilité (quand l'utiliser)

1. **Se débarrasser du constructeur télescopique.** Quand un constructeur a beaucoup de paramètres, dont la plupart sont facultatifs, le Builder permet de n'appeler que les étapes utiles.
2. **Créer plusieurs représentations d'un même produit.** Quand les étapes sont les mêmes mais les détails changent (maison en pierre ou en bois), on garde les mêmes étapes et on change de builder.
3. **Construire des objets en arbre ou des structures complexes.** Le Builder construit étape par étape, y compris de façon différée ou récursive.

**Quand ne pas l'utiliser :** si l'objet n'a que deux ou trois champs, un constructeur normal est plus simple. Le Builder ajoute des classes pour rien (critique n°3, le marteau).

---

## 7. Résumé des Avantages et Inconvénients

**Avantages**
* **Construction progressive :** Permet de créer un objet pas à pas ou d'exécuter des étapes de manière différée/récursive.
* **Réutilisation du code de construction :** Même processus pour créer des produits variés.
* **Principe de responsabilité unique (SRP) :** Isole la logique de construction complexe de la logique métier du produit final.

**Inconvénients**
* **Complexité globale :** Augmente le nombre de classes et d'interfaces dans le projet.
* **Dépendance forte :** Nécessite que la classe Builder soit mise à jour à chaque fois qu'un nouveau champ est ajouté au produit.
