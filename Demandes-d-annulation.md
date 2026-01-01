La demande d'annulation est une opération initiée par le client payeur pour solliciter le retour des fonds d'un paiement envoyé. Tant que le payé n'a pas retourné les fonds, le payeur peut demander l'annulation du paiement. Par exemple lorsque le payeur demande une deuxième fois l'annulation du paiement, une nouvelle demande d'annulation sera envoyée au payé. Le payeur peut demander l'annulation du paiement jusqu'à 90 jours après la date de paiement. Après 90 jours, la demande d'annulation ne peut plus être effectuée.

### 1. Accès au module
Le point d'entrée se fait via l'API principale :

```java
PaiementResourceWrapper paiementApi = piSpi.api().paiements();
```

### 2. Demander l'annulation d'un paiement]
Ce point de terminaison permet de demander l'annulation d'un paiement envoyé.

```java
// Exemple
PaiementRepresentation response = paiementApi.requestCancellation("ESNB00120230221103000KXvozkpNvhUk9e" , PaiementAnnulationMotif.AC03);
// {end2endId} et la raison d'annulation
```

### 3. Répondre à une demande d'annulation
Ce point de terminaison permet au business de répondre à une demande d'annulation de paiement.

```java
// Exemple
PaiementRepresentation response = paiementApi.respondToCancellation("ESNB00120230221103000KXvozkpNvhUk9e" , true);
```






