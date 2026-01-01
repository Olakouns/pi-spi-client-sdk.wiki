Les clients business peuvent configurer des [webhooks](https://developer.pispi.bceao.int/api-business/notification) pour recevoir des notifications lorsque des opérations sont effectuées sur leurs comptes.

### 1. Accès au module Webhook
Le point d'entrée se fait directement depuis l'instance principale du client.
```java
WebhookResourceWrapper webhookApi = piSpi.api().webhooks();
```

### 2. Lister les webhooks
```java
// Exemple
PagedResponse<WebhookRepresentation> responseWebhook = webhookApi.list("1", 5);
PagedResponse<WebhookRepresentation> responseWebhook2 = webhookApi.query()
    .page("1")
    .size(5)
    .execute();
```

### 3. Créer un lien de rappel

```java
// Exemple
// Callback URL par événement et alias
WebhookRepresentation createWebhookResponse = webhookApi.create(
    WebhookRequest.builder()
        .callbackUrl("https://businessmerchant.com/api/piz/webhooks/")
        .alias("9b1b2499-3e50-435b-b757-ac7a83d8aa8c")
        .events(Collections.singletonList(
                PiWebhookEvent.PAIEMENT_RECU
        ))
        .build()
);

// Callback URL général
WebhookRepresentation createWebhookResponse = webhookApi.create(
    WebhookRequest.builder()
        .callbackUrl("https://businessmerchant.com/api/piz/webhooks/")
        .build()
);

// Callback URL par événement
WebhookRepresentation createWebhookResponse = webhookApi.create(
    WebhookRequest.builder()
        .callbackUrl("https://businessmerchant.com/api/piz/webhooks/")
        .events(new ArrayList<>(
                Arrays.asList(
                        PiWebhookEvent.RTP_RECU,
                        PiWebhookEvent.RTP_REJETE
                        //..
                )
        ))
        .build()
);

//  Callback URL par alias
WebhookRepresentation createWebhookResponse = webhookApi.create(
    WebhookRequest.builder()
        .callbackUrl("https://businessmerchant.com/api/piz/webhooks/")
        .alias("9b1b2499-3e50-435b-b757-ac7a83d8aa8c")
        .build()
);
```

### 4. Recuperer un webhook

```java
// Exemple
WebhookRepresentation webhookDetails = webhookApi.findById("12345-7785-zrr5r5v-rf5v5f-r5ffc55a"); // {id}
```

### 5. Modifier un Webhook

```java
// Exemple
//  Modifier uniquement l'URL de callback
WebhookRepresentation updateWebhook = webhookApi.update(
        "12345-7785-zrr5r5v-rf5v5f-r5ffc55a", // {id} du webhook à mettre à jour
        WebhookRequest.builder()
            .callbackUrl("https://businessmerchant.com/api/piz/webhooks/")
            .build());

//  Modifier l'alias associé au webhook
WebhookRepresentation updateWebhook = webhookApi.update(
        "12345-7785-zrr5r5v-rf5v5f-r5ffc55a", // {id} du webhook à mettre à jour
        WebhookRequest.builder()
            .alias("9b1b2499-3e50-435b-b757-ac7a83d8aa8c")
            .build());

//  Modifier la liste des événements
WebhookRepresentation updateWebhook = webhookApi.update(
        "12345-7785-zrr5r5v-rf5v5f-r5ffc55a", // {id} du webhook à mettre à jour
        WebhookRequest.builder()
            .events(new ArrayList<>(
                Arrays.asList(
                        PiWebhookEvent.PAIEMENT_RECU,
                        PiWebhookEvent.PAIEMENT_ENVOYE,
                        PiWebhookEvent.PAIEMENT_REJETE,
                        PiWebhookEvent.RTP_RECU,
                        PiWebhookEvent.RTP_REJETE
                        // ..
                )
            ))
        .build());
```

### 6. Supprimer un Webhook

```java
// Exemple
webhookApi.delete("12345-7785-zrr5r5v-rf5v5f-r5ffc55a");
```

### 7. Renouveler le secret d'un webhook

```java
// Exemple
WebhookRepresentation renewedSecret = webhookApi.renewSecret(
        "12345-7785-zrr5r5v-rf5v5f-r5ffc55a", // {id} du webhook
        OffsetDateTime.now().plusMonths(6) // Nouvelle date d'expiration du secret
);
```
