# Cas d'utilisation réels du Design Pattern : Flyweight

Ce document présente 3 cas d'utilisation réels du patron **Flyweight** (ou *Poids Plume*) dans le développement d'applications à forte contrainte mémoire.

## Cas 1 : Moteur de Particules dans les Jeux Vidéo (Particle Engine)

### 1. Situation / Contexte

Dans un jeu vidéo d'action 2D ou 3D (ex: pluie, fumée, tirs de projectiles dans un *Bullet Hell*), le moteur de jeu doit afficher simultanément 50 000 à 100 000 particules à l'écran tout en maintenant un taux de rafraîchissement fluide à 60 FPS.

### 2. Le Problème

Si chaque particule individuelle est instanciée sous forme d'un objet lourd contenant :
* Sa sprite/texture HD.
* Ses vecteurs de comportement d'accélération.
* Sa couleur de base et son mode de rendu.

Instancier 100 000 objets complets par seconde sature la mémoire RAM et surcharge le garbage collector, provoquant des saccades de jeu (*stuttering*).

### 3. La Solution

Découpler les propriétés graphiques partagées (l'état intrinsèque) des variables individuelles de chaque particule (l'état extrinsèque).

* **`ParticleType` (Flyweight) :** Stocke la texture HD, la couleur et le sprite. Un seul objet existe par type de particule (ex: Particule de Feu, Particule de Pluie).
* **`Particle` (Contexte) :** Ne stocke que les coordonnées `(x, y)`, le vecteur de vitesse `(vx, vy)` et la durée de vie restante.

### 4. Code d'illustration (Java)

```java
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

// 1. Flyweight (État intrinsèque partagé)
class ParticleType {
    private String name;
    private String color;
    private String spriteTexture; // Donnée graphique lourde

    public ParticleType(String name, String color, String spriteTexture) {
        this.name = name;
        this.color = color;
        this.spriteTexture = spriteTexture;
    }

    public void render(double x, double y, double speed) {
        System.out.println("Rendu particule [" + name + " | " + color + "] à (" + x + ", " + y + ") Vitesse: " + speed);
    }
}

// 2. Flyweight Factory (Gestionnaire du cache de types)
class ParticleFactory {
    private static final Map<String, ParticleType> particleTypes = new HashMap<>();

    public static ParticleType getParticleType(String name, String color, String texture) {
        String key = name + "_" + color;
        ParticleType type = particleTypes.get(key);
        if (type == null) {
            type = new ParticleType(name, color, texture);
            particleTypes.put(key, type);
            System.out.println("-> [CACHE] Création d'un nouveau type de particule partagé : " + name);
        }
        return type;
    }
}

// 3. Contexte Léger (État extrinsèque individuel)
class Particle {
    private double x, y;
    private double speed;
    private ParticleType type; // Référence vers le Flyweight

    public Particle(double x, double y, double speed, ParticleType type) {
        this.x = x;
        this.y = y;
        this.speed = speed;
        this.type = type;
    }

    public void draw() {
        type.render(x, y, speed);
    }
}

// 4. Code Client / Moteur de Jeu
public class GameParticleEngine {
    public static void main(String[] args) {
        List<Particle> particles = new ArrayList<>();

        // Génération de 1000 particules de pluie
        for (int i = 0; i < 1000; i++) {
            ParticleType rainType = ParticleFactory.getParticleType("GouttePluie", "Bleu", "rain_drop.png");
            particles.add(new Particle(Math.random() * 1080, Math.random() * 1920, 12.5, rainType));
        }

        // Génération de 1000 particules d'étincelles
        for (int i = 0; i < 1000; i++) {
            ParticleType sparkType = ParticleFactory.getParticleType("Etincelle", "Jaune", "spark.png");
            particles.add(new Particle(Math.random() * 1080, Math.random() * 1920, 5.0, sparkType));
        }

        System.out.println("\nNombre total de particules instanciées : " + particles.size());
        System.out.println("Affichage d'un échantillon :");
        particles.get(0).draw();
        particles.get(1001).draw();
    }
}
```

---

## Cas 2 : Traitement de Texte et Rendu de Glyphes (Rich Text Editor)

### 1. Situation / Contexte

Un éditeur de texte enrichi (comme Microsoft Word, LibreOffice ou Google Docs) gère des documents volumineux pouvant contenir des millions de caractères répartis sur des centaines de pages.

### 2. Le Problème

Chaque caractère affiché à l'écran possède un ensemble de métadonnées de style : nom de la police (*Font Family*), taille en points, graisse (*Bold*), italique (*Italic*), couleur, espacement des lignes et métriques vectorielles de la typographie.

Si l'éditeur crée un objet Java complet pour chaque caractère saisie par l'utilisateur, un livre de 1 million de caractères consommerait plusieurs gigaoctets de mémoire vive uniquement pour stocker ces propriétés redondantes.

### 3. La Solution

Utiliser le patron Flyweight pour regrouper la mise en forme dans un objet `CharacterStyle` partagé.

* **`CharacterStyle` (Flyweight) :** Contient la police, la taille, la couleur et le style (ex: `Arial-12-Noir-Normal`).
* **`FormattedCharacter` (Contexte) :** Ne contient que le code du caractère (ex: `'a'`) et sa position relative dans la page, en pointant vers l'objet `CharacterStyle` correspondant.

### 4. Code d'illustration (Java)

```java
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

// 1. Flyweight : Style typographique partagé
class CharacterStyle {
    private String fontFamily;
    private int fontSize;
    private String color;
    private boolean isBold;

    public CharacterStyle(String fontFamily, int fontSize, String color, boolean isBold) {
        this.fontFamily = fontFamily;
        this.fontSize = fontSize;
        this.color = color;
        this.isBold = isBold;
    }

    public void renderCharacter(char symbol, int positionX, int positionY) {
        System.out.println("Affichage '" + symbol + "' à (" + positionX + "," + positionY + ") " +
                "Style [" + fontFamily + ", " + fontSize + "pt, " + color + ", Bold=" + isBold + "]");
    }
}

// 2. Factory de Styles
class StyleFactory {
    private static final Map<String, CharacterStyle> styles = new HashMap<>();

    public static CharacterStyle getStyle(String font, int size, String color, boolean isBold) {
        String key = font + "_" + size + "_" + color + "_" + isBold;
        CharacterStyle style = styles.get(key);
        if (style == null) {
            style = new CharacterStyle(font, size, color, isBold);
            styles.put(key, style);
            System.out.println("[Fabrique] Nouveau style créé et mis en cache : " + key);
        }
        return style;
    }
}

// 3. Contexte : Caractère individuel dans le document
class FormattedCharacter {
    private char symbol;
    private int posX;
    private int posY;
    private CharacterStyle style; // Référence Flyweight

    public FormattedCharacter(char symbol, int posX, int posY, CharacterStyle style) {
        this.symbol = symbol;
        this.posX = posX;
        this.posY = posY;
        this.style = style;
    }

    public void draw() {
        style.renderCharacter(symbol, posX, posY);
    }
}

// 4. Code Client
public class DocumentEditor {
    public static void main(String[] args) {
        List<FormattedCharacter> document = new ArrayList<>();

        // Définition de deux styles réutilisés
        CharacterStyle titleStyle = StyleFactory.getStyle("Times New Roman", 24, "Noir", true);
        CharacterStyle bodyStyle = StyleFactory.getStyle("Arial", 11, "Gris", false);

        // Titre : "Titre"
        document.add(new FormattedCharacter('T', 0, 0, titleStyle));
        document.add(new FormattedCharacter('i', 10, 0, titleStyle));
        document.add(new FormattedCharacter('t', 20, 0, titleStyle));
        document.add(new FormattedCharacter('r', 30, 0, titleStyle));
        document.add(new FormattedCharacter('e', 40, 0, titleStyle));

        // Corps du texte
        document.add(new FormattedCharacter('C', 0, 30, bodyStyle));
        document.add(new FormattedCharacter('o', 8, 30, bodyStyle));
        document.add(new FormattedCharacter('d', 16, 30, bodyStyle));
        document.add(new FormattedCharacter('e', 24, 30, bodyStyle));

        System.out.println("\nRendu du document :");
        for (FormattedCharacter character : document) {
            character.draw();
        }
    }
}
```

---

## Cas 3 : Marqueurs Géographiques sur Carte Interactive (Google Maps / OpenStreetMap)

### 1. Situation / Contexte

Une application de cartographie en ligne ou d'immobilier doit afficher simultanément plus de 200 000 points d'intérêt (restaurants, stations-service, hôtels, logements) sur la carte d'une grande métropole.

### 2. Le Problème

Chaque marqueur affiché sur la carte possède une icône vectorielle complexe, une catégorie, une couleur de pin et une structure d'infobulle personnalisée. Si l'application web ou mobile charge et conserve en mémoire un objet complet avec toutes les textures et structures graphiques pour chacun des 200 000 marqueurs, la consommation mémoire fait planter le navigateur ou l'application mobile.

### 3. La Solution (sans code)

On sépare les marqueurs en deux entités distinctes :

1. **`MarkerType` (Flyweight) :** Représente la catégorie du point d'intérêt (ex: "Restaurant", "Hôpital", "Station-Service"). Il contient le visuel vectoriel de l'icône, la couleur de la punaisse et le modèle d'affichage de l'infobulle. Il n'existe que quelques dizaines d'instances de `MarkerType` en mémoire.
2. **`MapMarker` (Contexte) :** Un objet minimaliste ne contenant que l'identifiant unique, les coordonnées GPS (`latitude`, `longitude`), le nom du lieu et une référence vers son `MarkerType`.

**Bénéfice :** Au lieu de stocker 200 000 images vectorielles et structures graphiques en mémoire RAM, l'application ne stocke que des paires de coordonnées numériques très légères qui pointent vers la poignée de types de marqueurs préchargés.
