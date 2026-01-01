Un paiement en masse est un ensemble de paiements qui sont liés entre eux par un identifiant unique (instructionId). Le paiement en masse peut être relancé en cas d'échec de paiement.

### 1. Accès au module
Le point d'entrée se fait via l'API principale : `paiementsGroupes()`
```java
PaiementGroupeResourceWrapper bulkApi = piSpi.api().paiementsGroupes();
```

### 2. Envoyer un paiement en masse
Ce point de terminaison permet au client d'envoyer des paiements en masse.

```java
// Exemple
// Paiement en masse de salaires avec confirmation
PaiementGroupeRequest batchRequest = PaiementGroupeRequest.builder()
        .instructionId("SALAIRES-2025-01-1")
        .payeurAlias("b1b2499-3e50-435b-b757-ac7a83d8aa7f")
        .confirmation(true)
        .motif("Salaire de janvier 2025")
        .transactions(
                Arrays.asList(
                        PaiementRepresentation.builder()
                                .txId("SAL-202501-C06946-1")
                                .payeAlias("9b1b2499-3e50-435b-b757-ac7a83d8aa8c")
                                .montant(BigDecimal.valueOf(1500000))
                                .build(),
                        PaiementRepresentation.builder()
                                .txId("SAL-202501-C06947-2")
                                .payeAlias("s03b2499-3e50-435b-b757-ac7a83d8aa8c")
                                .montant(BigDecimal.valueOf(1000000))
                                .build()

                )
        )
        .build();

bulkApi.create(batchRequest);


// Paiement en masse de salaires sans confirmation
PaiementGroupeRequest batchRequest2 = PaiementGroupeRequest.builder()
        .instructionId("FOURNISSEURS-2025-01-1")
        .payeurAlias("8b1b2499-3e50-435b-b757-ac7a83d8aa7f")
        .confirmation(false)
        .transactions(
                Arrays.asList(
                        PaiementRepresentation.builder()
                                .txId("FOURN-202501-C06946-1")
                                .payeAlias("9b1b2499-3e50-435b-b757-ac7a83d8aa8c")
                                .montant(BigDecimal.valueOf(1500000))
                                .setRefDocNumero("FAC-FOURNISSEUR-1-2025-001")
                                .refDocType(RefDocType.CINV)
                                .build(),
                        PaiementRepresentation.builder()
                                .txId("FOURN-202501-C06947-2")
                                .payeAlias("s03b2499-3e50-635b-b757-ac7a83d8aa8c")
                                .montant(BigDecimal.valueOf(1000000))
                                .setRefDocNumero("FAC-FOURNISSEUR-2-2025-002")
                                .refDocType(RefDocType.CINV)
                                .build()

                )
        )
        .build();
bulkApi.create(batchRequest2);
```

### 2. Détails d'un paiement en masse
Ce point de terminaison permet de consulter les détails d'un paiement en masse.

```java
// Exemple
PaiementGroupeRepresentation response = bulkApi.findById("SALAIRES-2025-01");
//response.getTransactionsTotal();
//response.getStatut();
//response.getTransactionsEnvoyees();
//response.getTransactionsInitiees();
// etc
```

### 3. Confirmer le paiement en masse
Ce point de terminaison permet de confirmer ou d'annuler un paiement en masse créé avec `confirmation: true`.

```java
// Exemple
PaiementGroupeRepresentation confirmResponse = bulkApi.confirm("SALAIRES-2025-01-1", true);
```


