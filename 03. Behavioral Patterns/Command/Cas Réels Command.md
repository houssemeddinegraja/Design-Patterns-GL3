# Cas d'Utilisation Réels : Command (Commande)

Voici 3 scénarios d'architecture logicielle couramment rencontrés en entreprise (et dans les sujets d'examen) illustrant l'application concrète du patron **Command** avec la séparation stricte des rôles (`Command`, `ConcreteCommand`, `Receiver`, `Invoker`, `Client`).

---

## Cas 1 : Télécommande Domotique Programmable avec Macros et Annulation (Smart Home)

### Contexte Métier
Dans un système de maison connectée (*Smart Home*), une télécommande murale possède plusieurs emplacements programmables ainsi qu'un bouton global **« Annuler »** et un mode **« Scénario Nuit » (Macro)** qui exécute simultanément plusieurs actions (éteindre les lumières, verrouiller la porte, baisser le thermostat).

### Pourquoi Command ?
La télécommande (*Invoker*) ne doit pas dépendre des classes spécifiques des appareils connectés (`Light`, `DoorLock`, `Thermostat`). Chaque bouton est lié à un objet `Command` générique. De plus, une macro (`MacroCommand`) est simplement une commande composée d'une liste d'autres commandes (combinaison classique **Command + Composite**).

### Implémentation Java

```java
import java.util.List;
import java.util.Stack;

// ===================================================
// 1. RECEIVERS (Les appareils domotiques)
// ===================================================
class SmartLight {
    private final String location;
    public SmartLight(String location) { this.location = location; }
    public void turnOn() { System.out.println("[Lumière " + location + "] Allumée."); }
    public void turnOff() { System.out.println("[Lumière " + location + "] Éteinte."); }
}

class SmartDoorLock {
    public void lock() { System.out.println("[Porte d'entrée] Verrouillée."); }
    public void unlock() { System.out.println("[Porte d'entrée] Déverrouillée."); }
}

// ===================================================
// 2. INTERFACE COMMAND
// ===================================================
interface HomeCommand {
    void execute();
    void undo();
}

// ===================================================
// 3. CONCRETE COMMANDS (Actions unitaires + Macro)
// ===================================================
class LightOffCommand implements HomeCommand {
    private final SmartLight light;
    public LightOffCommand(SmartLight light) { this.light = light; }

    @Override
    public void execute() { light.turnOff(); }

    @Override
    public void undo() { light.turnOn(); }
}

class DoorLockCommand implements HomeCommand {
    private final SmartDoorLock door;
    public DoorLockCommand(SmartDoorLock door) { this.door = door; }

    @Override
    public void execute() { door.lock(); }

    @Override
    public void undo() { door.unlock(); }
}

// MacroCommand (Exécute et annule un lot de commandes)
class MacroCommand implements HomeCommand {
    private final List<HomeCommand> commands;
    public MacroCommand(List<HomeCommand> commands) { this.commands = commands; }

    @Override
    public void execute() {
        for (HomeCommand cmd : commands) {
            cmd.execute();
        }
    }

    @Override
    public void undo() {
        // Annulation dans l'ordre inverse d'exécution
        for (int i = commands.size() - 1; i >= 0; i--) {
            commands.get(i).undo();
        }
    }
}

// ===================================================
// 4. INVOKER (La télécommande domotique)
// ===================================================
class SmartRemoteControl {
    private final Stack<HomeCommand> history = new Stack<>();

    public void pressButton(HomeCommand command) {
        command.execute();
        history.push(command);
    }

    public void pressUndoButton() {
        if (!history.isEmpty()) {
            System.out.println("--- Annulation de la dernière action ---");
            history.pop().undo();
        }
    }
}

// ===================================================
// 5. CLIENT
// ===================================================
public class SmartHomeApp {
    public static void main(String[] args) {
        SmartLight livingRoomLight = new SmartLight("Salon");
        SmartDoorLock frontDoor = new SmartDoorLock();

        HomeCommand nightModeMacro = new MacroCommand(List.of(
            new LightOffCommand(livingRoomLight),
            new DoorLockCommand(frontDoor)
        ));

        SmartRemoteControl remote = new SmartRemoteControl();
        System.out.println("--- Activation du Scénario Nuit ---");
        remote.pressButton(nightModeMacro);

        remote.pressUndoButton();
    }
}
```

---

## Cas 2 : File d'Attente de Tâches Asynchrones (Job Queue / Worker Pool)

### Contexte Métier
Dans une application web de e-commerce, lorsqu'un client valide sa commande, plusieurs tâches lourdes doivent être traitées en arrière-plan sans ralentir la réponse HTTP : générer la facture PDF, envoyer l'e-mail de confirmation et notifier l'entrepôt logistique.

### Pourquoi Command ?
En encapsulant chaque tâche sous forme d'un objet `JobCommand`, le serveur web (*Producer / Client*) place simplement ces objets dans une file d'attente (`BlockingQueue` ou `Queue`). Un processus d'arrière-plan (*Worker / Invoker*) dépile les commandes une par une et appelle `execute()` sans connaître la nature exacte de chaque tâche.

### Implémentation Java

```java
import java.util.LinkedList;
import java.util.Queue;

// ===================================================
// 1. RECEIVERS (Services techniques)
// ===================================================
class EmailService {
    public void sendInvoiceEmail(String clientEmail, String orderId) {
        System.out.println("[EmailService] Envoi de la facture #" + orderId + " à " + clientEmail);
    }
}

class WarehouseService {
    public void prepareShipment(String orderId) {
        System.out.println("[WarehouseService] Préparation du colis pour la commande #" + orderId);
    }
}

// ===================================================
// 2. INTERFACE COMMAND
// ===================================================
interface JobCommand {
    void execute();
}

// ===================================================
// 3. CONCRETE COMMANDS
// ===================================================
class SendEmailJob implements JobCommand {
    private final EmailService emailService;
    private final String email;
    private final String orderId;

    public SendEmailJob(EmailService emailService, String email, String orderId) {
        this.emailService = emailService;
        this.email = email;
        this.orderId = orderId;
    }

    @Override
    public void execute() {
        emailService.sendInvoiceEmail(email, orderId);
    }
}

class ShipOrderJob implements JobCommand {
    private final WarehouseService warehouseService;
    private final String orderId;

    public ShipOrderJob(WarehouseService warehouseService, String orderId) {
        this.warehouseService = warehouseService;
        this.orderId = orderId;
    }

    @Override
    public void execute() {
        warehouseService.prepareShipment(orderId);
    }
}

// ===================================================
// 4. INVOKER (Le gestionnaire de file d'attente)
// ===================================================
class BackgroundJobWorker {
    private final Queue<JobCommand> jobQueue = new LinkedList<>();

    public void enqueue(JobCommand job) {
        jobQueue.offer(job);
        System.out.println("[Queue] Tâche ajoutée à la file d'attente.");
    }

    public void processAll() {
        System.out.println("\n--- Démarrage du traitement des tâches ---");
        while (!jobQueue.isEmpty()) {
            JobCommand job = jobQueue.poll();
            job.execute();
        }
    }
}

// ===================================================
// 5. CLIENT
// ===================================================
public class OrderProcessingQueue {
    public static void main(String[] args) {
        EmailService emailService = new EmailService();
        WarehouseService warehouseService = new WarehouseService();
        BackgroundJobWorker worker = new BackgroundJobWorker();

        // Mise en file d'attente des tâches (exécution différée)
        worker.enqueue(new SendEmailJob(emailService, "etudiant@insat.ucar.tn", "CMD-2026"));
        worker.enqueue(new ShipOrderJob(warehouseService, "CMD-2026"));

        // Exécution par le worker
        worker.processAll();
    }
}
```

---

## Cas 3 : Transactions Bancaires avec Journalisation (Audit Log) et Rollback

### Contexte Métier
Un système bancaire doit exécuter des opérations financières (dépôt, retrait, virement), conserver un **journal d'audit immuable** de toutes les opérations effectuées et permettre d'annuler (*rollback*) une transaction en cas d'erreur sur une étape ultérieure.

### Pourquoi Command ?
Chaque transaction est un objet `BankCommand` qui encapsule le montant, le compte cible et la logique d'annulation (`undo()`). L'historique des commandes exécutées constitue naturellement le journal d'audit (*Audit Trail*) du système.

### Implémentation Java

```java
import java.util.ArrayList;
import java.util.List;

// ===================================================
// 1. RECEIVER (Le compte bancaire)
// ===================================================
class BankAccount {
    private final String accountNumber;
    private double balance;

    public BankAccount(String accountNumber, double initialBalance) {
        this.accountNumber = accountNumber;
        this.balance = initialBalance;
    }

    public void deposit(double amount) {
        balance += amount;
        System.out.println("[" + accountNumber + "] +" + amount + " DT | Nouveau solde : " + balance + " DT");
    }

    public boolean withdraw(double amount) {
        if (balance >= amount) {
            balance -= amount;
            System.out.println("[" + accountNumber + "] -" + amount + " DT | Nouveau solde : " + balance + " DT");
            return true;
        }
        System.out.println("[" + accountNumber + "] Échec retrait de " + amount + " DT : Solde insuffisant.");
        return false;
    }
}

// ===================================================
// 2. INTERFACE COMMAND
// ===================================================
interface TransactionCommand {
    boolean execute();
    void undo();
    String getAuditDescription();
}

// ===================================================
// 3. CONCRETE COMMANDS
// ===================================================
class DepositCommand implements TransactionCommand {
    private final BankAccount account;
    private final double amount;

    public DepositCommand(BankAccount account, double amount) {
        this.account = account;
        this.amount = amount;
    }

    @Override
    public boolean execute() {
        account.deposit(amount);
        return true;
    }

    @Override
    public void undo() {
        account.withdraw(amount);
    }

    @Override
    public String getAuditDescription() {
        return "DÉPÔT de " + amount + " DT";
    }
}

class WithdrawCommand implements TransactionCommand {
    private final BankAccount account;
    private final double amount;
    private boolean succeeded = false;

    public WithdrawCommand(BankAccount account, double amount) {
        this.account = account;
        this.amount = amount;
    }

    @Override
    public boolean execute() {
        succeeded = account.withdraw(amount);
        return succeeded;
    }

    @Override
    public void undo() {
        if (succeeded) {
            account.deposit(amount);
        }
    }

    @Override
    public String getAuditDescription() {
        return "RETRAIT de " + amount + " DT (" + (succeeded ? "SUCCÈS" : "ÉCHEC") + ")";
    }
}

// ===================================================
// 4. INVOKER (Gestionnaire de transactions + Audit)
// ===================================================
class TransactionBroker {
    private final List<TransactionCommand> auditLog = new ArrayList<>();

    public void executeTransaction(TransactionCommand cmd) {
        if (cmd.execute()) {
            auditLog.add(cmd);
        }
    }

    public void rollbackLast() {
        if (!auditLog.isEmpty()) {
            TransactionCommand last = auditLog.remove(auditLog.size() - 1);
            System.out.println("[ROLLBACK] Annulation de : " + last.getAuditDescription());
            last.undo();
        }
    }

    public void printAuditLog() {
        System.out.println("\n=== JOURNAL D'AUDIT ===");
        for (TransactionCommand cmd : auditLog) {
            System.out.println(" - " + cmd.getAuditDescription());
        }
    }
}

// ===================================================
// 5. CLIENT
// ===================================================
public class BankingSystem {
    public static void main(String[] args) {
        BankAccount account = new BankAccount("TN59-1000-2000", 1000.0);
        TransactionBroker broker = new TransactionBroker();

        broker.executeTransaction(new DepositCommand(account, 500.0));
        broker.executeTransaction(new WithdrawCommand(account, 300.0));
        broker.printAuditLog();

        broker.rollbackLast();
    }
}
```
