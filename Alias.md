# Alias
Cette section détaille comment utiliser le SDK pour interroger les informations relatives aux [alias](https://developer.pispi.bceao.int/api-business/alias).

### 1. Accès au module des alias
On y accède en passant par la ressource des comptes.
```java
// On cible d'abord le compte, puis ses alias
AliasResourceWrapper aliasApi = piSpi.api()
    .comptes()
    .alias("CIC2344256727788288822"); // {numero} du compte
```

### 2. Lister les alias
```java
// Exemple
PagedResponse<AliasRepresentation> responseV1 = aliasApi.list("0", 5);

PagedResponse<AliasRepresentation> responseV2 = aliasApi.query()
    .page("0")
    .size(5)
    .execute();
```

### 3. Créer un alias
```java
// Exemple
AliasRepresentation createAliasResponse = aliasApi.create(AliasType.MCOD);

AliasRepresentation createAliasResponse2 = aliasApi.create(AliasType.SHID);
```

### 4. Supprimer un alias
```java
// Exemple
aliasApi.delete("cle"); // {cle}
```
