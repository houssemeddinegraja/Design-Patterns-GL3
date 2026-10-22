# Cas d'utilisation réels du Design Pattern : Builder

Ce document présente 3 cas d'utilisation réels du patron **Builder** (ou *Monteur*) dans le développement logiciel moderne.

---

## Cas 1 : Constructeur de Requêtes SQL Dynamiques (SQL Query Builder)

### 1. Situation / Contexte

Dans les frameworks d'accès aux données (comme Hibernate Criteria API, Knex.js ou QueryDSL), les développeurs doivent générer dynamiquement des requêtes SQL complexes (`SELECT`, `JOIN`, `WHERE`, `GROUP BY`, `ORDER BY`, `LIMIT`) selon les filtres choisis par l'utilisateur dans une interface d'administration.

### 2. Le Problème

Construire une requête SQL par simple concaténation de chaînes de caractères (`sql += " WHERE age > 18"`) pose de graves problèmes :
- Risques élevés d'**injections SQL**.
- Erreurs de syntaxe indétectables à la compilation (oubli d'un espace, mauvaise virgule).
- Un constructeur classique de `SqlQuery` aurait besoin de 10 à 15 arguments facultatifs, rendant l'instanciation illisible.

### 3. La Solution

Utiliser un **Builder fluide** (*Fluent Builder*). Chaque méthode de configuration (`select()`, `where()`, `orderBy()`) configure une partie de la requête et renvoie le Builder lui-même (`return this`), ce qui permet de chaîner les appels de manière très lisible avant d'exécuter la méthode `build()`.

### 4. Code d'illustration (Java)

```java
import java.util.ArrayList;
import java.util.List;

// Produit complexe
class SqlQuery {
    private final String table;
    private final List<String> columns;
    private final List<String> whereClauses;
    private final String orderBy;
    private final Integer limit;

    // Constructeur privé : accessible uniquement via le Builder
    private SqlQuery(SqlQueryBuilder builder) {
        this.table = builder.table;
        this.columns = builder.columns;
        this.whereClauses = builder.whereClauses;
        this.orderBy = builder.orderBy;
        this.limit = builder.limit;
    }

    public String getSql() {
        StringBuilder sql = new StringBuilder("SELECT ");
        sql.append(columns.isEmpty() ? "*" : String.join(", ", columns));
        sql.append(" FROM ").append(table);

        if (!whereClauses.isEmpty()) {
            sql.append(" WHERE ").append(String.join(" AND ", whereClauses));
        }
        if (orderBy != null) {
            sql.append(" ORDER BY ").append(orderBy);
        }
        if (limit != null) {
            sql.append(" LIMIT ").append(limit);
        }
        return sql.toString();
    }

    // Builder statique imbriqué
    public static class SqlQueryBuilder {
        private String table;
        private List<String> columns = new ArrayList<>();
        private List<String> whereClauses = new ArrayList<>();
        private String orderBy;
        private Integer limit;

        public SqlQueryBuilder from(String table) {
            this.table = table;
            return this; // Permet le chaînage fluide
        }

        public SqlQueryBuilder select(String... cols) {
            for (String col : cols) {
                this.columns.add(col);
            }
            return this;
        }

        public SqlQueryBuilder where(String condition) {
            this.whereClauses.add(condition);
            return this;
        }

        public SqlQueryBuilder orderBy(String column) {
            this.orderBy = column;
            return this;
        }

        public SqlQueryBuilder limit(int limit) {
            this.limit = limit;
            return this;
        }

        public SqlQuery build() {
            if (table == null || table.isEmpty()) {
                throw new IllegalStateException("La table source (FROM) est obligatoire pour construire une requête SQL.");
            }
            return new SqlQuery(this);
        }
    }
}

// Démonstration d'utilisation client
public class MainSql {
    public static void main(String[] args) {
        // Construction lisible et étapes sur-mesure
        SqlQuery query = new SqlQuery.SqlQueryBuilder()
                .select("id", "nom", "email")
                .from("utilisateurs")
                .where("actif = true")
                .where("age >= 18")
                .orderBy("nom ASC")
                .limit(10)
                .build();

        System.out.println("Requête SQL générée : ");
        System.out.println(query.getSql());
    }
}
```

---

## Cas 2 : Construction de Requêtes HTTP (HTTP Client Request)

### 1. Situation / Contexte

Dans les bibliothèques HTTP modernes (comme le client HTTP natif de Java 11+, OkHttpClient ou Axios), les applications doivent configurer des requêtes web complexes avec des en-têtes (headers), des paramètres d'URL, des jetons d'authentification Bearer, des delais d'expiration (*timeouts*) et un corps de message (*body*).

### 2. Le Problème

Une requête HTTP comporte une multitude d'options optionnelles. Créer un objet `HttpRequest` sans Builder nécessiterait soit :
- Un constructeur géant : `new HttpRequest("POST", "https://api.com", headersMap, queryParamsMap, body, 5000, true)` rempli de valeurs `null` pour les paramètres non utilisés.
- De nombreuses méthodes setters modifiables après création, rendant l'objet instable et vulnérable aux modifications concurrentes dans un environnement multi-thread.

### 3. La Solution

Fournir un `HttpRequestBuilder` qui permet d'isoler la phase de configuration de la phase d'exécution. Une fois `build()` appelé, l'objet `HttpRequest` produit devient totalement **immuable** (impossible à modifier), garantissant la sécurité dans les appels réseau asynchrones.

### 4. Code d'illustration (Java)

```java
import java.util.HashMap;
import java.util.Map;

// Produit immuable
class HttpRequest {
    private final String url;
    private final String method;
    private final Map<String, String> headers;
    private final String body;
    private final int timeoutMs;

    private HttpRequest(Builder builder) {
        this.url = builder.url;
        this.method = builder.method;
        this.headers = builder.headers;
        this.body = builder.body;
        this.timeoutMs = builder.timeoutMs;
    }

    public void send() {
        System.out.println("Envoi requête [" + method + "] vers : " + url);
        System.out.println("Headers : " + headers);
        System.out.println("Body : " + (body != null ? body : "vide"));
        System.out.println("Timeout : " + timeoutMs + "ms");
    }

    public static class Builder {
        private final String url; // Champ obligatoire
        private String method = "GET"; // Valeur par défaut
        private Map<String, String> headers = new HashMap<>();
        private String body = null;
        private int timeoutMs = 3000; // Default timeout

        public Builder(String url) {
            if (url == null || url.isEmpty()) {
                throw new IllegalArgumentException("L'URL est obligatoire.");
            }
            this.url = url;
        }

        public Builder POST(String body) {
            this.method = "POST";
            this.body = body;
            return this;
        }

        public Builder addHeader(String key, String value) {
            this.headers.put(key, value);
            return this;
        }

        public Builder timeout(int ms) {
            this.timeoutMs = ms;
            return this;
        }

        public HttpRequest build() {
            return new HttpRequest(this);
        }
    }
}

// Démonstration d'utilisation
public class MainHttp {
    public static void main(String[] args) {
        // Création d'une requête POST d'API sécurisée
        HttpRequest request = new HttpRequest.Builder("https://api.exemple.com/v1/auth")
                .POST("{\"username\": \"admin\", \"password\": \"secret\"}")
                .addHeader("Content-Type", "application/json")
                .addHeader("Authorization", "Bearer token_12345")
                .timeout(5000)
                .build();

        request.send();
    }
}
```

---

## Cas 3 : Configurateur de Produits Sur-Mesure (PC sur-mesure / Véhicules)

### 1. Situation / Contexte

Sur un site d'e-commerce spécialisé dans le matériel informatique (ex. PCPartPicker, Dell) ou l'automobile (ex. configurateur Tesla), les utilisateurs assemblent un produit complexe composé de dizaines de pièces optionnelles compatibles entre elles.

### 2. Le Problème

Un ordinateur personnalisé (`Computer`) peut posséder des centaines de combinaisons :
- Processeur (CPU)
- Carte Graphique (GPU)
- Quantité de RAM
- Disques de stockage (SSD / HDD)
- Systèmes de refroidissement (Ventilateur / Watercooling)
- Options esthétiques (Boîtier, LED RGB)

Créer des sous-classes pour chaque modèle (`GamingPC`, `OfficePC`, `ServerPC`) est impossible en raison du nombre infini de variations. De plus, la création d'un PC nécessite de valider des contraintes métier (ex. vérifier si la carte mère est compatible avec le processeur choisi).

### 3. La Solution (sans code)

On utilise une interface `ComputerBuilder` implémentée par différents builders spécialisés (`GamingComputerBuilder`, `WorkstationBuilder`).

1. **Étapes dédiées :** Le builder propose des étapes précises (`addCPU()`, `addGPU()`, `addRAM()`, `addStorage()`).
2. **Gestion de la cohérence :** Le Builder ou un **Directeur** (*SalesConfigurator*) orchestre l'assemblage et vérifie les incompatibilités avant la livraison.
3. **Configurations pré-définies (Directeur) :** Le système peut proposer des recettes pré-configurées (ex: `constructStandardOfficePC()`, `constructUltraGamingPC()`) tout en laissant la possibilité au client de personnaliser la construction étape par étape.