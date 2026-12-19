# Flyweight / Poids Plume / Poids Mouche

Le patron de conception **Flyweight** (ou *Poids Plume*) est un patron structurel qui permet de faire tenir un très grand nombre d'objets en mémoire RAM en **partageant les données communes** entre plusieurs objets au lieu de les dupliquer dans chacun d'eux.

### 1. L'Intention

Économiser la mémoire vive (RAM) lorsqu'une application doit créer des milliers ou des millions d'objets quasiment identiques.

### 2. Le Problème (L'explosion de la mémoire RAM)

Imaginez que vous développiez un jeu de stratégie vidéo avec une forêt contenant $1\,000\,000$ d'arbres.

Chaque arbre est un objet qui possède :
* Sa position $(X, Y)$ sur la carte (unipersonnelle).
* Son modèle 3D complexe et sa texture haute définition (très lourds en mémoire, ex: 10 Mo).

Si chaque arbre instancie son propre modèle 3D complet :
$$1\,000\,000 \text{ arbres} \times 10 \text{ Mo} = 10 \text{ Terabytes de RAM}$$

Votre ordinateur ou console va planter instantanément par manque de mémoire. Pourtant, dans cette forêt, il n'y a en réalité que 3 espèces d'arbres (Chêne, Pin, Bouleau). Dupliquer $1\,000\,000$ de fois les mêmes textures 3D n'a aucun sens.

### 3. La Solution (Séparer pour partager)

Le patron Flyweight divise les données de vos objets en deux catégories :

1. **L'état Intrinsèque (Partagé / Lourd) :** Ce sont les données constantes qui ne changent jamais et qui sont identiques pour une même variété (ex: la texture 3D, le nom de l'espèce, la couleur). On crée **un seul objet "Poids Plume"** par espèce (ex: 1 objet pour le Chêne, 1 pour le Pin).
2. **L'état Extrinsèque (Unique / Léger) :** Ce sont les données qui changent pour chaque arbre individuel (ex: ses coordonnées $X, Y$ sur la carte, sa taille ou sa santé actuelle).

**Résultat :** 
Au lieu de $1\,000\,000$ d'objets lourds, vous avez **3 objets lourds partagés** en mémoire + $1\,000\,000$ de tout petits objets légers contenant uniquement une position $(X, Y)$ et un pointeur vers l'un des 3 objets partagés. La consommation de RAM passe de plusieurs Terabytes à quelques Megabytes.

### 4. La Structure (Les Rôles)

* **Flyweight (Poids Plume) :** Contient l'état intrinsèque (les données lourdes et immuables partagées par plusieurs éléments).
* **Flyweight Factory (La Fabrique) :** Un catalogue qui gère la création des objets Flyweight. Quand on lui demande un "Chêne", elle vérifie s'il existe déjà en mémoire. Si oui, elle le réutilise ; si non, elle le crée.
* **Context (Le Conteneur Léger) :** L'objet individuel qui contient l'état extrinsèque (ex: les coordonnées $X, Y$) et garde une référence vers le Flyweight partagé.
* **Client :** Calcule ou transmet l'état extrinsèque au Flyweight lors des opérations.

> **Analogie des caractères dans un traitement de texte:**  
> Dans un document Word de 100 pages, la lettre "a" apparaît 50 000 fois. Au lieu d'instancier 50 000 objets complets contenant la forme vectorielle du graphisme "a", l'éditeur ne conserve qu'un seul objet "Graphisme A" en mémoire. Chaque apparition dans le texte n'est qu'une simple référence légère indiquant sa position (page 12, ligne 5).

### 5. Exemple de Code Java

```java
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
// ===================================================
// 1. FLYWEIGHT : Contient l'état intrinsèque (lourd, partagé, immuable)
// ===================================================
class TreeType {
    private String name;      // ex: "Chêne"
    private String color;     // ex: "Vert"
    private String texture;   // Donnée lourde (ex: Modèle 3D/Texture HD)

    public TreeType(String name, String color, String texture) {
        this.name = name;
        this.color = color;
        this.texture = texture;
    }
    // L'état extrinsèque (x, y) est passé en paramètre lors du dessin
    public void draw(int x, int y) {
        System.out.println("Affichage de l'arbre [" + name + " - " + color + "] aux coordonnées (" + x + ", " + y + ")");
    }
}
// ===================================================
// 2. FLYWEIGHT FACTORY : Réutilise les instances existantes
// ===================================================
class TreeFactory {
    private static Map<String, TreeType> treeTypes = new HashMap<>();

    public static TreeType getTreeType(String name, String color, String texture) {
        TreeType result = treeTypes.get(name);
        if (result == null) {
            // S'il n'existe pas encore, on crée l'objet lourd et on le stocke
            result = new TreeType(name, color, texture);
            treeTypes.put(name, result);
            System.out.println("[Fabrique] Instanciation unique du Flyweight pour l'espèce : " + name);
        }
        return result;
    }
}
// ===================================================
// 3. CONTEXTE : Contient uniquement l'état extrinsèque (léger)
// ===================================================
class Tree {
    private int x;
    private int y;
    private TreeType type; // Référence vers le Flyweight partagé

    public Tree(int x, int y, TreeType type) {
        this.x = x;
        this.y = y;
        this.type = type;
    }
    public void draw() {
        type.draw(x, y);
    }
}
// ===================================================
// 4. CLIENT : Gère la création de la multitude d'objets
// ===================================================
class Forest {
    private List<Tree> trees = new ArrayList<>();

    public void plantTree(int x, int y, String name, String color, String texture) {
        // Récupère l'objet partagé via la fabrique
        TreeType type = TreeFactory.getTreeType(name, color, texture);
        // Crée le conteneur léger qui stocke uniquement x, y
        Tree tree = new Tree(x, y, type);
        trees.add(tree);
    }
    public void draw() {
        for (Tree tree : trees) {
            tree.draw();
        }
    }
}
// Code de démonstration
public class MainFlyweight {
    public static void main(String[] args) {
        Forest forest = new Forest();
        // Ajout de plusieurs arbres : la fabrique ne créera que 2 objets Flyweight uniques en RAM
        forest.plantTree(10, 20, "Chêne", "Vert", "Texture_Chene_4K.png");
        forest.plantTree(15, 25, "Chêne", "Vert", "Texture_Chene_4K.png");
        forest.plantTree(12, 30, "Chêne", "Vert", "Texture_Chene_4K.png");

        forest.plantTree(50, 80, "Pin", "Vert Foncé", "Texture_Pin_4K.png");
        forest.plantTree(55, 85, "Pin", "Vert Foncé", "Texture_Pin_4K.png");

        System.out.println("\n--- Affichage de la forêt ---");
        forest.draw();
    }
}
```

### 6. Résumé des Avantages et Inconvénients

**Avantages**
* **Gain massif de mémoire RAM :** Indispensable lorsque vous manipulez des centaines de milliers d'éléments simultanément.

**Inconvénients**
* **Léger coût en processeur (CPU) :** Retrouver ou transmettre l'état extrinsèque à chaque calcul peut demander un petit effort supplémentaire au processeur.
* **Complexification du code :** Découper la donnée d'un objet en deux parties (intrinsèque/extrinsèque) et gérer une fabrique rend l'architecture du code moins directe.
