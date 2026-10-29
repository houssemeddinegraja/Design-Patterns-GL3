# Cas d'utilisation réels du Design Pattern : Bridge

Ce document présente 3 cas d'utilisation réels du patron **Bridge** (ou *Pont*) issus du développement logiciel.

## Cas 1 : Télécommandes et Appareils Domotiques (Smart Home System)

### 1. Situation / Contexte

Une plateforme domotique gère une multitude d'appareils connectés à la maison (Téléviseurs, Radios, Ampoules connectées) et propose différents types d'interfaces de contrôle aux utilisateurs (Télécommande standard à boutons, Télécommande tactile avancée, Application mobile avec commandes vocales).

### 2. Le Problème

Si vous utilisez l'héritage classique pour lier chaque type de télécommande à chaque type d'appareil, le nombre de classes explose :

* `BasicRemoteTV`, `BasicRemoteRadio`

* `AdvancedRemoteTV`, `AdvancedRemoteRadio`

* `VoiceRemoteTV`, `VoiceRemoteRadio`

Ajouter un nouvel appareil (ex: `Projecteur`) ou une nouvelle télécommande (ex: `SmartWatchRemote`) vous obligerait à créer autant de nouvelles sous-classes que de combinaisons possibles ($N \times M$).

### 3. La Solution

Découpler l'**interface utilisateur de contrôle** (l'Abstraction) des **fonctions internes de l'appareil matériel** (l'Implémentation). La classe de base `RemoteControl` possède une référence vers une interface `Device`. La télécommande envoie des ordres génériques (`device.setVolume()`, `device.powerOn()`) sans se soucier du fonctionnement électronique spécifique à chaque marque d'appareil.

### 4. Code d'illustration (Java)

```java
// 1. Interface d'Implémentation (Détails techniques de l'appareil)
interface Device {
    boolean isEnabled();
    void enable();
    void disable();
    int getVolume();
    void setVolume(int percent);
    void printStatus();
}

// 2. Implémentations Concrètes : Téléviseur
class Tv implements Device {
    private boolean on = false;
    private int volume = 30;

    @Override public boolean isEnabled() { return on; }
    @Override public void enable() { on = true; }
    @Override public void disable() { on = false; }
    @Override public int getVolume() { return volume; }
    @Override public void setVolume(int percent) { this.volume = Math.min(100, Math.max(0, percent)); }
    @Override public void printStatus() {
        System.out.println(" TV : " + (on ? "Allumée" : "Éteinte") + " | Volume: " + volume + "%");
    }
}

// 2. Implémentations Concrètes : Radio
class Radio implements Device {
    private boolean on = false;
    private int volume = 15;

    @Override public boolean isEnabled() { return on; }
    @Override public void enable() { on = true; }
    @Override public void disable() { on = false; }
    @Override public int getVolume() { return volume; }
    @Override public void setVolume(int percent) { this.volume = Math.min(100, Math.max(0, percent)); }
    @Override public void printStatus() {
        System.out.println(" Radio : " + (on ? "Allumée" : "Éteinte") + " | Volume: " + volume + "%");
    }
}

// 3. Abstraction (Contrôle haut niveau)
class RemoteControl {
    protected Device device; // Le Pont (Bridge) vers l'implémentation

    public RemoteControl(Device device) {
        this.device = device;
    }

    public void togglePower() {
        if (device.isEnabled()) {
            device.disable();
        } else {
            device.enable();
        }
    }

    public void volumeDown() {
        device.setVolume(device.getVolume() - 10);
    }

    public void volumeUp() {
        device.setVolume(device.getVolume() + 10);
    }
}

// 4. Abstraction Raffinée (Télécommande avancée avec fonctions supplémentaires)
class AdvancedRemoteControl extends RemoteControl {
    public AdvancedRemoteControl(Device device) {
        super(device);
    }

    public void mute() {
        System.out.println(" Activation de la sourdine...");
        device.setVolume(0);
    }
}

// 5. Code Client
public class SmartHomeApp {
    public static void main(String[] args) {
        Device tv = new Tv();
        Device radio = new Radio();

        System.out.println("--- Utilisation d'une télécommande standard avec la TV ---");
        RemoteControl basicRemote = new RemoteControl(tv);
        basicRemote.togglePower();
        basicRemote.volumeUp();
        tv.printStatus();

        System.out.println("\n--- Utilisation d'une télécommande avancée avec la Radio ---");
        AdvancedRemoteControl advancedRemote = new AdvancedRemoteControl(radio);
        advancedRemote.togglePower();
        advancedRemote.mute();
        radio.printStatus();
    }
}
```

---

## Cas 2 : Moteur de Graphiques et Moteurs de Rendu (Chart Abstraction vs Graphics Engine)

### 1. Situation / Contexte

Un outil d'analyse de données ou de reporting financier doit afficher différents types de graphiques (**Histogrammes**, **Graphiques en Camembert**, **Courbes**) dans des formats de sortie variés : affichage vectoriel Web (**SVG**) ou rendu par pixels raster (**Canvas 2D**).

### 2. Le Problème

Sans le patron Bridge, il faudrait créer une sous-classe pour chaque type de graphique et chaque mode de rendu :

* `SvgBarChart`, `CanvasBarChart`

* `SvgPieChart`, `CanvasPieChart`

Si vous ajoutez un nouveau type de graphique (ex: `ScatterPlot`) et un moteur de rendu PDF, la prolifération de classes rend l'architecture rigide et redondante.

### 3. La Solution

Découpler la **structure logique du graphique** (l'Abstraction) du **moteur de rendu graphique** (l'Implémentation).

1. L'abstraction `Chart` contient la logique des données (valeurs, légendes, séries) et possède une référence vers `GraphicsEngine`.

2. L'interface `GraphicsEngine` expose des fonctions de bas niveau pour dessiner des formes élémentaires (`drawLine()`, `drawRectangle()`, `drawCircle()`).

3. Le graphique se dessine en appelant les méthodes élémentaires du moteur de rendu qui lui a été transmis.

### 4. Code d'illustration (Java)

```java
// 1. Interface d'Implémentation (Moteur de rendu bas niveau)
interface GraphicsEngine {
    void drawLine(int x1, int y1, int x2, int y2);
    void drawRectangle(int x, int y, int width, int height);
    void drawCircle(int x, int y, int radius);
}

// 2. Implémentation Concrète : Rendu Vectoriel SVG
class SvgRenderer implements GraphicsEngine {
    @Override
    public void drawLine(int x1, int y1, int x2, int y2) {
        System.out.println("<line x1=\"" + x1 + "\" y1=\"" + y1 + "\" x2=\"" + x2 + "\" y2=\"" + y2 + "\" />");
    }

    @Override
    public void drawRectangle(int x, int y, int width, int height) {
        System.out.println("<rect x=\"" + x + "\" y=\"" + y + "\" width=\"" + width + "\" height=\"" + height + "\" />");
    }

    @Override
    public void drawCircle(int x, int y, int radius) {
        System.out.println("<circle cx=\"" + x + "\" cy=\"" + y + "\" r=\"" + radius + "\" />");
    }
}

// 2. Implémentation Concrète : Rendu Canvas Pixel
class CanvasRenderer implements GraphicsEngine {
    @Override
    public void drawLine(int x1, int y1, int x2, int y2) {
        System.out.println("Canvas2D: Tracé ligne de (" + x1 + "," + y1 + ") à (" + x2 + "," + y2 + ")");
    }

    @Override
    public void drawRectangle(int x, int y, int width, int height) {
        System.out.println("Canvas2D: Remplissage rectangle en (" + x + "," + y + ") taille " + width + "x" + height);
    }

    @Override
    public void drawCircle(int x, int y, int radius) {
        System.out.println("Canvas2D: Dessin cercle en (" + x + "," + y + ") rayon " + radius);
    }
}

// 3. Abstraction (Graphique haut niveau)
abstract class Chart {
    protected GraphicsEngine renderer; // Le Pont

    public Chart(GraphicsEngine renderer) {
        this.renderer = renderer;
    }

    public abstract void draw();
}

// 4. Abstractions Raffinées
class BarChart extends Chart {
    public BarChart(GraphicsEngine renderer) {
        super(renderer);
    }

    @Override
    public void draw() {
        System.out.println("--- Rendu de l'Histogramme ---");
        renderer.drawLine(0, 0, 0, 100); // Axe Y
        renderer.drawLine(0, 0, 100, 0); // Axe X
        renderer.drawRectangle(10, 0, 20, 50); // Barre 1
        renderer.drawRectangle(40, 0, 20, 80); // Barre 2
    }
}

class PieChart extends Chart {
    public PieChart(GraphicsEngine renderer) {
        super(renderer);
    }

    @Override
    public void draw() {
        System.out.println("--- Rendu du Camembert ---");
        renderer.drawCircle(50, 50, 40); // Contour du camembert
    }
}

// 5. Client
public class AnalyticsApp {
    public static void main(String[] args) {
        GraphicsEngine svg = new SvgRenderer();
        GraphicsEngine canvas = new CanvasRenderer();

        // Même histogramme, moteurs de rendu différents
        Chart barChartSvg = new BarChart(svg);
        barChartSvg.draw();

        System.out.println();

        Chart barChartCanvas = new BarChart(canvas);
        barChartCanvas.draw();
    }
}
```

---

## Cas 3 : Système de Fichiers Virtuels Multi-Fournisseurs (Cloud Virtual File System)

### 1. Situation / Contexte

Un logiciel de gestion documentaire (GED) permet aux utilisateurs d'organiser leurs fichiers selon des concepts haut niveau de leur métier (**DossiersPartagés**, **DossiersChiffrés**, **DossiersTemporaires**). L'application doit stocker physiquement ces fichiers sur différentes infrastructures selon la souscription de l'utilisateur : Disque Dur Local, Amazon S3, Google Cloud Storage ou un serveur FTP d'entreprise.

### 2. Le Problème

Mélanger le type de comportement du dossier (ex: chiffrement à la volée, suppression automatique après 24h) avec le type de stockage physique (ex: appels API S3 vs écriture disque sur Linux) créerait une hiérarchie intenable. Un `DossierChiffreS3` contiendrait à la fois le code de cryptographie et le code réseau AWS.

### 3. La Solution (sans code)

Le patron Bridge permet de séparer les deux dimensions :

1. **L'Abstraction (`Directory`) :** Représente le type de comportement du dossier (`EncryptedDirectory`, `TemporaryDirectory`). Elle contient la logique métier (chiffrer les données, gérer les droits d'accès) et conserve une référence vers `StorageProvider`.

2. **L'Implémentation (`StorageProvider`) :** Interface déclarant les primitives techniques de stockage (`writeBytes()`, `readBytes()`, `delete()`). Les classes concrètes (`LocalStorageProvider`, `S3StorageProvider`, `FtpStorageProvider`) gèrent l'interaction directe avec le support physique.

**Bénéfice :** Si l'entreprise ajoute un nouveau support de stockage (ex: Azure Blob Storage), tous les types de dossiers existent déjà et fonctionnent immédiatement avec ce nouveau support sans modifier leur code.