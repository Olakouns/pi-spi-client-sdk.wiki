# 🚀 Quick Start

Le SDK PI-SPI utilise un **Builder fluide** inspiré des standards industriels pour simplifier la configuration de votre client, qu'il s'agisse d'un accès par API Key ou via un flux OAuth2 complet.

### 1. Initialisation du Client
Le point d'entrée unique de la bibliothèque est la classe `PiSpiClient`. Voici comment configurer une instance de base en utilisant le flux par défaut (`client_credentials`).

```java
import io.github.razacki.pispi.PiSpiClient;
import io.github.razacki.pispi.PiSpiClientBuilder;

// Initialisation sécurisée du client
PiSpiClient piSpi = PiSpiClientBuilder.builder()
    .serverUrl("https://votre-base-url.com/v1")
    .clientId("votre-client-id")
    .clientSecret("votre-secret-confidentiel")
    .build();