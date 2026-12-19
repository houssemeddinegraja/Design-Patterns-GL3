# Cas d'Utilisation Réels : State (État)

Voici 3 scénarios d'architecture logicielle couramment rencontrés en entreprise (et dans les sujets d'examen) illustrant l'application concrète du patron **State** avec la séparation stricte des rôles (`interface State`, `abstract class BaseState`, `ConcreteStates`, `Context`).

## Cas 1 : Lecteur Audio / Multimédia (Play, Pause, Verrouillé)

### Contexte Métier

Un lecteur audio mobile possède trois boutons physiques principaux : **Play/Pause**, **Suivant** et **Verrouiller**. Le comportement de chaque bouton dépend directement de l'état courant du lecteur :

* **État `ReadyState` (Prêt/En pause) :** Appuyer sur *Play* lance la lecture et bascule vers `PlayingState`.
* **État `PlayingState` (En lecture) :** Appuyer sur *Play* met en pause et bascule vers `ReadyState`.
* **État `LockedState` (Verrouillé) :** Tous les boutons de lecture sont ignorés tant que l'utilisateur n'a pas déverrouillé l'écran.

### Pourquoi State ?

Sans le patron **State**, chaque méthode (`clickPlay()`, `clickNext()`, `clickLock()`) contiendrait un bloc `switch(currentState)` dupliqué. Avec **State**, chaque état encapsule proprement les réactions autorisées et déclenche lui-même les transitions.

### Implémentation Java

```java
// ===================================================
// 1. INTERFACE STATE (Contrat des actions du lecteur)
// ===================================================
interface PlayerState {
    void clickPlay();
    void clickNext();
    void clickLock();
}

// ===================================================
// 2. CLASSE ABSTRAITE BASESTATE (Logique commune)
// ===================================================
// Factorise la référence vers le contexte (AudioPlayer) pour les transitions.
abstract class BasePlayerState implements PlayerState {
    protected AudioPlayer player;

    public BasePlayerState(AudioPlayer player) {
        this.player = player;
    }

    @Override
    public void clickNext() {
        System.out.println("  [Lecteur] Action 'Suivant' ignorée dans cet état.");
    }
}

// ===================================================
// 3. CONCRETE STATES (Comportements et transitions)
// ===================================================
class ReadyState extends BasePlayerState {
    public ReadyState(AudioPlayer player) {
        super(player);
    }

    @Override
    public void clickPlay() {
        System.out.println("[Ready] Démarrage de la lecture audio...");
        player.changeState(new PlayingState(player));
    }

    @Override
    public void clickLock() {
        System.out.println("[Ready] Verrouillage du lecteur.");
        player.changeState(new LockedState(player));
    }
}

class PlayingState extends BasePlayerState {
    public PlayingState(AudioPlayer player) {
        super(player);
    }

    @Override
    public void clickPlay() {
        System.out.println("[Playing] Mise en pause de la musique.");
        player.changeState(new ReadyState(player));
    }

    @Override
    public void clickNext() {
        System.out.println("[Playing] Passage à la piste suivante.");
    }

    @Override
    public void clickLock() {
        System.out.println("[Playing] Lecteur verrouillé (la musique continue).");
        player.changeState(new LockedState(player));
    }
}

class LockedState extends BasePlayerState {
    public LockedState(AudioPlayer player) {
        super(player);
    }

    @Override
    public void clickPlay() {
        System.out.println("[Locked] Impossible : écran verrouillé.");
    }

    @Override
    public void clickLock() {
        System.out.println("[Locked] Déverrouillage du lecteur.");
        player.changeState(new ReadyState(player));
    }
}

// ===================================================
// 4. CONTEXT (Le lecteur audio)
// ===================================================
class AudioPlayer {
    private PlayerState state;

    public AudioPlayer() {
        this.state = new ReadyState(this); // État initial
    }

    public void changeState(PlayerState newState) {
        this.state = newState;
    }

    public void clickPlay() { state.clickPlay(); }
    public void clickNext() { state.clickNext(); }
    public void clickLock() { state.clickLock(); }
}

// ===================================================
// 5. CLIENT
// ===================================================
public class AudioPlayerApp {
    public static void main(String[] args) {
        AudioPlayer player = new AudioPlayer();

        player.clickPlay(); // Ready -> Playing
        player.clickNext(); // Piste suivante
        player.clickLock(); // Playing -> Locked
        player.clickPlay(); // Ignoré (verrouillé)
        player.clickLock(); // Locked -> Ready
        player.clickPlay(); // Ready -> Playing
    }
}
```

## Cas 2 : Cycle de Vie d'une Commande E-Commerce

### Contexte Métier

Sur un site de vente en ligne, une commande (`Order`) suit un workflow strict :
**`Nouvelle` -> `Payée` -> `Expédiée` -> `Livrée`** (avec possibilité d'annulation **`Annulée`** uniquement avant l'expédition).

### Pourquoi State ?

Chaque état contrôle quelles transitions sont légales : il est impossible de payer une commande déjà annulée, ni d'annuler une commande déjà expédiée. Ces règles métier sont isolées dans chaque classe d'état.

### Implémentation Java

```java
// ===================================================
// 1. INTERFACE STATE
// ===================================================
interface OrderState {
    void pay();
    void ship();
    void cancel();
}

// ===================================================
// 2. CLASSE ABSTRAITE BASESTATE
// ===================================================
abstract class BaseOrderState implements OrderState {
    protected OrderContext order;

    public BaseOrderState(OrderContext order) {
        this.order = order;
    }

    @Override
    public void pay() {
        System.out.println("  [Erreur] Paiement impossible dans l'état actuel.");
    }

    @Override
    public void ship() {
        System.out.println("  [Erreur] Expédition impossible dans l'état actuel.");
    }

    @Override
    public void cancel() {
        System.out.println("  [Erreur] Annulation impossible dans l'état actuel.");
    }
}

// ===================================================
// 3. CONCRETE STATES
// ===================================================
class NewOrderState extends BaseOrderState {
    public NewOrderState(OrderContext order) {
        super(order);
    }

    @Override
    public void pay() {
        System.out.println("[Nouvelle] Paiement validé ! La commande passe en préparation.");
        order.changeState(new PaidOrderState(order));
    }

    @Override
    public void cancel() {
        System.out.println("[Nouvelle] Commande annulée avant paiement.");
        order.changeState(new CancelledOrderState(order));
    }
}

class PaidOrderState extends BaseOrderState {
    public PaidOrderState(OrderContext order) {
        super(order);
    }

    @Override
    public void ship() {
        System.out.println("[Payée] Colis remis au transporteur !");
        order.changeState(new ShippedOrderState(order));
    }

    @Override
    public void cancel() {
        System.out.println("[Payée] Commande annulée et remboursement déclenché.");
        order.changeState(new CancelledOrderState(order));
    }
}

class ShippedOrderState extends BaseOrderState {
    public ShippedOrderState(OrderContext order) {
        super(order);
    }
    // Ne redéfinit aucune action : impossible de payer, ré-expédier ou annuler.
}

class CancelledOrderState extends BaseOrderState {
    public CancelledOrderState(OrderContext order) {
        super(order);
    }
}

// ===================================================
// 4. CONTEXT
// ===================================================
class OrderContext {
    private OrderState currentState;

    public OrderContext() {
        this.currentState = new NewOrderState(this);
    }

    public void changeState(OrderState newState) {
        this.currentState = newState;
    }

    public void pay() { currentState.pay(); }
    public void ship() { currentState.ship(); }
    public void cancel() { currentState.cancel(); }
}

// ===================================================
// 5. CLIENT
// ===================================================
public class EcommerceOrderApp {
    public static void main(String[] args) {
        OrderContext order = new OrderContext();

        order.ship();   // Refusé : pas encore payée
        order.pay();    // New -> Paid
        order.ship();   // Paid -> Shipped
        order.cancel(); // Refusé : déjà expédiée
    }
}
```

## Cas 3 : Distributeur Automatique de Boissons (Vending Machine)

### Contexte Métier

Un distributeur automatique réagit aux actions **`insertCoin()`** (insérer une pièce) et **`dispense()`** (délivrer la boisson) selon deux états principaux :
* **`NoCoinState` (Sans pièce)** : Attend une pièce avant de pouvoir distribuer.
* **`HasCoinState` (Avec pièce)** : Permet de délivrer la boisson puis retourne automatiquement à `NoCoinState`.

### Pourquoi State ?

La machine délègue toute la logique à son état courant. Si l'on ajoute demain un état **`SoldOutState` (Rupture de stock)**, il suffit de créer une nouvelle classe héritant de `BaseVendingState` sans toucher au code des autres états.

### Implémentation Java

```java
// ===================================================
// 1. INTERFACE STATE
// ===================================================
interface VendingState {
    void insertCoin();
    void dispense();
}

// ===================================================
// 2. CLASSE ABSTRAITE BASESTATE
// ===================================================
abstract class BaseVendingState implements VendingState {
    protected VendingMachine machine;

    public BaseVendingState(VendingMachine machine) {
        this.machine = machine;
    }
}

// ===================================================
// 3. CONCRETE STATES
// ===================================================
class NoCoinState extends BaseVendingState {
    public NoCoinState(VendingMachine machine) {
        super(machine);
    }

    @Override
    public void insertCoin() {
        System.out.println("[Sans Pièce] Pièce acceptée. Vous pouvez choisir votre boisson.");
        machine.changeState(new HasCoinState(machine));
    }

    @Override
    public void dispense() {
        System.out.println("[Sans Pièce] Veuillez d'abord insérer une pièce.");
    }
}

class HasCoinState extends BaseVendingState {
    public HasCoinState(VendingMachine machine) {
        super(machine);
    }

    @Override
    public void insertCoin() {
        System.out.println("[Avec Pièce] Une pièce est déjà insérée.");
    }

    @Override
    public void dispense() {
        System.out.println("[Avec Pièce] Boisson distribuée ! Merci.");
        machine.changeState(new NoCoinState(machine));
    }
}

// ===================================================
// 4. CONTEXT
// ===================================================
class VendingMachine {
    private VendingState state;

    public VendingMachine() {
        this.state = new NoCoinState(this);
    }

    public void changeState(VendingState newState) {
        this.state = newState;
    }

    public void insertCoin() { state.insertCoin(); }
    public void dispense() { state.dispense(); }
}

// ===================================================
// 5. CLIENT
// ===================================================
public class VendingMachineApp {
    public static void main(String[] args) {
        VendingMachine machine = new VendingMachine();

        machine.dispense();   // Refusé : pas de pièce
        machine.insertCoin(); // NoCoin -> HasCoin
        machine.insertCoin(); // Refusé : déjà une pièce
        machine.dispense();   // HasCoin -> NoCoin
    }
}
```
