# Cas d'utilisation réels du Design Pattern : Decorator

Ce document présente 3 cas d'utilisation réels du patron **Decorator** (ou *Décorateur* / *Wrapper*) dans le développement logiciel moderne.

## Cas 1 : Flux de Traitement de Données (Chiffrement et Compression)

### 1. Situation / Contexte

Dans une application bancaire ou d'archivage sécurisé, des données sensibles doivent être enregistrées sur disque ou envoyées sur le réseau. Selon le niveau de confidentialité et le type de fichier, ces données doivent pouvoir être compressées (ZIP/GZIP), chiffrées (AES) ou simplement enregistrées en texte brut.

### 2. Le Problème

Créer des sous-classes rigides pour toutes les combinaisons possibles de traitement (`EncryptedCompressedFileStream`, `CompressedFileStream`, `EncryptedFileStream`) entraîne une explosion combinatoire de sous-classes. De plus, il est impossible d'ajouter ou de retirer un traitement dynamiquement pendant l'exécution du programme.

### 3. La Solution

L'interface commune `DataSource` définit les méthodes d'écriture et de lecture. Le composant de base (`FileDataSource`) gère l'écriture brute dans un fichier. Les décorateurs (`EncryptionDecorator`, `CompressionDecorator`) entourent la source de données de base. Ils exécutent leur transformation (chiffrer ou compresser) avant de passer la main à l'objet englobé.

### 4. Code d'illustration (Java)

```java
// 1. Interface Composant commune
interface DataSource {
    void writeData(String data);
    String readData();
}

// 2. Composant Concret (Objet de base)
class FileDataSource implements DataSource {
    private String filename;
    private String fileContent = "";

    public FileDataSource(String filename) {
        this.filename = filename;
    }

    @Override
    public void writeData(String data) {
        this.fileContent = data;
        System.out.println("-> Disque : Écriture brute dans " + filename + " : [" + data + "]");
    }

    @Override
    public String readData() {
        System.out.println("<- Disque : Lecture brute depuis " + filename);
        return fileContent;
    }
}

// 3. Décorateur de base
abstract class DataSourceDecorator implements DataSource {
    protected DataSource wrappee; // L'objet englobé

    public DataSourceDecorator(DataSource source) {
        this.wrappee = source;
    }

    @Override
    public void writeData(String data) {
        wrappee.writeData(data);
    }

    @Override
    public String readData() {
        return wrappee.readData();
    }
}

// 4. Décorateur Concret : Chiffrement
class EncryptionDecorator extends DataSourceDecorator {
    public EncryptionDecorator(DataSource source) {
        super(source);
    }

    @Override
    public void writeData(String data) {
        String encryptedData = encode(data);
        System.out.println(" [Chiffrement] Transformation des données avant écriture...");
        super.writeData(encryptedData);
    }

    @Override
    public String readData() {
        String data = super.readData();
        System.out.println(" [Déchiffrement] Restauration des données après lecture...");
        return decode(data);
    }

    private String encode(String data) {
        return "AES_ENCRYPTED(" + data + ")";
    }

    private String decode(String data) {
        return data.replace("AES_ENCRYPTED(", "").replace(")", "");
    }
}

// 4. Décorateur Concret : Compression
class CompressionDecorator extends DataSourceDecorator {
    public CompressionDecorator(DataSource source) {
        super(source);
    }

    @Override
    public void writeData(String data) {
        String compressedData = compress(data);
        System.out.println(" [Compression] Reduction de la taille des données...");
        super.writeData(compressedData);
    }

    @Override
    public String readData() {
        String data = super.readData();
        System.out.println(" [Décompression] Inversion du format de compression...");
        return decompress(data);
    }

    private String compress(String data) {
        return "GZIP(" + data + ")";
    }

    private String decompress(String data) {
        return data.replace("GZIP(", "").replace(")", "");
    }
}

// 5. Code Client
public class MainStream {
    public static void main(String[] args) {
        String records = "Donnees_Sensibles_RIB_123456789";

        System.out.println("=== Test 1 : Fichier Simple ===");
        DataSource plain = new FileDataSource("comptes.txt");
        plain.writeData(records);

        System.out.println("\n=== Test 2 : Fichier Chiffré ET Compressé ===");
        // On empile les décorateurs : Compression -> Chiffrement -> Disque
        DataSource encoded = new CompressionDecorator(
                                new EncryptionDecorator(
                                    new FileDataSource("comptes_securises.dat")));

        encoded.writeData(records);

        System.out.println("\n--- Lecture depuis le fichier sécurisé ---");
        String restored = encoded.readData();
        System.out.println("Données finales restaurées : " + restored);
    }
}
```

---

## Cas 2 : Système Multi-Canaux de Notification D'Alerte

### 1. Situation / Contexte

Une plateforme de supervision réseau (Monitoring DevOps) doit alerter les administrateurs en cas de panne de serveur. Selon la gravité de l'incident et l'heure de la journée, les alertes doivent être transmises par Email seul, ou combinées avec des notifications SMS, Slack et WhatsApp.

### 2. Le Problème

Chaque utilisateur peut choisir une combinaison sur-mesure de canaux d'avertissement. Tenter de résoudre ce besoin par héritage oblige à créer des classes comme `EmailSMSAndSlackNotifier`, rendant le système rigide, verbeux et impossible à faire évoluer lorsqu'un nouveau canal (ex: Telegram) est ajouté.

### 3. La Solution

L'interface `Notifier` expose la méthode `send(String message)`. Le composant de base `EmailNotifier` effectue toujours l'envoi de base par e-mail. On décore ensuite dynamiquement cet envoi de base avec `SMSDecorator` ou `SlackDecorator` en fonction des préférences sélectionnées au moment de l'événement.

### 4. Code d'illustration (Java)

```java
// 1. Interface Composant commune
interface Notifier {
    void send(String message);
}

// 2. Composant Concret (Canal par défaut)
class EmailNotifier implements Notifier {
    private String email;

    public EmailNotifier(String email) {
        this.email = email;
    }

    @Override
    public void send(String message) {
        System.out.println(" [Email] Envoi du mail à " + email + " : " + message);
    }
}

// 3. Décorateur de base
abstract class BaseNotifierDecorator implements Notifier {
    protected Notifier wrappee;

    public BaseNotifierDecorator(Notifier notifier) {
        this.wrappee = notifier;
    }

    @Override
    public void send(String message) {
        wrappee.send(message);
    }
}

// 4. Décorateur Concret : SMS
class SMSDecorator extends BaseNotifierDecorator {
    private String phoneNumber;

    public SMSDecorator(Notifier notifier, String phoneNumber) {
        super(notifier);
        this.phoneNumber = phoneNumber;
    }

    @Override
    public void send(String message) {
        super.send(message); // Exécute les canaux précédents
        sendSMS(message);     // Ajoute le canal SMS
    }

    private void sendSMS(String message) {
        System.out.println(" [SMS] Envoi du SMS au " + phoneNumber + " : " + message);
    }
}

// 4. Décorateur Concret : Slack
class SlackDecorator extends BaseNotifierDecorator {
    private String channel;

    public SlackDecorator(Notifier notifier, String channel) {
        super(notifier);
        this.channel = channel;
    }

    @Override
    public void send(String message) {
        super.send(message); // Exécute les canaux précédents
        sendSlackMessage(message); // Ajoute le canal Slack
    }

    private void sendSlackMessage(String message) {
        System.out.println(" [Slack] Message dans le canal #" + channel + " : " + message);
    }
}

// 5. Code Client
public class MainNotification {
    public static void main(String[] args) {
        boolean alertSMSInclus = true;
        boolean alertSlackInclus = true;

        System.out.println("=== Configuration de l'Alerte Incident ===");
        // Étape 1 : Notification de base par Email
        Notifier stackNotifier = new EmailNotifier("admin@entreprise.com");

        // Étape 2 : Ajout dynamique de SMS selon la configuration
        if (alertSMSInclus) {
            stackNotifier = new SMSDecorator(stackNotifier, "+33612345678");
        }

        // Étape 3 : Ajout dynamique de Slack selon la configuration
        if (alertSlackInclus) {
            stackNotifier = new SlackDecorator(stackNotifier, "alertes-devops");
        }

        // Déclenchement de l'alerte : une seule ligne déclenche toute la pile
        System.out.println("\n--- Déclenchement de l'alerte d'urgence ---");
        stackNotifier.send("CRITICAL: Serveur de base de données hors ligne !");
    }
}
```

---

## Cas 3 : Enchaînement de Middlewares et Gestion des Requêtes HTTP (Web Frameworks)

### 1. Situation / Contexte

Dans les frameworks web modernes (Express.js, Spring Boot, ASP.NET Core), chaque requête HTTP entrante vers une API REST doit subir une série de traitements transversaux avant d'atteindre le contrôleur métier : vérification du jeton d'authentification (JWT), limitation du débit d'appels (*Rate Limiting*), journalisation (*Logging*) et compression de la réponse (*GZIP*).

### 2. Le Problème

Polluer les contrôleurs métier avec du code technique (ex: vérifier le rôle de l'utilisateur, mesurer le temps d'exécution, ajouter des en-têtes CORS) rend l'application confuse et très difficile à maintenir. Par ailleurs, certaines routes nécessitent l'authentification alors que d'autres (routes publiques) n'en ont pas besoin.

### 3. La Solution (sans code)

Le gestionnaire de requête principal de l'API (`RequestHandler`) est emballé dans une suite de décorateurs de middleware :

1. **`LoggingDecorator` :** Enregistre le temps de début de la requête, passe la main, puis enregistre le temps de réponse.
2. **`AuthenticationDecorator` :** Valide le jeton d'accès. Si le jeton est invalide, il interrompt le traitement et renvoie une erreur 401 sans appeler l'objet englobé.
3. **`RateLimitingDecorator` :** Vérifie que l'adresse IP n'a pas dépassé son quota d'appels.

**Bénéfice :** Chaque middleware est un décorateur isolé et réutilisable. L'application assemble les pipelines de middlewares à la carte selon la sensibilité de chaque route HTTP.
