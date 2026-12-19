# Decorator / Décorateur / Wrapper

Le patron de conception Decorator (ou Décorateur / Wrapper) est un patron structurel qui permet d'ajouter dynamiquement de nouvelles fonctionnalités à un objet en le plaçant à l'intérieur d'un objet « conteneur » spécial qui agit comme un emballage.

---

## 1. L'Intention

Ajouter des responsabilités ou des comportements supplémentaires à des objets individuels au moment de l'exécution, de manière flexible, sans modifier la classe d'origine et sans utiliser l'héritage.

---

## 2. Le Problème

Imaginons une bibliothèque de **Notifications** (`Notifier`). Au départ, la classe envoie simplement un e-mail à vos utilisateurs.

Plus tard, les utilisateurs demandent à recevoir aussi des notifications par **SMS**, par **Slack** et par **WhatsApp**.

* **Le piège de l'héritage :** si vous tentez d'utiliser l'héritage, vous devez créer des sous-classes pour chaque combinaison possible :
   * `EmailNotifier`
   * `SMSNotifier`
   * `SlackNotifier`
   * `EmailAndSMSNotifier`
   * `EmailAndSlackNotifier`
   * `SMSAndSlackNotifier`
   * `EmailSMSAndSlackNotifier`...
* **L'explosion combinatoire :** l'héritage est statique (fixé à la compilation) et ne permet d'hériter que d'une seule classe parente dans la plupart des langages. Combiner plusieurs comportements devient un cauchemar de maintenance.

---

## 3. La Solution

Le patron Decorator **remplace l'héritage par la composition**.

1. **L'interface commune :** l'objet de base (composant) et tous les décorateurs implémentent la même interface (ex : `Notifier` avec la méthode `send()`).
2. **L'emballage (Wrapper) :** le décorateur contient un champ qui pointe vers l'objet `Notifier` qu'il emballe.
3. **L'empilement récursif :** le décorateur effectue son action spécifique (ex : envoyer un SMS), puis délègue le reste du travail à l'objet emballé.

Vous pouvez ainsi empiler les décorateurs comme des **couches d'oignon** : `SMSDecorator` ➔ englobe `SlackDecorator` ➔ englobe `EmailNotifier`.
Un seul appel à `notifier.send()` déclenchera l'envoi de l'e-mail, puis du message Slack, puis du SMS.

---

## 4. La Structure (les rôles)

| Participant | Dans notre exemple | Rôle |
|---|---|---|
| **Interface Composant** | `Notifier` | L'interface commune pour les objets de base et les décorateurs |
| **Composant Concret** | `EmailNotifier` | L'objet de base auquel on veut ajouter des fonctionnalités |
| **Décorateur de base** | `BaseDecorator` | Classe abstraite qui implémente l'interface Composant et conserve une référence vers l'objet emballé |
| **Décorateurs Concrets** | `SMSDecorator`, `SlackDecorator` | Ajoutent des fonctionnalités spécifiques avant ou après l'appel à l'objet emballé (autres exemples : `EncryptionDecorator`, `CompressionDecorator`) |
| **Client** | `Main` (le code qui assemble la pile) | Construit la pile de décorateurs et la manipule uniquement à travers l'interface `Notifier` |

(Note : un décorateur peut agir **avant** ou **après** avoir délégué à l'objet emballé. C'est ce choix, avec l'ordre d'empilement, qui détermine l'ordre dans lequel les actions se produisent.)

```
Client ──send()──> SMSDecorator ──délègue──> SlackDecorator ──délègue──> EmailNotifier
                    (+ SMS)                    (+ Slack)                  (e-mail de base)

Tous implémentent la même interface : Notifier
```

---

## 5. Code complet (Java, dans l'ordre)

L'exemple reprend le scénario du chapitre : un `EmailNotifier` de base, auquel on ajoute à volonté l'envoi par Slack et par SMS.

```java
// ============================================================
// ÉTAPE 1 : L'INTERFACE COMPOSANT (Notifier)
// Le contrat commun : l'objet de base ET tous les décorateurs
// l'implémentent. C'est ce qui permet de les empiler.
// ============================================================
interface Notifier {
    void send(String message);
}
// ============================================================
// ÉTAPE 2 : LE COMPOSANT CONCRET (EmailNotifier)
// L'objet de base, qui fait le travail de départ : envoyer un e-mail.
// Il ne sait rien des décorateurs.
// ============================================================
class EmailNotifier implements Notifier {
    @Override
    public void send(String message) {
        System.out.println("[E-mail] " + message);
    }
}
// ============================================================
// ÉTAPE 3 : LE DÉCORATEUR DE BASE (BaseDecorator)
// - il IMPLÉMENTE l'interface Notifier (donc on peut l'utiliser partout
//   où un Notifier est attendu)
// - il CONTIENT une référence vers un autre Notifier (composition)
// - par défaut, il se contente de DÉLÉGUER à l'objet emballé
// ============================================================
abstract class BaseDecorator implements Notifier {
    // L'objet emballé : un EmailNotifier, ou un autre décorateur.
    protected final Notifier wrapped;
    BaseDecorator(Notifier wrapped) {
        this.wrapped = wrapped;
    }
    @Override
    public void send(String message) {
        wrapped.send(message);   // délégation pure
    }
}
// ============================================================
// ÉTAPE 4 : LES DÉCORATEURS CONCRETS
// Chacun ajoute UNE seule fonctionnalité (principe de responsabilité unique).
// Ici, chaque décorateur délègue d'abord à l'objet emballé (super.send),
// puis fait sa propre action : l'e-mail part donc en premier.
// ============================================================
class SlackDecorator extends BaseDecorator {
    SlackDecorator(Notifier wrapped) {
        super(wrapped);
    }
    @Override
    public void send(String message) {
        super.send(message);                          // 1. d'abord ce qui est dessous
        System.out.println("[Slack] " + message);     // 2. puis l'ajout de ce décorateur
    }
}
class SMSDecorator extends BaseDecorator {
    SMSDecorator(Notifier wrapped) {
        super(wrapped);
    }
    @Override
    public void send(String message) {
        super.send(message);                          // 1. d'abord ce qui est dessous
        System.out.println("[SMS] " + message);       // 2. puis l'ajout de ce décorateur
    }
}
// ============================================================
// ÉTAPE 5 : LE CLIENT (l'assemblage)
// Il empile les décorateurs selon les besoins, À L'EXÉCUTION, et n'utilise que l'interface Notifier.
// ============================================================
public class Main {
    public static void main(String[] args) {
        // Réglages d'un utilisateur (ils pourraient venir d'une configuration)
        boolean veutSlack = true;
        boolean veutSms = true;
        // On part de l'objet de base...
        Notifier notifier = new EmailNotifier();
        // ...et on ajoute des couches selon les réglages
        if (veutSlack) {
            notifier = new SlackDecorator(notifier);   // englobe EmailNotifier
        }
        if (veutSms) {
            notifier = new SMSDecorator(notifier);     // englobe le reste
        }
        System.out.println("=== Pile : E-mail + Slack + SMS ===");
        notifier.send("Serveur en panne !");   // un seul appel, trois envois

        // Autre utilisateur : seulement e-mail + SMS, sans aucune nouvelle classe
        Notifier autre = new SMSDecorator(new EmailNotifier());
        System.out.println("=== Pile : E-mail + SMS ===");
        autre.send("Serveur en panne !");
    }
}
```

### Suivre l'exécution

1. Dans `main`, on construit la pile : `SMSDecorator` ➔ `SlackDecorator` ➔ `EmailNotifier`. Pour le client, `notifier` est juste un `Notifier`.
2. `notifier.send(...)` entre dans `SMSDecorator.send()`, qui appelle d'abord `super.send()`. Celui-ci délègue à l'objet emballé, c'est-à-dire `SlackDecorator`.
3. `SlackDecorator.send()` fait pareil : il délègue d'abord à `EmailNotifier`, qui affiche le message **E-mail**.
4. On remonte la pile : `SlackDecorator` affiche le message **Slack**, puis `SMSDecorator` affiche le message **SMS**.
5. Pour le deuxième utilisateur, on a simplement une pile plus courte, **sans créer de nouvelle classe** (`EmailAndSMSNotifier` n'existe pas).

---

## 6. Applicabilité

1. **Vous voulez ajouter des comportements à des objets au moment de l'exécution, sans casser le code qui les utilise.** Dans notre exemple, le client voit toujours un `Notifier`, quelle que soit la pile de décorateurs.
2. **Il est impossible ou peu pratique d'étendre un comportement avec l'héritage.** Cela arrive quand l'héritage provoque une explosion de sous-classes (les combinaisons du problème), ou quand la classe ne peut pas être étendue (par exemple une classe `final` en Java).

**Quand ne pas l'utiliser :**
- S'il n'y a qu'**une seule combinaison fixe** de comportements, une simple sous-classe ou une méthode en plus suffit (critique n°3, le marteau).
- Si vous avez besoin de **retirer une couche précise** au milieu de la pile, ou si le résultat dépend fortement de l'ordre d'empilement, le patron devient délicat à utiliser.

---

## 7. Résumé des Avantages et Inconvénients

**Avantages**

* **Grande flexibilité dynamique :** possibilité d'ajouter ou de retirer des responsabilités à un objet à la volée pendant l'exécution.
* **Combinaison de comportements :** on peut cumuler plusieurs décorateurs dans n'importe quel ordre.
* **Principe de responsabilité unique (SRP) :** une classe complexe est découpée en plusieurs décorateurs focalisés sur une seule tâche (chiffrement, compression, envoi SMS...).

**Inconvénients**

* **Difficile d'enlever une couche précise :** retirer un décorateur situé au milieu de la pile est complexe.
* **Ordre de la pile :** le résultat dépend parfois fortement de l'ordre d'empilement des décorateurs (ex : chiffrer puis compresser vs compresser puis chiffrer).
* **Code verbeux :** multiplie les petites classes de décorateurs secondaires.
