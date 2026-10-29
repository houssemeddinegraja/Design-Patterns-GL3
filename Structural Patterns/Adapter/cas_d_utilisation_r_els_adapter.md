# Cas d'utilisation réels du Design Pattern : Adapter

Ce document présente 3 cas d'utilisation réels du patron **Adapter** (ou *Adaptateur*) issus du développement logiciel moderne.

## Cas 1 : Intégration d'un SDK de Paiement Tiers (Passerelle de Paiement)

### 1. Situation / Contexte

Une application de e-commerce possède une interface interne standardisée `PaymentProcessor` pour traiter les règlements par carte bancaire. Lors du développement, l'entreprise décide d'intégrer un nouveau fournisseur de paiement populaire (par exemple **Stripe** ou **PayPal**), fourni sous forme de bibliothèque tierce (SDK).

### 2. Le Problème

L'application attend une méthode simple comme `processPayment(double amountInEuros)`. Cependant, le SDK Stripe possède ses propres méthodes avec des noms et des types de paramètres complètement différents, comme `chargeCard(int amountInCents, String currencyCode, String token)`.

* Vous ne pouvez pas modifier le code source du SDK Stripe (c'est une dépendance externe).

* Modifier l'interface de votre application pour l'adapter à Stripe pénaliserait les autres moyens de paiement déjà existants et violerait le principe Ouvert/Fermé (OCP).

### 3. La Solution

Créer une classe adaptatrice `StripePaymentAdapter` qui implémente votre interface `PaymentProcessor` et contient une instance du SDK Stripe. L'adaptateur reçoit la demande au format habituel de l'application, convertit le montant en centimes et le code devise, puis appelle la méthode spécifique du SDK Stripe.

### 4. Code d'illustration (Java)

```
// 1. Interface attendue par votre application (Target)
interface PaymentProcessor {
    void processPayment(double amountInEuros);
}

// 2. Classe existante dans votre application
class StandardBankProcessor implements PaymentProcessor {
    @Override
    public void processPayment(double amountInEuros) {
        System.out.println("Paiement standard traité : " + amountInEuros + " €");
    }
}

// 3. Service Tiers incompatible (Adaptee - SDK Stripe)
class StripeSDK {
    public void chargeCard(int amountInCents, String currency, String cardToken) {
        System.out.println(" API Stripe appelée : Charge de " + amountInCents + " " + currency + " avec le token " + cardToken);
    }
}

// 4. L'Adaptateur
class StripePaymentAdapter implements PaymentProcessor {
    private StripeSDK stripeSDK;
    private String defaultToken;

    public StripePaymentAdapter(StripeSDK stripeSDK, String defaultToken) {
        this.stripeSDK = stripeSDK;
        this.defaultToken = defaultToken;
    }

    @Override
    public void processPayment(double amountInEuros) {
        // Conversion de l'interface de l'application vers l'interface requise par Stripe
        int amountInCents = (int) (amountInEuros * 100);
        String currency = "EUR";

        // Appel de la méthode spécifique du SDK tiers
        stripeSDK.chargeCard(amountInCents, currency, defaultToken);
    }
}

// 5. Client
public class ECommerceApp {
    public static void main(String[] args) {
        // Utilisation du processeur classique
        PaymentProcessor standardPayment = new StandardBankProcessor();
        standardPayment.processPayment(49.99);

        // Intégration transparente de Stripe via l'adaptateur
        StripeSDK stripeSDK = new StripeSDK();
        PaymentProcessor stripeAdapter = new StripePaymentAdapter(stripeSDK, "tok_visa_12345");
        
        // Le code client appelle exactement la même méthode !
        stripeAdapter.processPayment(49.99);
    }
}

```

## Cas 2 : Normalisation de Données Métriques et Capteurs IoT

### 1. Situation / Contexte

Un tableau de bord de supervision de centre de données doit afficher la température des serveurs en temps réel. Le système d'affichage interne consomme des données via une interface `TemperatureSensor` qui fournit des températures en **degrés Celsius** sous forme de nombres décimaux (`double`).

### 2. Le Problème

Pour surveiller de nouveaux équipements importés des États-Unis, vous devez lire les données d'une bibliothèque matérielle tierce (`AmericanHardwareMonitor`). Cette dernière renvoie la température en **degrés Fahrenheit** intégrée dans un format texte XML (`<temp>98.6</temp>`).

* Le tableau de bord planterait s'il affichait des Fahrenheit à la place des Celsius.

* Extraire et convertir les données manuellement partout dans le code d'affichage créerait un code désordonné et difficile à maintenir.

### 3. La Solution

Créer un `AmericanSensorAdapter` qui implémente `TemperatureSensor`. À chaque demande de température, l'adaptateur interroge le matériel américain, extrait la valeur numérique Fahrenheit du flux XML, applique la formule de conversion en Celsius `(F - 32) * 5 / 9` et renvoie la valeur normalisée au tableau de bord.

### 4. Code d'illustration (Java)

```
// 1. Interface cible attendue par le tableau de bord
interface TemperatureSensor {
    double getTemperatureInCelsius();
}

// 2. Capteur européen natif
class EuropeanServerSensor implements TemperatureSensor {
    @Override
    public double getTemperatureInCelsius() {
        return 38.5; // Directement en °C
    }
}

// 3. Service Tiers incompatible (Matériel US)
class AmericanHardwareMonitor {
    public String getRawFahrenheitXml() {
        // Renseignements fournis en Fahrenheit au format XML
        return "<sensor><temp>102.2</temp></sensor>";
    }
}

// 4. Adaptateur de conversion de données
class AmericanSensorAdapter implements TemperatureSensor {
    private AmericanHardwareMonitor americanHardware;

    public AmericanSensorAdapter(AmericanHardwareMonitor hardware) {
        this.americanHardware = hardware;
    }

    @Override
    public double getTemperatureInCelsius() {
        // 1. Récupération des données brutes
        String xmlData = americanHardware.getRawFahrenheitXml();

        // 2. Extraction/Parsing de la valeur
        double fahrenheit = parseFahrenheitFromXml(xmlData);

        // 3. Conversion mathématique Fahrenheit -> Celsius
        double celsius = (fahrenheit - 32) * 5.0 / 9.0;

        return Math.round(celsius * 10.0) / 10.0;
    }

    private double parseFahrenheitFromXml(String xml) {
        int start = xml.indexOf("<temp>") + 6;
        int end = xml.indexOf("</temp>");
        return Double.parseDouble(xml.substring(start, end));
    }
}

// 5. Tableau de bord (Client)
public class DashboardApp {
    public static void main(String[] args) {
        TemperatureSensor euroSensor = new EuropeanServerSensor();
        TemperatureSensor usAdapter = new AmericanSensorAdapter(new AmericanHardwareMonitor());

        System.out.println("Température serveur Euro : " + euroSensor.getTemperatureInCelsius() + " °C");
        System.out.println("Température serveur US (adaptée) : " + usAdapter.getTemperatureInCelsius() + " °C");
    }
}

```

## Cas 3 : Migration de Système de Stockage de Fichiers (Local Disk vers AWS S3 Cloud)

### 1. Situation / Contexte

Une application d'archivage d'entreprise enregistrait historiquement tous les documents des utilisateurs sur le disque dur local du serveur via une interface interne `FileStorage` fournissant des opérations de gestion de fichiers basiques (`saveFile(String path, byte[] bytes)`, `readFile(String path)`). L'entreprise décide de migrer vers le stockage cloud **Amazon S3** pour des raisons de scalabilité.

### 2. Le Problème

Le SDK AWS S3 n'a pas les mêmes méthodes qu'un système de fichiers classique. Il parle en termes de *Buckets*, de *Keys*, d'objets `PutObjectRequest` et d'appels d'API asynchrones via le réseau. Le code métier de l'application est vaste (gestion des factures, contrats, photos d'utilisateurs) et fait appel à `FileStorage` dans des centaines de services différents. Réécrire tout le code métier pour utiliser le SDK AWS directement prendrait des mois et comporterait de grands risques de régression.

### 3. La Solution (sans code)

On crée un adaptateur `S3StorageAdapter` qui implémente l'interface historique `FileStorage`.

1. **Isolation de la migration :** L'adaptateur reçoit les commandes classiques de l'application (ex: `saveFile("/docs/contrat.pdf", bytes)`).

2. **Traduction des concepts :** Il traduit le chemin du fichier en une clé S3 (`Key`) et envoie les données vers le *Bucket* AWS configuré à l'aide des méthodes du SDK S3 (`s3Client.putObject(...)`).

3. **Inversion de dépendance instantanée :** Il suffit de remplacer l'instance `LocalFileStorage` par `S3StorageAdapter` au niveau de l'injection de dépendances au démarrage de l'application. Tout le reste du système bascule sur le Cloud sans avoir modifié une seule ligne du code métier.