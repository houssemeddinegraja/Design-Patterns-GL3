# Cas d'utilisation réels du Design Pattern : Facade

Ce document présente 3 cas d'utilisation réels du patron **Facade** (ou *Façade*) dans l'architecture et le développement logiciel.

## Cas 1 : Traitement et Validation de Commandes E-Commerce (Order Fulfillment Facade)

### 1. Situation / Contexte

Dans une plateforme d'e-commerce (comme Amazon ou Shopify), lorsqu'un utilisateur clique sur le bouton **"Payer et Commander"**, l'application doit effectuer une séquence complète d'opérations métiers complexes réparties sur plusieurs sous-systèmes indépendants.

### 2. Le Problème

Pour finaliser un achat, l'application doit interagir avec :
* Le service de gestion des stocks (`InventoryService`) pour réserver les articles.
* La passerelle de paiement (`PaymentProcessor`) pour débiter la carte du client.
* Le service de logistique (`ShippingService`) pour créer le bordereau d'expédition.
* Le service de notification (`EmailService`) pour envoyer la facture.

Si le contrôleur Web ou l'application mobile gère ces étapes directement, le code devient extrêmement couplé, difficile à tester et sujet à des incohérences si l'ordre des étapes change.

### 3. La Solution

Créer une façade `OrderPlacementFacade` qui fournit une méthode unique `placeOrder(userId, cartId, paymentDetails)`. La façade orchestre toutes les étapes du sous-système de commande et gère la cohérence de l'ensemble.

### 4. Code d'illustration (Java)

```java
// --- Sous-systèmes complexes ---
class InventoryService {
    public boolean checkAndReserveStock(String cartId) {
        System.out.println("1. [Stock] Vérification et réservation des articles pour le panier : " + cartId);
        return true;
    }
}

class PaymentProcessor {
    public boolean processPayment(String userId, double amount) {
        System.out.println("2. [Paiement] Débit de " + amount + " € pour l'utilisateur : " + userId);
        return true;
    }
}

class ShippingService {
    public String createShippingLabel(String cartId, String userId) {
        String trackingId = "TRACK-" + System.currentTimeMillis();
        System.out.println("3. [Logistique] Étiquette d'expédition générée : " + trackingId);
        return trackingId;
    }
}

class NotificationService {
    public void sendConfirmationEmail(String userId, String trackingId) {
        System.out.println("4. [Notification] Email de confirmation envoyé avec le suivi : " + trackingId);
    }
}

// --- La Façade ---
class OrderPlacementFacade {
    private InventoryService inventoryService;
    private PaymentProcessor paymentProcessor;
    private ShippingService shippingService;
    private NotificationService notificationService;

    public OrderPlacementFacade() {
        this.inventoryService = new InventoryService();
        this.paymentProcessor = new PaymentProcessor();
        this.shippingService = new ShippingService();
        this.notificationService = new NotificationService();
    }

    public boolean placeOrder(String userId, String cartId, double totalAmount) {
        System.out.println("=== Traitement de la commande via OrderPlacementFacade ===");

        if (!inventoryService.checkAndReserveStock(cartId)) {
            System.out.println(" Échec : Stock insuffisant.");
            return false;
        }

        if (!paymentProcessor.processPayment(userId, totalAmount)) {
            System.out.println(" Échec : Paiement refusé.");
            return false;
        }

        String trackingId = shippingService.createShippingLabel(cartId, userId);
        notificationService.sendConfirmationEmail(userId, trackingId);

        System.out.println(" Commande validée avec succès !\n");
        return true;
    }
}

// --- Code Client ---
public class ECommerceApp {
    public static void main(String[] args) {
        // Le client web ou mobile interagit uniquement avec la façade
        OrderPlacementFacade orderFacade = new OrderPlacementFacade();
        orderFacade.placeOrder("USR-9821", "CART-4410", 149.99);
    }
}
```

---

## Cas 2 : Contrôle Domotique Home Cinéma (Smart Home Theater Facade)

### 1. Situation / Contexte

Un système domotique haut de gamme permet de contrôler une salle de cinéma privée composée de multiples appareils électroniques (Amplificateur audio, Projecteur 4K, Lecteur de streaming, Variateur de lumière, Écran motorisé).

### 2. Le Problème

Pour lancer un film, l'utilisateur ou l'application doit effectuer manuellement une dizaine d'actions dans un ordre strict :
1. Tamiser les lumières à 10%.
2. Descendre l'écran de projection.
3. Allumer le projecteur et régler l'entrée sur HDMI 1.
4. Allumer l'amplificateur, sélectionner la source audio et régler le volume.
5. Allumer le lecteur multimédia et démarrer le film.

Répéter cette chaîne d'instructions à chaque démarrage ou arrêt de film engendre du code verbeux et répétitif.

### 3. La Solution

Mettre en place une classe `HomeTheaterFacade` exposant des méthodes haut niveau simples comme `watchMovie("Inception")` et `endMovie()`. La façade gère la mise en marche et l'extinction ordonnée de tous les équipements.

### 4. Code d'illustration (Java)

```java
// --- Équipements de la salle (Sous-systèmes) ---
class SmartLights {
    public void dim(int level) { System.out.println(" Lumières ajustées à " + level + "%"); }
    public void on() { System.out.println(" Lumières allumées à 100%"); }
}

class Projector {
    public void on() { System.out.println(" Projecteur 4K allumé"); }
    public void setInput(String input) { System.out.println(" Entrée projecteur réglée sur " + input); }
    public void off() { System.out.println(" Projecteur éteint"); }
}

class SoundSystem {
    public void on() { System.out.println(" Amplificateur audio allumé"); }
    public void setVolume(int level) { System.out.println(" Volume audio réglé à " + level); }
    public void off() { System.out.println(" Amplificateur audio éteint"); }
}

class StreamingDevice {
    public void play(String title) { System.out.println(" Lecture du film : " + title); }
    public void stop() { System.out.println(" Arrêt de la lecture vidéo"); }
}

// --- La Façade Home Cinéma ---
class HomeTheaterFacade {
    private SmartLights lights = new SmartLights();
    private Projector projector = new Projector();
    private SoundSystem sound = new SoundSystem();
    private StreamingDevice player = new StreamingDevice();

    public void watchMovie(String movieTitle) {
        System.out.println("=== Action : Démarrage de la séance cinéma ===");
        lights.dim(10);
        projector.on();
        projector.setInput("HDMI-1");
        sound.on();
        sound.setVolume(25);
        player.play(movieTitle);
        System.out.println(" Bon film !\n");
    }

    public void endMovie() {
        System.out.println("=== Action : Extinction de la séance cinéma ===");
        player.stop();
        sound.off();
        projector.off();
        lights.on();
        System.out.println(" Séance terminée.\n");
    }
}

// --- Code Client ---
public class SmartHomeApp {
    public static void main(String[] args) {
        HomeTheaterFacade homeTheater = new HomeTheaterFacade();

        // Lancement d'un film via une seule méthode
        homeTheater.watchMovie("Interstellar");

        // Fin du film via une seule méthode
        homeTheater.endMovie();
    }
}
```

---

## Cas 3 : Intégration d'un Système Legacy Mainframe Bancaire (Core Banking Integration Facade)

### 1. Situation / Contexte

Une banque traditionnelle souhaite lancer une nouvelle application mobile ultra-moderne pour permettre à ses clients de consulter leurs comptes et faire des virements. Cependant, l'infrastructure centrale de la banque repose sur un système informatique hérité (*Legacy Mainframe*) datant de plusieurs décennies.

### 2. Le Problème

Pour effectuer un simple virement, le système bancaire d'arrière-plan exige :
* L'ouverture d'un socket TCP bas niveau avec échange de poignées de main (*handshake*).
* La préparation de paquets de données binaires ou au format EBCDIC/COBOL à octets fixes.
* La gestion de jetons de session cryptographiques spécifiques et la validation de codes de transactions complexes.

Obliger les développeurs d'applications mobiles à comprendre et manipuler ces protocoles anciens est risqué, lent et source d'erreurs de sécurité.

### 3. La Solution (sans code)

L'équipe d'architecture met en place un service façade `CoreBankingServiceFacade` (souvent sous la forme d'un microservice API REST) :

1. **Abstraction complète :** La façade expose des méthodes simples et modernes au format JSON (ex: `transferFunds(sourceAcc, destAcc, amount)`).
2. **Gestion de la complexité en coulisses :** La façade traduit l'objet JSON moderne en trames binaires bas niveau, gère l'ouverture des sockets TCP vers le Mainframe, gère le time-out et les tentatives d'échec.
3. **Sécurisation et isolation :** Les développeurs de l'application mobile travaillent uniquement avec une API propre et claire sans jamais toucher aux détails techniques du système Mainframe.