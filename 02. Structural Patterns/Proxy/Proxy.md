# Proxy / Procuration / Intermédiaire

Le patron de conception **Proxy** est un patron structurel qui fournit un substitut ou un espace réservé (*placeholder*) pour un autre objet. Il permet d'intercepter et de contrôler tous les accès à cet objet sous-jacent (pour gérer le chargement différé, la sécurité, la mise en cache ou la journalisation).

### 1. L'Intention

Interposer un objet intermédiaire devant un objet réel pour contrôler l'accès à celui-ci, différer son instanciation lourde ou effectuer des traitements transversaux de manière transparente pour le client.

### 2. Le Problème

Imaginons une application qui interroge un service externe très lourd (comme un téléchargeur de vidéos ou une connexion à une base de données distante) :

* **Initialisation lourde :** Si l'application instancie le service lourd dès le démarrage, cela ralentit inutilement l'application, même si l'utilisateur n'utilise jamais ce service pendant sa session.

* **Absence de contrôle d'accès et de cache :** Si tous les modules appelants interagissent directement avec le service réel, chaque module doit réimplémenter la vérification des permissions, la gestion des logs ou la mise en cache des réponses.

### 3. La Solution

Créer une classe **Proxy** qui implémente exactement la même interface que le service réel.

1. Le client interagit avec le Proxy comme s'il s'agissait de l'objet réel.

2. Le Proxy intercepte la requête du client et peut :
   * **Chargement différé (*Lazy Loading*) :** N'instancier l'objet réel qu'au moment du premier appel effectif.
   * **Contrôle d'accès :** Vérifier les droits ou jetons d'accès avant de déléguer.
   * **Mise en cache :** Renvoyer directement un résultat déjà mis en mémoire si la requête a déjà été exécutée.

3. Si la requête est valide et nécessaire, le Proxy transmet le travail à l'objet réel.

### 4. La Structure (Les Rôles)

* **Interface Service (`ServiceInterface`) :** Déclare les méthodes communes que le Proxy et le Service Réel doivent implémenter.

* **Service Réel (`RealService`) :** La classe qui contient la véritable logique métier lourde ou sensible.

* **Proxy :** Conserve une référence vers l'objet réel, contrôle son accès et gère son cycle de vie.

* **Client :** Dialogue uniquement via l'interface commune, sans savoir s'il manipule le Proxy ou le Service Réel.

### 5. Exemple de Code Java

```java
import java.util.HashMap;
import java.util.Map;
// ===================================================
// 1. INTERFACE SERVICE : Commune au Proxy et au Service Réel
// ===================================================
interface VideoDownloader {
    String downloadVideo(String videoId);
}
// ===================================================
// 2. SERVICE RÉEL : Opération lourde et coûteuse
// ===================================================
class RealVideoDownloader implements VideoDownloader {
    public RealVideoDownloader() {
        // Simulation d'une connexion réseau lourde au démarrage
        System.out.println("[Service Réel] Connexion lourde aux serveurs vidéo en cours...");
    }

    @Override
    public String downloadVideo(String videoId) {
        System.out.println("[Service Réel] Téléchargement du flux vidéo haute définition pour : " + videoId);
        // Simulation du traitement lourd
        return "Contenu_Video_HD_Data(" + videoId + ")";
    }
}
// ===================================================
// 3. PROXY : Gère le cache et le chargement différé (Lazy Loading)
// ===================================================
class ProxyVideoDownloader implements VideoDownloader {
    private RealVideoDownloader realService;
    private Map<String, String> cache = new HashMap<>();

    @Override
    public String downloadVideo(String videoId) {
        // 1. Vérification dans le cache
        if (cache.containsKey(videoId)) {
            System.out.println("[Proxy] Récupération instantanée depuis le CACHE pour : " + videoId);
            return cache.get(videoId);
        }
        // 2. Initialisation différée (Lazy Initialization)
        if (realService == null) {
            System.out.println("[Proxy] Premier appel : Instanciation du service réel...");
            realService = new RealVideoDownloader();
        }
        // 3. Délégation au service réel et mise en cache du résultat
        String videoData = realService.downloadVideo(videoId);
        cache.put(videoId, videoData);
        return videoData;
    }
}
// ===================================================
// 4. CLIENT
// ===================================================
public class MainProxy {
    public static void main(String[] args) {
        VideoDownloader downloader = new ProxyVideoDownloader();

        System.out.println("--- Premier appel (Déclenche l'initialisation + téléchargement) ---");
        downloader.downloadVideo("vid_101");

        System.out.println("\n--- Deuxième appel avec le même ID (Utilise le cache) ---");
        downloader.downloadVideo("vid_101");

        System.out.println("\n--- Troisième appel avec un nouvel ID (Télécharge et met en cache) ---");
        downloader.downloadVideo("vid_202");
    }
}
```

> **Analogie:**  
> Une **carte de crédit** agit comme un Proxy pour votre **compte bancaire**. Le compte contient l'argent physique réel. La carte permet d'effectuer des opérations (paiement, vérification de solde) en contrôlant votre code PIN et les plafonds autorisés, évitant ainsi de devoir transporter de vrais billets de banque.

### 6. Résumé des Avantages et Inconvénients

**Avantages**

* **Optimisation des ressources :** Chargement différé (*Lazy Loading*) des objets lourds uniquement quand ils sont requis.

* **Transparence totale :** Fonctionne de manière invisible pour le client grâce à l'interface commune.

* **Gestion centralisée de la sécurité/cache :** Respecte le principe de responsabilité unique (SRP) et le principe Ouvert/Fermé (OCP).

**Inconvénients**

* **Indirection supplémentaire :** Peut introduire une très légère latence au moment d'intercepter les requêtes.

* **Complexité accrue :** Nécessite la création de classes supplémentaires dans l'architecture.
