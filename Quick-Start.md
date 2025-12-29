# 🚀 Quick Start

Le SDK PI-SPI utilise un **Builder fluide** inspiré des standards industriels pour simplifier la configuration de votre client, qu'il s'agisse d'un accès par API Key ou via un flux OAuth2 complet.

### 1. Initialisation du Client
Le point d'entrée unique de la bibliothèque est la classe `PiSpiClient`. Voici comment configurer une instance de base en utilisant le flux par défaut (`client_credentials`).

```java
import io.github.razacki.pispi.PiSpiClient;
import io.github.razacki.pispi.PiSpiClientBuilder;

// Initialisation sécurisée du client
PiSpiClient piSpi = PiSpiClientBuilder.builder()
    .serverUrl("https://votre-base-url.com/v1")
    .clientId("votre-client-id")
    .clientSecret("votre-secret-confidentiel")
    .build();
```

### 2. Effectuer une demande de paiement
Une fois le client initialisé, l'accès aux ressources métier se fait de manière intuitive. Voici un exemple pour soumettre une demande de paiement.

```java
import io.github.razacki.representation.DemandesPaiementsRepresentation;
import io.github.razacki.representation.enums.PaiementCategory;
import java.math.BigDecimal;
import java.time.OffsetDateTime;

// 1. Préparation de la demande
DemandesPaiementsRepresentation rtp = DemandesPaiementsRepresentation.builder()
        .categorie(PaiementCategory.CODE_401)
        .txId("23511722")
        .payeurAlias("8b1b2499-3e50-435b-b757-ac7a83d8aa7f")
        .payeAlias("8b1b2499-3e50-435b-b757-ac7a83d8aa8c")
        .confirmation(true)
        .montant(BigDecimal.valueOf(3000000))
        .dateLimitePaiement(OffsetDateTime.now().plusDays(8))
        .build();

// 2. Envoi de la demande
DemandesPaiementsRepresentation response = piSpi
        .api()
        .demandesPaiements()
        .create(rtp);

System.out.println("Demande envoyée ! Statut : " + reponse.getStatut());
```

### 3. Lister les comptes
Permet au client business de consulter la liste de tous ses comptes auprès du participant..

```java
import io.github.razacki.representation.CompteRepresentation;
import io.github.razacki.representation.PagedResponse;
import io.github.razacki.representation.enums.CompteType;


// 1. Envoi de la requête paginée pour lister les comptes
PagedResponse<CompteRepresentation> pagedResponse = piSpi.api()
        .comptes()
        .list("1", 20);

System.out.println("Total des comptes : " + pagedResponse.getMeta().getTotal());

// 2. Envoi de la requête filtrée:
// URL générée ${BASE_URL}/comptes?numero[contains]=CIC23442&type[eq]=CACC&sort=statut&page=0&size=20
PagedResponse<CompteRepresentation> filterPagedResponse = piSpi.api()
        .comptes()
        .query()
        .filter(filterBuilder -> {
            filterBuilder
                    .contains("numero", "CIC23442") // numero[contains]=CIC23442
                    .eq("type", CompteType.CACC) // type[eq]=CACC
                    .sortAsc("statut"); // sort=statut
        })
        .page("0")
        .size(20)
        .execute();

System.out.println("Total des comptes : " + filterPagedResponse.getMeta().getTotal());
```

### 💡 À savoir absolument

* **🏢 Gestion des Instances** : Le `PiSpiClient` gère son propre pool de connexions HTTP. Pour des performances optimales et une gestion efficace des ressources, créez une **instance unique (Singleton)** pour toute votre application.
* **💰 Précision financière** : N'utilisez jamais `Double` ou `Float` pour les montants. Le SDK impose l'usage de **`BigDecimal`** pour garantir l'intégrité des calculs monétaires et éviter toute perte de précision.
* **🛡️ Validation stricte** : Le Builder sécurise vos appels. Si des paramètres obligatoires comme `serverUrl` ou `clientId` sont manquants, une `IllegalStateException` sera levée immédiatement au moment du `.build()`, vous évitant des erreurs difficiles à débugger au runtime.

---

**Prochaine étape :** [Découvrez les configurations de sécurité avancées](https://github.com/Olakouns/pi-spi-client-sdk/wiki/Configuration)