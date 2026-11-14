# 📘 Introduction & Installation

Bienvenue dans la documentation officielle du **SDK PiSpi**.  
Cette section vous permettra de comprendre rapidement ce qu'est le SDK, ses objectifs, et comment l’installer pour commencer à l’utiliser.

---

## 🟢 Qu'est-ce que le SDK PiSpi ?

Le SDK PiSpi est une bibliothèque Java qui simplifie l'intégration avec l’API PiSpi. Il agit comme une couche d'abstraction (Wrapper) au-dessus des API, gérant pour vous la complexité technique afin que vous puissiez vous concentrer sur les flux métiers. Le SDK encapsule la communication HTTP et fournit des objets métiers pour travailler directement avec Java.

---

## ⚙️ Prérequis

Avant d’utiliser le SDK PiSpi, assurez-vous d’avoir :

* **Java 8 ou supérieur**
* **Maven** ou **Gradle** pour gérer les dépendances
* Une **connexion Internet** pour accéder à l’API PiSpi
* Vos **identifiants API / certificats** selon le type d’authentification choisi

---

## 💾 Installation

### Maven

Ajoutez la dépendance suivante dans votre `pom.xml` :

```xml
<dependency>
    <groupId>io.github.olakouns</groupId>
    <artifactId>pi-spi-admin-client</artifactId>
    <version>1.0.1</version>
</dependency>
```

### Gradle

Ajoutez cette ligne dans votre fichier build.gradle :

```gradle
dependencies {
  implementation 'io.github.olakouns:pi-spi-admin-client:1.0.0'
}
```
