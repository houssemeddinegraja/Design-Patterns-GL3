# Cas d'utilisation réels du Design Pattern : Proxy

Ce document présente 3 cas d'utilisation réels du patron **Proxy** (ou *Procuration* / *Intermédiaire*) dans des architectures logicielles professionnelles.

## Cas 1 : Virtual Proxy - Chargement Différé d'Images Haute Résolution (Lazy Loading)

### 1. Situation / Contexte

Une application d'édition de documents graphiques ou une galerie photo affiche des catalogues contenant des centaines d'images haute définition (4K/8K).

### 2. Le Problème

Si l'application charge l'intégralité du contenu binaire de chaque image HD en mémoire RAM dès l'ouverture du catalogue, l'application consomme plusieurs gigaoctets de mémoire et met plusieurs dizaines de secondes à démarrer. De plus, l'utilisateur ne fera défiler qu'une petite portion du catalogue.

### 3. La Solution

Utiliser un **Proxy Virtuel** (`ProxyImage`). Le proxy instancie un objet léger qui conserve uniquement le chemin du fichier. L'image lourde (`RealImage`) n'est réellement lue sur le disque et chargée en mémoire qu'au moment précis où la méthode `display()` est appelée (quand la photo devient visible à l'écran).

### 4. Code d'illustration (Java)

```java
// 1. Interface commune
interface HighResImage {
    void display();
}

// 2. Objet Réel (Lourd)
class RealImage implements HighResImage {
    private String filename;

    public RealImage(String filename) {
        this.filename = filename;
        loadFromDisk(); // Opération lourde d'E/S
    }

    private void loadFromDisk() {
        System.out.println("-> [E/S Disque] Chargement lourd du fichier 4K : " + filename + " en mémoire...");
    }

    @Override
    public void display() {
        System.out.println(" Affichage à l'écran de l'image HD : " + filename);
    }
}

// 3. Proxy Virtuel (Chargement différé / Lazy Loading)
class ProxyImage implements HighResImage {
    private String filename;
    private RealImage realImage; // Référence instanciée à la demande

    public ProxyImage(String filename) {
        this.filename = filename;
    }

    @Override
    public void display() {
        // L'instanciation lourde n'a lieu qu'à la première demande d'affichage
        if (realImage == null) {
            System.out.println("[Proxy] Image demandée par l'IHM. Instanciation du composant réel...");
            realImage = new RealImage(filename);
        }
        realImage.display();
    }
}

// 4. Code Client
public class MainGallery {
    public static void main(String[] args) {
        // Création d'une liste de proxys légers (aucun fichier lourd n'est encore chargé)
        HighResImage image1 = new ProxyImage("photo_vacances_4k.raw");
        HighResImage image2 = new ProxyImage("portrait_studio_8k.raw");

        System.out.println("=== Galerie initialisée instantanément en mémoire ===\n");

        // L'utilisateur clique uniquement sur la première photo
        System.out.println("--- Utilisateur clique sur Image 1 ---");
        image1.display();

        System.out.println("\n--- Utilisateur ré-affiche Image 1 (Déjà en mémoire) ---");
        image1.display();

        // Image 2 n'a jamais été chargée sur disque
    }
}
```

---

## Cas 2 : Protection Proxy - Sécurisation des Dossiers Médicaux (Access Control)

### 1. Situation / Contexte

Un système d'information hospitalier (SIH) gère la consultation et la modification des dossiers médicaux informatisés (DMI) des patients.

### 2. Le Problème

Pour respecter le secret médical et la réglementation RGPD, les données sensibles d'un patient ne doivent être accessibles qu'aux médecins traitants ou au personnel médical autorisé. Inserer des blocs de vérification de rôles (`if user.hasRole(...)`) directement dans toutes les méthodes du service métier pollue le code et crée un risque d'oubli de faille de sécurité.

### 3. La Solution

Mettre en place un **Proxy de Protection** (`ProtectionProxyPatientService`). Ce proxy intercepte les requêtes de consultation du dossier, vérifie le rôle et l'habilitation de l'utilisateur connecté, et rejette la demande avec une exception de sécurité si les droits sont insuffisants avant d'atteindre le service réel.

### 4. Code d'illustration (Java)

```java
// 1. Modèle d'utilisateur et de rôle
class User {
    private String name;
    private String role; // ex: "MEDECIN", "INFIRMIER", "STAGIAIRE"

    public User(String name, String role) {
        this.name = name;
        this.role = role;
    }

    public String getName() { return name; }
    public String getRole() { return role; }
}

// 2. Interface du Service Médical
interface PatientRecordService {
    void viewMedicalHistory(String patientId);
    void updateDiagnosis(String patientId, String newDiagnosis);
}

// 3. Service Métier Réel (Sans code de vérification de droits)
class RealPatientRecordService implements PatientRecordService {
    @Override
    public void viewMedicalHistory(String patientId) {
        System.out.println(" [Service Métier] Historique médical du patient " + patientId + " : [Antécédents, Traitements, Analyses]");
    }

    @Override
    public void updateDiagnosis(String patientId, String newDiagnosis) {
        System.out.println(" [Service Métier] Diagnostic du patient " + patientId + " mis à jour : " + newDiagnosis);
    }
}

// 4. Protection Proxy (Gestion du contrôle d'accès)
class ProtectionProxyPatientService implements PatientRecordService {
    private RealPatientRecordService realService = new RealPatientRecordService();
    private User currentUser;

    public ProtectionProxyPatientService(User user) {
        this.currentUser = user;
    }

    @Override
    public void viewMedicalHistory(String patientId) {
        if ("MEDECIN".equals(currentUser.getRole()) || "INFIRMIER".equals(currentUser.getRole())) {
            System.out.println("[Protection Proxy] Accès en lecture AUTORISÉ pour " + currentUser.getName());
            realService.viewMedicalHistory(patientId);
        } else {
            System.out.println(" [Protection Proxy] ÉCHEC : Accès REFUSÉ à l'historique pour " + currentUser.getName() + " (" + currentUser.getRole() + ")");
        }
    }

    @Override
    public void updateDiagnosis(String patientId, String newDiagnosis) {
        if ("MEDECIN".equals(currentUser.getRole())) {
            System.out.println("[Protection Proxy] Accès en écriture AUTORISÉ pour " + currentUser.getName());
            realService.updateDiagnosis(patientId, newDiagnosis);
        } else {
            System.out.println(" [Protection Proxy] ÉCHEC : Seuls les Médecins peuvent modifier un diagnostic (" + currentUser.getName() + " refusé)");
        }
    }
}

// 5. Code Client
public class HospitalApp {
    public static void main(String[] args) {
        User doctor = new User("Dr. House", "MEDECIN");
        User intern = new User("Stagiaire Bob", "STAGIAIRE");

        System.out.println("=== Tentative d'accès par le Stagiaire ===");
        PatientRecordService internProxy = new ProtectionProxyPatientService(intern);
        internProxy.viewMedicalHistory("PAT-1002");
        internProxy.updateDiagnosis("PAT-1002", "Grippe saisonnière");

        System.out.println("\n=== Tentative d'accès par le Médecin ===");
        PatientRecordService doctorProxy = new ProtectionProxyPatientService(doctor);
        doctorProxy.viewMedicalHistory("PAT-1002");
        doctorProxy.updateDiagnosis("PAT-1002", "Grippe A (H1N1)");
    }
}
```

---

## Cas 3 : Remote Proxy - Client Stub pour Communication Microservices / RPC (gRPC / RMI)

### 1. Situation / Contexte

Dans une architecture distribuée composée de microservices, un service métier local (ex: Service de Facturation) doit interroger un service distant d'évaluation de solvabilité (*Credit Scoring Service*) hébergé sur une autre machine à travers le réseau.

### 2. Le Problème

Pour appeler une méthode distante sur un autre serveur, l'application locale doit gérer :
* La sérialisation des arguments en binaire/JSON.
* La création de connexions TCP/HTTP2 sécurisées (TLS).
* La gestion du réseau, du découpage en paquets et des échecs de connexion (timeouts).
* La désérialisation de la réponse reçue du serveur distant.

Si le développeur doit écrire ce code réseau à chaque appel d'API distante, le code métier devient illisible et couplé à la couche réseau.

### 3. La Solution (sans code)

Utiliser un **Proxy Distant** (*Remote Proxy* ou *Client Stub*).

1. L'application locale injecte une interface commune `CreditScoringService`.
2. Le **Proxy Distant** (`CreditScoringClientStub`) implémente cette interface localement.
3. Lorsque l'application appelle `creditService.checkScore(userId)`, elle pense appeler un objet Java local.
4. En coulisses, le Proxy Distant intercepte l'appel, sérialise les données, envoie la trame réseau au microservice distant, attend la réponse binaire, la convertit en objet Java et la renvoie au code appelant.

**Bénéfice :** Le code client communique avec un service distant localisé sur un autre continent exactement comme s'il s'agissait d'une simple classe locale en mémoire.
