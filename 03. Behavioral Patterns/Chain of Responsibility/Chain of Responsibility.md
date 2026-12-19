# Patron de conception : Chain of Responsibility (Chaîne de responsabilité)


Le patron de conception **Chain of Responsibility** est un patron **comportemental** qui permet de faire circuler une requête le long d'une chaîne dynamique d'objets appelés **handlers** (gestionnaires). Lorsqu'un handler reçoit une demande, il décide soit de la traiter, soit de la transmettre au handler suivant de la chaîne (ou les deux).

### 1. L'Intention

Éviter de coupler l'émetteur d'une requête à son récepteur en donnant à plusieurs objets la possibilité de traiter la requête. Les objets récepteurs sont chaînés et font circuler la demande jusqu'à ce qu'elle soit traitée ou interrompue.

### 2. Le Problème

Imaginons un système de commandes en ligne où chaque requête HTTP entrante doit subir une série de vérifications séquentielles avant d'accéder au cœur métier :

1. Vérifier que l'utilisateur est authentifié.
2. Vérifier que les données sont valides et purgées (contre les injections).
3. Filtrer les attaques par force brute (trop de requêtes depuis la même IP).
4. Vérifier si le résultat n'est pas déjà en cache.

**Conséquences d'une approche naïve (tout dans un gros bloc `if/else`) :**
* Le code devient monolithique, rigide et illisible.
* Modifier l'ordre des vérifications ou en ajouter une nouvelle oblige à modifier le code existant (violation de l'OCP).
* Réutiliser seulement une partie des vérifications pour un autre module impose de dupliquer le code.

### 3. La Solution

Transformer chaque vérification ou comportement en un objet autonome appelé **Handler** qui implémente une interface commune.

* Chaque handler possède une référence vers le **handler suivant** (`nextHandler`).
* Lorsqu'une requête arrive au premier maillon, il exécute sa vérification :
  * **En cas d'échec (ou s'il résout totalement la demande) :** Il interrompt la chaîne immédiatement et renvoie la réponse.
  * **En cas de succès (ou s'il ne peut pas la traiter) :** Il passe le relais au handler suivant (`next.handle(request)`).
* L'ordre et la composition de la chaîne peuvent être configurés dynamiquement à l'exécution.

> **Analogie :**
>
> Un appel au **support technique** : vous passez d'abord par un répondeur automatique (Niveau 1). S'il ne résout pas votre problème, il transfère votre appel à un opérateur humain (Niveau 2), qui, s'il est bloqué, transfère l'appel à un ingénieur spécialisé (Niveau 3).

### 4. La Structure (Les Rôles)

* **Handler (Interface) :** Déclare l'interface commune pour traiter les requêtes (ex: `handle(request)`) et éventuellement pour définir le maillon suivant (`setNext(handler)`).
* **BaseHandler (Classe abstraite facultative) :** Factorise le code commun, notamment le stockage de la référence `next` et le comportement par défaut de transmission au maillon suivant.
* **ConcreteHandlers :** Contiennent la logique réelle de traitement. Chacun décide s'il traite la demande et s'il poursuit ou stoppe la propagation.
* **Client :** Assemble la chaîne de handlers selon les besoins métier et déclenche la requête sur le premier maillon (ou n'importe quel maillon).

### 5. Exemple de Code Java (Pipeline de Sécurité Web)

```java
// ===================================================
// 1. INTERFACE HANDLER (Contrat pur)
// ===================================================
interface Handler {
    Handler setNext(Handler next);
    boolean handle(String email, String password);
}

// ===================================================
// 2. CLASSE ABSTRAITE BASEHANDLER (Logique de chaînage)
// ===================================================
abstract class BaseHandler implements Handler {
    private Handler next;

    @Override
    public Handler setNext(Handler next) {
        this.next = next;
        return next; // Permet de chaîner les appels de manière fluide : h1.setNext(h2).setNext(h3)
    }

    // Transmet la demande au maillon suivant s'il existe
    protected boolean handleNext(String email, String password) {
        if (next == null) {
            return true; // Fin de la chaîne atteinte avec succès
        }
        return next.handle(email, password);
    }
}

// ===================================================
// 3. CONCRETE HANDLERS
// ===================================================
class ThrottlingHandler extends BaseHandler {
    private int requestCount = 0;

    @Override
    public boolean handle(String email, String password) {
        requestCount++;
        if (requestCount > 3) {
            System.out.println("[Sécurité] ÉCHEC : Trop de tentatives de connexion !");
            return false; // Interrompt la chaîne
        }
        System.out.println("[Sécurité] OK : Limite de requêtes respectée.");
        return handleNext(email, password);
    }
}

class AuthenticationHandler extends BaseHandler {
    @Override
    public boolean handle(String email, String password) {
        if (!"admin@insat.tn".equals(email) || !"1234".equals(password)) {
            System.out.println("[Auth] ÉCHEC : Identifiants invalides.");
            return false; // Interrompt la chaîne
        }
        System.out.println("[Auth] OK : Utilisateur authentifié.");
        return handleNext(email, password);
    }
}

class RoleCheckHandler extends BaseHandler {
    @Override
    public boolean handle(String email, String password) {
        if ("admin@insat.tn".equals(email)) {
            System.out.println("[Rôle] OK : Bienvenue Administrateur !");
            return handleNext(email, password);
        }
        System.out.println("[Rôle] OK : Accès utilisateur standard.");
        return handleNext(email, password);
    }
}

// ===================================================
// 4. CLIENT
// ===================================================
public class MainChain {
    public static void main(String[] args) {
        // Assemblage de la chaîne de responsabilité
        Handler securityChain = new ThrottlingHandler();
        securityChain.setNext(new AuthenticationHandler())
                     .setNext(new RoleCheckHandler());

        System.out.println("--- Tentative 1 (Mauvais mot de passe) ---");
        securityChain.handle("admin@insat.tn", "wrong");

        System.out.println("\n--- Tentative 2 (Valide) ---");
        securityChain.handle("admin@insat.tn", "1234");
    }
}
```

### 6. Mots Déclencheurs pour les QCM

Repérez ces indices dans les énoncés d'examen :
* *« Faire circuler une demande le long d'une chaîne de gestionnaires / handlers »*
* *« Série de vérifications / filtres / middlewares exécutés dans un ordre précis »*
* *« Décider de traiter la demande ou de la passer au suivant »*
* *« Découpler l'émetteur d'une requête de ses récepteurs potentiels »*
* *« Propagation d'événements dans une interface graphique (du bouton vers la fenêtre) »*

### 7. Résumé des Avantages et Inconvénients

**Avantages**
* **Contrôle de l'ordre :** Vous maîtrisez l'ordre exact d'exécution des traitements.
* **Principe de Responsabilité Unique (SRP) :** Découple les classes qui déclenchent l'opération de celles qui la réalisent.
* **Principe Ouvert/Fermé (OCP) :** Vous pouvez ajouter de nouveaux handlers ou réorganiser la chaîne dynamiquement sans casser le code client.

**Inconvénients**
* **Aucune garantie de traitement :** Il est possible qu'une requête atteigne la fin de la chaîne sans qu'aucun handler ne la traite.
* **Débogage :** Le suivi du flux d'exécution à travers de nombreux maillons dynamiques peut être plus difficile à tracer.
