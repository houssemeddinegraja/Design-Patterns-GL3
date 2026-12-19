# Cas d'Utilisation Réels : Strategy (Stratégie)

Voici 3 scénarios d'architecture logicielle couramment rencontrés en entreprise (et dans les sujets d'examen) illustrant l'application concrète du patron **Strategy** avec la séparation stricte des rôles (`interface Strategy`, `abstract class BaseStrategy`, `ConcreteStrategies`, `Context`).

## Cas 1 : Passerelle de Paiement E-Commerce

### Contexte Métier

Un site de vente en ligne permet à ses clients de régler leur panier via plusieurs moyens de paiement : **Carte Bancaire**, **PayPal** ou **Virement Bancaire**. Chaque mode possède ses propres règles de validation et de frais, mais le tunnel de commande (`CheckoutContext`) doit rester identique.

### Pourquoi Strategy ?

Le panier (`CheckoutContext`) délègue simplement l'appel `pay(amount)` à l'objet `PaymentStrategy` choisi par l'utilisateur. Ajouter **Apple Pay** ou **Crypto** demain consiste uniquement à ajouter une nouvelle classe concrète.

### Implémentation Java

```java
// ===================================================
// 1. INTERFACE STRATEGY (Contrat de paiement)
// ===================================================
interface PaymentStrategy {
    void pay(double amount);
}

// ===================================================
// 2. CLASSE ABSTRAITE BASESTRATEGY (Logique commune)
// ===================================================
abstract class BasePaymentStrategy implements PaymentStrategy {
    protected void validateAmount(double amount) {
        if (amount <= 0) {
            throw new IllegalArgumentException("Le montant doit être positif.");
        }
    }
}

// ===================================================
// 3. CONCRETE STRATEGIES
// ===================================================
class CreditCardPayment extends BasePaymentStrategy {
    private final String cardNumber;

    public CreditCardPayment(String cardNumber) {
        this.cardNumber = cardNumber;
    }

    @Override
    public void pay(double amount) {
        validateAmount(amount);
        System.out.println("[Carte Bancaire " + cardNumber + "] Paiement de " + amount + " DT accepté.");
    }
}

class PayPalPayment extends BasePaymentStrategy {
    private final String email;

    public PayPalPayment(String email) {
        this.email = email;
    }

    @Override
    public void pay(double amount) {
        validateAmount(amount);
        System.out.println("[PayPal " + email + "] Paiement de " + amount + " DT effectué.");
    }
}

// ===================================================
// 4. CONTEXT (Le tunnel de commande)
// ===================================================
class CheckoutContext {
    private PaymentStrategy paymentStrategy;

    public void setPaymentStrategy(PaymentStrategy paymentStrategy) {
        this.paymentStrategy = paymentStrategy;
    }

    public void checkout(double totalAmount) {
        if (paymentStrategy == null) {
            throw new IllegalStateException("Aucune méthode de paiement sélectionnée.");
        }
        paymentStrategy.pay(totalAmount);
    }
}

// ===================================================
// 5. CLIENT
// ===================================================
public class EcommercePaymentApp {
    public static void main(String[] args) {
        CheckoutContext checkout = new CheckoutContext();

        checkout.setPaymentStrategy(new CreditCardPayment("****-1234"));
        checkout.checkout(250.0);

        checkout.setPaymentStrategy(new PayPalPayment("etudiant@insat.tn"));
        checkout.checkout(89.5);
    }
}
```

## Cas 2 : Compression de Fichiers (ZIP, RAR, GZIP)

### Contexte Métier

Un outil de sauvegarde (*Backup*) doit compresser des répertoires en laissant l'utilisateur choisir le format de sortie selon ses besoins : **ZIP** (rapide et universel) ou **GZIP** (taux de compression optimal).

### Pourquoi Strategy ?

Le service d'archivage (`BackupArchiver`) ne dépend d'aucun algorithme de compression précis. Il utilise une `CompressionStrategy` interchangeable à l'exécution.

### Implémentation Java

```java
// ===================================================
// 1. INTERFACE STRATEGY
// ===================================================
interface CompressionStrategy {
    String compress(String fileName);
}

// ===================================================
// 2. CLASSE ABSTRAITE BASESTRATEGY
// ===================================================
abstract class BaseCompressionStrategy implements CompressionStrategy {
    protected String stripExtension(String fileName) {
        int dotIndex = fileName.lastIndexOf('.');
        return (dotIndex == -1) ? fileName : fileName.substring(0, dotIndex);
    }
}

// ===================================================
// 3. CONCRETE STRATEGIES
// ===================================================
class ZipCompression extends BaseCompressionStrategy {
    @Override
    public String compress(String fileName) {
        return stripExtension(fileName) + ".zip (compression rapide)";
    }
}

class GzipCompression extends BaseCompressionStrategy {
    @Override
    public String compress(String fileName) {
        return stripExtension(fileName) + ".tar.gz (compression maximale)";
    }
}

// ===================================================
// 4. CONTEXT
// ===================================================
class BackupArchiver {
    private CompressionStrategy strategy;

    public BackupArchiver(CompressionStrategy strategy) {
        this.strategy = strategy;
    }

    public void setStrategy(CompressionStrategy strategy) {
        this.strategy = strategy;
    }

    public void archive(String fileName) {
        System.out.println("Archive générée : " + strategy.compress(fileName));
    }
}

// ===================================================
// 5. CLIENT
// ===================================================
public class BackupApp {
    public static void main(String[] args) {
        BackupArchiver archiver = new BackupArchiver(new ZipCompression());
        archiver.archive("cours_uml.pdf");

        archiver.setStrategy(new GzipCompression());
        archiver.archive("cours_uml.pdf");
    }
}
```

## Cas 3 : Stratégies de Remise Promotionnelle (Pricing Engine)

### Contexte Métier

Une application commerciale calcule le prix final d'une commande selon la politique commerciale active : **Aucune remise**, **Remise Fidélité (-10%)** ou **Remise Black Friday (-30%)**.

### Pourquoi Strategy ?

Le moteur de tarification (`PriceCalculator`) encapsule la formule de calcul dans des stratégies indépendantes, ce qui permet d'activer ou de désactiver une promotion sans toucher à la logique de facturation.

### Implémentation Java

```java
// ===================================================
// 1. INTERFACE STRATEGY
// ===================================================
interface DiscountStrategy {
    double applyDiscount(double basePrice);
}

// ===================================================
// 2. CLASSE ABSTRAITE BASESTRATEGY
// ===================================================
abstract class BaseDiscountStrategy implements DiscountStrategy {
    protected double ensureNonNegative(double price) {
        return Math.max(0.0, price);
    }
}

// ===================================================
// 3. CONCRETE STRATEGIES
// ===================================================
class NoDiscount extends BaseDiscountStrategy {
    @Override
    public double applyDiscount(double basePrice) {
        return ensureNonNegative(basePrice);
    }
}

class LoyaltyDiscount extends BaseDiscountStrategy {
    @Override
    public double applyDiscount(double basePrice) {
        return ensureNonNegative(basePrice * 0.90);
    }
}

class BlackFridayDiscount extends BaseDiscountStrategy {
    @Override
    public double applyDiscount(double basePrice) {
        return ensureNonNegative(basePrice * 0.70);
    }
}

// ===================================================
// 4. CONTEXT
// ===================================================
class PriceCalculator {
    private DiscountStrategy strategy;

    public PriceCalculator(DiscountStrategy strategy) {
        this.strategy = strategy;
    }

    public void setStrategy(DiscountStrategy strategy) {
        this.strategy = strategy;
    }

    public double calculateFinalPrice(double basePrice) {
        return strategy.applyDiscount(basePrice);
    }
}

// ===================================================
// 5. CLIENT
// ===================================================
public class PricingApp {
    public static void main(String[] args) {
        PriceCalculator calculator = new PriceCalculator(new NoDiscount());
        System.out.println("Prix standard : " + calculator.calculateFinalPrice(200.0) + " DT");

        calculator.setStrategy(new LoyaltyDiscount());
        System.out.println("Prix fidélité : " + calculator.calculateFinalPrice(200.0) + " DT");

        calculator.setStrategy(new BlackFridayDiscount());
        System.out.println("Prix Black Friday : " + calculator.calculateFinalPrice(200.0) + " DT");
    }
}
```
