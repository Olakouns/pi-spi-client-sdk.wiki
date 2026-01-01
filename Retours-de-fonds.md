L'opération de retour de fonds est initiée par le client payé pour retourner les fonds d'un paiement reçu. Le payé peut retourner les fonds jusqu'à 90 jours après la date de paiement. Après 90 jours, le retour de fonds ne peut plus être effectué.

### 1. Accès au module
Le point d'entrée se fait via l'API principale :

```java
PaiementResourceWrapper paiementApi = piSpi.api().paiements();
```

### 2. Retourner les fonds
Ce point de terminaison permet au business de retourner les fonds d'un paiement reçu.

```java
// Exemple
PaiementRepresentation response = paiementApi.returnFunds("ESNB00120230221103000KXvozkpNvhUk9e");
```