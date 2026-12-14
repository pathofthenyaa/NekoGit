# NekoGit v0.1.0 — integralność pakietu APK

**Status: APK przygotowane lokalnie; nieopublikowane.**

Dane dostarczone po lokalnym podpisaniu i weryfikacji narzędziem Android SDK `apksigner` w dniu 14 grudnia 2026 r.

| Pole | Wartość |
| --- | --- |
| Nazwa pliku | `NekoGit-v0.1.0.apk` |
| Wersja | `0.1.0` |
| Application ID (według konfiguracji źródłowej) | `pl.pathofthenyaa.nekogit` |
| Alias magazynu kluczy | `nekofeed` |
| Certyfikat | `C=PL, O=The Path of the Nyaa, OU=Android Applications, CN=The Path of the Nyaa` |
| Algorytm klucza | RSA 2048 |
| Liczba podpisujących | 1 |

## Suma SHA-256 pakietu

```text
db38b76a9b9342000db0a968de8fa6e5a7a6daed8a255e2c106de69e583b788d  NekoGit-v0.1.0.apk
```

## Odcisk SHA-256 certyfikatu

```text
25:8D:9C:0D:0A:5C:E2:1C:F1:28:3C:37:FA:C2:90:58:B0:29:14:4A:24:12:CB:88:FE:F5:B8:8A:70:D7:1E:38
```

Odcisk certyfikatu i suma pliku APK są różnymi wartościami.

## Weryfikacja pobranego pliku

```bash
sha256sum NekoGit-v0.1.0.apk
apksigner verify --verbose --print-certs NekoGit-v0.1.0.apk
```

**Uwaga:** metadane pochodzą z raportu lokalnego podpisywania. Plik APK nie został jeszcze przesłany do repozytorium, a test instalacji wersji release na urządzeniu nie został jeszcze potwierdzony. Po publikacji należy sprawdzić, czy pobrany z GitHub Releases asset ma identyczną sumę SHA-256.
