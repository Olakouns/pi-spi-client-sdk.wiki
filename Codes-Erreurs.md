a. Le SDK PI-SPI centralise toutes les erreurs de l'API dans une exception unique et riche : **`PiSpiApiException`**. Cette exception contient un objet détaillé permettant de comprendre précisément pourquoi une requête a échoué.

### 1. Structure de l'Exception
L'exception `PiSpiApiException` vous donne accès à l'objet `ApiErrorResponse` :

```java
import io.github.razacki.exception.PiSpiApiException;

try {
    piSpi.api().paiements().create(monPaiement);
} catch (PiSpiApiException e) {
    ApiErrorResponse error = e.getErrorResponse();

    System.out.println("Titre : " + error.getTitle());   // Ex: Bad Request
    System.out.println("Détail : " + error.getDetail()); // Ex: Le solde est insuffisant
    System.out.println("Status : " + e.getStatus());     // Ex: 400
}
```
### 2. Traitement des erreurs de validation
Lorsqu'une requête est mal formée (code 400), l'API renvoie souvent une liste de paramètres invalides. C'est extrêmement utile pour afficher des messages d'erreur précis sur vos interfaces utilisateur.

```java
catch (PiSpiApiException e) {
    if (e.getStatus() == 400 && e.getErrorResponse().getInvalidParams() != null) {
        for (ApiErrorResponse.InvalidParam param : e.getErrorResponse().getInvalidParams()) {
            System.err.println("Champ en faute : " + param.getName());
            System.err.println("Raison du rejet : " + param.getReason());
        }
    }
}
```

### 3. Anatomie d'une erreur API
Différents attributs de `ApiErrorResponse`

Champ | Description
-- | --
type | Une URI de référence identifiant le type de problème.
title | Un résumé court et lisible de l'erreur (ex: "Solde insuffisant").
status | Le code de statut HTTP original (400, 401, 404, 500).
detail | Une explication détaillée et spécifique à cette occurrence de l'erreur.
invalid-params | (Optionnel) Une liste des champs du formulaire/JSON qui ont échoué à la validation.

### 4. Conseil pour la Production
Ne vous contentez pas d'afficher `e.getMessage()`. Utilisez toujours `error.getDetail()` pour donner une information pertinente à vos utilisateurs finaux.

b. Erreurs de validation locale `(PiSpiException)`

Si vous oubliez un paramètre obligatoire lors d'un appel de méthode, le SDK lèvera une `PiSpiException`. Contrairement à l'exception API, celle-ci est levée avant que la requête ne quitte votre application.

```java
try {
    
    piSpi.api().comptes().findByNumero(null); 
} catch (PiSpiException e) {
    System.err.println("Erreur de configuration : " + e.getMessage());
}
```