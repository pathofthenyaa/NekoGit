# NekoGit

NekoGit to menedżer repozytoriów GitHub i plików dla Androida tworzony przez **The Path of the Nyaa**.

Aplikacja łączy wygodną obsługę repozytoriów, staging, commity, transfery plików oraz lokalny menedżer plików z wbudowanym terminalem Git.

## Pobieranie

Oficjalne pliki instalacyjne będą publikowane wyłącznie w sekcji **[Releases](https://github.com/pathofthenyaa/NekoGit/releases)** tego repozytorium oraz w kanałach wskazanych przez The Path of the Nyaa.

> Nie instaluj plików APK podpisanych innym certyfikatem ani zmodyfikowanych przez osoby trzecie.

**Stan na 15 grudnia 2026:** oficjalne wydanie [`v0.1.0`](https://github.com/pathofthenyaa/NekoGit/releases/tag/v0.1.0) zostało opublikowane z plikiem `NekoGit-v0.1.0.apk`. Plik podpisano certyfikatem The Path of the Nyaa. Końcowa kontrola polega na porównaniu SHA-256 pobranego assetu z wartością w `RELEASE_CHECKSUMS.md`.

Metadane przygotowanego pakietu znajdują się w [RELEASE_CHECKSUMS.md](RELEASE_CHECKSUMS.md).

Identyfikator aplikacji: `pl.pathofthenyaa.nekogit`

Wymagania: Android **16 (API 36)** lub nowszy; terminal Git jest przeznaczony dla urządzeń **ARM64**.

## Najważniejsze funkcje

- obsługa wielu kont GitHub, repozytoriów i gałęzi;
- przeglądanie plików, historii commitów i zmian między gałęziami;
- staging plików, usuwanie i zmiana nazw oraz tworzenie commitów;
- pobieranie plików, paczek ZIP, kopii repozytoriów i zasobów GitHub Releases;
- historia i kolejka transferów, w tym anulowanie oraz ponawianie;
- lokalny menedżer plików z obsługą katalogów i archiwów ZIP;
- integracja z NekoEdytorem;
- wbudowany terminal Git z dostępem HTTPS do GitHub (nie jest to pełna powłoka systemowa);
- interfejs polski, angielski i rosyjski oraz Kronika Nekorium.

## Instalacja

1. Otwórz najnowsze wydanie w sekcji **Releases**.
2. Pobierz oficjalny plik `.apk`.
3. Jeśli Android o to poprosi, zezwól przeglądarce lub menedżerowi plików na instalowanie aplikacji z tego źródła.
4. Zainstaluj NekoGit.

Aktualizację można zainstalować bez usuwania poprzedniej wersji, jeśli identyfikator pakietu i klucz podpisu są zgodne. Wydanie podpisane kluczem release nie musi dać się zainstalować bezpośrednio na starszej instalacji debugowej.

## Uprawnienia i prywatność

NekoGit wymaga dostępu do sieci dla funkcji GitHub i terminala Git. Lokalny menedżer plików korzysta z rozszerzonego dostępu do plików, przyznawanego świadomie przez użytkownika.

Dane uwierzytelniające są przechowywane w chronionej warstwie natywnej Androida, a nie w kodzie interfejsu WebView. Szczegóły znajdują się w [Polityce prywatności](PRIVACY.md).

## Wsparcie

Jeżeli NekoGit ułatwia Ci codzienną pracę, możesz dobrowolnie wesprzeć projekty The Path of the Nyaa:

https://suppi.pl/pathofthenyaa

## Kontakt

`pathofthenyaa@icloud.com`

## Licencja i kod źródłowy

Aplikacja jest darmowa do prywatnego, niekomercyjnego użytku. Dalsze wykorzystanie i rozpowszechnianie reguluje [LICENSE](LICENSE).

Kod źródłowy pozostaje prywatny. To repozytorium służy wyłącznie do publikowania oficjalnych plików instalacyjnych, informacji o wydaniach i dokumentów użytkownika.

Copyright © 2026 The Path of the Nyaa.
