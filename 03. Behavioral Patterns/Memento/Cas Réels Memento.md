# Cas d'Utilisation Réels : Memento (Mémento)

Voici 3 scénarios d'architecture logicielle couramment rencontrés en entreprise (et dans les sujets d'examen) illustrant l'application concrète du patron **Memento** avec la séparation stricte des rôles (`interface Memento`, `Originator`, `ConcreteMemento` encapsulé, `Caretaker`).

## Cas 1 : Système de Sauvegarde de Partie dans un Jeu Vidéo (Save / Load Checkpoints)

### Contexte Métier

Dans un jeu de rôle (RPG), le joueur progresse à travers différents niveaux en modifiant ses **points de vie (`health`)**, son **score (`score`)** et sa **position (`level`)**. Avant un combat difficile ou à chaque point de passage (*checkpoint*), le jeu doit créer une sauvegarde afin de permettre au joueur de recharger exactement cet état en cas d'échec, sans jamais permettre à un module externe de tricher en modifiant les points de vie dans la sauvegarde.

### Pourquoi Memento ?

La classe `GameCharacter` (`Originator`) est la seule à pouvoir créer et lire l'objet interne `CharacterSnapshot` (`ConcreteMemento`). Le gestionnaire de sauvegardes (`SaveSlotManager` / `Caretaker`) stocke simplement des références vers l'interface restreinte `GameMemento` indexées par nom de sauvegarde.

### Implémentation Java

```java
import java.util.HashMap;
import java.util.Map;

// ===================================================
// 1. INTERFACE MEMENTO (Vue restreinte / opaque)
// ===================================================
// Le Caretaker ne voit que les métadonnées (le nom du checkpoint).
interface GameMemento {
    String getCheckpointName();
}

// ===================================================
// 2. ORIGINATOR (Le personnage du jeu)
// ===================================================
class GameCharacter {
    private String level;
    private int health;
    private int score;

    public GameCharacter(String level, int health, int score) {
        this.level = level;
        this.health = health;
        this.score = score;
    }

    public void play(String newLevel, int healthDelta, int scoreDelta) {
        this.level = newLevel;
        this.health = Math.max(0, this.health + healthDelta);
        this.score += scoreDelta;
        System.out.println("[Héros] Niveau: " + level + " | Vie: " + health + " | Score: " + score);
    }

    // Crée un instantané immuable de l'état interne actuel
    public GameMemento saveCheckpoint(String checkpointName) {
        return new CharacterSnapshot(checkpointName, level, health, score);
    }

    // Restaure l'état interne à partir d'un instantané
    public void loadCheckpoint(GameMemento memento) {
        if (memento instanceof CharacterSnapshot snapshot) {
            this.level = snapshot.level;
            this.health = snapshot.health;
            this.score = snapshot.score;
            System.out.println("[Héros] Partie rechargée ('" + snapshot.getCheckpointName()
                    + "') -> Niveau: " + level + " | Vie: " + health + " | Score: " + score);
        }
    }

    // Classe interne privée (ConcreteMemento) : encapsulation garantie !
    private static class CharacterSnapshot implements GameMemento {
        private final String checkpointName;
        private final String level;
        private final int health;
        private final int score;

        private CharacterSnapshot(String checkpointName, String level, int health, int score) {
            this.checkpointName = checkpointName;
            this.level = level;
            this.health = health;
            this.score = score;
        }

        @Override
        public String getCheckpointName() {
            return checkpointName;
        }
    }
}

// ===================================================
// 3. CARETAKER (Le gestionnaire d'emplacements de sauvegarde)
// ===================================================
class SaveSlotManager {
    private final Map<String, GameMemento> slots = new HashMap<>();

    public void save(String slotName, GameCharacter character) {
        slots.put(slotName, character.saveCheckpoint(slotName));
        System.out.println("  -> [SaveManager] Sauvegarde enregistrée dans '" + slotName + "'.");
    }

    public void load(String slotName, GameCharacter character) {
        GameMemento memento = slots.get(slotName);
        if (memento != null) {
            character.loadCheckpoint(memento);
        } else {
            System.out.println("  -> [SaveManager] Aucune sauvegarde trouvée pour '" + slotName + "'.");
        }
    }
}

// ===================================================
// 4. CLIENT
// ===================================================
public class RpgGameApp {
    public static void main(String[] args) {
        GameCharacter hero = new GameCharacter("Forêt", 100, 500);
        SaveSlotManager saves = new SaveSlotManager();

        // Sauvegarde avant le boss
        saves.save("Avant_Boss", hero);

        // Le joueur subit de lourds dégâts
        hero.play("Donjon du Boss", -95, 100);
        hero.play("Donjon du Boss", -10, 0); // Défaite (Vie: 0)

        // Chargement du checkpoint
        System.out.println("\n--- Chargement de la sauvegarde ---");
        saves.load("Avant_Boss", hero);
    }
}
```

## Cas 2 : Éditeur Graphique / CAO avec Historique Annuler / Rétablir (Undo / Redo)

### Contexte Métier

Dans un logiciel de dessin vectoriel (type Figma ou Illustrator), l'utilisateur déplace une forme, change sa couleur et ajuste sa taille. Il doit pouvoir revenir en arrière avec **Ctrl+Z (`Undo`)** et annuler son annulation avec **Ctrl+Y (`Redo`)**.

### Pourquoi Memento ?

Le gestionnaire d'historique (`CanvasHistory`) maintient deux piles : `undoStack` et `redoStack`. Avant chaque modification majeure, un instantané immuable de la forme (`ShapeCanvas`) est empilé dans `undoStack`. Le `Caretaker` n'a jamais besoin de connaître les coordonnées `(x, y)` ni le code hexadécimal de la couleur.

### Implémentation Java

```java
import java.util.Stack;

// ===================================================
// 1. INTERFACE MEMENTO
// ===================================================
interface CanvasMemento {
    String getTimestampLabel();
}

// ===================================================
// 2. ORIGINATOR (Le canevas graphique)
// ===================================================
class ShapeCanvas {
    private int x;
    private int y;
    private String color;

    public ShapeCanvas(int x, int y, String color) {
        this.x = x;
        this.y = y;
        this.color = color;
    }

    public void updateShape(int x, int y, String color) {
        this.x = x;
        this.y = y;
        this.color = color;
        System.out.println("[Canvas] Forme -> Position(" + x + ", " + y + "), Couleur: " + color);
    }

    public CanvasMemento createSnapshot(String label) {
        return new ShapeSnapshot(label, x, y, color);
    }

    public void restoreSnapshot(CanvasMemento memento) {
        if (memento instanceof ShapeSnapshot snap) {
            this.x = snap.x;
            this.y = snap.y;
            this.color = snap.color;
            System.out.println("[Canvas] Restauré -> Position(" + x + ", " + y + "), Couleur: " + color);
        }
    }

    private static class ShapeSnapshot implements CanvasMemento {
        private final String label;
        private final int x;
        private final int y;
        private final String color;

        private ShapeSnapshot(String label, int x, int y, String color) {
            this.label = label;
            this.x = x;
            this.y = y;
            this.color = color;
        }

        @Override
        public String getTimestampLabel() {
            return label;
        }
    }
}

// ===================================================
// 3. CARETAKER (Double pile Undo / Redo)
// ===================================================
class CanvasHistory {
    private final Stack<CanvasMemento> undoStack = new Stack<>();
    private final Stack<CanvasMemento> redoStack = new Stack<>();

    public void saveState(ShapeCanvas canvas, String label) {
        undoStack.push(canvas.createSnapshot(label));
        redoStack.clear(); // Toute nouvelle action invalide l'historique Redo
    }

    public void undo(ShapeCanvas canvas) {
        if (!undoStack.isEmpty()) {
            // Sauvegarde l'état actuel dans Redo avant de revenir en arrière
            redoStack.push(canvas.createSnapshot("Avant Undo"));
            CanvasMemento previous = undoStack.pop();
            System.out.println("  -> [Undo] Retour à : " + previous.getTimestampLabel());
            canvas.restoreSnapshot(previous);
        }
    }

    public void redo(ShapeCanvas canvas) {
        if (!redoStack.isEmpty()) {
            undoStack.push(canvas.createSnapshot("Avant Redo"));
            CanvasMemento next = redoStack.pop();
            System.out.println("  -> [Redo] Rétablissement de l'état suivant");
            canvas.restoreSnapshot(next);
        }
    }
}

// ===================================================
// 4. CLIENT
// ===================================================
public class VectorEditorApp {
    public static void main(String[] args) {
        ShapeCanvas canvas = new ShapeCanvas(0, 0, "Bleu");
        CanvasHistory history = new CanvasHistory();

        history.saveState(canvas, "Initial");
        canvas.updateShape(10, 25, "Rouge");

        history.saveState(canvas, "Déplacé Rouge");
        canvas.updateShape(50, 80, "Vert");

        System.out.println("\n--- Ctrl+Z ---");
        history.undo(canvas);

        System.out.println("\n--- Ctrl+Y ---");
        history.redo(canvas);
    }
}
```

## Cas 3 : Configuration de Serveur avec Retour Arrière Transactionnel (Config Rollback)

### Contexte Métier

Lors de l'administration d'un serveur cloud ou d'une base de données, un administrateur modifie plusieurs paramètres critiques (`port`, `maxConnections`, `sslEnabled`). Si la nouvelle configuration échoue au test de santé (*health check*), le système doit **automatiquement restaurer la dernière configuration valide** sans exposer les paramètres sensibles à l'outil de déploiement.

### Pourquoi Memento ?

Le service de déploiement (`ConfigDeploymentManager` / `Caretaker`) prend un instantané avant d'appliquer les modifications. En cas d'échec de validation, il demande simplement au serveur (`ServerConfiguration` / `Originator`) de se restaurer à partir de cet instantané.

### Implémentation Java

```java
// ===================================================
// 1. INTERFACE MEMENTO
// ===================================================
interface ConfigMemento {
    String getVersionTag();
}

// ===================================================
// 2. ORIGINATOR (Configuration du serveur)
// ===================================================
class ServerConfiguration {
    private int port;
    private int maxConnections;
    private boolean sslEnabled;

    public ServerConfiguration(int port, int maxConnections, boolean sslEnabled) {
        this.port = port;
        this.maxConnections = maxConnections;
        this.sslEnabled = sslEnabled;
    }

    public void applyChanges(int port, int maxConnections, boolean sslEnabled) {
        this.port = port;
        this.maxConnections = maxConnections;
        this.sslEnabled = sslEnabled;
        System.out.println("[Serveur] Config appliquée -> port=" + port
                + ", maxConn=" + maxConnections + ", SSL=" + sslEnabled);
    }

    public boolean runHealthCheck() {
        // Simulation d'une règle de validation : SSL obligatoire sur le port 443
        return !(port == 443 && !sslEnabled);
    }

    public ConfigMemento takeBackup(String versionTag) {
        return new ConfigSnapshot(versionTag, port, maxConnections, sslEnabled);
    }

    public void rollbackTo(ConfigMemento memento) {
        if (memento instanceof ConfigSnapshot snap) {
            this.port = snap.port;
            this.maxConnections = snap.maxConnections;
            this.sslEnabled = snap.sslEnabled;
            System.out.println("[Serveur] Rollback effectué vers '" + snap.getVersionTag()
                    + "' -> port=" + port + ", maxConn=" + maxConnections + ", SSL=" + sslEnabled);
        }
    }

    private static class ConfigSnapshot implements ConfigMemento {
        private final String versionTag;
        private final int port;
        private final int maxConnections;
        private final boolean sslEnabled;

        private ConfigSnapshot(String versionTag, int port, int maxConnections, boolean sslEnabled) {
            this.versionTag = versionTag;
            this.port = port;
            this.maxConnections = maxConnections;
            this.sslEnabled = sslEnabled;
        }

        @Override
        public String getVersionTag() {
            return versionTag;
        }
    }
}

// ===================================================
// 3. CARETAKER (Orchestrateur de déploiement)
// ===================================================
class ConfigDeploymentManager {
    private ConfigMemento lastStableBackup;

    public void createStablePoint(ServerConfiguration server, String tag) {
        this.lastStableBackup = server.takeBackup(tag);
        System.out.println("[DeployManager] Point de restauration stable créé : " + tag);
    }

    public void verifyOrRollback(ServerConfiguration server) {
        if (!server.runHealthCheck()) {
            System.out.println("[DeployManager] ÉCHEC du Health Check ! Déclenchement du rollback...");
            server.rollbackTo(lastStableBackup);
        } else {
            System.out.println("[DeployManager] Health Check réussi. Configuration validée.");
        }
    }
}

// ===================================================
// 4. CLIENT
// ===================================================
public class ServerAdminApp {
    public static void main(String[] args) {
        ServerConfiguration server = new ServerConfiguration(443, 500, true);
        ConfigDeploymentManager deployer = new ConfigDeploymentManager();

        deployer.createStablePoint(server, "v1.0-prod");

        // Tentative de mise à jour invalide (port 443 sans SSL)
        server.applyChanges(443, 1000, false);
        deployer.verifyOrRollback(server);
    }
}
```
