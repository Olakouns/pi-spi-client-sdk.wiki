# QR Code PI-SPI

Depuis la version **1.0.1**, le SDK génère et valide le [QR Code interopérable PI-SPI](https://developer.pispi.bceao.int/guides/qr-overview) défini par la BCEAO (format EMV, TLV + CRC16). Toute la logique est locale (`io.github.olakouns.qrcode`, module `core`) : aucun appel réseau n'est effectué pour construire ou lire un QR code.

> Le SDK ne génère pas d'image QR (PNG/SVG). Il produit la **charge utile** (payload) EMV ; utilisez ensuite la bibliothèque de votre choix (ex. [ZXing](https://github.com/zxing/zxing)) pour afficher le visuel.

## Sommaire

- [Cas d'usage](#cas-dusage)
- [Générer un QR Code](#générer-un-qr-code)
- [Lire et valider un QR Code](#lire-et-valider-un-qr-code)
- [Référence des champs](#référence-des-champs)
- [Merchant Channel](#merchant-channel)
- [Champs non configurables](#champs-non-configurables)
- [Gestion des erreurs](#gestion-des-erreurs)
- [Sources](#sources)

## Cas d'usage

| Scénario | `merchantChannel` | Montant | Reference Label (TxID) |
|---|---|---|---|
| QR statique marchand (comptoir, vitrine, réutilisable) | `MerchantChannel.STATIC_MERCHANT` | optionnel | recommandé (identifiant point de vente/caisse) |
| QR statique marchand à montant fixe (péage, facture pré-imprimée) | `MerchantChannel.STATIC_MERCHANT` | oui | recommandé |
| QR dynamique marchand (caisse connectée, facture dématérialisée) | `MerchantChannel.DYNAMIC_MERCHANT` | généralement oui | obligatoire et unique par transaction |
| QR de transfert entre particuliers (affiché dans l'appli mobile du bénéficiaire) | `MerchantChannel.STATIC_INDIVIDUAL` | non (saisi côté payeur) | non |

## Générer un QR Code

### QR statique marchand

```java
String payload = new PiSpiQrCodeBuilder()
        .alias("341c3e1b-4312-49ec-b75e-4c8c74c10fd7") // alias PI-SPI actif (account proxy)
        .countryCode(PiCountry.CI)
        .merchantChannel(MerchantChannel.STATIC_MERCHANT)
        .referenceLabel("CAISSE_01") // optionnel : TxID, utile pour la réconciliation
        .build();
```

### QR statique avec montant

Péages, tarifs fixes, factures pré-imprimées : montant pré-rempli, canal toujours `000` (comme le QR statique sans montant), TxID recommandé.

```java
String payload = new PiSpiQrCodeBuilder()
        .alias("341c3e1b-4312-49ec-b75e-4c8c74c10fd7")
        .countryCode(PiCountry.CI)
        .merchantChannel(MerchantChannel.STATIC_MERCHANT) // toujours 000, même avec un montant
        .amount(500) // 500 XOF, montant fixe pré-rempli
        .referenceLabel("PEAGE_A1") // recommandé
        .build();
```

### QR dynamique marchand avec montant

```java
String payload = new PiSpiQrCodeBuilder()
        .alias("341c3e1b-4312-49ec-b75e-4c8c74c10fd7")
        .countryCode(PiCountry.CI)
        .merchantChannel(MerchantChannel.DYNAMIC_MERCHANT)
        .amount(1000) // 1000 XOF
        .referenceLabel("TX-20261113-0001") // généré unique par transaction, ≤ 25 caractères
        .build();
```

### QR de transfert entre particuliers

```java
String payload = new PiSpiQrCodeBuilder()
        .alias("341c3e1b-4312-49gc-b75e-4i8c74c60hJ2") // alias du bénéficiaire
        .countryCode(PiCountry.TG)
        .merchantChannel(MerchantChannel.STATIC_INDIVIDUAL)
        .build(); // pas de montant ni de référence : le montant est saisi côté payeur
```

`build()` lève une `PiSpiException` si un champ obligatoire manque ou viole une contrainte (voir [Référence des champs](#référence-des-champs)).

## Lire et valider un QR Code

```java
PiSpiQrPayload data = PiSpiQrCodeParser.parse(payload);

data.alias();           // "341c3e1b-4312-49ec-b75e-4c8c74c10fd7"
data.countryCode();     // PiCountry.CI
data.merchantChannel(); // MerchantChannel.STATIC_MERCHANT
data.referenceLabel();  // "CAISSE_01" ou null si absent du QR
data.amount();          // 1000L ou null si absent du QR
data.rawPayload();      // la chaîne d'origine, inchangée
```

`parse(...)` applique, dans cet ordre, les deux contrôles documentés par la BCEAO avant d'extraire quoi que ce soit :

1. **GUI** (sous-champ `36-00`) : doit valoir exactement `int.bceao.pi`. C'est le premier point de vérification à la lecture d'un QR — un QR dont le GUI ne correspond pas n'est pas un QR PI-SPI.
2. **CRC** (`63`) : recalculé et comparé à la valeur transmise, pour détecter toute altération de la charge utile.

Les deux lèvent une `PiSpiException` explicite (voir [Gestion des erreurs](#gestion-des-erreurs)) ; aucun champ n'est retourné si l'un des deux échoue.

## Référence des champs

Structure EMV exacte, dans l'ordre où les champs apparaissent dans la charge utile :

| ID | Champ | Taille | Statut | Détail |
|---|---|---|---|---|
| `00` | Payload Format Indicator | 2 | Obligatoire | Fixe, `"01"` |
| `36` | Merchant Account Information | variable | Obligatoire | Sous-champs ci-dessous |
| `36-00` | GUI | 12 | Obligatoire | Fixe, `"int.bceao.pi"` |
| `36-01` | Alias (account proxy) | ≤ 36 | Obligatoire | Adresse de paiement du bénéficiaire |
| `52` | Merchant Category Code | 4 | Obligatoire | Fixe, `"0000"` |
| `53` | Transaction Currency | 3 | Obligatoire | Fixe, `"952"` (XOF) |
| `54` | Transaction Amount | 1 à 13 | Optionnel | Chiffres uniquement, sans séparateur |
| `58` | Country Code | 2 | Obligatoire | ISO 3166-1 alpha-2, zone UEMOA uniquement |
| `59` | Merchant Name | 1 à 25 | Obligatoire | Fixe, `"X"` |
| `60` | Merchant City | 1 à 15 | Obligatoire | Fixe, `"X"` |
| `62` | Additional Data Field Template | ≤ 87 | Conditionnel | Sous-champs ci-dessous |
| `62-05` | Reference Label (TxID) | ≤ 25 | Optionnel | Référence libre, à usage du marchand |
| `62-11` | Merchant Channel | 3 | Obligatoire | Voir [Merchant Channel](#merchant-channel) |
| `63` | CRC16 | 4 | Obligatoire | CRC-CCITT, polynôme `0x1021`, valeur initiale `0xFFFF` |

## Country Code

| Code | Constante |
|---|---|
| `BJ` | `PiCountry.BJ` (Bénin) |
| `BF` | `PiCountry.BF` (Burkina Faso) |
| `CI` | `PiCountry.CI` (Côte d'Ivoire) |
| `GW` | `PiCountry.GW` (Guinée-Bissau) |
| `ML` | `PiCountry.ML` (Mali) |
| `NE` | `PiCountry.NE` (Niger) |
| `SN` | `PiCountry.SN` (Sénégal) |
| `TG` | `PiCountry.TG` (Togo) |

Comme `MerchantChannel`, `PiCountry` n'est pas un `enum` Java : `PiCountry.of("<code>")` permet de représenter dès aujourd'hui un code pays que la BCEAO ajouterait un jour à l'union, sans attendre une nouvelle version du SDK — pratique pour `PiSpiQrCodeParser`, qui lit un QR existant et ne doit pas planter sur un code pays qu'il ne connaît pas encore (`parse(...)` ne rejette jamais un code inconnu). `PiSpiQrCodeBuilder`, en revanche, **rejette** un `PiCountry` non documenté (`build()` lève une `PiSpiException` si `countryCode.isKnown()` est `false`) : on ne génère que des QR conformes à la liste connue. La liste à jour est accessible via `PiCountry.knownCodes()`.

## Merchant Channel

| Code | Constante | Signification |
|---|---|---|
| `000` | `MerchantChannel.STATIC_MERCHANT` | 000 - QR statique personne morale |
| `400` | `MerchantChannel.DYNAMIC_MERCHANT` | 400 - QR dynamique personne morale |
| `731` | `MerchantChannel.STATIC_INDIVIDUAL` | 731 - QR transfert personne physique |

`MerchantChannel` n'est volontairement pas un `enum` Java : `MerchantChannel.of("<code>")` permet de représenter dès aujourd'hui une valeur que la BCEAO documenterait plus tard, sans attendre une nouvelle version du SDK. `PiSpiQrCodeParser` l'utilise à la lecture et ne rejette jamais un code de canal inconnu. `PiSpiQrCodeBuilder`, lui, **rejette** un `MerchantChannel` non documenté (`build()` lève une `PiSpiException` si `merchantChannel.isKnown()` est `false`) : seules les trois valeurs connues peuvent être émises. La liste à jour est accessible via `MerchantChannel.knownCodes()`.

## Champs non configurables

Merchant Category Code, Transaction Currency, Merchant Name et Merchant City **ne sont pas exposés** dans `PiSpiQrCodeBuilder`. Ce n'est pas une limitation technique : la BCEAO fixe ces valeurs par conception, dans le cadre du choix structurant "aucune donnée personnelle" du format. Le SDK ne propose donc aucun moyen de les modifier.

## Gestion des erreurs

Toutes les erreurs de validation — génération comme lecture — sont des `PiSpiException` (même convention que le reste du SDK) :

```java
try {
    PiSpiQrPayload data = PiSpiQrCodeParser.parse(payload);
} catch (PiSpiException e) {
    System.err.println("QR Code invalide : " + e.getMessage());
}
```

Quelques messages caractéristiques :
- `GUI mismatch: expected "int.bceao.pi", got "..."` — le QR n'est pas un QR PI-SPI, ou a été altéré.
- `CRC mismatch: expected "...", got "..."` — la charge utile a été altérée.
- `alias is required` / `countryCode is required` / `merchantChannel is required` — champ obligatoire manquant à la génération.
- `countryCode must be one of the UEMOA ISO 3166-1 alpha-2 codes: [...]` / `merchantChannel must be one of the documented values: [...]` — valeur non documentée passée à la génération (voir `PiCountry.of(...)` / `MerchantChannel.of(...)`).

## Sources

- [Vue d'ensemble du QR Code PI-SPI](https://developer.pispi.bceao.int/guides/qr-overview)
- [Spécifications techniques du QR Code PI-SPI](https://developer.pispi.bceao.int/guides/qr-specifications)
- [Générer un QR Code PI-SPI](https://developer.pispi.bceao.int/guides/qr-generation)

> **Note de transparence — coquille confirmée dans la doc BCEAO** : la page [*Spécifications techniques*](https://developer.pispi.bceao.int/guides/qr-specifications) affiche un CRC `9618` pour son exemple de QR dynamique ("Paiement marchand par QR Code dynamique"), mais ce `9618` est en réalité la sortie de l'exemple *générique* du script Python de calcul du CRC — recopiée telle quelle depuis le bloc de code juste au-dessus (le même bloc, avec le même commentaire `"Le CRC est retourné est 9618"`, est d'ailleurs dupliqué à l'identique sur la page [*Générer un QR Code*](https://developer.pispi.bceao.int/guides/qr-generation)) — et non une valeur recalculée pour les champs propres à cet exemple.
>
> En appliquant leur algorithme CRC16-CCITT (poly `0x1021`, init `0xFFFF`) aux valeurs de champs exactes de cet exemple, on obtient `2E79` — vérifié de trois façons indépendantes : (1) recalcul manuel octet par octet sur un payload identique au leur, (2) le générateur de QR intégré à leur propre page *Générer un QR Code* produit aussi `2E79` pour ces mêmes champs, et (3) l'algorithme est validé à l'identique sur les deux autres exemples de la page (`255B` et `4448`, tous deux exacts). Le SDK est donc testé contre `2E79`.
