Cette section détaille comment utiliser le SDK pour interroger les informations relatives aux [comptes](https://developer.pispi.bceao.int/api-business/comptes) via l'API PI-SPI.

### 1. Accès au module des comptes
Toutes les opérations passent par le point d'entrée `api().comptes()`.

```java
import io.github.razacki.resource.wrapper.ComptesResourceWrapper;
...

// Initialisation rapide pour l'exemple
PiSpiClient piSpi = PiSpiClientBuilder.builder()
    .serverUrl("https://votre-base-url.com/v1")
    .clientId("...")
    .clientSecret("...")
    .build();

ComptesResourceWrapper accounts = piSpi.api().comptes();

```

### 2. Lister les comptes
Vous pouvez lister l'ensemble des comptes auxquels vous avez accès. Il est fortement recommandé d'utiliser le [Filtrage Avancé](https://github.com/Olakouns/pi-spi-client-sdk/wiki/Pagination-and-Sorting#-filtrage-avanc%C3%A9) pour limiter les résultats.

```java
// Exemple
PagedResponse<CompteRepresentation> accountPage = accounts.list("1", 10);

PagedResponse<CompteRepresentation> response = accounts.query()
    .filter(f -> f
            .eq("type", "CACC") // Compte Courant
            .contains("numero", "CIC234425672778")
    )
    .page("0")
    .size(10)
    .execute();
```

### 3. Détails d'un compte

```java
// Exemple
// Récupération par numero
CompteRepresentation monCompte = accounts.findByNumero("ACC-778822");
```

### 4. Lister les transferts intra-comptes
Endpoint pour la consultation des transferts entre ses differents comptes chez le participant.

```java
// Exemple
PagedResponse<TransactionRepresentation> response = accounts.transactions().list("0", 10);

PagedResponse<TransactionRepresentation> responseFilter = accounts.transactions().query()
    .filter(f -> f
            .eq("statut", TransactionStatut.INITIE)
            .lt("montant", 2000)
            .contains("txId", "1722")
    )
    .page("0")
    .size(10)
    .execute();
```

### 5. Faire un Transfert intra-comptes
```java
// Exemple
TransactionRepresentation createTransfertResponse = accounts.transactions().create(
    TransactionRepresentation.builder()
        .txId("1722")
        .payeurNumero("ac7a83d8aa7f")
        .payeNumero("jdko7588578")
        .montant(BigDecimal.valueOf(150000))
        .build()
);
```

