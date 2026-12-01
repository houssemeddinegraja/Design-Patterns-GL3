# Patron de conception : Command (Commande)

*Alias : Action, Transaction*

Le patron de conception **Command** est un patron **comportemental** qui transforme une requête (ou une action) en un objet autonome contenant toutes les informations nécessaires à son exécution. Cette transformation permet de paramétrer des méthodes avec différentes requêtes, de différer ou planifier l'exécution d'une action, de mettre les requêtes en file d'attente et de prendre en charge les opérations réversibles (**annuler / rétablir**).

### 1. L'Intention

Encapsuler une requête sous la forme d'un objet, permettant ainsi de paramétrer les clients avec différentes requêtes, de gérer des files d'attente ou un journal d'exécution (*logging*), et de supporter l'annulation des opérations (*Undo / Redo*).

### 2. Le Problème

Imaginons le développement d'un éditeur de texte doté d'une barre d'outils contenant de nombreux boutons (`Copier`, `Couper`, `Coller`, `Sauvegarder`, `Annuler`).

**Conséquences d'une approche naïve (créer une sous-classe par bouton) :**

* **Explosion du nombre de classes :** Si vous créez une sous-classe `CopyButton`, `PasteButton`, `SaveButton`, vous obtenez des dizaines de classes uniquement pour des clics de boutons.
* **Duplication de code :** L'action « Copier » peut être déclenchée depuis un bouton de la barre d'outils, un menu contextuel (clic droit) ou un raccourci clavier (`Ctrl+C`). Sans découplage, le code métier de copie est dupliqué à trois endroits différents.
* **Couplage fort :** L'interface graphique (UI) dépend directement des classes de logique métier.

### 3. La Solution

Appliquer le **Principe de Responsabilité Unique (SRP)** en séparant l'interface utilisateur de la logique métier grâce à une couche intermédiaire :

1. **L'émetteur (*Invoker*) :** L'élément d'interface (bouton, raccourci, planificateur de tâches) ne sait plus *comment* exécuter l'opération. Il conserve simplement une référence vers un objet implémentant l'interface `Command` et appelle sa méthode `execute()`.
2. **La commande (*Command*) :** Encapsule la demande, les paramètres nécessaires et la référence vers le **destinataire (*Receiver*)** qui effectuera le véritable travail métier.
3. **Le destinataire (*Receiver*) :** L'objet métier (ex : l'éditeur de texte, le moteur de base de données) qui contient la logique réelle.

> **Analogie :**
>
> La **commande au restaurant** : Vous (le *Client*) passez commande au serveur (*Invoker*). Le serveur écrit votre demande sur un bon papier (*Command*) et l'accroche en cuisine. Le cuisinier (*Receiver*) lit le bon et prépare le plat. Le serveur n'a pas besoin de savoir cuisiner, et le cuisinier n'a pas besoin de parler aux clients.

### 4. La Structure (Les Rôles)

* **Command (Interface) :** Déclare généralement une seule méthode pour exécuter la commande (`execute()`), et éventuellement une méthode `undo()` pour l'annulation.
* **ConcreteCommand :** Implémente `Command`. Définit le lien entre un objet `Receiver` et une action. Stocke les paramètres de la requête ainsi que l'état précédent si l'opération doit être annulable.
* **Receiver (Destinataire) :** Contient la logique métier réelle. N'importe quelle classe peut jouer le rôle de destinataire.
* **Invoker (Émetteur / Déclencheur) :** Demande à la commande d'exécuter la requête. Il ne connaît que l'interface `Command` (pas les classes concrètes ni le `Receiver`).
* **Client :** Crée et configure les objets `ConcreteCommand` en leur associant leur `Receiver` et leurs paramètres, puis les injecte dans l'`Invoker`.

### 5. Exemple de Code Java (Éditeur de Texte avec Annulation / Undo)

```java
import java.util.Stack;

// ===================================================
// 1. RECEIVER (La logique métier réelle)
// ===================================================
class TextEditor {
    private StringBuilder text = new StringBuilder();

    public void append(String newText) {
        text.append(newText);
    }

    public void deleteLast(int length) {
        int start = Math.max(0, text.length() - length);
        text.delete(start, text.length());
    }

    public String getText() {
        return text.toString();
    }
}

// ===================================================
// 2. INTERFACE COMMAND
// ===================================================
interface Command {
    void execute();
    void undo();
}

// ===================================================
// 3. CONCRETE COMMAND
// ===================================================
class WriteCommand implements Command {
    private final TextEditor editor;
    private final String textToWrite;

    public WriteCommand(TextEditor editor, String textToWrite) {
        this.editor = editor;
        this.textToWrite = textToWrite;
    }

    @Override
    public void execute() {
        editor.append(textToWrite);
    }

    @Override
    public void undo() {
        editor.deleteLast(textToWrite.length());
    }
}

// ===================================================
// 4. INVOKER (Déclencheur + Historique d'annulation)
// ===================================================
class CommandManager {
    private final Stack<Command> history = new Stack<>();

    public void executeCommand(Command command) {
        command.execute();
        history.push(command);
    }

    public void undoLast() {
        if (!history.isEmpty()) {
            Command lastCommand = history.pop();
            lastCommand.undo();
        } else {
            System.out.println("[Info] Rien à annuler.");
        }
    }
}

// ===================================================
// 5. CLIENT
// ===================================================
public class MainCommand {
    public static void main(String[] args) {
        TextEditor editor = new TextEditor();
        CommandManager manager = new CommandManager();

        manager.executeCommand(new WriteCommand(editor, "Bonjour "));
        manager.executeCommand(new WriteCommand(editor, "INSAT !"));
        System.out.println("Texte actuel : " + editor.getText()); // Bonjour INSAT !

        manager.undoLast();
        System.out.println("Après Undo   : " + editor.getText()); // Bonjour 
    }
}
```

### 6. Mots Déclencheurs pour les QCM

Repérez ces indices dans les énoncés d'examen :

* *« Encapsuler une requête / une action sous forme d'un objet »*
* *« Implémenter un mécanisme d'annulation / rétablissement (Undo / Redo) »*
* *« Mettre des opérations en file d'attente (Queue), planifier leur exécution ou les exécuter de manière asynchrone »*
* *« Enregistrer un historique ou un journal d'opérations (Logging / Transactions) »*
* *« Découpler l'objet qui invoque l'opération (ex: bouton UI) de celui qui sait comment l'exécuter »*
* *« Créer des macros (combinaisons séquentielles de plusieurs actions) »*

### 7. Résumé des Avantages et Inconvénients

**Avantages**

* **Principe de Responsabilité Unique (SRP) :** Découple les classes qui déclenchent des opérations de celles qui les exécutent.
* **Principe Ouvert/Fermé (OCP) :** Vous pouvez introduire de nouvelles commandes dans l'application sans casser le code existant.
* **Fonctionnalités avancées :** Facilite l'implémentation de l'historique (`Undo/Redo`), des tâches différées et des macros (assemblage de commandes).

**Inconvénients**

* **Complexité accrue :** Ajoute une couche d'indirection supplémentaire entre les émetteurs et les destinataires, multipliant le nombre de petites classes de commandes.
