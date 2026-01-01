Une [demande de paiement](https://developer.pispi.bceao.int/api-business/demandesdepaiement) est une demande adressée à une personne ou à une entité pour solliciter le règlement d'un achat, d'un service rendu, d'une dette ou de toute autre obligation financière.

### 1. Accès au module
Le point d'entrée se fait via l'instance principale du client :

```java
import io.github.razacki.resource.wrapper.DemandesPaiementsResourceWrapper;

DemandesPaiementsResourceWrapper demandesPaiementsApi = piSpi.api().demandesPaiements();
```

### 2. Lister les demandes
Ce point de terminaison permet de lister les demandes de paiements effectuées par le client.

```java
// Exemple
PagedResponse<DemandesPaiementsRepresentation> response = demandesPaiementsApi.list("0", 10);

PagedResponse<DemandesPaiementsRepresentation> response1 = demandesPaiementsApi.query()
    .filter(f ->
        f
            .contains("payeAlias", "9b1b2499-3e50-435b-b757-ac")
            .contains("txId", "RTP-2023")
    )
    .page("0")
    .size(10)
    .execute();
```

### 3. Envoyer une demande
Ce point de terminaison permet d'envoyer une demande de paiement.

```java
// Exemple
// Confirmation requise
DemandesPaiementsRepresentation createDemandePaiement = demandesPaiementsApi.create(
        DemandesPaiementsRepresentation.builder()
                .categorie(PaiementCategory.CODE_401)
                .txId("23511722")
                .payeurAlias("8b1b2499-3e50-435b-b757-ac7a83d8aa7f")
                .payeAlias("8b1b2499-3e50-435b-b757-ac7a83d8aa8c")
                .montant(BigDecimal.valueOf(3000000))
                .confirmation(true)
                .dateLimitePaiement(OffsetDateTime.now().plusMonths(6))
                .build()
);

// Paiement immédiat sur site (point de vente physique)
DemandesPaiementsRepresentation createDemandePaiement = demandesPaiementsApi.create(
        DemandesPaiementsRepresentation.builder()
                .categorie(PaiementCategory.CODE_500)
                .txId("RTP-2023-001")
                .confirmation(false)
                .payeurAlias("9b1b3499-3e50-435b-b757-ac7a83d8aa96")
                .payeAlias("9b1b2499-3e50-435b-b757-ac7a83d8aa8c")
                .montant(BigDecimal.valueOf(15000))
                .motif("Achat en magasin")
                .build()
);

// Confirmation non requise
DemandesPaiementsRepresentation createDemandePaiement = demandesPaiementsApi.create(
        DemandesPaiementsRepresentation.builder()
                .txId("23552722")
                .payeurAlias("8b1b2499-3e50-435b-b757-ac7a83d8aa7f")
                .payeAlias("8b1b2499-3e50-435b-b757-ac7a83d8aa8c")
                .montant(BigDecimal.valueOf(3000000))
                .confirmation(false)
                .dateLimitePaiement(OffsetDateTime.now().plusDays(8))
                .build()
);

//Paiement en ligne avec débit différé (BNPL e-commerce)
DemandesPaiementsRepresentation createDemandePaiement = demandesPaiementsApi.create(
    DemandesPaiementsRepresentation.builder()
        .categorie(PaiementCategory.CODE_521)
        .txId("RTP-2023-007")
        .confirmation(false)
        .payeurAlias("9b1b3499-3e50-435b-b757-ac7a83d8aa96")
        .payeAlias("9b1b2499-3e50-435b-b757-ac7a83d8aa8c")
        .montant(BigDecimal.valueOf(100000))
        .debitDiffere(true)
        .remise(RemiseRepresentation.builder()
                .montant(BigDecimal.valueOf(1000))
                .build()
        )
        .refDocType(RefDocType.PUOR)
        .refDocNumero("WEB-2023-789")
        .build()
);

// etc.
```
Consulter la documentation [API](https://developer.pispi.bceao.int/api-business/demandePaiementCreer) pour les autres types d'options;


### 4. Consulter une demande
Cet point de terminaison permet de consulter les details d'une demande de paiement.

```java
// Exemple
DemandesPaiementsRepresentation demandeDetails = demandesPaiementsApi.findById("23552722"); // {txId} de la demande
```

### 5. Confirmer la demande
Ce point de terminaison permet d'envoyer la confirmation de l'envoi d'une demande de paiement.

```java
// Exemple
DemandesPaiementsRepresentation response = demandesPaiementsApi.confirm(
        "23511722", // {txId} de la demande
        true // décision de confirmation
);
```

### 6. Accepter ou rejeter la demande
Ce point de terminaison permet au client d'accepter ou de rejeter une demande de paiement reçue.

```java
DemandesPaiementsRepresentation response = demandesPaiementsApi.sendDecision(
    "23511722", // {txId} de la demande
    ConfirmationRequest.builder()
            .decision(false)  // accepter ou rejeter la demande de paiement
            .raison(StatutRaison.AM09) // motif du rejet si applicable
            .build()
);
```



