# Polityka prywatności NekoGit

Data obowiązywania: 14 grudnia 2026 r.

NekoGit to aplikacja do pracy z GitHub i lokalnymi plikami na Androidzie, tworzona przez The Path of the Nyaa.

## Dane przechowywane na urządzeniu

Aplikacja może zapisywać na urządzeniu:

- dane niezbędne do obsługi podłączonych kont GitHub, w tym zaszyfrowane poświadczenia zabezpieczane mechanizmami Android Keystore;
- ustawienia aplikacji, języka, wyglądu i blokady dostępu;
- informacje o wybranych repozytoriach, gałęziach i historii terminala;
- lokalny staging, dzienniki odzyskiwania commitów i sesji edycji;
- informacje o transferach, ich stanie i miejscach zapisu;
- dzienniki diagnostyczne, z ograniczaniem i maskowaniem danych wrażliwych.

Mechanizm kopii zapasowej danych aplikacji Android jest wyłączony (`allowBackup=false`). Nie oznacza to automatycznego zabezpieczenia plików zapisanych w lokalizacjach udostępnionych przez użytkownika.

## GitHub i połączenia sieciowe

Po wybraniu funkcji sieciowych NekoGit komunikuje się z GitHub przez HTTPS w celu obsługi kont, repozytoriów, plików, commitów, pobierania i transferów Git.

Przy korzystaniu z GitHub obowiązują również warunki i polityka prywatności tego serwisu. Serwery, z którymi aplikacja się łączy, mogą przetwarzać standardowe dane połączenia, takie jak adres IP, informacje o żądaniu i czas dostępu.

Tokeny kont GitHub pozostają w natywnej warstwie aplikacji; nie są przekazywane do JavaScript interfejsu. Wbudowany terminal używa ograniczonego, lokalnego mechanizmu pośredniczącego przy uwierzytelnionych operacjach Git.

Treści plików mogą być przekazywane do GitHub, gdy użytkownik świadomie uruchamia operacje sieciowe, takie jak commit, push lub upload.

## Dostęp do plików

NekoGit oferuje lokalny menedżer plików i wykorzystuje specjalny dostęp Androida do zarządzania plikami (`MANAGE_EXTERNAL_STORAGE`). Uprawnienie to służy operacjom zleconym przez użytkownika, takim jak odczyt, zapis, przenoszenie, usuwanie i archiwizacja.

Przed przyznaniem dostępu użytkownik powinien zapoznać się z zakresem uprawnień wyświetlanym przez Androida.

## Integracja z NekoEdytorem

Po włączeniu integracji przez użytkownika NekoGit może udostępniać NekoEdytorowi wskazany plik do edycji. Działanie integracji wykorzystuje ograniczone uprawnienia URI oraz kontrolę sesji i konfliktów.

## Usuwanie danych

Poświadczenia połączonego konta można usunąć przez funkcje zarządzania kontami w aplikacji. Dane prywatne aplikacji można również usunąć w ustawieniach Androida lub przez odinstalowanie NekoGit.

Pliki pobrane lub zapisane w pamięci współdzielonej mogą pozostać na urządzeniu po usunięciu aplikacji. W celu ich usunięcia należy skorzystać z menedżera plików.

## Zewnętrzne odnośniki

Otwarcie strony wsparcia lub innej zewnętrznej witryny podlega polityce prywatności odpowiedniego serwisu.

## Zmiany polityki

Aktualna polityka prywatności będzie dostępna w tym repozytorium. Istotne zmiany zostaną opisane w dokumentacji kolejnych wydań.

## Kontakt

`pathofthenyaa@icloud.com`

Copyright © 2026 The Path of the Nyaa.
