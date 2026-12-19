# Patron de conception : State (État)

*Alias : Objects for States*

Le patron de conception **State** est un patron **comportemental** qui permet à un objet de modifier son comportement lorsque son état interne change. L'objet donne alors l'impression de **changer de classe**.

### 1. L'Intention

Permettre à un objet (le **Contexte**) de déléguer son comportement dépendant de l'état à des objets d'état distincts, et de modifier dynamiquement ce comportement lors des transitions d'état à l'exécution.

### 2. Le Problème

Imaginons une classe `Document` pouvant se trouver dans trois états : **Brouillon (`Draft`)**, **Modération (`Moderation`)** et **Publié (`Published`)**. Le comportement de la méthode `publish()` dépend entièrement de l'état actuel :

* En `Draft`, le document est envoyé en `Moderation`.
* En `Moderation`, il devient `Published` (uniquement si l'utilisateur est administrateur).
* En `Published`, la méthode `publish()` ne fait plus rien.

**Conséquences d'une approche naïve (grands blocs `if/else` ou `switch`) :**

* **Violation du Principe Ouvert/Fermé (OCP) :** Ajouter un nouvel état (ex : `Archived`) oblige à ouvrir et modifier toutes les méthodes contenant des `switch(state)`.
* **Code monolithique et illisible :** Plus le nombre d'états et d'actions augmente, plus les conditions imbriquées deviennent impossibles à maintenir.

### 3. La Solution

Créer une classe distincte pour chaque état possible de l'objet et extraire tous les comportements spécifiques à cet état dans cette classe :

1. L'objet principal (le **Contexte**) ne gère plus les conditions lui-même ; il conserve simplement une référence vers l'objet `State` actuel et lui **délègue** tout le travail.
2. Pour passer d'un état à un autre (**transition**), il suffit de remplacer l'objet `State` actif par une autre instance de `State` via `context.changeState(newState)`.
3. Contrairement au patron **Strategy**, les états concrets peuvent se connaître entre eux et **déclencher eux-mêmes les transitions** vers un autre état.

> **Analogie :**
>
> Les **boutons d'un smartphone** : Le comportement du bouton physique d'alimentation change radicalement selon l'état du téléphone : s'il est *Verrouillé*, il allume l'écran ; s'il est *Déverrouillé*, il verrouille l'écran ; s'il est *Éteint*, il démarre le système.

### 4. La Structure (Les Rôles)

* **State (Interface) :** Déclare les méthodes spécifiques aux états qui doivent être implémentées par tous les états concrets.
* **BaseState (Classe abstraite) :** Factorise la référence protégée vers le `Context` (`protected Context context;`) ainsi que les comportements par défaut communs aux états.
* **ConcreteStates (États concrets) :** Implémentent le comportement propre à un état donné et déclenchent éventuellement les transitions vers l'état suivant via le `context`.
* **Context (Contexte) :** Conserve une référence vers une instance de `State` représentant son état actuel, expose une méthode `changeState(State)` et délègue toutes les requêtes clients à l'objet état actif.

### 5. Exemple de Code Java (Cycle de Vie d'un Document)

```java
// ===================================================
// 1. INTERFACE STATE (Contrat des états)
// ===================================================
// Déclare les actions dont le comportement varie selon l'état du document.
interface DocumentState {
    void render();
    void publish(boolean isAdmin);
}

// ===================================================
// 2. CLASSE ABSTRAITE BASESTATE (Logique commune)
// ===================================================
// Factorise la référence vers le Context pour permettre aux états concrets
// de déclencher des transitions d'état.
abstract class BaseDocumentState implements DocumentState {
    protected DocumentContext context;

    public BaseDocumentState(DocumentContext context) {
        this.context = context;
    }

    @Override
    public void render() {
        System.out.println("[Document] Affichage standard du contenu.");
    }
}

// ===================================================
// 3. CONCRETE STATES (Comportements et transitions)
// ===================================================
class DraftState extends BaseDocumentState {
    public DraftState(DocumentContext context) {
        super(context);
    }

    @Override
    public void publish(boolean isAdmin) {
        System.out.println("[Brouillon] Envoi du document en modération...");
        // Transition déclenchée par l'état lui-même
        context.changeState(new ModerationState(context));
    }
}

class ModerationState extends BaseDocumentState {
    public ModerationState(DocumentContext context) {
        super(context);
    }

    @Override
    public void publish(boolean isAdmin) {
        if (isAdmin) {
            System.out.println("[Modération] Approuvé par l'admin ! Publication en cours...");
            context.changeState(new PublishedState(context));
        } else {
            System.out.println("[Modération] Refusé : seul un administrateur peut publier.");
        }
    }
}

class PublishedState extends BaseDocumentState {
    public PublishedState(DocumentContext context) {
        super(context);
    }

    @Override
    public void publish(boolean isAdmin) {
        System.out.println("[Publié] Le document est déjà en ligne. Aucune action requise.");
    }
}

// ===================================================
// 4. CONTEXT (L'objet dont le comportement change)
// ===================================================
class DocumentContext {
    private DocumentState currentState;

    public DocumentContext() {
        // État initial par défaut
        this.currentState = new DraftState(this);
    }

    public void changeState(DocumentState newState) {
        this.currentState = newState;
    }

    public void render() {
        currentState.render();
    }

    public void publish(boolean isAdmin) {
        // Délégation totale à l'état actuel
        currentState.publish(isAdmin);
    }
}

// ===================================================
// 5. CLIENT
// ===================================================
public class MainState {
    public static void main(String[] args) {
        DocumentContext doc = new DocumentContext();

        doc.publish(false); // Draft -> Moderation
        doc.publish(false); // Moderation -> Refusé (pas admin)
        doc.publish(true);  // Moderation -> Published
        doc.publish(true);  // Published -> Déjà en ligne
    }
}
```

### 6. Mots Déclencheurs pour les QCM

Repérez ces indices dans les énoncés d'examen :

* *« Un objet modifie son comportement lorsque son état interne change (il semble changer de classe) »*
* *« Remplacer de gigantesques instructions conditionnelles (`if/else`, `switch`) basées sur un état ou un statut »*
* *« Modéliser une machine à états finis (Finite State Machine) avec des transitions explicites »*
* *« Les états concrets déclenchent eux-mêmes les transitions vers l'état suivant via une référence au Contexte »*

### 7. Résumé des Avantages et Inconvénients

**Avantages**

* **Principe de Responsabilité Unique (SRP) :** Le code lié à un état particulier est isolé dans sa propre classe.
* **Principe Ouvert/Fermé (OCP) :** Vous pouvez introduire de nouveaux états sans modifier les états existants ni le contexte.
* **Simplification du code :** Élimine les longues chaînes de conditions (`switch/case`) dans le contexte.

**Inconvénients**

* **Surcharge inutile :** Si une machine à états ne comporte que deux ou trois états très simples qui changent rarement, appliquer ce patron alourdit le code.
