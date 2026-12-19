# Cas d'Utilisation Réels : Template Method (Patron de méthode)

Voici 3 scénarios d'architecture logicielle couramment rencontrés en entreprise (et dans les sujets d'examen) illustrant l'application concrète du patron **Template Method** avec la hiérarchie stricte (`interface` + `abstract class` + classes concrètes).

## Cas 1 : Générateur de Rapports (PDF vs Excel)

### Contexte Métier

Une application de gestion doit exporter un rapport mensuel dans plusieurs formats (**PDF** et **Excel**). Les étapes de récupération des données en base et d'envoi par e-mail sont strictement identiques ; seul le formatage du corps du rapport varie selon le type de fichier.

### Implémentation Java

```java
// ===================================================
// 1. INTERFACE
// ===================================================
interface ReportGenerator {
    void generateReport();
}

// ===================================================
// 2. CLASSE ABSTRAITE (Méthode gabarit final)
// ===================================================
abstract class AbstractReportGenerator implements ReportGenerator {
    @Override
    public final void generateReport() {
        fetchData();
        formatHeader();
        formatBody();
        sendByEmail();
    }

    protected void fetchData() {
        System.out.println("  [Commun] Récupération des données depuis la base SQL...");
    }

    protected abstract void formatHeader();
    protected abstract void formatBody();

    protected void sendByEmail() {
        System.out.println("  [Commun] Envoi du rapport final au directeur.\n");
    }
}

// ===================================================
// 3. CONCRETE CLASSES
// ===================================================
class PdfReportGenerator extends AbstractReportGenerator {
    @Override
    protected void formatHeader() {
        System.out.println("[PDF] Ajout du logo vectoriel et de l'en-tête PDF.");
    }

    @Override
    protected void formatBody() {
        System.out.println("[PDF] Génération des tableaux paginés.");
    }
}

class ExcelReportGenerator extends AbstractReportGenerator {
    @Override
    protected void formatHeader() {
        System.out.println("[Excel] Création de la ligne de titres en gras.");
    }

    @Override
    protected void formatBody() {
        System.out.println("[Excel] Remplissage des cellules et formules SUM().");
    }
}

// ===================================================
// 4. CLIENT
// ===================================================
public class ReportApp {
    public static void main(String[] args) {
        ReportGenerator pdf = new PdfReportGenerator();
        pdf.generateReport();

        ReportGenerator excel = new ExcelReportGenerator();
        excel.generateReport();
    }
}
```

## Cas 2 : Préparation de Boissons Chaudes (Café vs Thé)

### Contexte Métier

Un automate de boissons suit toujours la même recette de base : **faire bouillir l'eau**, **infuser l'ingrédient**, **verser dans la tasse**, et **ajouter des condiments (hook optionnel)**.

### Implémentation Java

```java
// ===================================================
// 1. INTERFACE
// ===================================================
interface BeverageRecipe {
    void prepareRecipe();
}

// ===================================================
// 2. CLASSE ABSTRAITE
// ===================================================
abstract class HotBeverage implements BeverageRecipe {
    @Override
    public final void prepareRecipe() {
        boilWater();
        brew();
        pourInCup();
        if (customerWantsCondiments()) { // Hook conditionnel
            addCondiments();
        }
    }

    protected void boilWater() {
        System.out.println("  [Commun] Ébullition de l'eau.");
    }

    protected void pourInCup() {
        System.out.println("  [Commun] Versement dans la tasse.");
    }

    protected abstract void brew();
    protected abstract void addCondiments();

    // Hook : activé par défaut, surchargeable par les sous-classes
    protected boolean customerWantsCondiments() {
        return true;
    }
}

// ===================================================
// 3. CONCRETE CLASSES
// ===================================================
class Tea extends HotBeverage {
    @Override
    protected void brew() {
        System.out.println("[Thé] Infusion du sachet de thé.");
    }

    @Override
    protected void addCondiments() {
        System.out.println("[Thé] Ajout de citron et de menthe.");
    }
}

class BlackCoffee extends HotBeverage {
    @Override
    protected void brew() {
        System.out.println("[Café] Passage de l'eau à travers le café moulu.");
    }

    @Override
    protected void addCondiments() {
        System.out.println("[Café] Ajout de sucre et de lait.");
    }

    @Override
    protected boolean customerWantsCondiments() {
        return false; // Café noir : désactive le hook !
    }
}

// ===================================================
// 4. CLIENT
// ===================================================
public class BeverageApp {
    public static void main(String[] args) {
        System.out.println("--- Préparation d'un Thé ---");
        new Tea().prepareRecipe();

        System.out.println("\n--- Préparation d'un Café Noir ---");
        new BlackCoffee().prepareRecipe();
    }
}
```

## Cas 3 : Pipeline CI/CD de Build Logiciel (Java Maven vs Node.js)

### Contexte Métier

Un orchestrateur d'intégration continue exécute toujours le même pipeline : **`checkoutCode()` -> `installDependencies()` -> `runTests()` -> `deploy()`**. Les commandes d'installation et de tests dépendent de la technologie du projet.

### Implémentation Java

```java
// ===================================================
// 1. INTERFACE
// ===================================================
interface CiPipeline {
    void execute();
}

// ===================================================
// 2. CLASSE ABSTRAITE
// ===================================================
abstract class AbstractCiPipeline implements CiPipeline {
    @Override
    public final void execute() {
        checkoutCode();
        installDependencies();
        runTests();
        deploy();
    }

    protected void checkoutCode() {
        System.out.println("  [Git] Clone du dépôt distant.");
    }

    protected abstract void installDependencies();
    protected abstract void runTests();

    protected void deploy() {
        System.out.println("  [Docker] Déploiement du conteneur en production.\n");
    }
}

// ===================================================
// 3. CONCRETE CLASSES
// ===================================================
class MavenPipeline extends AbstractCiPipeline {
    @Override
    protected void installDependencies() {
        System.out.println("[Maven] mvn dependency:resolve");
    }

    @Override
    protected void runTests() {
        System.out.println("[Maven] mvn test (JUnit)");
    }
}

class NodePipeline extends AbstractCiPipeline {
    @Override
    protected void installDependencies() {
        System.out.println("[Node] npm ci");
    }

    @Override
    protected void runTests() {
        System.out.println("[Node] npm test (Jest)");
    }
}

// ===================================================
// 4. CLIENT
// ===================================================
public class DevOpsPipelineApp {
    public static void main(String[] args) {
        new MavenPipeline().execute();
        new NodePipeline().execute();
    }
}
```
