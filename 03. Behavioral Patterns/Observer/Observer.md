# Patron de conception : Observer (Observateur)

*Alias : Publish-Subscribe (Pub-Sub), Event-Subscriber, Listener (Écouteur)*

Le patron de conception **Observer** est un patron **comportemental** qui permet de mettre en place un mécanisme de souscription (*abonnement*) afin de notifier automatiquement plusieurs objets de tout événement ou changement d'état affectant l'objet qu'ils observent.

### 1. L'Intention

Définir une dépendance **un-à-plusieurs (`1..N`)** entre des objets de sorte que, lorsqu'un objet (le **Sujet / Éditeur**) change d'état, tous ses dépendants (les **Observateurs / Abonnés**) en soient **notifiés et mis à jour automatiquement**.

### 2. Le Problème

Imaginons deux types d'objets : un **`Client`** et un **`Magasin`**. Le client est très intéressé par la sortie prochaine d'un nouveau modèle de smartphone qui sera disponible dans ce magasin.

**Conséquences d'une approche naïve :**

* **Interrogation répétée (*Polling*) :** Le client se déplace (ou envoie une requête) au magasin tous les jours pour vérifier la disponibilité du produit. C'est du gaspillage de temps et de ressources réseau tant que le produit n'est pas arrivé.

* **Spam de notifications :** Le magasin envoie un e-mail à *tous* ses clients à chaque nouvelle livraison. Cela évite les déplacements inutiles, mais inonde les clients qui ne sont pas intéressés par ce produit spécifique.

### 3. La Solution

Introduire un mécanisme d'**abonnement / désabonnement** directement dans l'objet qui possède l'état intéressant (le **Sujet / Éditeur / Publisher**) :

1. Le `Subject` maintient une liste de références vers des objets **Observateurs (`Observer`)**.

2. Il expose des méthodes publiques permettant à n'importe quel objet de s'abonner (`attach` / `subscribe`) ou de se désabonner (`detach` / `unsubscribe`) dynamiquement à l'exécution.

3. Dès qu'un événement important se produit dans le `Subject`, il parcourt sa liste d'abonnés et appelle la méthode `update()` sur chacun d'eux.

> **Analogie :**
>
> L'**abonnement à un magazine ou un journal** : Vous n'allez pas au kiosque tous les matins pour demander si le nouveau numéro est sorti. Vous vous abonnez (*subscribe*) auprès de l'éditeur (*Subject*), et dès qu'un nouveau numéro est imprimé, il est livré directement dans votre boîte aux lettres (*update*). Si vous n'êtes plus intéressé, vous vous désabonnez (*unsubscribe*).

### 4. La Structure (Les Rôles)

* **Subject / Publisher (Interface) :** Déclare les opérations de gestion des abonnements : `attach(Observer)`, `detach(Observer)` et `notifyObservers()`.

* **BaseSubject (Classe abstraite) :** Factorise la liste des observateurs (`List<Observer>`) ainsi que l'implémentation commune de `attach()`, `detach()` et `notifyObservers()`.

* **ConcreteSubject (Éditeur concret) :** Contient l'état métier réel. Dès que son état change, il appelle `notifyObservers()` héritée de `BaseSubject`.

* **Observer / Subscriber (Interface) :** Déclare l'interface de notification, généralement constituée d'une seule méthode `update(String eventData)` (ou `update(Subject s)`).

* **ConcreteObservers (Abonnés concrets) :** Implémentent `Observer` et définissent la réaction spécifique à effectuer lors de la réception d'une notification.

* **Client :** Crée le `Subject` et les `Observer`, puis enregistre les abonnés auprès du sujet.

### 5. Exemple de Code Java (Système de Notification de Sortie de Produit)

```java
import java.util.ArrayList;
import java.util.List;

// ===================================================
// 1. INTERFACE OBSERVER (Contrat des abonnés)
// ===================================================
// Déclare la méthode unique que le sujet appellera lors d'une notification.
interface Observer {
    void update(String eventMessage);
}

// ===================================================
// 2. INTERFACE SUBJECT (Contrat de l'éditeur)
// ===================================================
// Définit les opérations d'abonnement, de désabonnement et de diffusion.
interface Subject {
    void attach(Observer observer);
    void detach(Observer observer);
    void notifyObservers(String eventMessage);
}

// ===================================================
// 3. CLASSE ABSTRAITE BASESUBJECT (Logique commune)
// ===================================================
// Centralise la gestion de la liste des abonnés pour éviter toute duplication.
abstract class BaseSubject implements Subject {
    private final List<Observer> observers = new ArrayList<>();

    @Override
    public void attach(Observer observer) {
        if (!observers.contains(observer)) {
            observers.add(observer);
        }
    }

    @Override
    public void detach(Observer observer) {
        observers.remove(observer);
    }

    @Override
    public void notifyObservers(String eventMessage) {
        // Notifie dynamiquement tous les abonnés inscrits
        for (Observer observer : observers) {
            observer.update(eventMessage);
        }
    }
}

// ===================================================
// 4. CONCRETE SUBJECT (Le magasin)
// ===================================================
// Possède l'état métier (stock) et déclenche les notifications à chaque mise à jour.
class StoreSubject extends BaseSubject {
    private String latestProduct;

    public void addNewProduct(String productName) {
        this.latestProduct = productName;
        System.out.println("[Magasin] Nouveau produit en stock : " + latestProduct);
        // Alerte automatique de tous les abonnés
        notifyObservers("Le produit '" + latestProduct + "' est maintenant disponible !");
    }
}

// ===================================================
// 5. CONCRETE OBSERVERS (Les différents types de clients)
// ===================================================
class EmailSubscriber implements Observer {
    private final String email;

    public EmailSubscriber(String email) {
        this.email = email;
    }

    @Override
    public void update(String eventMessage) {
        System.out.println("  -> [EMAIL vers " + email + "] " + eventMessage);
    }
}

class SmsSubscriber implements Observer {
    private final String phoneNumber;

    public SmsSubscriber(String phoneNumber) {
        this.phoneNumber = phoneNumber;
    }

    @Override
    public void update(String eventMessage) {
        System.out.println("  -> [SMS vers " + phoneNumber + "] " + eventMessage);
    }
}

// ===================================================
// 6. CLIENT
// ===================================================
public class MainObserver {
    public static void main(String[] args) {
        StoreSubject store = new StoreSubject();

        Observer aliceEmail = new EmailSubscriber("alice@insat.tn");
        Observer bobSms = new SmsSubscriber("+216 55 000 111");

        // Abonnement dynamique à l'exécution
        store.attach(aliceEmail);
        store.attach(bobSms);

        System.out.println("--- 1er Arrivage ---");
        store.addNewProduct("Laptop Pro 2026");

        // Désabonnement d'Alice
        store.detach(aliceEmail);

        System.out.println("\n--- 2ème Arrivage (après désabonnement d'Alice) ---");
        store.addNewProduct("Casque Audio ANC");
    }
}
```

### 6. Mots Déclencheurs pour les QCM

Repérez ces indices dans les énoncés d'examen :

* *« Dépendance un-à-plusieurs (1-to-Many) : quand un objet change d'état, tous ses dépendants sont notifiés automatiquement »*
* *« Mécanisme d'abonnement / désabonnement (Subscribe / Unsubscribe, Attach / Detach) »*
* *« Éditeur / Abonné (Publisher / Subscriber) ou Écouteur d'événements (Event Listener) »*
* *« Éviter l'interrogation périodique (polling) inefficace »*
* *« Découpler le sujet (qui produit l'événement) des observateurs (qui réagissent à l'événement) »*

### 7. Résumé des Avantages et Inconvénients

**Avantages**

* **Principe Ouvert/Fermé (OCP) :** Vous pouvez introduire de nouvelles classes d'abonnés (`Observer`) sans jamais modifier le code de l'éditeur (`Subject`).
* **Relations dynamiques :** Vous pouvez établir et rompre des liens entre objets pendant l'exécution du programme.

**Inconvénients**

* **Ordre de notification aléatoire :** Les abonnés sont notifiés dans un ordre qui n'est généralement pas garanti.
* **Risque de fuites mémoire (*Memory Leaks*) :** Si un observateur n'est pas correctement désabonné (`detach()`), le sujet conserve une référence vers lui et empêche le *Garbage Collector* de le libérer.
