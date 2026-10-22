# Cas d'utilisation réels du Design Pattern : Prototype

Ce document présente 3 cas d'utilisation réels du patron **Prototype** (ou *Clonage*) dans le développement logiciel.

## Cas 1 : Duplication d'Éléments dans un Éditeur Graphique (CAD / Vector Graphics)

### 1. Situation / Contexte

Dans les logiciels d'édition vectorielle ou de conception assistée par ordinateur (comme Figma, Illustrator, AutoCAD ou Canva), les utilisateurs créent des formes complexes (cercles, polygones, groupes d'objets) puis utilisent la fonctionnalité **Copier / Coller** ou **Dupliquer** (`Ctrl+D`).

### 2. Le Problème

Une zone de dessin (*Canvas*) manipule une liste générique d'éléments graphiques (`List<Shape>`). Lorsqu'un utilisateur sélectionne un ensemble d'objets heterogènes et clique sur "Dupliquer" :
* Le logiciel ne connaît pas les classes concrètes exactes de chaque élément sélectionné au moment de la compilation.
* Instancier les objets à la main nécessiterait une suite de `if (shape instanceof Circle) ... else if (shape instanceof Rectangle)...`, violant le principe Ouvert/Fermé (OCP).
* De plus, copier les propriétés privées (positions, styles, ombres, transformations) depuis l'extérieur est complexe et verbeux.

### 3. La Solution

Chaque forme graphique implémente une interface `Shape` déclarant la méthode `clone()`. Lorsqu'on duplique la sélection, le canvas boucle simplement sur la liste et appelle `shape.clone()`. Chaque objet graphique se charge lui-même de recopier ses propres attributs.

### 4. Code d'illustration (Java)

```java
import java.util.ArrayList;
import java.util.List;

// 1. Interface Prototype
interface Shape {
    Shape clone();
    void draw();
}

// 2. Prototype Concret : Cercle
class Circle implements Shape {
    private int x, y;
    private int radius;
    private String color;

    public Circle(int x, int y, int radius, String color) {
        this.x = x;
        this.y = y;
        this.radius = radius;
        this.color = color;
    }

    // Constructeur par copie
    private Circle(Circle target) {
        if (target != null) {
            this.x = target.x + 10; // Décalage visuel pour la copie
            this.y = target.y + 10;
            this.radius = target.radius;
            this.color = target.color;
        }
    }

    @Override
    public Shape clone() {
        return new Circle(this);
    }

    @Override
    public void draw() {
        System.out.println("Cercle " + color + " de rayon " + radius + " aux coordonnées (" + x + "," + y + ")");
    }
}

// 2. Prototype Concret : Rectangle
class Rectangle implements Shape {
    private int width, height;
    private String color;

    public Rectangle(int width, int height, String color) {
        this.width = width;
        this.height = height;
        this.color = color;
    }

    private Rectangle(Rectangle target) {
        if (target != null) {
            this.width = target.width;
            this.height = target.height;
            this.color = target.color;
        }
    }

    @Override
    public Shape clone() {
        return new Rectangle(this);
    }

    @Override
    public void draw() {
        System.out.println("Rectangle " + color + " [" + width + "x" + height + "]");
    }
}

// 3. Application Client
public class CanvasEditor {
    public static void main(String[] args) {
        List<Shape> userSelection = new ArrayList<>();
        userSelection.add(new Circle(100, 200, 45, "Rouge"));
        userSelection.add(new Rectangle(50, 80, "Bleu"));

        System.out.println("--- Formes d'origine ---");
        for (Shape shape : userSelection) {
            shape.draw();
        }

        // Duplication générique sans connaître les classes concrètes
        List<Shape> duplicatedShapes = new ArrayList<>();
        for (Shape shape : userSelection) {
            duplicatedShapes.add(shape.clone());
        }

        System.out.println("\n--- Formes Dupliquées ---");
        for (Shape shape : duplicatedShapes) {
            shape.draw();
        }
    }
}
```

---

## Cas 2 : Spawning d'Ennemis et Gestionnaire de Cache (Game Engine Prototype Registry)

### 1. Situation / Contexte

Dans un jeu vidéo (RPG ou RTS), le moteur de jeu doit faire apparaître (*spawner*) des centaines de monstres ou PNJ pendant une partie. Charger les modèles 3D, les configurations d'armes, les textures et les statistiques de chaque ennemi depuis le disque dur ou une base de données à chaque fois est extrêmement coûteux en temps de calcul et crée des ralentissements (*lags*).

### 2. Le Problème

Appeler `new Goblin()` nécessite de recharger l'ensemble des ressources lourdes du monstre. L'initialisation via un constructeur classique est trop lente pour être effectuée en plein milieu d'un combat ou d'une vague d'ennemis.

### 3. La Solution

Le moteur de jeu crée au démarrage une instance "modèle" de chaque type d'ennemi (ex: `GoblinPrototypes`) et la conserve dans un **Registre de Prototypes** (`EnemyRegistry`). Lorsqu'un ennemi doit apparaître à l'écran, le jeu demande au registre un clone du prototype préchargé en mémoire, puis lui attribue juste une nouvelle position X, Y.

### 4. Code d'illustration (Java)

```java
import java.util.HashMap;
import java.util.Map;

// Interface Prototype
interface Enemy {
    Enemy clone();
    void setPosition(int x, int y);
    void render();
}

// Prototype Concret avec initialisation lourde
class Goblin implements Enemy {
    private String name;
    private int health;
    private String textureData; // Ressource lourde
    private int x, y;

    public Goblin(String name, int health) {
        this.name = name;
        this.health = health;
        // Simulation d'un chargement lourd (fichiers, 3D, sons)
        this.textureData = "Texture_Goblin_HD_v2.png (Chargée depuis le disque)";
        System.out.println("-> [CHARGEMENT LOURD] Initialisation complète du modèle " + name);
    }

    // Constructeur par copie rapide (réutilise les ressources lourdes en mémoire)
    private Goblin(Goblin target) {
        this.name = target.name;
        this.health = target.health;
        this.textureData = target.textureData; // Partage de la référence réseau/mémoire
    }

    @Override
    public Enemy clone() {
        return new Goblin(this);
    }

    @Override
    public void setPosition(int x, int y) {
        this.x = x;
        this.y = y;
    }

    @Override
    public void render() {
        System.out.println("Spawn " + name + " [PV: " + health + "] à la position (" + x + ", " + y + ")");
    }
}

// Registre de Prototypes (Prototype Registry / Cache)
class EnemyRegistry {
    private Map<String, Enemy> prototypes = new HashMap<>();

    public void registerPrototype(String key, Enemy prototype) {
        prototypes.put(key, prototype);
    }

    public Enemy getClone(String key) {
        Enemy prototype = prototypes.get(key);
        if (prototype != null) {
            return prototype.clone(); // Renvoie un clone instantané
        }
        throw new IllegalArgumentException("Aucun prototype pour la clé : " + key);
    }
}

// Code Client
public class GameSpawner {
    public static void main(String[] args) {
        EnemyRegistry registry = new EnemyRegistry();

        // Phase 1 : Initialisation au chargement du niveau
        System.out.println("=== Phase de chargement du niveau ===");
        registry.registerPrototype("Goblin_Standard", new Goblin("Goblin Guerrier", 100));
        registry.registerPrototype("Goblin_Elite", new Goblin("Goblin Chef", 250));

        // Phase 2 : En cours de jeu (Spawning ultra rapide)
        System.out.println("\n=== Vague d'ennemis (En jeu) ===");
        
        Enemy g1 = registry.getClone("Goblin_Standard");
        g1.setPosition(10, 20);
        g1.render();

        Enemy g2 = registry.getClone("Goblin_Standard");
        g2.setPosition(15, 25);
        g2.render();

        Enemy boss = registry.getClone("Goblin_Elite");
        boss.setPosition(50, 50);
        boss.render();
    }
}
```

---

## Cas 3 : Moteur de Simulation Financière & Scénarios "What-If" (Financial Modeling Engine)

### 1. Situation / Contexte

Dans les logiciels d'analyse financière, de gestion de risques ou d'assurance, les analystes créent un "Scénario de Base" complexe contenant des milliers d'hypothèses d'investissements, de flux de trésorerie et d'indicateurs macro-économiques. Ils exécutent ensuite des simulations dites *"What-If"* (ex: "Que se passe-t-il si l'inflation augmente de 2% ?", "Que se passe-t-il si les taux d'intérêt chutent ?").

### 2. Le Problème

Reconstruire le modèle financier complet à partir de zéro pour chaque hypothèse prendrait un temps considérable et nécessiterait d'exécuter à nouveau toutes les requêtes en base de données et les calculs d'initialisation. Modifier directement l'objet du scénario de base est impossible car cela altérerait l'état d'origine nécessaire pour les autres simulations.

### 3. La Solution (sans code)

L'objet `FinancialModel` principal implémente l'interface `Prototype`.

1. **Calcul de l'état de référence :** Le système génère une fois l'état de référence du modèle financier.
2. **Clonage instantané de l'état (Deep Copy) :** Pour chaque branche de simulation "What-If", le moteur clone l'intégralité du modèle financier en mémoire (`FinancialModel.clone()`).
3. **Application des deltas :** La branche de simulation modifie uniquement la variable spécifique à tester (ex: taux d'intérêt +2%) sur son propre clone isolé.
4. **Exécution parallèle :** Plusieurs simulations peuvent être exécutées en parallèle sur leurs clones respectifs sans aucun risque de télescopage ou de corruption de l'état d'origine.