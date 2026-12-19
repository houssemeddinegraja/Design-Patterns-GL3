# Cas d'utilisation réels du Design Pattern : Abstract Factory

Ce document présente 3 cas d'utilisation du patron **Abstract Factory** issus de situations réelles de développement logiciel.

---

## Cas 1 : Composants d'Interface Graphique Multi-Plateforme (Cross-Platform UI Framework)

### 1. Situation / Contexte
Un framework d'interface utilisateur (comme Electron, Flutter ou Qt) doit afficher des éléments graphiques (boutons, cases à cocher, menus) qui s'adaptent nativement au système d'exploitation hôte (Windows, macOS ou Linux).

### 2. Le Problème
Chaque système possède sa propre apparence et son propre comportement pour les composants graphiques. Si l'application mélange par inadvertance un bouton au style Windows avec une case à cocher au style macOS, l'interface devient visuellement incohérente. De plus, disséminer des tests du type `if (os == "Windows")` dans l'ensemble du code de l'interface rend l'application très difficile à maintenir.

### 3. La Solution
Définir une interface pour chaque composant (`Button`, `Checkbox`) et créer une usine abstraite (`GUIFactory`) capable de fabriquer l'ensemble de ces composants. Chaque système d'exploitation possède sa propre usine concrète (`WinFactory`, `MacFactory`) qui garantit l'instanciation de composants 100 % compatibles entre eux.

### 4. Code d'illustration (Java)

```java
// 1. Interfaces des Produits
interface Button {
    void render();
}

interface Checkbox {
    void render();
}

// 2. Produits Concrets pour Windows
class WinButton implements Button {
    public void render() { System.out.println("Rendu d'un bouton au style Windows 11"); }
}

class WinCheckbox implements Checkbox {
    public void render() { System.out.println("Rendu d'une case à cocher au style Windows 11"); }
}

// 2. Produits Concrets pour macOS
class MacButton implements Button {
    public void render() { System.out.println("Rendu d'un bouton au style macOS Sonoma"); }
}

class MacCheckbox implements Checkbox {
    public void render() { System.out.println("Rendu d'une case à cocher au style macOS Sonoma"); }
}

// 3. Interface de l'Abstract Factory
interface GUIFactory {
    Button createButton();
    Checkbox createCheckbox();
}

// 4. Usines Concrètes
class WinFactory implements GUIFactory {
    public Button createButton() { return new WinButton(); }
    public Checkbox createCheckbox() { return new WinCheckbox(); }
}

class MacFactory implements GUIFactory {
    public Button createButton() { return new MacButton(); }
    public Checkbox createCheckbox() { return new MacCheckbox(); }
}

// 5. Code Client (utilisant uniquement les abstractions)
class Application {
    private Button button;
    private Checkbox checkbox;

    public Application(GUIFactory factory) {
        // La fabrique garantit que le bouton et la case à cocher appartiennent à la même famille
        this.button = factory.createButton();
        this.checkbox = factory.createCheckbox();
    }

    public void paint() {
        button.render();
        checkbox.render();
    }
}

// Démonstration d'utilisation
public class Main {
    public static void main(String[] args) {
        String currentOS = "macOS"; // Viendrait du système au démarrage

        GUIFactory factory;
        if (currentOS.equalsIgnoreCase("Windows")) {
            factory = new WinFactory();
        } else {
            factory = new MacFactory();
        }

        Application app = new Application(factory);
        app.paint();
    }
}
```

---

## Cas 2 : Couche d'Accès aux Données Multi-Bases (Database Access Layer)

### 1. Situation / Contexte
Un logiciel de gestion d'entreprise doit pouvoir fonctionner avec différents SGBD (PostgreSQL, MySQL ou Oracle) selon l'infrastructure choisie par le client.

### 2. Le Problème
Pour effectuer des opérations en base de données, l'application a besoin d'un ensemble d'objets cohérents : une **Connexion**, une **Commande** (pour exécuter des requêtes), et un **Lecteur** (pour parcourir les résultats). Tenter d'exécuter une `PostgreSQLCommand` sur une `MySQLConnection` provoquera une erreur critique.

### 3. La Solution
Créer une `DatabaseFactory` abstraite déclarant des méthodes de création pour chaque élément de la suite d'outils (`createConnection()`, `createCommand()`). Les usines concrètes (`PostgreSQLFactory`, `MySQLFactory`) s'assurent que tous les objets produits appartiennent au même dialecte de base de données.

### 4. Code d'illustration (Java)

```java
// 1. Interfaces des Produits
interface Connection {
    void open();
}

interface Command {
    void execute(String query);
}

// 2. Produits Concrets PostgreSQL
class PostgreSQLConnection implements Connection {
    public void open() { System.out.println("Connexion au serveur PostgreSQL établie."); }
}

class PostgreSQLCommand implements Command {
    public void execute(String query) { System.out.println("Exécution SQL (dialecte PL/pgSQL) : " + query); }
}

// 2. Produits Concrets MySQL
class MySQLConnection implements Connection {
    public void open() { System.out.println("Connexion au serveur MySQL établie."); }
}

class MySQLCommand implements Command {
    public void execute(String query) { System.out.println("Exécution SQL (dialecte MySQL) : " + query); }
}

// 3. Interface de l'Abstract Factory
interface DatabaseFactory {
    Connection createConnection();
    Command createCommand();
}

// 4. Usines Concrètes
class PostgreSQLFactory implements DatabaseFactory {
    public Connection createConnection() { return new PostgreSQLConnection(); }
    public Command createCommand() { return new PostgreSQLCommand(); }
}

class MySQLFactory implements DatabaseFactory {
    public Connection createConnection() { return new MySQLConnection(); }
    public Command createCommand() { return new MySQLCommand(); }
}

// 5. Code Client
class DataService {
    private Connection connection;
    private Command command;

    public DataService(DatabaseFactory dbFactory) {
        this.connection = dbFactory.createConnection();
        this.command = dbFactory.createCommand();
    }

    public void runQuery(String sql) {
        connection.open();
        command.execute(sql);
    }
}

// Démonstration d'utilisation
public class MainDb {
    public static void main(String[] args) {
        // Configuration de l'application (ex. fichier application.properties)
        String dbType = "POSTGRESQL"; 

        DatabaseFactory factory;
        if (dbType.equalsIgnoreCase("POSTGRESQL")) {
            factory = new PostgreSQLFactory();
        } else {
            factory = new MySQLFactory();
        }

        DataService service = new DataService(factory);
        service.runQuery("SELECT * FROM users;");
    }
}
```

---

## Cas 3 : Moteur de Rendu pour Moteur de Jeu Vidéo (Rendering Pipeline)

### 1. Situation / Contexte
Un moteur de jeu 3D (comme Unreal Engine ou Unity) doit supporter différentes API graphiques de bas niveau selon la plateforme cible : **DirectX 12** sur Windows/Xbox, **Vulkan** sur Android/PC, ou **Metal** sur macOS/iOS.

### 2. Le Problème
Le rendu d'une scène 3D nécessite de manipuler conjointement des **Textures**, des **Shaders** (programmes de rendu) et des **Buffers d'instructions**. Chaque API graphique a une gestion mémoire et une structure de structures internes totalement distinctes. Si le moteur tente de lier un Shader compilé pour DirectX à un Buffer d'instructions préparé pour Vulkan, le pilote graphique plantera instantanément.

### 3. La Solution
Le moteur graphique définit une interface d'usine de rendu `RenderFactory`. En fonction de la carte graphique et de la plateforme, le moteur initialise la fabrique correspondante (`DirectXFactory`, `VulkanFactory` ou `MetalFactory`). Tous les sous-systèmes du jeu (moteur physique, gestionnaire d'effets visuels) utilisent cette usine pour fabriquer des objets de rendu sans jamais se soucier de l'API graphique sous-jacente.