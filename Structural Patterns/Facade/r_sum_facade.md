# Patron de conception : Facade (Façade)

Le patron de conception **Facade** est un patron structurel qui fournit une **interface simplifiée** à un ensemble complexe de classes, une bibliothèque ou un framework.

---

### 1. L'Intention
Masquer la complexité d'un sous-système sous-jacent en offrant une porte d'entrée unique et facile à utiliser pour les cas d'utilisation les plus fréquents.

---

### 2. Le Problème

Imaginons que vous deviez utiliser une bibliothèque tierce très puissante de **Conversion Vidéo**.

Pour convertir une simple vidéo `.avi` en `.mp4`, la bibliothèque exige que vous manipuliez directement une dizaine de classes :
1. Initialiser le `VideoFile`
2. Lire le `AudioBuffer`
3. Instancier le `BitrateReader`
4. Appliquer un `ColorCodec`
5. Configurer le `MPEG4CompressionCodec`
6. Mixer les pistes audio et vidéo
7. Écrire le fichier final sur le disque.

* **Inconvénients :** 
  * Votre code devient extrêmement lourd et dépendant (*couplé*) de dizaines de classes internes de la bibliothèque.
  * Chaque développeur de votre équipe doit réapprendre toute la mécanique interne de la bibliothèque juste pour faire une conversion basique.
  * Si la bibliothèque met à jour ses classes internes, tout votre code risque de casser à plusieurs endroits.

---

### 3. La Solution

Le patron **Facade** crée une classe unique (la *Façade*) qui regroupe et orchestre toutes ces opérations complexes.

1. La classe `VideoConverterFacade` met à disposition une seule méthode ultra-simple : `convertVideo(filename, format)`.
2. À l'intérieur de cette méthode, la Façade s'occupe d'instancier les codecs, d'ordonner les étapes, d'initialiser les tampons et de sauvegarder le fichier.
3. Le code principal de votre application n'interagit plus qu'avec cette méthode unique.

*(Remarque : Les utilisateurs avancés qui auraient besoin d'un contrôle ultra-précis peuvent toujours contourner la Façade et utiliser les classes internes directement).*

---

### 4. La Structure (Les Rôles)

* **Façade (`Facade`) :** Fournit des méthodes haut niveau simples et pratiques. Elle sait quelles classes du sous-système appeler et dans quel ordre.
* **Sous-système complexe (`Complex Subsystem`) :** L'ensemble des dizaines de classes spécialisées qui font le travail technique lourd. Elles ne connaissent pas l'existence de la Façade.
* **Client :** Utilise la Façade au lieu de dialoguer directement avec la multitude de classes du sous-système.

---

### 5. Exemple de Code Java

```java
// ===================================================
// 1. CLASSES DU SOUS-SYSTÈME COMPLEXE
// Ces classes gèrent les détails techniques de bas niveau.
// ===================================================

class VideoFile {
    private String name;
    public VideoFile(String name) { this.name = name; }
    public String getName() { return name; }
}

class CodecFactory {
    public static String extract(VideoFile file) {
        System.out.println("[Sous-système] Extraction du codec source de " + file.getName());
        return "avi";
    }
}

class MPEG4CompressionCodec {
    public void compress() {
        System.out.println("[Sous-système] Application de la compression MPEG4...");
    }
}

class AudioMixer {
    public void fixAudio() {
        System.out.println("[Sous-système] Ajustement et mixage des pistes audio...");
    }
}

// ===================================================
// 2. LA FAÇADE
// Elle orchestre tout le sous-système derrière une méthode simple.
// ===================================================

class VideoConverterFacade {
    // Méthode simplifiée mise à disposition du client
    public void convertVideo(String fileName, String format) {
        System.out.println("--- Début de la conversion via la Façade ---");
        
        // La Façade gère l'ordre d'exécution et l'instanciation des objets complexes
        VideoFile file = new VideoFile(fileName);
        String sourceCodec = CodecFactory.extract(file);
        
        MPEG4CompressionCodec codec = new MPEG4CompressionCodec();
        codec.compress();
        
        AudioMixer audioMixer = new AudioMixer();
        audioMixer.fixAudio();
        
        System.out.println(" Conversion réussie ! Fichier disponible en ." + format + "\n");
    }
}

// ===================================================
// 3. CODE CLIENT
// Le client n'a plus besoin de connaître le sous-système.
// ===================================================

public class MainFacade {
    public static void main(String[] args) {
        // Au lieu d'instancier et d'enchaîner 4 classes complexes, 
        // le client appelle une seule méthode haut niveau.
        VideoConverterFacade converter = new VideoConverterFacade();
        converter.convertVideo("vacances.avi", "mp4");
    }
}
```

> **Remarque (Analogie) :** Le rôle de la Façade est semblable à celui du **Concierge d'un hôtel** : au lieu d'appeler vous-même le restaurant, la compagnie de taxis et la billetterie de spectacle, vous demandez simplement au concierge *"Organisez ma soirée"*, et il se charge de contacter tous les services en coulisses.

---

### 6. Résumé des Avantages et Inconvénients

**Avantages**
* **Isolation de la complexité :** Protège votre code principal des détails techniques d'un sous-système complexe.
* **Découplage fort :** Réduit les dépendances entre votre application et les bibliothèques tierces (facilite les mises à jour ou le remplacement d'outils).
* **Simplicité d'utilisation :** Offre un point d'accès rapide pour 90 % des besoins courants.

**Inconvénients**
* **Risque de "Classe Dieu" (*God Object*) :** Si la Façade essaie de tout faire, elle peut devenir une classe gigantesque et difficile à maintenir.