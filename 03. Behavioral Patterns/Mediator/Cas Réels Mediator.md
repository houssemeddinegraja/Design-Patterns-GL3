# Cas d'Utilisation Réels : Mediator (Médiateur)

Voici 3 scénarios d'architecture logicielle couramment rencontrés en entreprise (et dans les sujets d'examen) illustrant l'application concrète du patron **Mediator** avec la séparation stricte des rôles (`interface Mediator`, `ConcreteMediator`, `abstract class Component`, `ConcreteComponents`).

## Cas 1 : Salon de Discussion en Ligne (Chat Room)

### Contexte Métier

Dans une application de messagerie instantanée (type Slack, Discord ou Teams), de nombreux utilisateurs (`User`) peuvent s'envoyer des messages dans un salon commun ou en privé. Si chaque utilisateur devait maintenir une liste de références directes vers tous les autres utilisateurs du salon, la gestion des connexions/déconnexions et du routage des messages deviendrait ingérable.

### Pourquoi Mediator ?

Le salon de discussion (`ChatRoom`) joue le rôle de **Médiateur central**. Chaque utilisateur ne connaît que l'interface `ChatMediator` et y envoie ses messages. Le médiateur se charge ensuite de diffuser le message à tous les autres participants inscrits (sauf l'expéditeur).

### Implémentation Java

```java
import java.util.ArrayList;
import java.util.List;

// ===================================================
// 1. INTERFACE MEDIATOR (Contrat du salon de chat)
// ===================================================
interface ChatMediator {
    void registerUser(ChatUser user);
    void sendMessage(String message, ChatUser sender);
}

// ===================================================
// 2. CLASSE ABSTRAITE COMPONENT (Base d'un utilisateur)
// ===================================================
abstract class ChatUser {
    protected ChatMediator mediator; // Référence unique vers le médiateur
    protected String name;

    public ChatUser(ChatMediator mediator, String name) {
        this.mediator = mediator;
        this.name = name;
    }

    public String getName() { return name; }

    public abstract void send(String message);
    public abstract void receive(String message, String senderName);
}

// ===================================================
// 3. CONCRETE COMPONENT (Utilisateur standard)
// ===================================================
class StandardUser extends ChatUser {
    public StandardUser(ChatMediator mediator, String name) {
        super(mediator, name);
    }

    @Override
    public void send(String message) {
        System.out.println("[" + name + " envoie] : " + message);
        mediator.sendMessage(message, this); // Délègue la diffusion au médiateur
    }

    @Override
    public void receive(String message, String senderName) {
        System.out.println("  -> [" + name + " reçoit de " + senderName + "] : " + message);
    }
}

// ===================================================
// 4. CONCRETE MEDIATOR (Le salon de discussion)
// ===================================================
class ChatRoom implements ChatMediator {
    private final List<ChatUser> users = new ArrayList<>();

    @Override
    public void registerUser(ChatUser user) {
        users.add(user);
        System.out.println("[ChatRoom] " + user.getName() + " a rejoint le salon.");
    }

    @Override
    public void sendMessage(String message, ChatUser sender) {
        for (ChatUser user : users) {
            // On ne renvoie pas le message à son propre expéditeur
            if (user != sender) {
                user.receive(message, sender.getName());
            }
        }
    }
}

// ===================================================
// 5. CLIENT
// ===================================================
public class ChatApplication {
    public static void main(String[] args) {
        ChatMediator chatRoom = new ChatRoom();

        ChatUser alice = new StandardUser(chatRoom, "Alice");
        ChatUser bob = new StandardUser(chatRoom, "Bob");
        ChatUser charlie = new StandardUser(chatRoom, "Charlie");

        chatRoom.registerUser(alice);
        chatRoom.registerUser(bob);
        chatRoom.registerUser(charlie);

        System.out.println("\n--- Échange dans le salon ---");
        alice.send("Salut tout le monde, prêt pour l'examen INSAT ?");
    }
}
```

## Cas 2 : Tour de Contrôle Aérienne (Air Traffic Control)

### Contexte Métier

Dans un aéroport, plusieurs avions (`Aircraft`) demandent simultanément à atterrir ou à décoller sur une piste unique. La sécurité impose qu'aucun avion ne communique directement avec les autres appareils pour négocier la priorité, car une information manquante ou contradictoire provoquerait une collision.

### Pourquoi Mediator ?

La **Tour de Contrôle (`ControlTower`)** centralise l'état de la piste (`runwayAvailable`). Chaque avion envoie simplement ses requêtes (`requestLanding()`, `notifyLanded()`) au médiateur, qui autorise ou met en attente les appareils selon l'occupation réelle de la piste.

### Implémentation Java

```java
// ===================================================
// 1. INTERFACE MEDIATOR (Contrat de la tour de contrôle)
// ===================================================
interface AirTrafficMediator {
    void requestLanding(Aircraft aircraft);
    void notifyRunwayCleared(Aircraft aircraft);
}

// ===================================================
// 2. CLASSE ABSTRAITE COMPONENT (Base d'un aéronef)
// ===================================================
abstract class Aircraft {
    protected AirTrafficMediator tower;
    protected String callSign;

    public Aircraft(AirTrafficMediator tower, String callSign) {
        this.tower = tower;
        this.callSign = callSign;
    }

    public String getCallSign() { return callSign; }

    public abstract void requestLanding();
    public abstract void receiveClearance(String message);
}

// ===================================================
// 3. CONCRETE COMPONENT (Avion de ligne)
// ===================================================
class CommercialFlight extends Aircraft {
    public CommercialFlight(AirTrafficMediator tower, String callSign) {
        super(tower, callSign);
    }

    @Override
    public void requestLanding() {
        System.out.println("[" + callSign + "] Demande d'autorisation d'atterrissage...");
        tower.requestLanding(this);
    }

    @Override
    public void receiveClearance(String message) {
        System.out.println("  -> [" + callSign + " reçoit] : " + message);
    }
}

// ===================================================
// 4. CONCRETE MEDIATOR (La tour de contrôle)
// ===================================================
class ControlTower implements AirTrafficMediator {
    private boolean runwayAvailable = true;

    @Override
    public void requestLanding(Aircraft aircraft) {
        if (runwayAvailable) {
            runwayAvailable = false;
            aircraft.receiveClearance("AUTORISÉ à atterrir sur la piste 1.");
        } else {
            aircraft.receiveClearance("EN ATTENTE : la piste 1 est actuellement occupée.");
        }
    }

    @Override
    public void notifyRunwayCleared(Aircraft aircraft) {
        runwayAvailable = true;
        System.out.println("[Tour de Contrôle] Piste 1 libérée par " + aircraft.getCallSign() + ".");
    }
}

// ===================================================
// 5. CLIENT
// ===================================================
public class AirportSimulation {
    public static void main(String[] args) {
        AirTrafficMediator tower = new ControlTower();

        Aircraft flight1 = new CommercialFlight(tower, "TU-716");
        Aircraft flight2 = new CommercialFlight(tower, "AF-1184");

        flight1.requestLanding();
        flight2.requestLanding(); // Sera mis en attente car TU-716 occupe la piste

        tower.notifyRunwayCleared(flight1);
        flight2.requestLanding(); // Maintenant autorisé
    }
}
```

## Cas 3 : Écosystème Domotique Centralisé (Smart Home Hub)

### Contexte Métier

Une maison connectée regroupe des capteurs et des actionneurs indépendants : un **capteur de mouvement**, une **caméra de sécurité**, un **système d'éclairage** et une **alarme**. Lorsqu'un mouvement est détecté la nuit, il faut allumer les lumières, déclencher l'enregistrement vidéo et armer l'alarme.

### Pourquoi Mediator ?

Sans médiateur, le capteur de mouvement devrait connaître et appeler directement les classes `Light`, `Camera` et `Alarm`. En utilisant une centrale domotique (`SmartHomeHub`), chaque appareil ne signale son changement d'état qu'au Hub, ce qui permet de changer facilement les scénarios d'automatisation sans reprogrammer les capteurs.

### Implémentation Java

```java
// ===================================================
// 1. INTERFACE MEDIATOR
// ===================================================
interface SmartHomeMediator {
    void onEvent(SmartDevice sender, String event);
}

// ===================================================
// 2. CLASSE ABSTRAITE COMPONENT
// ===================================================
abstract class SmartDevice {
    protected SmartHomeMediator hub;

    public SmartDevice(SmartHomeMediator hub) {
        this.hub = hub;
    }
}

// ===================================================
// 3. CONCRETE COMPONENTS (Capteurs et Actionneurs)
// ===================================================
class MotionSensor extends SmartDevice {
    public MotionSensor(SmartHomeMediator hub) { super(hub); }

    public void detectMotion() {
        System.out.println("[Capteur Mouvement] Mouvement détecté dans le jardin !");
        hub.onEvent(this, "MOTION_DETECTED");
    }
}

class SecurityLight extends SmartDevice {
    public SecurityLight(SmartHomeMediator hub) { super(hub); }

    public void turnOn() {
        System.out.println("  -> [Éclairage] Projecteurs extérieurs ALLUMÉS.");
    }
}

class SecurityCamera extends SmartDevice {
    public SecurityCamera(SmartHomeMediator hub) { super(hub); }

    public void startRecording() {
        System.out.println("  -> [Caméra] Enregistrement vidéo DÉMARRÉ.");
    }
}

// ===================================================
// 4. CONCRETE MEDIATOR (Le Hub Domotique)
// ===================================================
class SmartHomeHub implements SmartHomeMediator {
    private MotionSensor sensor;
    private SecurityLight light;
    private SecurityCamera camera;

    public void setDevices(MotionSensor sensor, SecurityLight light, SecurityCamera camera) {
        this.sensor = sensor;
        this.light = light;
        this.camera = camera;
    }

    @Override
    public void onEvent(SmartDevice sender, String event) {
        if (sender == sensor && "MOTION_DETECTED".equals(event)) {
            System.out.println("[SmartHomeHub] Déclenchement du scénario d'intrusion :");
            light.turnOn();
            camera.startRecording();
        }
    }
}

// ===================================================
// 5. CLIENT
// ===================================================
public class SmartHomeMediatorApp {
    public static void main(String[] args) {
        SmartHomeHub hub = new SmartHomeHub();

        MotionSensor sensor = new MotionSensor(hub);
        SecurityLight light = new SecurityLight(hub);
        SecurityCamera camera = new SecurityCamera(hub);

        hub.setDevices(sensor, light, camera);

        sensor.detectMotion();
    }
}
```
