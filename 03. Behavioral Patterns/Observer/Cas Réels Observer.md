# Cas d'Utilisation Réels : Observer (Observateur)

Voici 3 scénarios d'architecture logicielle couramment rencontrés en entreprise (et dans les sujets d'examen) illustrant l'application concrète du patron **Observer** avec la séparation stricte des rôles (`interface Subject`, `abstract class BaseSubject`, `ConcreteSubject`, `interface Observer`, `ConcreteObservers`).

## Cas 1 : Tableau de Bord Boursier en Temps Réel (Stock Ticker)

### Contexte Métier

Dans une application de trading financier, le cours d'une action (ex : `AAPL`, `TSLA`) évolue plusieurs fois par seconde. Plusieurs modules indépendants doivent réagir immédiatement à chaque variation de prix :

* **L'affichage graphique (`MobileChartDisplay`)** doit rafraîchir la courbe en temps réel.

* **Le système d'alerte (`PriceAlertBot`)** doit envoyer une notification si le prix dépasse un seuil critique.

* **Le journal d'audit (`TradeLogger`)** doit archiver chaque cotation dans une base de données.

### Pourquoi Observer ?

Le flux boursier (`StockMarket`) ne doit pas être couplé aux modules d'affichage, d'alerte ou de journalisation. En héritant de `BaseStockSubject`, il diffuse simplement le nouveau prix à tous les observateurs abonnés à cette action.

### Implémentation Java

```java
import java.util.ArrayList;
import java.util.List;

// ===================================================
// 1. INTERFACE OBSERVER (Contrat des modules abonnés)
// ===================================================
interface StockObserver {
    void onPriceUpdate(String stockSymbol, double newPrice);
}

// ===================================================
// 2. INTERFACE SUBJECT (Contrat du marché boursier)
// ===================================================
interface StockSubject {
    void subscribe(StockObserver observer);
    void unsubscribe(StockObserver observer);
    void notifyObservers(String stockSymbol, double newPrice);
}

// ===================================================
// 3. CLASSE ABSTRAITE BASESUBJECT (Logique commune)
// ===================================================
abstract class BaseStockSubject implements StockSubject {
    private final List<StockObserver> observers = new ArrayList<>();

    @Override
    public void subscribe(StockObserver observer) {
        if (!observers.contains(observer)) {
            observers.add(observer);
        }
    }

    @Override
    public void unsubscribe(StockObserver observer) {
        observers.remove(observer);
    }

    @Override
    public void notifyObservers(String stockSymbol, double newPrice) {
        for (StockObserver observer : observers) {
            observer.onPriceUpdate(stockSymbol, newPrice);
        }
    }
}

// ===================================================
// 4. CONCRETE SUBJECT (La source de cotation)
// ===================================================
class StockTicker extends BaseStockSubject {
    private final String symbol;
    private double price;

    public StockTicker(String symbol, double initialPrice) {
        this.symbol = symbol;
        this.price = initialPrice;
    }

    public void setPrice(double newPrice) {
        this.price = newPrice;
        System.out.println("\n[Bourse] Mise à jour " + symbol + " -> " + price + " USD");
        notifyObservers(symbol, price);
    }
}

// ===================================================
// 5. CONCRETE OBSERVERS (Les différents consommateurs)
// ===================================================
class MobileChartDisplay implements StockObserver {
    @Override
    public void onPriceUpdate(String symbol, double newPrice) {
        System.out.println("  -> [Graphique Mobile] Courbe " + symbol + " redessinée à " + newPrice + " $");
    }
}

class PriceAlertBot implements StockObserver {
    private final double threshold;

    public PriceAlertBot(double threshold) {
        this.threshold = threshold;
    }

    @Override
    public void onPriceUpdate(String symbol, double newPrice) {
        if (newPrice >= threshold) {
            System.out.println("  -> [ALERTE BOT] SEUIL ATTEINT pour " + symbol + " (" + newPrice + " $ >= " + threshold + " $)");
        }
    }
}

// ===================================================
// 6. CLIENT
// ===================================================
public class StockTradingApp {
    public static void main(String[] args) {
        StockTicker appleStock = new StockTicker("AAPL", 180.0);

        StockObserver chart = new MobileChartDisplay();
        StockObserver alertBot = new PriceAlertBot(190.0);

        appleStock.subscribe(chart);
        appleStock.subscribe(alertBot);

        appleStock.setPrice(185.5); // Seul le graphique réagit visuellement
        appleStock.setPrice(192.0); // Le graphique ET le bot d'alerte réagissent
    }
}
```

## Cas 2 : Chaîne YouTube et Notifications d'Abonnés

### Contexte Métier

Sur une plateforme de streaming vidéo (type YouTube), un créateur de contenu publie régulièrement de nouvelles vidéos. Des milliers d'utilisateurs peuvent s'abonner à la chaîne et choisir d'être notifiés via l'application mobile ou par e-mail dès qu'une vidéo est mise en ligne.

### Pourquoi Observer ?

La chaîne (`YouTubeChannel`) ne gère pas la logique d'envoi de notifications push ou d'e-mails. Elle se contente de maintenir sa liste d'abonnés (`List<ChannelObserver>`) et d'appeler `notifyObservers(videoTitle)` à chaque publication.

### Implémentation Java

```java
import java.util.ArrayList;
import java.util.List;

// ===================================================
// 1. INTERFACE OBSERVER
// ===================================================
interface ChannelObserver {
    void update(String channelName, String videoTitle);
}

// ===================================================
// 2. INTERFACE SUBJECT
// ===================================================
interface ChannelSubject {
    void subscribe(ChannelObserver observer);
    void unsubscribe(ChannelObserver observer);
    void notifySubscribers(String videoTitle);
}

// ===================================================
// 3. CLASSE ABSTRAITE BASESUBJECT
// ===================================================
abstract class BaseChannelSubject implements ChannelSubject {
    protected final String channelName;
    private final List<ChannelObserver> subscribers = new ArrayList<>();

    public BaseChannelSubject(String channelName) {
        this.channelName = channelName;
    }

    @Override
    public void subscribe(ChannelObserver observer) {
        subscribers.add(observer);
    }

    @Override
    public void unsubscribe(ChannelObserver observer) {
        subscribers.remove(observer);
    }

    @Override
    public void notifySubscribers(String videoTitle) {
        for (ChannelObserver sub : subscribers) {
            sub.update(channelName, videoTitle);
        }
    }
}

// ===================================================
// 4. CONCRETE SUBJECT
// ===================================================
class YouTubeChannel extends BaseChannelSubject {
    public YouTubeChannel(String channelName) {
        super(channelName);
    }

    public void uploadVideo(String title) {
        System.out.println("\n[" + channelName + "] Nouvelle vidéo publiée : \"" + title + "\"");
        notifySubscribers(title);
    }
}

// ===================================================
// 5. CONCRETE OBSERVERS
// ===================================================
class PushNotificationSubscriber implements ChannelObserver {
    private final String username;

    public PushNotificationSubscriber(String username) {
        this.username = username;
    }

    @Override
    public void update(String channelName, String videoTitle) {
        System.out.println("  -> [Push @" + username + "] " + channelName + " vient de poster : " + videoTitle);
    }
}

class EmailDigestSubscriber implements ChannelObserver {
    private final String email;

    public EmailDigestSubscriber(String email) {
        this.email = email;
    }

    @Override
    public void update(String channelName, String videoTitle) {
        System.out.println("  -> [Email " + email + "] Nouvelle vidéo sur " + channelName + " : " + videoTitle);
    }
}

// ===================================================
// 6. CLIENT
// ===================================================
public class StreamingPlatformApp {
    public static void main(String[] args) {
        YouTubeChannel techChannel = new YouTubeChannel("CodeMaster FR");

        ChannelObserver user1 = new PushNotificationSubscriber("amine_dev");
        ChannelObserver user2 = new EmailDigestSubscriber("sarra@insat.tn");

        techChannel.subscribe(user1);
        techChannel.subscribe(user2);

        techChannel.uploadVideo("Maîtriser le patron Observer en 10 minutes");

        techChannel.unsubscribe(user2);
        techChannel.uploadVideo("Introduction au patron Strategy");
    }
}
```

## Cas 3 : Système de Monitoring de Serveur (Alertes Multi-Canaux)

### Contexte Métier

Dans une infrastructure Cloud, une sonde système surveille l'utilisation du CPU d'un serveur. Si la charge dépasse un seuil critique (ex : **85 %**), plusieurs équipes et outils doivent être alertés simultanément : envoi d'un message sur **Slack**, déclenchement d'une alerte **PagerDuty** et écriture dans un **log d'incidents**.

### Pourquoi Observer ?

Le capteur CPU (`CpuMonitor`) reste simple et indépendant des outils d'alerte utilisés par l'entreprise. Ajouter plus tard une notification **Discord** ou **Teams** consiste uniquement à créer une nouvelle classe implémentant `MonitoringObserver` et à l'abonner à la sonde (Principe Ouvert/Fermé).

### Implémentation Java

```java
import java.util.ArrayList;
import java.util.List;

// ===================================================
// 1. INTERFACE OBSERVER
// ===================================================
interface MonitoringObserver {
    void onAlert(String serverName, double cpuUsage);
}

// ===================================================
// 2. INTERFACE SUBJECT
// ===================================================
interface MonitoringSubject {
    void attach(MonitoringObserver observer);
    void detach(MonitoringObserver observer);
    void notifyObservers(String serverName, double cpuUsage);
}

// ===================================================
// 3. CLASSE ABSTRAITE BASESUBJECT
// ===================================================
abstract class BaseMonitoringSubject implements MonitoringSubject {
    private final List<MonitoringObserver> listeners = new ArrayList<>();

    @Override
    public void attach(MonitoringObserver observer) {
        listeners.add(observer);
    }

    @Override
    public void detach(MonitoringObserver observer) {
        listeners.remove(observer);
    }

    @Override
    public void notifyObservers(String serverName, double cpuUsage) {
        for (MonitoringObserver listener : listeners) {
            listener.onAlert(serverName, cpuUsage);
        }
    }
}

// ===================================================
// 4. CONCRETE SUBJECT
// ===================================================
class CpuMonitor extends BaseMonitoringSubject {
    private final String serverName;
    private final double criticalThreshold;

    public CpuMonitor(String serverName, double criticalThreshold) {
        this.serverName = serverName;
        this.criticalThreshold = criticalThreshold;
    }

    public void checkCpuLoad(double currentUsage) {
        System.out.println("\n[Sonde " + serverName + "] Charge CPU actuelle : " + currentUsage + "%");
        if (currentUsage >= criticalThreshold) {
            notifyObservers(serverName, currentUsage);
        }
    }
}

// ===================================================
// 5. CONCRETE OBSERVERS
// ===================================================
class SlackAlertObserver implements MonitoringObserver {
    @Override
    public void onAlert(String serverName, double cpuUsage) {
        System.out.println("  -> [Slack #ops-alerts] ATTENTION : " + serverName + " CPU à " + cpuUsage + "% !");
    }
}

class IncidentLogObserver implements MonitoringObserver {
    @Override
    public void onAlert(String serverName, double cpuUsage) {
        System.out.println("  -> [LogDB] Incident critique enregistré pour " + serverName + " (" + cpuUsage + "%).");
    }
}

// ===================================================
// 6. CLIENT
// ===================================================
public class CloudMonitoringApp {
    public static void main(String[] args) {
        CpuMonitor prodMonitor = new CpuMonitor("prod-server-01", 85.0);

        prodMonitor.attach(new SlackAlertObserver());
        prodMonitor.attach(new IncidentLogObserver());

        prodMonitor.checkCpuLoad(42.0); // Charge normale : aucune alerte
        prodMonitor.checkCpuLoad(91.5); // Seuil dépassé : alerte multi-canaux !
    }
}
```
