# NekoGit v0.1.0 — integralność pakietu APK

**Status: wydanie [`v0.1.0`](https://github.com/pathofthenyaa/NekoGit/releases/tag/v0.1.0) opublikowane z assetem `NekoGit-v0.1.0.apk`; zgodność SHA-256 pobranego assetu oczekuje na niezależne sprawdzenie.**

Dane dostarczone po lokalnym podpisaniu i weryfikacji narzędziem Android SDK `apksigner` dla finalnego kandydata z 15 grudnia 2026 r.

| Pole | Wartość |
| --- | --- |
| Nazwa pliku | `NekoGit-v0.1.0.apk` |
| Wersja | `0.1.0` |
| Application ID (według konfiguracji źródłowej) | `pl.pathofthenyaa.nekogit` |
| Alias magazynu kluczy | `nekofeed` |
| Certyfikat | `C=PL, O=The Path of the Nyaa, OU=Android Applications, CN=The Path of the Nyaa` |
| Algorytm klucza | RSA 2048 |
| Liczba podpisujących | 1 |
| Scalony PR SP-NG-011 | [#23](https://github.com/margoth-gh/NekoGit/pull/23) |
| Commit scalający | `3eeb0eac99ad15f73190b27f22ab033e645570a9` |

## Suma SHA-256 pakietu

```text
ebea75b211efd7a3b87e40b12f7ed8086e7f1e93a373c354c7b73d64e4a3b7ac  NekoGit-v0.1.0.apk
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

**Uwaga:** metadane pochodzą z raportu lokalnego podpisywania. Plik APK nie został jeszcze przesłany do repozytorium, a odbiór UI poprawki SP-NG-011 na urządzeniu został potwierdzony przed finalnym buildem, lecz nie odnotowano odrębnego testu instalacji finalnego pliku z powyższą sumą SHA-256. Po publikacji należy sprawdzić, czy pobrany z GitHub Releases asset ma identyczną sumę SHA-256.
