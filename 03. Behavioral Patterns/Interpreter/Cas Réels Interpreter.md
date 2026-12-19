# Cas d'Utilisation Réels : Interpreter (Interpréteur)

Voici 3 scénarios d'architecture logicielle couramment rencontrés en entreprise (et dans les sujets d'examen) illustrant l'application concrète du patron **Interpreter** avec la hiérarchie stricte (`interface Expression` + `abstract class BaseExpression` + expressions terminales et non-terminales).

## Cas 1 : Moteur de Règles Booléennes (Contrôle d'Accès / Filtres)

### Contexte Métier

Dans une plateforme d'entreprise, l'accès à une ressource sensible dépend d'une expression logique combinant des rôles ou permissions : par exemple `(ADMIN OR (MANAGER AND ACTIVE))`.

### Pourquoi Interpreter ?

Chaque permission élémentaire (`TerminalRule`) vérifie la présence du mot-clé dans le contexte utilisateur, tandis que les opérateurs logiques (`AndRule`, `OrRule`) combinent récursivement les résultats.

### Implémentation Java

```java
import java.util.Set;

// ===================================================
// 1. CONTEXT (Ensemble des permissions d'un utilisateur)
// ===================================================
class UserContext {
    private final Set<String> claims;

    public UserContext(Set<String> claims) {
        this.claims = claims;
    }

    public boolean hasClaim(String claim) {
        return claims.contains(claim);
    }
}

// ===================================================
// 2. INTERFACE & CLASSE ABSTRAITE EXPRESSION
// ===================================================
interface BooleanExpression {
    boolean interpret(UserContext context);
}

abstract class BaseBooleanExpression implements BooleanExpression {
    protected void checkContext(UserContext context) {
        if (context == null) {
            throw new IllegalArgumentException("UserContext requis.");
        }
    }
}

// ===================================================
// 3. TERMINAL EXPRESSION (Vérifie une permission simple)
// ===================================================
class ClaimExpression extends BaseBooleanExpression {
    private final String requiredClaim;

    public ClaimExpression(String requiredClaim) {
        this.requiredClaim = requiredClaim;
    }

    @Override
    public boolean interpret(UserContext context) {
        checkContext(context);
        return context.hasClaim(requiredClaim);
    }
}

// ===================================================
// 4. NON-TERMINAL EXPRESSIONS (Opérateurs AND / OR)
// ===================================================
class AndExpression extends BaseBooleanExpression {
    private final BooleanExpression left;
    private final BooleanExpression right;

    public AndExpression(BooleanExpression left, BooleanExpression right) {
        this.left = left;
        this.right = right;
    }

    @Override
    public boolean interpret(UserContext context) {
        checkContext(context);
        return left.interpret(context) && right.interpret(context);
    }
}

class OrExpression extends BaseBooleanExpression {
    private final BooleanExpression left;
    private final BooleanExpression right;

    public OrExpression(BooleanExpression left, BooleanExpression right) {
        this.left = left;
        this.right = right;
    }

    @Override
    public boolean interpret(UserContext context) {
        checkContext(context);
        return left.interpret(context) || right.interpret(context);
    }
}

// ===================================================
// 5. CLIENT
// ===================================================
public class AccessControlInterpreterApp {
    public static void main(String[] args) {
        // Règle : ADMIN OR (MANAGER AND ACTIVE)
        BooleanExpression accessRule = new OrExpression(
            new ClaimExpression("ADMIN"),
            new AndExpression(
                new ClaimExpression("MANAGER"),
                new ClaimExpression("ACTIVE")
            )
        );

        UserContext alice = new UserContext(Set.of("MANAGER", "ACTIVE"));
        UserContext bob = new UserContext(Set.of("MANAGER"));

        System.out.println("Accès Alice : " + accessRule.interpret(alice)); // true
        System.out.println("Accès Bob   : " + accessRule.interpret(bob));   // false
    }
}
```

## Cas 2 : Formateur de Dates Dynamique (Date Pattern Interpreter)

### Contexte Métier

Un outil de reporting génère des noms de fichiers horodatés à partir d'un modèle simple (ex : `YYYY-MM-DD`). Chaque jeton (`YYYY`, `MM`, `DD`) doit être remplacé par la composante correspondante de la date fournie dans le contexte.

### Implémentation Java

```java
import java.time.LocalDate;
import java.util.List;

// ===================================================
// 1. CONTEXT (Date à formater)
// ===================================================
class DateContext {
    private final LocalDate date;

    public DateContext(LocalDate date) {
        this.date = date;
    }

    public LocalDate getDate() {
        return date;
    }
}

// ===================================================
// 2. INTERFACE & CLASSE ABSTRAITE EXPRESSION
// ===================================================
interface DateExpression {
    String interpret(DateContext context);
}

abstract class BaseDateExpression implements DateExpression {
    protected String padTwoDigits(int value) {
        return (value < 10) ? "0" + value : String.valueOf(value);
    }
}

// ===================================================
// 3. TERMINAL EXPRESSIONS (Jetons atomiques)
// ===================================================
class YearExpression extends BaseDateExpression {
    @Override
    public String interpret(DateContext context) {
        return String.valueOf(context.getDate().getYear());
    }
}

class MonthExpression extends BaseDateExpression {
    @Override
    public String interpret(DateContext context) {
        return padTwoDigits(context.getDate().getMonthValue());
    }
}

class DayExpression extends BaseDateExpression {
    @Override
    public String interpret(DateContext context) {
        return padTwoDigits(context.getDate().getDayOfMonth());
    }
}

class LiteralExpression extends BaseDateExpression {
    private final String text;

    public LiteralExpression(String text) {
        this.text = text;
    }

    @Override
    public String interpret(DateContext context) {
        return text;
    }
}

// ===================================================
// 4. NON-TERMINAL EXPRESSION (Séquence de jetons)
// ===================================================
class SequenceDateExpression extends BaseDateExpression {
    private final List<DateExpression> parts;

    public SequenceDateExpression(List<DateExpression> parts) {
        this.parts = parts;
    }

    @Override
    public String interpret(DateContext context) {
        StringBuilder sb = new StringBuilder();
        for (DateExpression part : parts) {
            sb.append(part.interpret(context));
        }
        return sb.toString();
    }
}

// ===================================================
// 5. CLIENT
// ===================================================
public class DateFormatInterpreterApp {
    public static void main(String[] args) {
        DateContext context = new DateContext(LocalDate.of(2026, 12, 19));

        // Modèle : DD/MM/YYYY
        DateExpression formatter = new SequenceDateExpression(List.of(
            new DayExpression(),
            new LiteralExpression("/"),
            new MonthExpression(),
            new LiteralExpression("/"),
            new YearExpression()
        ));

        System.out.println("Date formatée : " + formatter.interpret(context));
    }
}
```

## Cas 3 : Mini-Langage de Recherche Textuelle (Search Query Interpreter)

### Contexte Métier

Dans un moteur de recherche interne, un utilisateur saisit une requête combinant des mots-clés avec des opérateurs simples (ex : `java AND (patterns OR uml)`). L'application interprète cette requête pour déterminer si un document donné correspond.

### Implémentation Java

```java
// ===================================================
// 1. CONTEXT (Contenu du document analysé)
// ===================================================
class DocumentContext {
    private final String contentLower;

    public DocumentContext(String content) {
        this.contentLower = content.toLowerCase();
    }

    public boolean containsWord(String word) {
        return contentLower.contains(word.toLowerCase());
    }
}

// ===================================================
// 2. INTERFACE & CLASSE ABSTRAITE EXPRESSION
// ===================================================
interface SearchExpression {
    boolean interpret(DocumentContext context);
}

abstract class BaseSearchExpression implements SearchExpression {
    protected String normalize(String word) {
        return word.trim().toLowerCase();
    }
}

// ===================================================
// 3. TERMINAL EXPRESSION (Mot-clé recherché)
// ===================================================
class KeywordExpression extends BaseSearchExpression {
    private final String keyword;

    public KeywordExpression(String keyword) {
        this.keyword = normalize(keyword);
    }

    @Override
    public boolean interpret(DocumentContext context) {
        return context.containsWord(keyword);
    }
}

// ===================================================
// 4. NON-TERMINAL EXPRESSIONS (Opérateurs logiques)
// ===================================================
class SearchAndExpression extends BaseSearchExpression {
    private final SearchExpression left;
    private final SearchExpression right;

    public SearchAndExpression(SearchExpression left, SearchExpression right) {
        this.left = left;
        this.right = right;
    }

    @Override
    public boolean interpret(DocumentContext context) {
        return left.interpret(context) && right.interpret(context);
    }
}

class SearchOrExpression extends BaseSearchExpression {
    private final SearchExpression left;
    private final SearchExpression right;

    public SearchOrExpression(SearchExpression left, SearchExpression right) {
        this.left = left;
        this.right = right;
    }

    @Override
    public boolean interpret(DocumentContext context) {
        return left.interpret(context) || right.interpret(context);
    }
}

// ===================================================
// 5. CLIENT
// ===================================================
public class SearchQueryInterpreterApp {
    public static void main(String[] args) {
        // Requête : "java" AND ("patterns" OR "uml")
        SearchExpression query = new SearchAndExpression(
            new KeywordExpression("java"),
            new SearchOrExpression(
                new KeywordExpression("patterns"),
                new KeywordExpression("uml")
            )
        );

        DocumentContext doc1 = new DocumentContext("Cours complet sur les Design Patterns en Java");
        DocumentContext doc2 = new DocumentContext("Introduction à Python et aux bases de données");

        System.out.println("Doc 1 correspond ? " + query.interpret(doc1)); // true
        System.out.println("Doc 2 correspond ? " + query.interpret(doc2)); // false
    }
}
```
