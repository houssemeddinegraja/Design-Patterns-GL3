# Patron de conception : Template Method (Patron de méthode)

*Alias : Méthode Gabarit*

Le patron de conception **Template Method** est un patron **comportemental** qui définit le squelette d'un algorithme dans une superclasse abstraite, mais laisse les sous-classes redéfinir certaines étapes spécifiques de cet algorithme **sans changer sa structure globale**.

### 1. L'Intention

Définir le squelette (l'enchaînement fixe des étapes) d'un algorithme dans une opération d'une classe mère, en déléguant certaines étapes variables aux sous-classes. Cela permet aux sous-classes de redéfinir ces étapes sans modifier la structure de l'algorithme.

### 2. Le Problème

Imaginons une application d'analyse de données (*Data Mining*) capable de lire et d'analyser trois formats de fichiers différents : **DOC**, **CSV** et **PDF**.

Au départ, chaque classe (`DocDataMiner`, `CsvDataMiner`, `PdfDataMiner`) est écrite indépendamment. Très vite, on remarque que :
* Les étapes d'**extraction** et de **parsing** diffèrent selon le format.
* En revanche, les étapes d'**analyse des données**, de **génération du rapport** et d'**envoi du rapport** sont **identiques** et dupliquées dans les trois classes.

**Conséquences d'une approche naïve :**
* **Duplication massive de code :** Toute correction sur la logique d'analyse doit être répliquée dans chaque classe.
* **Rigidité de l'enchaînement :** Rien ne garantit que chaque format exécute les étapes dans le bon ordre.

### 3. La Solution

Regrouper toutes les étapes dans une **classe abstraite** dotée d'une **méthode modèle (`templateMethod()`)** généralement déclarée **`final`** (pour empêcher les sous-classes de modifier l'ordre des étapes) :

1. Les étapes **communes** sont implémentées directement dans la classe abstraite.
2. Les étapes **variables obligatoires** sont déclarées **`abstract`** : les sous-classes doivent impérativement les implémenter.
3. Des **crochets (*hooks*)** peuvent être ajoutés : ce sont des méthodes concrètes avec une implémentation vide ou par défaut que les sous-classes *peuvent* redéfinir si elles le souhaitent.

> **Analogie :**
>
> La **construction d'une maison** : Le plan directeur (la méthode gabarit) impose toujours le même ordre : fondations -> murs -> toit -> finitions. Chaque constructeur (sous-classe) peut personnaliser les matériaux des murs ou du toit, mais ne peut pas construire le toit avant les fondations.

### 4. La Structure (Les Rôles)

* **TemplateContract (Interface) :** Expose le contrat public minimal (`mine(path)` ou `execute()`) pour le code client.
* **AbstractClass (Classe abstraite) :** Déclare la méthode gabarit **`final`** qui orchestre l'enchaînement des étapes, implémente les étapes communes, définit les étapes `abstract` obligatoires et propose d'éventuels *hooks* optionnels.
* **ConcreteClasses (Sous-classes concrètes) :** Implémentent les étapes `abstract` spécifiques et peuvent optionnellement surcharger les *hooks*, **sans jamais modifier la méthode gabarit**.

### 5. Exemple de Code Java (Analyseur de Documents Multi-Formats)

```java
// ===================================================
// 1. INTERFACE (Contrat public pour le client)
// ===================================================
interface DataMiner {
    void mine(String filePath);
}

// ===================================================
// 2. CLASSE ABSTRAITE (Squelette de l'algorithme)
// ===================================================
// Définit la méthode gabarit 'final' pour verrouiller l'ordre d'exécution.
abstract class AbstractDataMiner implements DataMiner {

    // --- LA TEMPLATE METHOD (final = structure non modifiable) ---
    @Override
    public final void mine(String filePath) {
        String rawFile = openFile(filePath);
        String rawData = extractData(rawFile);
        String parsedData = parseData(rawData);
        String analysis = analyzeData(parsedData);
        sendReport(analysis);
        afterReportHook(); // Étape optionnelle (Hook)
    }

    // Étapes abstraites obligatoires : chaque sous-classe fournit sa propre logique
    protected abstract String openFile(String filePath);
    protected abstract String extractData(String fileContent);
    protected abstract String parseData(String rawData);

    // Étapes communes implémentées une seule fois dans la classe mère
    protected String analyzeData(String parsedData) {
        System.out.println("  [Analyse commune] Traitement statistique sur : " + parsedData);
        return "Rapport_Analysé(" + parsedData + ")";
    }

    protected void sendReport(String report) {
        System.out.println("  [Envoi commun] Rapport envoyé : " + report);
    }

    // Hook (crochet) : comportement par défaut vide, surcharge facultative
    protected void afterReportHook() {
        // Ne fait rien par défaut
    }
}

// ===================================================
// 3. CONCRETE CLASSES (Personnalisation des étapes)
// ===================================================
class PdfDataMiner extends AbstractDataMiner {
    @Override
    protected String openFile(String filePath) {
        System.out.println("[PDF] Ouverture du fichier binaire : " + filePath);
        return "FLUX_PDF";
    }

    @Override
    protected String extractData(String fileContent) {
        return "Texte_Extrait_Depuis_" + fileContent;
    }

    @Override
    protected String parseData(String rawData) {
        return "Données_PDF_Structurées";
    }

    @Override
    protected void afterReportHook() {
        System.out.println("  [Hook PDF] Nettoyage du cache OCR temporaire.");
    }
}

class CsvDataMiner extends AbstractDataMiner {
    @Override
    protected String openFile(String filePath) {
        System.out.println("[CSV] Ouverture du fichier texte : " + filePath);
        return "LIGNES_CSV";
    }

    @Override
    protected String extractData(String fileContent) {
        return "Colonnes_Extraites_Depuis_" + fileContent;
    }

    @Override
    protected String parseData(String rawData) {
        return "Données_CSV_Structurées";
    }
}

// ===================================================
// 4. CLIENT
// ===================================================
public class MainTemplateMethod {
    public static void main(String[] args) {
        DataMiner pdfMiner = new PdfDataMiner();
        System.out.println("--- Exécution sur PDF ---");
        pdfMiner.mine("rapport_annuel.pdf");

        DataMiner csvMiner = new CsvDataMiner();
        System.out.println("\n--- Exécution sur CSV ---");
        csvMiner.mine("ventes_2026.csv");
    }
}
```

### 6. Mots Déclencheurs pour les QCM

Repérez ces indices dans les énoncés d'examen :

* *« Définir le squelette d'un algorithme dans une classe abstraite (souvent `final`) »*
* *« Laisser les sous-classes redéfinir certaines étapes sans changer la structure / l'ordre global »*
* *« Basé sur l'héritage (contrairement à Strategy qui est basé sur la composition) »*
* *« Méthodes crochets (hooks) optionnelles et méthodes abstraites obligatoires »*
* *« Principe d'Hollywood : Ne nous appelez pas, c'est nous qui vous appellerons »*

### 7. Résumé des Avantages et Inconvénients

**Avantages**

* **Élimination de la duplication :** Les parties communes de l'algorithme remontent dans la classe mère.
* **Contrôle strict de l'ordre d'exécution :** Le mot-clé `final` empêche toute sous-classe de casser la séquence métier.

**Inconvénients**

* **Couplage par héritage :** Moins flexible que **Strategy**, car le comportement est figé à la compilation (une sous-classe ne peut pas changer de template à l'exécution).
* **Risque de violation du principe de substitution de Liskov (LSP)** si une sous-classe supprime une étape héritée.
