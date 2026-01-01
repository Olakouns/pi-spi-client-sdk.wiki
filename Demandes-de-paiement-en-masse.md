Le module `paiementsGroupes()` permet d'envoyer plusieurs demandes de paiement en une seule action. Voir la documentation de [l'API](https://developer.pispi.bceao.int/api-business/demandesdepaiementenmasse)

### 1. Accès au module
Le point d'entrée se fait via l'API principale :
```java
DemandePaiementGroupeResourceWrapper batchApi = piSpi.api().demandesPaiementsGroupes();
```

### 2. Envoyer une demande de paiement en masse
Ce point de terminaison permet au client business d'envoyer plusieurs demandes de paiement à la fois. Pour effectuer une demande de paiement en masse, vous devez soumettre un objet `DemandePaiementGroupeRequest`. Cet objet agit comme une enveloppe (un conteneur) qui regroupe les métadonnées de l'opération et la liste des transactions à effectuer.

```java
// Exemple
DemandePaiementGroupeRequest batchRequest =  DemandePaiementGroupeRequest.builder()
    .instructionId("FACTURES-2025-01-1")
    .payeAlias("8b1b2499-3e50-435b-b757-ac7a83d8aa7f")
    .confirmation(false)
    .transactions(
        Arrays.asList(
                DemandesPaiementsRepresentation.builder()
                        .txId("123-456-789")
                        .payeurAlias("9b1b2499-3e50-435b-b757-ac7a83d8aa8c")
                        .montant(BigDecimal.valueOf(150000000))
                        .dateLimitePaiement(OffsetDateTime.parse("2023-12-31T23:59:59.999Z"))
                        .build(),
                DemandesPaiementsRepresentation.builder()
                        .txId("987-000-234")
                        .payeurAlias("s03b2499-3e50-435b-b757-ac7a83d8aa8c")
                        .refDocNumero("FAC-2023-001")
                        .refDocType(RefDocType.CINV)
                        .montant(BigDecimal.valueOf(3000000))
                        .dateLimitePaiement(OffsetDateTime.parse("2023-12-31T23:59:59.999Z"))
                        .build()

        )
    )
    .build();
batchApi.create(batchRequest);
```

### 3. Détails d'une demande de paiement en masse
Ce point de terminaison permet de consulter les détails d'une demande de paiement en masse.

```java
// Exemple
PaiementGroupeRepresentation response = batchApi.findById("RTP-MASSE-2025-01");
// response.getStatut()
// response.getTransactionsTotal()
// etc
```

### Confirmer la demande de paiement en masse
Ce point de terminaison permet de confirmer ou d'annuler une demande de paiement en masse créée avec confirmation: true.

```java
// Exemple
PaiementGroupeRepresentation response = batchApi.confirm("RTP-MASSE-2025-01", true);
```

L'objet retourné `PaiementGroupeRepresentation` lors de la consultation d'une demande de paiement en masse permet de suivre l'état global et l'avancement détaillé du traitement.

Attribut | Type 
-- | -- 
instructionId | String 
statut | Enum 
dateDemande | OffsetDateTime
dateConfirmation | OffsetDateTime
dateExpiration | OffsetDateTime 
dateAnnulation | OffsetDateTime 
transactionsTotal | Integer 
transactionsInitiees | Integer
transactionsEnvoyees | Integer
transactionsIrrevocables | Integer
transactionsRejetees | Integer