# Cas d'utilisation réels du Design Pattern Factory Method

Ce document présente deux cas d'utilisation réels du patron de conception **Factory Method**, couramment rencontrés dans le développement logiciel professionnel.

---

# Cas 1 : Système Multi-Canaux de Notifications

## 1. Contexte du monde réel
Dans une application d'e-commerce ou de services bancaires, le système doit notifier l'utilisateur lors d'événements importants (confirmation de commande, alerte de sécurité, code OTP). Ces messages doivent emprunter différents canaux : **Email**, **SMS**, ou **Notification Push Mobile**.

## 2. Analogie avec la vie quotidienne
Un service d'expédition en entreprise : la direction demande l'envoi d'un pli. Selon l'urgence et la destination, le pôle logistique choisit et prépare le moyen adéquat (coursier à vélo, camionnette de livraison, fret aérien) sans que l'expéditeur initial n'ait à piloter les détails techniques de chaque véhicule.

## 3. Le Problème sans Factory Method
Sans ce patron, le code métier instancie directement les clients d'API tiers (`SendGrid`, `Twilio`, `Firebase`) à l'aide de conditions :

```java
if (channel.equals("EMAIL")) {
    SendGridEmail email = new SendGridEmail();
    email.send(user.getEmail(), message);
} else if (channel.equals("SMS")) {
    TwilioSMS sms = new TwilioSMS();
    sms.send(user.getPhone(), message);
}
```

**Conséquences :**
- **Couplage fort** avec des bibliothèques externes.
- **Duplication** de la logique conditionnelle dans plusieurs modules.
- **Violation du principe Ouvert/Fermé (OCP)** : l'ajout d'un canal (ex. WhatsApp) implique de modifier du code existant et éprouvé.

## 4. La Solution avec Factory Method
Le code métier dépend uniquement d'une interface `Notification` et d'une classe créatrice abstraite `NotificationFactory`.

```
       [Notification] <--- Interface Produit
        /     |     \
  [Email]   [SMS]   [Push] <--- Produits Concrets

    [NotificationFactory] <--- Créateur Abstrait
        /     |     \
 [EmailFact] [SMSFact] [PushFact] <--- Créateurs Concrets
```

## 5. Implémentation en Java

```java
// Interface Produit
interface Notification {
    void send(String recipient, String content);
}

// Produits Concrets
class EmailNotification implements Notification {
    public void send(String recipient, String content) {
        System.out.println("Envoi Email à " + recipient + " : " + content);
    }
}

class SMSNotification implements Notification {
    public void send(String recipient, String content) {
        System.out.println("Envoi SMS à " + recipient + " : " + content);
    }
}

// Créateur Abstrait
abstract class NotificationFactory {
    public abstract Notification createNotification();

    public void notifyUser(String recipient, String content) {
        Notification notification = createNotification();
        notification.send(recipient, content);
    }
}

// Créateurs Concrets
class EmailNotificationFactory extends NotificationFactory {
    @Override
    public Notification createNotification() {
        return new EmailNotification();
    }
}

class SMSNotificationFactory extends NotificationFactory {
    @Override
    public Notification createNotification() {
        return new SMSNotification();
    }
}

// Client
public class Main {
    public static void main(String[] args) {
        NotificationFactory factory = new SMSNotificationFactory();
        factory.notifyUser("+33612345678", "Votre code est 4821");
    }
}
```

---

# Cas 2 : Générateur et Exportateur de Rapports Multi-Formats

## 1. Contexte du monde réel
Dans les logiciels de gestion d'entreprise (ERP, CRM, comptabilité), les utilisateurs exportent leurs bilans sous différents formats :
- **PDF** pour l'impression officielle et l'archivage.
- **CSV** pour l'intégration automatique dans d'autres scripts.
- **Excel (XLSX)** pour l'analyse financière interactive.

## 2. Analogie avec la vie quotidienne
Un studio d'impression photo : à partir d'un fichier numérique unique (les données), le studio utilise des machines différentes selon le produit final commandé (tirage sur papier glacé, impression sur T-shirt, gravure sur verre).

## 3. Le Problème sans Factory Method
La logique métier de calcul des données financières est mélangée avec la manipulation complexe d'outils d'exportation lourds (ex. Apache POI pour Excel, iText pour PDF).

## 4. La Solution avec Factory Method
Chaque format possède son moteur d'exportation implémentant l'interface `DocumentExporter`. Un `ReportGenerator` abstrait contient la logique d'extraction et d'agrégation des données, déléguant la création de l'exportateur aux sous-classes.

## 5. Implémentation en Java

```java
// Interface Produit
interface DocumentExporter {
    void export(String data);
}

// Produits Concrets
class PdfExporter implements DocumentExporter {
    public void export(String data) {
        System.out.println("Génération du document PDF avec mise en page...");
    }
}

class ExcelExporter implements DocumentExporter {
    public void export(String data) {
        System.out.println("Création des feuilles et cellules Excel...");
    }
}

// Créateur Abstrait
abstract class ReportGenerator {
    public abstract DocumentExporter createExporter();

    public void generateReport() {
        String data = fetchFinancialData(); // Logique métier partagée
        DocumentExporter exporter = createExporter();
        exporter.export(data);
    }

    private String fetchFinancialData() {
        return "Données financières du T3";
    }
}

// Créateurs Concrets
class PdfReportGenerator extends ReportGenerator {
    @Override
    public DocumentExporter createExporter() {
        return new PdfExporter();
    }
}

class ExcelReportGenerator extends ReportGenerator {
    @Override
    public DocumentExporter createExporter() {
        return new ExcelExporter();
    }
}

// Client
public class MainReport {
    public static void main(String[] args) {
        ReportGenerator reportGen = new PdfReportGenerator();
        reportGen.generateReport();
    }
}
```
---

# Cas 3 : Passerelles de Paiement en Ligne (Payment Gateways)

## 1. Situation / Contexte

Une plateforme e-commerce internationale doit accepter différents moyens de paiement selon le pays de l'acheteur (Stripe, PayPal, Apple Pay, Klarna ou virement bancaire local).

## 2. Analogie de la vie quotidienne

Un bureau de change à l'aéroport. Vous donnez votre carte ou vos billets, et le guichetier se charge de faire l'interface avec la banque locale ou la devise du pays de destination, sans que vous n'ayez à négocier directement avec les banques étrangères.

## 3. Le Problème (sans Factory Method)

Le processus de validation de panier (checkout) contient de nombreuses conditions pour initialiser les SDK de chaque processeur de paiement. L'ajout d'une méthode de paiement spécifique à un nouveau pays nécessite d'altérer le tunnel de commande principal, risquant d'introduire des bugs sur les paiements existants.

## 4. La Solution (avec Factory Method)

Le tunnel d'achat interagit uniquement avec un processeur de paiement abstrait. Une fabrique dédiée instancie le connecteur de paiement exact en fonction de la devise et du pays du client. Le code de commande reste identique peu importe le mode de règlement.
