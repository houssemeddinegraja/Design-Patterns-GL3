# Patron de conception : Memento (Mémento)

*Alias : Snapshot (Instantané), Token*

Le patron de conception **Memento** est un patron **comportemental** qui permet de sauvegarder et de restaurer l'état précédent d'un objet sans révéler les détails de son implémentation (sans violer son **encapsulation**).

### 1. L'Intention

Capturer et externaliser l'état interne d'un objet afin que celui-ci puisse être restauré dans cet état ultérieurement, le tout **sans violer le principe d'encapsulation**.

### 2. Le Problème

Imaginons un éditeur de texte avancé qui doit implémenter une fonctionnalité **Annuler (`Undo`)**. Avant d'effectuer une modification sur le document, l'application doit enregistrer son état actuel (texte, position du curseur, style de police, etc.).

**Conséquences d'une approche naïve (copier les attributs depuis l'extérieur) :**

* **Violation de l'encapsulation :** La plupart des attributs importants d'un objet sont `private`. Un objet externe ne peut donc pas y accéder pour les copier.

* **Couplage fort :** Si vous rendez tous les attributs `public` pour pouvoir faire des sauvegardes, vous exposez les détails internes de la classe. Dès que vous ajoutez ou modifiez un attribut dans l'éditeur, toutes les classes de sauvegarde cassent.

### 3. La Solution

Confier la création des instantanés (**snapshots**) à l'objet lui-même, le **Créateur (`Originator`)** :

1. Seul l'`Originator` a un accès complet à ses propres attributs privés. Il crée donc un objet **Memento** immuable qui contient une copie de son état interne.

2. Cet objet **Memento** est transmis à un **Gardien (`Caretaker`)** qui le stocke dans un historique (souvent une pile `Stack`), **sans jamais lire ni modifier le contenu interne du Memento**.

3. Lorsque l'utilisateur clique sur « Annuler », le `Caretaker` récupère le dernier `Memento` de la pile et le redonne à l'`Originator` pour qu'il restaure lui-même son état.

> **Analogie :**
>
> La **sauvegarde dans un jeu vidéo** (*Save/Load*) : Avant d'affronter un boss, vous créez une sauvegarde. Le fichier de sauvegarde (`Memento`) contient toute la mémoire interne du jeu (vie, inventaire, position), mais le système de gestion des fichiers (`Caretaker`) ne peut pas modifier vos points de vie en ouvrant le fichier ; il se contente de le conserver pour que le jeu (`Originator`) puisse le recharger si vous perdez.

### 4. La Structure (Les Rôles)

* **Originator (Créateur) :** L'objet métier dont on veut sauvegarder l'état. Il fournit deux méthodes clés : `save()` (crée un instantané de son état courant) et `restore(memento)` (restaure son état depuis un instantané).

* **Memento (Interface / Classe immuable) :** Un objet de valeur qui agit comme un instantané de l'état de l'`Originator`. Par bonne pratique d'encapsulation, il est **immuable** (pas de *setters*) et ne révèle pas ses données internes au `Caretaker` (souvent implémenté comme une classe interne ou via une interface marqueur `Memento` pour le `Caretaker`).

* **Caretaker (Gardien) :** Conserve l'historique des `Memento` (ex : une `Stack<Memento>`). Il sait *quand* et *pourquoi* demander une sauvegarde ou une restauration, mais ne sait jamais ce qu'il y a à l'intérieur du `Memento`.

### 5. Exemple de Code Java (Éditeur de Texte avec Encapsulation Stricte)

```java
import java.util.Stack;

// ===================================================
// 1. INTERFACE MEMENTO (Vue restreinte pour le Caretaker)
// ===================================================
// Le Caretaker ne manipule que cette interface : il ne peut ni lire
// ni modifier l'état interne sauvegardé (encapsulation strictement préservée).
interface Memento {
    String getSnapshotName();
}

// ===================================================
// 2. ORIGINATOR (L'objet dont on sauvegarde l'état)
// ===================================================
class TextEditor {
    private String content = "";
    private int cursorPosition = 0;

    public void write(String text) {
        this.content += text;
        this.cursorPosition = this.content.length();
        System.out.println("[Editor] État actuel : \"" + content + "\" (curseur: " + cursorPosition + ")");
    }

    // Crée un instantané (Memento) de l'état interne actuel
    public Memento save(String label) {
        return new EditorSnapshot(label, this.content, this.cursorPosition);
    }

    // Restaure l'état interne à partir d'un Memento fourni par le Caretaker
    public void restore(Memento memento) {
        if (memento instanceof EditorSnapshot snapshot) {
            this.content = snapshot.savedContent;
            this.cursorPosition = snapshot.savedCursor;
            System.out.println("[Editor] Restauré vers '" + snapshot.getSnapshotName()
                    + "' -> \"" + content + "\" (curseur: " + cursorPosition + ")");
        }
    }

    // Classe interne privée (ConcreteMemento) : seul TextEditor peut lire ses attributs privés !
    private static class EditorSnapshot implements Memento {
        private final String name;
        private final String savedContent;
        private final int savedCursor;

        private EditorSnapshot(String name, String content, int cursor) {
            this.name = name;
            this.savedContent = content;
            this.savedCursor = cursor;
        }

        @Override
        public String getSnapshotName() {
            return name;
        }
    }
}

// ===================================================
// 3. CARETAKER (Le gardien de l'historique)
// ===================================================
// Stocke les Mementos sans jamais connaître ou altérer leur contenu interne.
class HistoryCaretaker {
    private final Stack<Memento> history = new Stack<>();

    public void backup(TextEditor editor, String label) {
        System.out.println("  -> [History] Sauvegarde créée : " + label);
        history.push(editor.save(label));
    }

    public void undo(TextEditor editor) {
        if (!history.isEmpty()) {
            Memento last = history.pop();
            System.out.println("  -> [History] Annulation vers : " + last.getSnapshotName());
            editor.restore(last);
        } else {
            System.out.println("  -> [History] Aucune sauvegarde disponible.");
        }
    }
}

// ===================================================
// 4. CLIENT
// ===================================================
public class MainMemento {
    public static void main(String[] args) {
        TextEditor editor = new TextEditor();
        HistoryCaretaker history = new HistoryCaretaker();

        editor.write("Bonjour ");
        history.backup(editor, "v1");

        editor.write("l'INSAT ");
        history.backup(editor, "v2");

        editor.write("!!! (erreur de frappe)");

        System.out.println("\n--- Déclenchement du Undo ---");
        history.undo(editor);
        history.undo(editor);
    }
}
```

### 6. Mots Déclencheurs pour les QCM

Repérez ces indices dans les énoncés d'examen :

* *« Sauvegarder et restaurer l'état précédent d'un objet (instantané / snapshot / checkpoint) »*

* *« Sans violer le principe d'encapsulation / sans exposer les attributs privés »*

* *« Mécanisme d'annulation (Undo) ou de retour arrière (Rollback) basé sur des états sauvegardés »*

* *« Séparation entre Originator (qui crée l'état), Memento (l'instantané immuable) et Caretaker (l'historique) »*

### 7. Résumé des Avantages et Inconvénients

**Avantages**

* **Respect strict de l'encapsulation :** Vous pouvez produire des instantanés de l'état d'un objet sans exposer ses attributs privés.

* **Simplification de l'`Originator` :** Le code de gestion de l'historique est délégué au `Caretaker` (Principe de Responsabilité Unique).

**Inconvénients**

* **Consommation mémoire (RAM) :** Si les clients créent des mémentos trop fréquemment ou si l'état de l'`Originator` est très volumineux, la pile d'historique peut saturer la mémoire.

* **Coût de maintenance :** Le `Caretaker` doit suivre le cycle de vie de l'`Originator` pour nettoyer les anciens mémentos devenus inutiles.
