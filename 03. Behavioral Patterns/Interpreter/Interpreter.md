# Patron de conception : Interpreter (Interpréteur)

*Alias : Aucun alias courant (11ᵉ patron comportemental du catalogue GoF, absent de Refactoring.Guru)*

Le patron de conception **Interpreter** est un patron **comportemental** qui permet de définir une représentation grammaticale pour un langage simple ainsi qu'un **interpréteur** utilisant cette représentation pour évaluer (interpréter) des phrases écrites dans ce langage.

### 1. L'Intention

Étant donné un langage (souvent un mini-langage métier ou **DSL** — *Domain Specific Language*), définir une représentation de sa grammaire sous forme de classes ainsi qu'un interpréteur qui évalue les expressions de ce langage en parcourant un **arbre syntaxique abstrait (AST)**.

### 2. Le Problème

Imaginons une application qui doit régulièrement évaluer des expressions formulées selon des règles précises : des calculs mathématiques (`5 + 3 - 2`), des règles de filtrage (`(role == 'ADMIN' AND active == true)`) ou des requêtes de recherche textuelle.

**Conséquences d'une approche naïve (analyse manuelle avec des boucles et `if/else` imbriqués) :**

* **Code complexe et fragile :** Mélanger l'analyse syntaxique et la logique d'évaluation dans une seule grande méthode rend le code impossible à maintenir dès que la grammaire s'enrichit.
* **Violation du Principe Ouvert/Fermé (OCP) :** Ajouter un nouvel opérateur (ex : la multiplication ou l'opérateur `NOT`) oblige à réécrire la logique centrale de parsing et d'évaluation.

### 3. La Solution

Modéliser chaque règle de la grammaire comme une **classe distincte** organisée en arbre (proche du patron **Composite**) :

1. **Expressions terminales (`TerminalExpression`) :** Représentent les feuilles de l'arbre (les valeurs de base, littéraux, variables ou constantes) qui n'ont pas de sous-expressions.
2. **Expressions non-terminales (`NonTerminalExpression`) :** Représentent les règles composites ou opérateurs (`Addition`, `Soustraction`, `ET`, `OU`) qui contiennent une ou plusieurs sous-expressions et délèguent récursivement l'appel `interpret(context)`.
3. **Contexte (`Context`) :** Contient les informations globales nécessaires à l'évaluation (ex : dictionnaire des valeurs de variables `x = 10`, `y = 5`).

> **Analogie :**
>
> La **lecture d'une partition de musique** : Les notes isolées (*Do, Ré, Mi*) sont des **expressions terminales**, tandis que les accords, liaisons et mesures sont des **expressions non-terminales** qui combinent les notes selon des règles précises. Le musicien lit la partition et **interprète** chaque symbole pour produire de la musique.

### 4. La Structure (Les Rôles)

* **AbstractExpression (Interface) :** Déclare l'opération commune `interpret(Context)` que tous les nœuds de l'arbre syntaxique doivent implémenter.
* **BaseExpression (Classe abstraite) :** Factorise les comportements ou validations communs aux expressions (ex : vérification de non-nullité du contexte).
* **TerminalExpression :** Implémente `interpret()` pour les symboles terminaux de la grammaire (feuilles de l'AST, ex : un nombre ou une variable).
* **NonTerminalExpression :** Implémente `interpret()` pour une règle grammaticale composite (opérateur binaire ou unaire). Elle contient des références vers d'autres `AbstractExpression` et appelle récursivement leur méthode `interpret()`.
* **Context :** Stocke les données globales ou l'environnement partagé pendant l'interprétation (ex : table de correspondance variable -> valeur).
* **Client :** Construit l'arbre syntaxique abstrait (AST) représentant une phrase du langage, puis invoque `interpret(context)` sur le nœud racine.

### 5. Exemple de Code Java (Évaluateur d'Expressions Arithmétiques avec Variables)

```java
import java.util.Map;

// ===================================================
// 1. CONTEXT (Environnement d'évaluation)
// ===================================================
// Contient les valeurs réelles associées aux variables du langage.
class MathContext {
    private final Map<String, Integer> variables;

    public MathContext(Map<String, Integer> variables) {
        this.variables = variables;
    }

    public int lookup(String variableName) {
        if (!variables.containsKey(variableName)) {
            throw new IllegalArgumentException("Variable inconnue : " + variableName);
        }
        return variables.get(variableName);
    }
}

// ===================================================
// 2. INTERFACE EXPRESSION (Contrat commun)
// ===================================================
// Déclare la méthode d'interprétation récursive pour tout nœud de l'AST.
interface Expression {
    int interpret(MathContext context);
}

// ===================================================
// 3. CLASSE ABSTRAITE BASEEXPRESSION (Logique commune)
// ===================================================
// Factorise la validation du contexte avant toute interprétation.
abstract class BaseExpression implements Expression {
    protected void ensureContext(MathContext context) {
        if (context == null) {
            throw new IllegalArgumentException("Le contexte ne peut pas être null.");
        }
    }
}

// ===================================================
// 4. TERMINAL EXPRESSIONS (Les feuilles de l'arbre)
// ===================================================
// Représente une constante numérique entière (ex: 5).
class NumberExpression extends BaseExpression {
    private final int number;

    public NumberExpression(int number) {
        this.number = number;
    }

    @Override
    public int interpret(MathContext context) {
        ensureContext(context);
        return number;
    }
}

// Représente une variable dont la valeur est résolue via le Contexte (ex: "x").
class VariableExpression extends BaseExpression {
    private final String name;

    public VariableExpression(String name) {
        this.name = name;
    }

    @Override
    public int interpret(MathContext context) {
        ensureContext(context);
        return context.lookup(name);
    }
}

// ===================================================
// 5. NON-TERMINAL EXPRESSIONS (Opérateurs composites)
// ===================================================
// Règle grammaticale pour l'addition : left + right.
class AddExpression extends BaseExpression {
    private final Expression left;
    private final Expression right;

    public AddExpression(Expression left, Expression right) {
        this.left = left;
        this.right = right;
    }

    @Override
    public int interpret(MathContext context) {
        ensureContext(context);
        return left.interpret(context) + right.interpret(context);
    }
}

// Règle grammaticale pour la soustraction : left - right.
class SubtractExpression extends BaseExpression {
    private final Expression left;
    private final Expression right;

    public SubtractExpression(Expression left, Expression right) {
        this.left = left;
        this.right = right;
    }

    @Override
    public int interpret(MathContext context) {
        ensureContext(context);
        return left.interpret(context) - right.interpret(context);
    }
}

// ===================================================
// 6. CLIENT (Construit l'AST et lance l'évaluation)
// ===================================================
public class MainInterpreter {
    public static void main(String[] args) {
        // Environnement : x = 10, y = 4
        MathContext context = new MathContext(Map.of("x", 10, "y", 4));

        // Construction de l'arbre syntaxique pour l'expression : (x + y) - 2
        Expression expr = new SubtractExpression(
            new AddExpression(
                new VariableExpression("x"),
                new VariableExpression("y")
            ),
            new NumberExpression(2)
        );

        int result = expr.interpret(context);
        System.out.println("Résultat de (x + y) - 2 = " + result); // Affiche 12
    }
}
```

### 6. Mots Déclencheurs pour les QCM

Repérez ces indices dans les énoncés d'examen :

* *« Définir une grammaire pour un langage simple (mini-langage / DSL) et un interpréteur pour évaluer ses phrases »*
* *« Représenter chaque règle grammaticale par une classe (TerminalExpression et NonTerminalExpression) »*
* *« Arbre syntaxique abstrait (AST) évalué récursivement via une méthode `interpret(Context)` »*
* *« Évaluation d'expressions booléennes, mathématiques, de règles métier ou de filtres de recherche »*

### 7. Résumé des Avantages et Inconvénients

**Avantages**

* **Extensibilité de la grammaire (OCP) :** Il est très simple d'ajouter de nouvelles règles (nouveaux opérateurs) en créant une nouvelle classe implémentant `Expression`.
* **Lisibilité :** La hiérarchie de classes reflète fidèlement la structure de la grammaire.

**Inconvénients**

* **Explosion du nombre de classes :** Si la grammaire est complexe (ex : un langage de programmation complet comme Java), le nombre de classes devient ingérable.
* **Performances limitées :** L'évaluation récursive d'un grand arbre est plus lente qu'un parseur ou compilateur dédié.
