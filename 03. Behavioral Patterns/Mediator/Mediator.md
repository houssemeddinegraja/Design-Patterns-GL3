# Patron de conception : Mediator (Médiateur)

*Alias : Intermediary, Controller (Contrôleur)*

Le patron de conception **Mediator** est un patron **comportemental** qui permet de réduire les dépendances chaotiques entre des objets. Le patron restreint les communications directes entre les objets et les force à collaborer uniquement via un objet **médiateur**.

### 1. L'Intention

Définir un objet qui encapsule la façon dont un ensemble d'objets interagissent. Le médiateur favorise un couplage faible en empêchant les objets de se référencer explicitement les uns les autres, et vous permet de faire varier leurs interactions de manière indépendante.

### 2. Le Problème

Imaginons une boîte de dialogue d'authentification contenant plusieurs composants d'interface graphique : un bouton `OK`, une case à cocher `Se souvenir de moi`, un champ `Email`, un champ `Mot de passe` et un bouton `Annuler`.

**Conséquences d'une approche naïve (communication directe entre composants) :**

* **Couplage fort (« plat de spaghettis ») :** Si la case à cocher doit afficher ou masquer un champ texte, elle doit posséder une référence directe vers ce champ. Le bouton `OK` doit connaître tous les champs pour les valider avant de soumettre.

* **Impossibilité de réutiliser les composants :** Un composant `Button` ou `TextBox` rempli de logique spécifique à la fenêtre d'authentification ne peut plus être réutilisé ailleurs dans l'application.

* **Maintenance difficile :** Ajouter un nouveau composant oblige à modifier de multiples classes existantes.

### 3. La Solution

Interdire toute communication directe entre les composants et les faire passer par un objet central appelé **Médiateur** :

1. Chaque composant ne possède qu'une seule référence : celle vers l'interface **`Mediator`**.

2. Lorsqu'un événement se produit sur un composant (un clic, une saisie de texte, un cochage), il notifie simplement le médiateur (`mediator.notify(this, "click")`).

3. Le médiateur reçoit l'événement et coordonne lui-même les réactions des autres composants concernés.

> **Analogie :**
>
> La **tour de contrôle d'un aéroport** : Les pilotes des avions (*Components*) ne se parlent jamais directement pour décider qui a le droit d'atterrir en premier. Ils communiquent tous exclusivement avec la tour de contrôle (*Mediator*), qui a une vue globale du trafic et coordonne les atterrissages sans collision.

### 4. La Structure (Les Rôles)

* **Mediator (Interface) :** Déclare la méthode de communication utilisée par les composants pour notifier le médiateur (généralement une seule méthode `notify(sender, event)`).

* **ConcreteMediator :** Implémente `Mediator`. Encapsule les relations entre les différents composants en conservant souvent des références vers tous les composants qu'il supervise.

* **Component (Classe abstraite de base) :** Contient une référence vers l'interface `Mediator` et factorise la logique commune à tous les composants (ex : enregistrer le médiateur via un constructeur ou un setter).

* **ConcreteComponents :** Contiennent la logique métier propre à chaque élément. Ils ne se connaissent **pas** entre eux et communiquent uniquement via leur `mediator`.

### 5. Exemple de Code Java (Boîte de Dialogue d'Authentification)

```java
// ===================================================
// 1. INTERFACE MEDIATOR (Contrat de communication)
// ===================================================
// Définit la méthode unique que les composants appellent pour signaler un événement.
interface Mediator {
    void notify(Component sender, String event);
}

// ===================================================
// 2. CLASSE ABSTRAITE COMPONENT (Base des collègues)
// ===================================================
// Factorise la référence vers le médiateur pour tous les composants concrets.
abstract class Component {
    protected Mediator mediator; // Référence unique vers le médiateur (jamais vers un autre composant)

    public Component(Mediator mediator) {
        this.mediator = mediator;
    }

    public void setMediator(Mediator mediator) {
        this.mediator = mediator;
    }
}

// ===================================================
// 3. CONCRETE COMPONENTS (Composants indépendants)
// ===================================================
// Ne connaissent que le Mediator et ignorent totalement l'existence des autres composants.
class CheckBox extends Component {
    private boolean checked = false;

    public CheckBox(Mediator mediator) {
        super(mediator);
    }

    public void check() {
        this.checked = !this.checked;
        System.out.println("[CheckBox] État changé : " + (checked ? "Cochée" : "Décochée"));
        mediator.notify(this, "check"); // Notifie le médiateur sans décider de la suite
    }

    public boolean isChecked() {
        return checked;
    }
}

class TextBox extends Component {
    private final String name;
    private boolean visible = true;

    public TextBox(Mediator mediator, String name) {
        super(mediator);
        this.name = name;
    }

    public void setVisible(boolean visible) {
        this.visible = visible;
        System.out.println("[TextBox '" + name + "'] Visibilité : " + (visible ? "Affiché" : "Masqué"));
    }

    public void input(String text) {
        System.out.println("[TextBox '" + name + "'] Saisie : " + text);
        mediator.notify(this, "keypress");
    }
}

class Button extends Component {
    private final String label;

    public Button(Mediator mediator, String label) {
        super(mediator);
        this.label = label;
    }

    public void click() {
        System.out.println("[Button '" + label + "'] Cliqué !");
        mediator.notify(this, "click");
    }
}

// ===================================================
// 4. CONCRETE MEDIATOR (Le chef d'orchestre)
// ===================================================
// Centralise toute la logique de coordination entre les composants de la fenêtre.
class AuthenticationDialog implements Mediator {
    private CheckBox loginOrRegisterChkBx;
    private TextBox loginUsername;
    private TextBox registrationEmail;
    private Button okBtn;

    // Méthodes pour enregistrer les composants auprès du médiateur
    public void setLoginOrRegisterChkBx(CheckBox chkBx) { this.loginOrRegisterChkBx = chkBx; }
    public void setLoginUsername(TextBox txt) { this.loginUsername = txt; }
    public void setRegistrationEmail(TextBox txt) { this.registrationEmail = txt; }
    public void setOkBtn(Button btn) { this.okBtn = btn; }

    @Override
    public void notify(Component sender, String event) {
        // Règle 1 : Si la case à cocher change, on bascule les champs visibles
        if (sender == loginOrRegisterChkBx && "check".equals(event)) {
            if (loginOrRegisterChkBx.isChecked()) {
                System.out.println("  -> [Mediator] Mode INSCRIPTION activé.");
                loginUsername.setVisible(false);
                registrationEmail.setVisible(true);
            } else {
                System.out.println("  -> [Mediator] Mode CONNEXION activé.");
                loginUsername.setVisible(true);
                registrationEmail.setVisible(false);
            }
        }

        // Règle 2 : Si on clique sur OK, on valide le formulaire actif
        if (sender == okBtn && "click".equals(event)) {
            System.out.println("  -> [Mediator] Validation et soumission du formulaire en cours...");
        }
    }
}

// ===================================================
// 5. CLIENT
// ===================================================
public class MainMediator {
    public static void main(String[] args) {
        AuthenticationDialog dialog = new AuthenticationDialog();

        // Création des composants reliés uniquement au médiateur
        CheckBox modeCheckbox = new CheckBox(dialog);
        TextBox loginUser = new TextBox(dialog, "Username");
        TextBox regEmail = new TextBox(dialog, "Email");
        Button okButton = new Button(dialog, "OK");

        // Enregistrement des composants dans le médiateur
        dialog.setLoginOrRegisterChkBx(modeCheckbox);
        dialog.setLoginUsername(loginUser);
        dialog.setRegistrationEmail(regEmail);
        dialog.setOkBtn(okButton);

        System.out.println("--- Action 1 : L'utilisateur coche la case ---");
        modeCheckbox.check();

        System.out.println("\n--- Action 2 : L'utilisateur clique sur OK ---");
        okButton.click();
    }
}

```

### 6. Mots Déclencheurs pour les QCM

Repérez ces indices dans les énoncés d'examen :

* *« Réduire les dépendances chaotiques (couplage fort) entre plusieurs objets qui communiquent entre eux »*

* *« Centraliser la logique de communication / coordination dans un objet intermédiaire unique »*

* *« Empêcher les composants de se référencer directement les uns les autres (communication plusieurs-à-plusieurs transformée en étoile) »*

* *« Réutiliser des composants UI (boutons, cases à cocher) dans différentes boîtes de dialogue »*

* *« Analogie de la tour de contrôle aérienne ou d'un salon de chat (Chatroom) »*

### 7. Résumé des Avantages et Inconvénients

**Avantages**

* **Principe de Responsabilité Unique (SRP) :** Regroupe les communications entre plusieurs composants en un seul endroit, plus facile à comprendre et à maintenir.

* **Principe Ouvert/Fermé (OCP) :** Vous pouvez introduire de nouveaux médiateurs sans modifier les composants eux-mêmes.

* **Couplage faible et réutilisabilité :** Les composants deviennent indépendants et facilement réutilisables.

**Inconvénients**

* **Risque de « God Object » (Objet Dieu) :** Avec le temps, le médiateur peut devenir excessivement complexe et concentrer trop de responsabilités s'il gère trop de composants.
