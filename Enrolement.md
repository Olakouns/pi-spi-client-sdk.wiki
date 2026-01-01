L'enrôlement de l'alias est le processus par lequel une entreprise enregistre et associe un alias — l'adresse de paiement — à chacun de ses clients ou fournisseurs. Cet alias devient alors la référence utilisée pour recevoir ou envoyer des paiements, ce qui simplifie la gestion des opérations.

### 1. Accès au module
Le point d'entrée se fait via l'API principale :

```java
EnrollmentResourceWrapper enrollmentApi = piSpi.api().enrollment();
```

### 2. Rechercher un alias
Ce endpoint permet de vérifier l'existence d'un alias dans le système. L'alias doit être une adresse de paiement valide. Retourne les informations du client et de l'alias si l'alias existe, ou lève une exception `PiSpiApiException` si l'alias n'existe pas. Consulter la section [Gestion des exceptions]()

```java
Exemple
EnrollmentRepresentation response = enrollmentApi.check("550e8400-e29b-41d4-a716-446655440000"); // {cle}
```