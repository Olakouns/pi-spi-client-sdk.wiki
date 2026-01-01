Cette fonctionnalité `paiements()` permet au business d'effectuer des paiements à destination. Consultez [l'API](https://developer.pispi.bceao.int/api-business/paiementimmediat) pour plus d’informations.

### 1. Accès au module
Le point d'entrée se fait via l'instance principale du client :

```java
PaiementResourceWrapper paiementApi = piSpi.api().paiements();
```

### 2. Lister les paiements
Ce point de terminaison permet de lister les paiements effectués par le client. Il hérite des fonctionnalités de recherche avancée pour explorer l'historique des paiements.

```java
// Exemple
PagedResponse<PaiementRepresentation> history = paiementApi.list("1", 20);
        
PagedResponse<PaiementRepresentation> history = paiementApi.query()
    .filter(f -> f
            .contains("payeAlias", "b1b3499-3e50")
            .gt("montantAchat", 10000)
            // .. autres filtres possibles
    )
    .page("1")
    .size(20)
    .execute();

```

### 3. Envoyer un paiement
Ce point de terminaison permet au business d’effectuer des paiements. Le destinataire du paiement est identifié par son alias de compte.

```java
// Exemple
// Paiement immediat - confirmation demandée
PaiementRepresentation response = paiementApi.create(
        PaiementRepresentation.builder()
                .txId("123-456-789")
                .payeurAlias("8b1b2499-3e50-435b-b757-ac7a83d8aa7f")
                .payeAlias("9b1b2499-3e50-435b-b757-ac7a83d8aa8c")
                .montant(BigDecimal.valueOf(150000000))
                .confirmation(true)
                .build()
);

//Paiement immediat - confirmation non requise
PaiementRepresentation response = paiementApi.create(
        PaiementRepresentation.builder()
                .txId("123-456-789")
                .payeurAlias("8b1b2499-3e50-435b-b757-ac7a83d8aa7f")
                .payeAlias("9b1b2499-3e50-435b-b757-ac7a83d8aa8c")
                .montant(BigDecimal.valueOf(150000000))
                .confirmation(false)
                .build()
);
```

### 4. Détails d'un paiement
Cet point de terminaison permet de consulter les details d'un paiement.

```java
// Exemple
PaiementRepresentation response = paiementApi.findById("Tag-a7d96dfdsdf965dfdsdf");
```

### 5. Confirmer le paiement
Ce point de terminaison permet d'envoyer la confirmation de l'envoi d'un paiement immédiat après vérification du nom et du pays du bénéficiaire.

```java
// Exemple
PaiementRepresentation response = paiementApi.confirm("23552722", true);
```

### 6. Vérifier un paiement
Ce point de terminaison permet de vérifier la réception d’un paiement à partir de l'`end2endId`

```java
// Exemple
PaiementRepresentation response = paiementApi.getStatus("ESNB00120230221103000KXvozkpNvhUk9e");
```








