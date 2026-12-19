# Cas d'Utilisation Réels : Iterator (Itérateur)

Voici 3 scénarios d'architecture logicielle couramment rencontrés en entreprise (et dans les sujets d'examen) illustrant l'application concrète du patron **Iterator** avec la séparation stricte des rôles (`Iterator`, `ConcreteIterator`, `IterableCollection`, `ConcreteCollection`).

---

## Cas 1 : Parcours d'une Arborescence de Fichiers (DFS vs BFS)

### Contexte Métier
Dans un explorateur de fichiers ou un outil de sauvegarde système, les dossiers et fichiers sont organisés sous forme d'un **arbre hiérarchique** (chaque dossier contient une liste d'enfants). Selon le besoin métier, l'application doit parcourir cette arborescence de deux manières différentes :
* **Parcours en profondeur (*Depth-First Search* - DFS) :** Pour calculer la taille totale d'un dossier ou supprimer récursivement son contenu.
* **Parcours en largeur (*Breadth-First Search* - BFS) :** Pour afficher les fichiers niveau par niveau dans une interface graphique ou rechercher un fichier proche de la racine.

### Pourquoi Iterator ?
Plutôt que d'encombrer la classe `Folder` avec des piles (`Stack`) et des files (`Queue`) de parcours, chaque algorithme de traversée est encapsulé dans son propre `ConcreteIterator`. Le client manipule uniquement l'interface `FileSystemIterator`.

### Implémentation Java

```java
import java.util.*;

// ===================================================
// OBJET MÉTIER (Nœud de l'arborescence)
// ===================================================
// Représente un fichier ou un dossier contenant d'autres éléments.
class FileNode {
    private final String name;
    private final boolean isDirectory;
    private final List<FileNode> children = new ArrayList<>();

    public FileNode(String name, boolean isDirectory) {
        this.name = name;
        this.isDirectory = isDirectory;
    }

    public void addChild(FileNode child) {
        if (isDirectory) {
            children.add(child);
        }
    }

    public String getName() { return name; }
    public List<FileNode> getChildren() { return children; }
}

// ===================================================
// 1. INTERFACE ITERATOR (Contrat de parcours)
// ===================================================
// Masque la structure arborescente (arbre N-aire) derrière deux méthodes simples.
interface FileSystemIterator {
    boolean hasNext();
    FileNode getNext();
}

// ===================================================
// 2. INTERFACE ITERABLE COLLECTION
// ===================================================
// Permet d'obtenir différents itérateurs sur la même arborescence.
interface FileTreeCollection {
    FileSystemIterator createDepthFirstIterator();
    FileSystemIterator createBreadthFirstIterator();
}

// ===================================================
// 3. CONCRETE ITERATOR A : Parcours en Profondeur (DFS)
// ===================================================
// Utilise une pile (Stack) pour descendre au plus profond de chaque branche.
class DepthFirstFileIterator implements FileSystemIterator {
    private final Deque<FileNode> stack = new ArrayDeque<>();

    public DepthFirstFileIterator(FileNode root) {
        if (root != null) {
            stack.push(root);
        }
    }

    @Override
    public boolean hasNext() {
        return !stack.isEmpty();
    }

    @Override
    public FileNode getNext() {
        if (!hasNext()) return null;
        FileNode current = stack.pop();
        // Empile les enfants en ordre inverse pour visiter le premier enfant en premier
        List<FileNode> children = current.getChildren();
        for (int i = children.size() - 1; i >= 0; i--) {
            stack.push(children.get(i));
        }
        return current;
    }
}

// ===================================================
// 4. CONCRETE ITERATOR B : Parcours en Largeur (BFS)
// ===================================================
// Utilise une file (Queue) pour explorer l'arbre niveau par niveau.
class BreadthFirstFileIterator implements FileSystemIterator {
    private final Queue<FileNode> queue = new LinkedList<>();

    public BreadthFirstFileIterator(FileNode root) {
        if (root != null) {
            queue.offer(root);
        }
    }

    @Override
    public boolean hasNext() {
        return !queue.isEmpty();
    }

    @Override
    public FileNode getNext() {
        if (!hasNext()) return null;
        FileNode current = queue.poll();
        // Ajoute tous les enfants à la fin de la file
        queue.addAll(current.getChildren());
        return current;
    }
}

// ===================================================
// 5. CONCRETE COLLECTION (Conteneur de la racine)
// ===================================================
class FileDirectoryTree implements FileTreeCollection {
    private final FileNode root;

    public FileDirectoryTree(FileNode root) {
        this.root = root;
    }

    @Override
    public FileSystemIterator createDepthFirstIterator() {
        return new DepthFirstFileIterator(root);
    }

    @Override
    public FileSystemIterator createBreadthFirstIterator() {
        return new BreadthFirstFileIterator(root);
    }
}

// ===================================================
// 6. CLIENT
// ===================================================
public class FileExplorerApp {
    public static void printTree(FileSystemIterator iterator) {
        while (iterator.hasNext()) {
            System.out.print(iterator.getNext().getName() + " -> ");
        }
        System.out.println("FIN");
    }

    public static void main(String[] args) {
        FileNode root = new FileNode("Projet_INSAT", true);
        FileNode src = new FileNode("src", true);
        FileNode docs = new FileNode("docs", true);
        src.addChild(new FileNode("Main.java", false));
        src.addChild(new FileNode("Handler.java", false));
        docs.addChild(new FileNode("UML.pdf", false));
        root.addChild(src);
        root.addChild(docs);

        FileTreeCollection tree = new FileDirectoryTree(root);

        System.out.println("Parcours en Profondeur (DFS) :");
        printTree(tree.createDepthFirstIterator());

        System.out.println("\nParcours en Largeur (BFS) :");
        printTree(tree.createBreadthFirstIterator());
    }
}
```

---

## Cas 2 : Pagination Transparente d'une API REST / Base de Données (Lazy Loading)

### Contexte Métier
Lorsqu'une application récupère des millions de commandes depuis une API REST externe ou une base de données distante, il est impossible de charger toutes les lignes en mémoire d'un seul coup (`OutOfMemoryError`). L'API renvoie les données **page par page** (ex : 100 enregistrements par requête réseau).

### Pourquoi Iterator ?
Le code client veut simplement écrire une boucle `while (iterator.hasNext())` pour traiter tous les enregistrements un par un. L'itérateur (`PaginatedApiIterator`) gère en coulisses un tampon (*buffer*) local et déclenche automatiquement l'appel HTTP vers la page suivante uniquement lorsque le tampon courant est épuisé.

### Implémentation Java

```java
import java.util.*;

// ===================================================
// OBJET MÉTIER (Un enregistrement retourné par l'API)
// ===================================================
class CustomerRecord {
    private final int id;
    private final String name;

    public CustomerRecord(int id, String name) {
        this.id = id;
        this.name = name;
    }

    @Override
    public String toString() {
        return "Client #" + id + " (" + name + ")";
    }
}

// ===================================================
// 1. INTERFACE ITERATOR
// ===================================================
interface CustomerIterator {
    boolean hasNext();
    CustomerRecord getNext();
}

// ===================================================
// 2. INTERFACE ITERABLE COLLECTION
// ===================================================
interface RemoteCustomerRepository {
    CustomerIterator createIterator();
}

// ===================================================
// 3. CONCRETE COLLECTION (Simule une API REST paginée)
// ===================================================
// Expose uniquement la récupération par page, cachant la complexité réseau.
class RestCustomerApi implements RemoteCustomerRepository {
    private final List<CustomerRecord> remoteDatabase;
    private final int pageSize;

    public RestCustomerApi(List<CustomerRecord> remoteDatabase, int pageSize) {
        this.remoteDatabase = remoteDatabase;
        this.pageSize = pageSize;
    }

    // Simule un appel HTTP GET /customers?page=X
    public List<CustomerRecord> fetchPage(int pageNumber) {
        int start = pageNumber * pageSize;
        if (start >= remoteDatabase.size()) {
            return Collections.emptyList();
        }
        int end = Math.min(start + pageSize, remoteDatabase.size());
        System.out.println("  [HTTP GET] Chargement de la page " + pageNumber + " depuis le serveur...");
        return remoteDatabase.subList(start, end);
    }

    @Override
    public CustomerIterator createIterator() {
        return new PaginatedApiIterator(this);
    }
}

// ===================================================
// 4. CONCRETE ITERATOR (Gère le buffer et la pagination)
// ===================================================
class PaginatedApiIterator implements CustomerIterator {
    private final RestCustomerApi api;
    private int currentPage = 0;
    private int indexInPage = 0;
    private List<CustomerRecord> currentBuffer = new ArrayList<>();
    private boolean initialized = false;

    public PaginatedApiIterator(RestCustomerApi api) {
        this.api = api;
    }

    // Charge la page suivante dès que le tampon local est vide
    private void ensureBufferLoaded() {
        if (!initialized || indexInPage >= currentBuffer.size()) {
            currentBuffer = api.fetchPage(currentPage);
            currentPage++;
            indexInPage = 0;
            initialized = true;
        }
    }

    @Override
    public boolean hasNext() {
        ensureBufferLoaded();
        return !currentBuffer.isEmpty();
    }

    @Override
    public CustomerRecord getNext() {
        if (!hasNext()) return null;
        return currentBuffer.get(indexInPage++);
    }
}

// ===================================================
// 5. CLIENT (Ignore totalement la pagination réseau)
// ===================================================
public class DataExportBatch {
    public static void main(String[] args) {
        List<CustomerRecord> fakeDb = List.of(
            new CustomerRecord(1, "Amine"),
            new CustomerRecord(2, "Sarra"),
            new CustomerRecord(3, "Youssef"),
            new CustomerRecord(4, "Meriem"),
            new CustomerRecord(5, "Kais")
        );

        // API configurée avec des pages de 2 éléments maximum
        RemoteCustomerRepository api = new RestCustomerApi(fakeDb, 2);
        CustomerIterator iterator = api.createIterator();

        // Le client parcourt les 5 éléments de manière fluide et transparente
        while (iterator.hasNext()) {
            System.out.println("Export : " + iterator.getNext());
        }
    }
}
```

---

## Cas 3 : Playlist Musicale avec Modes de Lecture (Séquentiel, Aléatoire, Favoris)

### Contexte Métier
Dans une application de streaming audio (type Spotify), une playlist stocke une liste ordonnée de morceaux (`Song`). L'utilisateur peut basculer dynamiquement entre plusieurs modes de lecture sans jamais modifier l'ordre original des morceaux dans sa playlist :
* **Mode Standard :** Lecture dans l'ordre d'ajout.
* **Mode Aléatoire (*Shuffle*) :** Lecture dans un ordre mélangé sans répétition.
* **Mode Favoris uniquement :** Ne lit que les morceaux marqués comme favoris (`isFavorite == true`).

### Pourquoi Iterator ?
Si l'on modifiait directement la liste interne de la playlist pour la mélanger, l'ordre original serait perdu. En créant un `ConcreteIterator` distinct pour chaque mode de lecture, la collection reste intacte et plusieurs lecteurs peuvent même lire la même playlist selon des modes différents.

### Implémentation Java

```java
import java.util.*;

// ===================================================
// OBJET MÉTIER (Un morceau de musique)
// ===================================================
class Song {
    private final String title;
    private final String artist;
    private final boolean favorite;

    public Song(String title, String artist, boolean favorite) {
        this.title = title;
        this.artist = artist;
        this.favorite = favorite;
    }

    public boolean isFavorite() { return favorite; }

    @Override
    public String toString() {
        return "\"" + title + "\" - " + artist + (favorite ? " [★]" : "");
    }
}

// ===================================================
// 1. INTERFACE ITERATOR
// ===================================================
interface SongIterator {
    boolean hasNext();
    Song getNext();
}

// ===================================================
// 2. INTERFACE ITERABLE COLLECTION
// ===================================================
interface PlaylistCollection {
    void addSong(Song song);
    SongIterator createSequentialIterator();
    SongIterator createShuffleIterator();
    SongIterator createFavoritesIterator();
}

// ===================================================
// 3. CONCRETE ITERATORS (3 stratégies de lecture)
// ===================================================
// 3a. Lecture séquentielle classique
class SequentialSongIterator implements SongIterator {
    private final List<Song> songs;
    private int position = 0;

    public SequentialSongIterator(List<Song> songs) {
        this.songs = songs;
    }

    @Override
    public boolean hasNext() {
        return position < songs.size();
    }

    @Override
    public Song getNext() {
        return hasNext() ? songs.get(position++) : null;
    }
}

// 3b. Lecture aléatoire (mélange une copie interne sans toucher à la playlist)
class ShuffleSongIterator implements SongIterator {
    private final List<Song> shuffledSongs;
    private int position = 0;

    public ShuffleSongIterator(List<Song> originalSongs) {
        this.shuffledSongs = new ArrayList<>(originalSongs);
        Collections.shuffle(this.shuffledSongs);
    }

    @Override
    public boolean hasNext() {
        return position < shuffledSongs.size();
    }

    @Override
    public Song getNext() {
        return hasNext() ? shuffledSongs.get(position++) : null;
    }
}

// 3c. Lecture filtrée (uniquement les morceaux favoris)
class FavoritesSongIterator implements SongIterator {
    private final List<Song> songs;
    private int position = 0;

    public FavoritesSongIterator(List<Song> songs) {
        this.songs = songs;
    }

    @Override
    public boolean hasNext() {
        // Avance le curseur jusqu'au prochain morceau favori
        while (position < songs.size()) {
            if (songs.get(position).isFavorite()) {
                return true;
            }
            position++;
        }
        return false;
    }

    @Override
    public Song getNext() {
        return hasNext() ? songs.get(position++) : null;
    }
}

// ===================================================
// 4. CONCRETE COLLECTION (La Playlist)
// ===================================================
class MusicPlaylist implements PlaylistCollection {
    private final List<Song> songs = new ArrayList<>();

    @Override
    public void addSong(Song song) {
        songs.add(song);
    }

    @Override
    public SongIterator createSequentialIterator() {
        return new SequentialSongIterator(songs);
    }

    @Override
    public SongIterator createShuffleIterator() {
        return new ShuffleSongIterator(songs);
    }

    @Override
    public SongIterator createFavoritesIterator() {
        return new FavoritesSongIterator(songs);
    }
}

// ===================================================
// 5. CLIENT (Le lecteur audio)
// ===================================================
public class MusicPlayerApp {
    public static void playAll(SongIterator iterator) {
        while (iterator.hasNext()) {
            System.out.println("  Lecture : " + iterator.getNext());
        }
    }

    public static void main(String[] args) {
        PlaylistCollection playlist = new MusicPlaylist();
        playlist.addSong(new Song("Bohemian Rhapsody", "Queen", true));
        playlist.addSong(new Song("Shape of You", "Ed Sheeran", false));
        playlist.addSong(new Song("Imagine", "John Lennon", true));

        System.out.println("--- Mode Séquentiel ---");
        playAll(playlist.createSequentialIterator());

        System.out.println("\n--- Mode Favoris uniquement ---");
        playAll(playlist.createFavoritesIterator());

        System.out.println("\n--- Mode Aléatoire (Shuffle) ---");
        playAll(playlist.createShuffleIterator());
    }
}
```
