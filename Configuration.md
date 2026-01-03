L'API PI-SPI (BCEAO) repose sur un modèle de `sécurité en profondeur`. Pour qu'une requête soit acceptée, elle doit généralement franchir trois barrières de sécurité. Le SDK centralise ces configurations au sein du `PiSpiClientBuilder`. [En savoir plus](https://developer.pispi.bceao.int/guides/securite-overview)

##  1. Les trois couches de sécurité

### **Niveau 1 : OAuth 2.0 (Autorisation)**
 
C'est la couche qui gère vos droits d'accès. Le SDK utilise vos identifiants pour obtenir automatiquement un jeton (Bearer Token) et le renouveler si nécessaire.
Méthodes : `.clientId()`, `.clientSecret()`, `.scopes()`, `.grantType()`.

### **Niveau 2 : mTLS (Authentification Mutuelle)**

Authentifie physiquement votre serveur auprès de la passerelle de la BCEAO via un certificat SSL/TLS.                                             
Méthodes : `.sslContext()` ou `.resteasyClient()`.

### **Niveau 3 : API Key (Contrôle d'accès)**

Une clé d'identification supplémentaire (X-API-Key) exigée par certains environnements de la passerelle.                                         
Méthode : `.apiKey()`

## 2. Exemples de Configuration

### A. Configuration Standard (OAuth2 + API Key)
C'est la configuration la plus courante pour les environnements de test ou de développement.
```java
PiSpiClient client = PiSpiClientBuilder.builder()
        .serverUrl("https://api.pi-spi.org")
        .clientId("votre-client-id")
        .clientSecret("votre-client-secret") // Obligatoire pour client_credentials
        .apiKey("votre-api-key")
        // .grantType("client_credentials") // Optionnel car défini par défaut
        .scopes(Arrays.asList(
                        ScopeConstants.Compte.COMPTE_READ, // ScopeConstants contient la liste des scopes disponibles
                        ScopeConstants.Paiement.PAIEMENT_WRITE
                )
        )
        .build();
```

### B. Sécurité complète (OAuth2 + API Key + mTLS)
Vous devez fournir un `SSLContext` configuré avec votre certificat client.
```java
SSLContext sslContext = // ... Chargement de votre certificat

PiSpiClient client = PiSpiClientBuilder.builder()
        .serverUrl("https://api.pispi.bceao.int")
        .clientId("votre-client-id")
        .clientSecret("votre-client-secret")
        .apiKey("votre-api-key")
        .scopes(Arrays.asList(
                        ScopeConstants.Compte.COMPTE_READ,
                        ScopeConstants.Paiement.PAIEMENT_WRITE
                )
        )
        .sslContext(sslContext) // Le SDK crée un client HTTP sécurisé par mTLS
        .build();
```

## 3. Priorités et Injection de Client
Si vous avez des besoins spécifiques (Proxy, Timeouts personnalisés), vous pouvez injecter votre propre client JAX-RS.

Si vous fournissez... | Alors...
-- | --
resteasyClient(...) | Le SDK utilise ce client. Le `sslContext()` est ignoré. Vous devez configurer le SSL vous-même sur votre client.
sslContext(...) | Le SDK crée automatiquement un client Resteasy optimisé incluant ce contexte SSL.
Rien | Le SDK crée un client HTTP par défaut (sans mTLS).


## 4. Résumé des paramètres du Builder 

Méthode | Description | Valeur par défaut / Contrainte
-- | -- | --
serverUrl(String) | URL de base de l'API. | Obligatoire
clientId(String) | Identifiant client OAuth2. | Obligatoire
clientSecret(String) | Secret client OAuth2. | Obligatoire pour client_credentials
grantType(String) | Type de flux OAuth2. | Défaut : client_credentials
apiKey(String) | La clé X-API-Key. | Optionnel
scopes(List<String>) | Liste des permissions. | Optionnel
sslContext(SSLContext) | Contexte pour l'authentification mTLS. | Ignoré si resteasyClient est fourni
resteasyClient(Client) | Instance personnalisée du client JAX-RS. | Priorité maximale pour le transport







