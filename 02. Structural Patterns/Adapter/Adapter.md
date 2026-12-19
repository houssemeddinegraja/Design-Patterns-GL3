# Adapter / Adaptateur / Wrapper

Le patron de conception Adapter (ou Adaptateur / Wrapper) est un patron structurel qui permet à des objets ayant des interfaces incompatibles de collaborer ensemble.

---

## 1. L'Intention

Convertir l'interface d'une classe en une autre interface attendue par le client, afin de faire fonctionner ensemble des classes qui ne l'auraient pas pu à cause d'incompatibilités.

---

## 2. Le Problème

Imaginez que vous développiez une application d'analyse boursière qui télécharge des données financières au format XML pour afficher de superbes graphiques.
Vous souhaitez ajouter une nouvelle fonctionnalité basée sur une bibliothèque tierce très puissante d'analyse de données. Le souci : cette bibliothèque ne fonctionne qu'avec le format JSON.

* **Le dilemme :**
   1. Vous ne pouvez pas modifier le code de la bibliothèque tierce (soit parce qu'il est verrouillé, soit parce qu'il appartient à un tiers).
   2. Réécrire votre application existante pour tout passer en JSON risquerait de casser l'ensemble de votre système.

---

## 3. La Solution

Le patron Adapter crée une classe intermédiaire (l'Adaptateur) qui enveloppe (wrap) l'un des objets pour masquer la complexité de la conversion.

1. L'adaptateur implémente une interface que le code client comprend.
2. Le client appelle une méthode sur l'adaptateur en utilisant son format habituel (ex: XML).
3. L'adaptateur traduit ensuite cette demande dans le format requis par le service tiers (ex: convertit XML en JSON).
4. L'adaptateur transmet la requête convertie à l'objet tiers et renvoie le résultat au client.

---

## 4. La Structure (les rôles)

| Participant | Dans notre exemple | Rôle |
|---|---|---|
| **Client** | `Dashboard` | Le code qui contient la logique métier et qui veut utiliser un service |
| **Interface Client (Target)** | `XmlAnalyzer` | Le protocole ou contrat que le client sait manipuler |
| **Service (Adaptee)** | `JsonAnalyticsLibrary` | La classe existante ou la bibliothèque tierce à réutiliser, dont l'interface est incompatible avec le client |
| **Adapter (Adaptateur)** | `JsonLibraryAdapter` | La classe qui implémente l'Interface Client et contient une référence vers le Service. Elle fait la traduction des appels entre le client et le service |

(Note : Il existe deux variantes : l'adaptateur d'objets, qui utilise la composition (recommandé), et l'adaptateur de classes, qui utilise l'héritage multiple quand le langage le permet).

```
Dashboard  --appelle-->  XmlAnalyzer  <--implémente--  JsonLibraryAdapter  --contient/appelle-->  JsonAnalyticsLibrary
 (Client)                 (Target)                        (Adapter)                                   (Adaptee)
```

---

## 5. Code complet (Java, dans l'ordre)

L'exemple reprend ton scénario : le client travaille en XML, la bibliothèque tierce n'accepte que du JSON.

```java
import java.io.StringReader;
import java.util.regex.Matcher;
import java.util.regex.Pattern;
import javax.xml.parsers.DocumentBuilderFactory;
import org.w3c.dom.Document;
import org.w3c.dom.Element;
import org.w3c.dom.NodeList;
import org.xml.sax.InputSource;
// ============================================================
// ÉTAPE 1 : L'INTERFACE CLIENT (Target)
// Le contrat que NOTRE application comprend : on lui donne du XML.
// Le client ne connaîtra que ce type.
// ============================================================
interface XmlAnalyzer {
    String analyze(String xml);
}
// ============================================================
// ÉTAPE 2 : LE SERVICE (Adaptee) = la bibliothèque tierce
// On SUPPOSE qu'on ne peut pas la modifier. Elle n'accepte que du JSON,
// donc son interface est incompatible avec XmlAnalyzer.
// (Ici, c'est une version simplifiée qui simule la bibliothèque.)
// ============================================================
class JsonAnalyticsLibrary {
    String analyzeJson(String json) {
        // Calcul fictif : le prix moyen de toutes les actions du JSON reçu.
        Matcher m = Pattern.compile("\"price\":([0-9.]+)").matcher(json);
        double sum = 0;
        int count = 0;
        while (m.find()) {
            sum += Double.parseDouble(m.group(1));
            count++;
        }
        return "{\"count\":" + count + ",\"averagePrice\":" + (count == 0 ? 0 : sum / count) + "}";
    }
}
// ============================================================
// ÉTAPE 3 : L'ADAPTATEUR (Adapter)
// - il IMPLÉMENTE l'interface du client (XmlAnalyzer)
// - il CONTIENT une référence vers le service (composition)
// - il TRADUIT : XML en entrée -> JSON pour le service
// ============================================================
class JsonLibraryAdapter implements XmlAnalyzer {

    // Le service enveloppé. On le reçoit de l'extérieur.
    private final JsonAnalyticsLibrary library;
    JsonLibraryAdapter(JsonAnalyticsLibrary library) {
        this.library = library;
    }
    // Méthode attendue par le client : elle prend du XML.
    @Override
    public String analyze(String xml) {
        String json = xmlToJson(xml);                                  // 1. traduire la demande
        System.out.println("[Adaptateur] JSON envoyé : " + json);       // (affichage pour la démonstration)
        return library.analyzeJson(json);                              // 2. transmettre et renvoyer le résultat
    }
    // Toute la logique de conversion est isolée ici, à un seul endroit.
    private String xmlToJson(String xml) {
        try {
            Document doc = DocumentBuilderFactory.newInstance().newDocumentBuilder()
                    .parse(new InputSource(new StringReader(xml)));
            NodeList stocks = doc.getElementsByTagName("stock");

            StringBuilder json = new StringBuilder("[");
            for (int i = 0; i < stocks.getLength(); i++) {
                Element s = (Element) stocks.item(i);
                if (i > 0) {
                    json.append(",");
                }
                json.append("{\"symbol\":\"").append(s.getAttribute("symbol"))
                    .append("\",\"price\":").append(s.getAttribute("price")).append("}");
            }
            return json.append("]").toString();
        } catch (Exception e) {
            throw new IllegalArgumentException("XML invalide", e);
        }
    }
}
// ============================================================
// ÉTAPE 4 : LE CLIENT
// Il dépend uniquement de l'interface XmlAnalyzer. Il ignore s'il
// parle à un adaptateur, à une bibliothèque JSON ou à autre chose.
// ============================================================
class Dashboard {
    private final XmlAnalyzer analyzer;
    Dashboard(XmlAnalyzer analyzer) {
        this.analyzer = analyzer;
    }
    void show(String xml) {
        System.out.println("Dashboard -> XML reçu : " + xml);
        String result = analyzer.analyze(xml);
        System.out.println("Dashboard -> résultat : " + result);
    }
}
// ============================================================
// ÉTAPE 5 : L'ASSEMBLAGE
// On enveloppe la bibliothèque dans l'adaptateur, puis on donne l'adaptateur au client.
// ============================================================
public class Main {
    public static void main(String[] args) {
        String xml = "<stocks>"
                + "<stock symbol=\"AAA\" price=\"10.0\"/>"
                + "<stock symbol=\"BBB\" price=\"20.0\"/>"
                + "<stock symbol=\"CCC\" price=\"30.0\"/>"
                + "</stocks>";
        XmlAnalyzer analyzer = new JsonLibraryAdapter(new JsonAnalyticsLibrary());
        new Dashboard(analyzer).show(xml);
    }
}
```

**Affichage obtenu :**

```
Dashboard -> XML reçu : <stocks><stock symbol="AAA" price="10.0"/><stock symbol="BBB" price="20.0"/><stock symbol="CCC" price="30.0"/></stocks>
[Adaptateur] JSON envoyé : [{"symbol":"AAA","price":10.0},{"symbol":"BBB","price":20.0},{"symbol":"CCC","price":30.0}]
Dashboard -> résultat : {"count":3,"averagePrice":20.0}
```

### Suivre l'exécution

1. `Dashboard.show(xml)` appelle `analyzer.analyze(xml)`. Pour `Dashboard`, `analyzer` est juste un `XmlAnalyzer`.
2. C'est en réalité un `JsonLibraryAdapter` qui répond. Il convertit le XML en JSON avec `xmlToJson()`.
3. L'adaptateur appelle `library.analyzeJson(json)`, la seule méthode que la bibliothèque comprend.
4. Le résultat remonte jusqu'au `Dashboard`, qui n'a jamais vu de JSON.


## 6. Applicabilité

1. **Tu veux utiliser une classe existante, mais son interface n'est pas compatible avec le reste de ton code.** C'est le cas XML / JSON : tu ne peux pas modifier la bibliothèque, et tu ne veux pas réécrire ton application.
2. **Tu veux réutiliser plusieurs classes existantes qui manquent d'une fonctionnalité commune, que tu ne peux pas ajouter à leur classe parente.** Tu enveloppes chacune dans un adaptateur qui apporte ce qui manque.

**Quand ne pas l'utiliser :**
- Si tu contrôles le code du service, il est parfois plus simple de le modifier directement que d'ajouter un adaptateur.
- Si la conversion n'est utilisée qu'à un seul endroit et ne changera pas, une simple fonction utilitaire suffit (critique n°3, le marteau).

---

## 7. Résumé des Avantages et Inconvénients

**Avantages**

* **Principe de responsabilité unique (SRP) :** La logique de conversion de données ou d'interface est entièrement isolée dans l'adaptateur.
* **Principe Ouvert/Fermé (OCP) :** Vous pouvez introduire de nouveaux adaptateurs sans modifier le code client existant ni les services tiers.
* **Réutilisation de code :** Permet de réutiliser des classes existantes sans altérer leur code d'origine.

**Inconvénients**

* **Augmentation de la complexité :** Introduit de nouvelles interfaces et de nouvelles classes dans le projet. Si vous avez le contrôle sur le service tiers, il est parfois plus simple de modifier directement son code plutôt que d'ajouter un adaptateur.
