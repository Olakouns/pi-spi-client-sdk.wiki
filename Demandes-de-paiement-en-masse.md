# Demandes de paiement en masse
Le module `paiementsGroupes()` permet d'envoyer  plusieurs demandes de paiement en une seule action. Voir la documentation de [l'API](https://developer.pispi.bceao.int/api-business/demandesdepaiementenmasse)

### 1. Accès au module
Le point d'entrée se fait via l'API principale :
```java
DemandePaiementGroupeResourceWrapper batchApi = piSpi.api().demandesPaiementsGroupes();
```

### 2. Envoyer une demande de paiement en masse
Ce point de terminaison permet au client business d'envoyer plusieurs demandes de paiement à la fois.

```java
```