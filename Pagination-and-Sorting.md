# 📑 Pagination & Tri

Pour les requêtes de recherche, le SDK structure les réponses conformément aux standards de l'**API PI-SPI** ([voir documentation officielle](https://developer.pispi.bceao.int/api-business/introduction)).

### 🔄 L'objet PagedResponse
Chaque requête de recherche retourne un objet `PagedResponse<T>`. Les données utiles se trouvent dans `data`, tandis que les informations de navigation sont regroupées dans l'objet `meta`.

```java
PagedResponse<CompteRepresentation> response = piSpi.api().comptes().query().execute();

// 1. Accès à la liste des résultats
List<CompteRepresentation> comptes = response.getData();

// 2. Accès aux métadonnées de pagination
PagedResponse.Meta meta = response.getMeta();

System.out.println("Total d'éléments : " + meta.getTotal());
System.out.println("Page actuelle : " + meta.getPage()); // Retourne un String
System.out.println("Éléments par page : " + meta.getSize());

```

### 🛠️ Navigation et Limites

L'objet `Meta` fournit les clés nécessaires pour gérer le parcours de grands jeux de données :

* **`total`** : Nombre total d'éléments (optionnel, si calculé).
* **`page`** : Page actuelle (peut être un entier ou un token).
* **`size`** : Nombre d'éléments par page.
* **`limit`** : Le nombre maximum d'éléments demandés par page.
* **`next`** : Token ou numéro de la page suivante (optionnel)
* **`prev`** : Token ou numéro de la page précédente (optionnel)

### 📏 Exemple de requête paramétrée

Vous pouvez définir vos critères de pagination directement dans la chaîne d'appel :

```java
PagedResponse<CompteRepresentation> response = piSpi.api()
    .comptes()
    .query()
    .page("0")    // Index de la page (String)
    .size(20)     // Nombre d'éléments par page
    .execute();

```

### 🔃 Le Tri (Sorting)

Vous pouvez ordonner vos résultats avant de les récupérer en utilisant les méthodes de tri :

#### 1. Méthodes expressives (Recommandé)
Pour un tri simple et lisible, utilisez les méthodes dédiées :

```java
// Tri Ascendant sur le statut
piSpi.api().comptes().query()
    .filter(f -> f.sortAsc("statut"))
    .execute();

// Tri Descendant sur le statut
piSpi.api().comptes().query()
    .filter(f -> f.sortDesc("statut"))
    .execute();
```

#### 2. Méthodes dynamiques (Booléennes)
Utile si l'ordre de tri est stocké dans une variable (ex: true pour Asc, false pour Desc) :
```java
boolean isAscending = true;

piSpi.api().comptes().query()
    .filter(f -> f.sort("statut", isAscending))
    .execute();
```

---

# 🔍 Filtrage Avancé

Le SDK propose un `FilterBuilder` fluide qui traduit vos instructions Java en requêtes d'URL complexes suivant le format attendu par l'API : `champ[opérateur]=valeur`.

### 🛠️ Utilisation du FilterBuilder

Le filtrage s'active via la méthode `.filter()` dans la chaîne d'appel.

#### Option A : Approche Fluent (Recommandée)
Idéale pour les requêtes dont les critères sont connus à l'avance. Elle offre une meilleure lisibilité et l'auto-complétion.

```java
PagedResponse<CompteRepresentation> resultats = piSpi.api()
    .comptes()
    .query()
    .filter(f -> f
        .contains("numero", "CIC2344") // numero[contains]=CIC2344
        .eq("type", "CACC")             // type[eq]=CACC
        .gt("solde", 100000)            // solde[gt]=100000
    )
    .execute();

```

#### Option B : Approche par Map (Dynamique)
Idéale lorsque vos filtres proviennent dynamiquement d'une autre couche de l'application.

```java
Map<String, String> filtresDynamiques = new HashMap<>();
filtresDynamiques.put("numero[contains]", "CIC2344");
filtresDynamiques.put("type[eq]", "CACC");

PagedResponse<CompteRepresentation> resultats = piSpi.api()
        .comptes()
        .query()
        .filters(filtresDynamiques) // Passage direct de la Map
        .execute();
```

### 📋 Opérateurs supportés

Voici la correspondance entre les méthodes du SDK et les opérateurs générés dans l'URL :

| Méthode Java | Opérateur URL | Usage |
| --- | --- | --- |
| `.eq(key, val)` | `[eq]` | Égalité exacte |
| `.neq(key, val)` | `[neq]` | Différent de |
| `.contains(key, val)` | `[contains]` | Recherche partielle |
| `.gt(key, val)` | `[gt]` | Supérieur à |
| `.gte(key, val)` | `[gte]` | Supérieur ou égal |
| `.lt(key, val)` | `[lt]` | Inférieur à |
| `.lte(key, val)` | `[lte]` | Inférieur ou égal |
| `.in(key, List)` | `[in]` | Présent dans la liste |

### 🔗 Combinaison de critères

Tous les filtres ajoutés au sein d'un même `.filter()` sont cumulatifs (logique **ET**).

```java
// Recherche : Comptes (Type = SAVINGS) ET (Solde > 500 000)
piSpi.api().comptes().query()
    .filter(f -> f
        .eq("type", "SAVINGS")
        .gt("solde", 500000)
    )
    .sortDesc("solde")
    .execute();

```

> ⚠️ **Note technique** : Le SDK s'occupe automatiquement de l'URL-Encoding des caractères spéciaux comme les crochets `[` et `]`.