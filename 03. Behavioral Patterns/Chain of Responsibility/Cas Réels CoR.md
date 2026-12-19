# Cas d'Utilisation Réels : Chain of Responsibility (Chaîne de responsabilité)

Voici 3 scénarios d'architecture logicielle couramment rencontrés en entreprise (et dans les sujets d'examen) illustrant l'application concrète du patron **Chain of Responsibility** avec la structure canonique (`interface Handler` + `abstract class BaseHandler`).

---


## Cas 1 : Système de Validation de Dépenses en Entreprise (Workflow d'Approbation)

### Contexte Métier
Dans un ERP de gestion financière, un employé soumet une note de frais ou une demande d'achat. Selon le montant de la dépense, le niveau hiérarchique requis pour la validation change :
* **Jusqu'à 500 DT :** Le **Chef d'Équipe (Team Lead)** peut approuver directement.
* **De 501 DT à 5 000 DT :** Le **Directeur de Département** doit valider la demande.
* **Au-delà de 5 000 DT :** Seul le **Directeur Général (CEO)** a l'autorité pour approuver (avec un plafond maximal de 50 000 DT).

### Pourquoi Chain of Responsibility ?
L'émetteur de la demande (`ExpenseRequest`) n'a pas besoin de connaître l'organigramme de l'entreprise ni de savoir quel responsable est disponible. Si un manager n'a pas le plafond d'autorité suffisant, il transmet automatiquement le dossier à son supérieur hiérarchique.

### Implémentation Java

```java
// Objet Requête
class ExpenseRequest {
    private final String description;
    private final double amount;

    public ExpenseRequest(String description, double amount) {
        this.description = description;
        this.amount = amount;
    }

    public String getDescription() { return description; }
    public double getAmount() { return amount; }
}

// 1. INTERFACE HANDLER
interface ApproverHandler {
    ApproverHandler setNext(ApproverHandler next);
    void approve(ExpenseRequest request);
}

// 2. CLASSE ABSTRAITE BASEHANDLER
abstract class BaseApproverHandler implements ApproverHandler {
    private ApproverHandler next;

    @Override
    public ApproverHandler setNext(ApproverHandler next) {
        this.next = next;
        return next;
    }

    protected void passToNext(ExpenseRequest request) {
        if (next != null) {
            next.approve(request);
        } else {
            System.out.println("[REJETÉ] Aucun responsable n'a l'autorité pour approuver : " 
                + request.getAmount() + " DT (" + request.getDescription() + ")");
        }
    }
}

// 3. CONCRETE HANDLERS
class TeamLeadHandler extends BaseApproverHandler {
    @Override
    public void approve(ExpenseRequest request) {
        if (request.getAmount() <= 500) {
            System.out.println("[Team Lead] Approuvé : " + request.getDescription() + " (" + request.getAmount() + " DT)");
        } else {
            System.out.println("[Team Lead] Montant trop élevé, transfert au Directeur...");
            passToNext(request);
        }
    }
}

class DepartmentDirectorHandler extends BaseApproverHandler {
    @Override
    public void approve(ExpenseRequest request) {
        if (request.getAmount() <= 5000) {
            System.out.println("[Directeur Département] Approuvé : " + request.getDescription() + " (" + request.getAmount() + " DT)");
        } else {
            System.out.println("[Directeur Département] Montant trop élevé, transfert au CEO...");
            passToNext(request);
        }
    }
}

class CeoHandler extends BaseApproverHandler {
    @Override
    public void approve(ExpenseRequest request) {
        if (request.getAmount() <= 50000) {
            System.out.println("[CEO] Approuvé : " + request.getDescription() + " (" + request.getAmount() + " DT)");
        } else {
            passToNext(request);
        }
    }
}

// 4. CLIENT
public class ExpenseApprovalSystem {
    public static void main(String[] args) {
        ApproverHandler approvalChain = new TeamLeadHandler();
        approvalChain.setNext(new DepartmentDirectorHandler())
                     .setNext(new CeoHandler());

        approvalChain.approve(new ExpenseRequest("Licences logiciels", 350));
        System.out.println("---");
        approvalChain.approve(new ExpenseRequest("Serveur dédié", 3200));
        System.out.println("---");
        approvalChain.approve(new ExpenseRequest("Rachat d'entreprise", 120000));
    }
}
```

---

## Cas 2 : Distributeur Automatique de Billets (ATM Cash Dispenser)

### Contexte Métier
Un distributeur automatique de billets doit délivrer une somme demandée par un client en utilisant le **minimum de billets possible**, en commençant par les plus grosses coupures disponibles dans le distributeur (ex: coupures de **50 DT**, **20 DT**, et **10 DT**). Si la somme n'est pas un multiple de 10, l'opération doit être rejetée avant même de distribuer le moindre billet.

### Pourquoi Chain of Responsibility ?
Chaque compartiment de billets est modélisé par un maillon indépendant :
1. Le maillon **50 DT** calcule combien de billets de 50 il peut fournir, soustrait ce montant du total, et transmet le **reste à payer** au maillon suivant.
2. Le maillon **20 DT** fait de même avec le reste reçu, puis transmet au maillon **10 DT**.
3. On peut facilement ajouter ou retirer un compartiment (ex: ajouter un maillon **100 DT** ou désactiver le maillon **20 DT** s'il est vide) sans toucher au reste du système.

### Implémentation Java

```java
// 1. INTERFACE HANDLER
interface CashDispenserHandler {
    CashDispenserHandler setNext(CashDispenserHandler next);
    void dispense(int amount);
}

// 2. CLASSE ABSTRAITE BASEHANDLER
abstract class BaseCashDispenser implements CashDispenserHandler {
    private CashDispenserHandler next;

    @Override
    public CashDispenserHandler setNext(CashDispenserHandler next) {
        this.next = next;
        return next;
    }

    protected void dispenseNext(int remainder) {
        if (remainder > 0 && next != null) {
            next.dispense(remainder);
        } else if (remainder > 0) {
            System.out.println("[ERREUR] Impossible de distribuer le reliquat de " + remainder + " DT.");
        }
    }
}

// 3. CONCRETE HANDLERS
class Bill50Dispenser extends BaseCashDispenser {
    @Override
    public void dispense(int amount) {
        if (amount >= 50) {
            int count = amount / 50;
            int remainder = amount % 50;
            System.out.println("Distribution de " + count + " billet(s) de 50 DT");
            dispenseNext(remainder);
        } else {
            dispenseNext(amount);
        }
    }
}

class Bill20Dispenser extends BaseCashDispenser {
    @Override
    public void dispense(int amount) {
        if (amount >= 20) {
            int count = amount / 20;
            int remainder = amount % 20;
            System.out.println("Distribution de " + count + " billet(s) de 20 DT");
            dispenseNext(remainder);
        } else {
            dispenseNext(amount);
        }
    }
}

class Bill10Dispenser extends BaseCashDispenser {
    @Override
    public void dispense(int amount) {
        if (amount >= 10) {
            int count = amount / 10;
            int remainder = amount % 10;
            System.out.println("Distribution de " + count + " billet(s) de 10 DT");
            dispenseNext(remainder);
        } else {
            dispenseNext(amount);
        }
    }
}

// 4. CLIENT
public class AtmMachine {
    public static void main(String[] args) {
        CashDispenserHandler atmChain = new Bill50Dispenser();
        atmChain.setNext(new Bill20Dispenser())
                .setNext(new Bill10Dispenser());

        int amountToWithdraw = 180;
        if (amountToWithdraw % 10 != 0) {
            System.out.println("Le montant doit être un multiple de 10 DT.");
        } else {
            System.out.println("Retrait demandé : " + amountToWithdraw + " DT");
            atmChain.dispense(amountToWithdraw);
        }
    }
}
```

---

## Cas 3 : Traitement et Routage des Logs Applicatifs (Logger)

### Contexte Métier
Une application critique génère des journaux d'événements (*logs*) avec différents niveaux de sévérité : `INFO` (Niveau 1), `WARNING` (Niveau 2) et `ERROR` (Niveau 3).
* Les messages `INFO` sont simplement affichés dans la **console**.
* Les messages `WARNING` sont affichés dans la **console** ET enregistrés dans un **fichier local**.
* Les messages `ERROR` sont affichés dans la **console**, enregistrés dans le **fichier**, ET envoyés par **alerte e-mail** à l'équipe d'astreinte.

### Pourquoi Chain of Responsibility ?
Ici, contrairement aux cas 1 et 2 où la chaîne s'arrête dès qu'un maillon a traité la demande, **tous les maillons concernés traitent la requête et continuent de la propager** le long de la chaîne jusqu'au bout.

### Implémentation Java

```java
// 1. INTERFACE HANDLER
interface LogHandler {
    int INFO = 1;
    int WARNING = 2;
    int ERROR = 3;

    LogHandler setNext(LogHandler next);
    void logMessage(int level, String message);
}

// 2. CLASSE ABSTRAITE BASEHANDLER
abstract class BaseLogger implements LogHandler {
    protected int level;
    private LogHandler next;

    public BaseLogger(int level) {
        this.level = level;
    }

    @Override
    public LogHandler setNext(LogHandler next) {
        this.next = next;
        return next;
    }

    @Override
    public void logMessage(int messageLevel, String message) {
        if (this.level <= messageLevel) {
            write(message);
        }
        // Propagation systématique au maillon suivant
        if (next != null) {
            next.logMessage(messageLevel, message);
        }
    }

    protected abstract void write(String message);
}

// 3. CONCRETE HANDLERS
class ConsoleLogger extends BaseLogger {
    public ConsoleLogger(int level) { super(level); }

    @Override
    protected void write(String message) {
        System.out.println("[CONSOLE] " + message);
    }
}

class FileLogger extends BaseLogger {
    public FileLogger(int level) { super(level); }

    @Override
    protected void write(String message) {
        System.out.println("[FICHIER app.log] Écriture : " + message);
    }
}

class EmailAlertLogger extends BaseLogger {
    public EmailAlertLogger(int level) { super(level); }

    @Override
    protected void write(String message) {
        System.out.println("[ALERTE EMAIL] Envoi aux admins : " + message);
    }
}

// 4. CLIENT
public class LoggingPipeline {
    public static void main(String[] args) {
        LogHandler loggerChain = new ConsoleLogger(LogHandler.INFO);
        loggerChain.setNext(new FileLogger(LogHandler.WARNING))
                   .setNext(new EmailAlertLogger(LogHandler.ERROR));

        System.out.println("--- Log INFO ---");
        loggerChain.logMessage(LogHandler.INFO, "Démarrage du serveur sur le port 8080.");

        System.out.println("\n--- Log WARNING ---");
        loggerChain.logMessage(LogHandler.WARNING, "Utilisation mémoire à 85%.");

        System.out.println("\n--- Log ERROR ---");
        loggerChain.logMessage(LogHandler.ERROR, "Perte de connexion avec la base de données !");
    }
}
```
