
# 001 — Notatnik: zapisywanie i przegląd notatek

## Cel

Celem programu jest umożliwienie użytkownikowi szybkiego tworzenia i przechowywania krótkich notatek. Użytkownik powinien móc zapisywać swoje myśli, przechowywać je na komputerze i wracać do nich po ponownym uruchomieniu programu.

Program ma być prosty w obsłudze i przechowywać dane w jednym pliku tekstowym.

## Dla kogo

Program jest przeznaczony dla jednej osoby, która regularnie zapisuje krótkie notatki na swoim komputerze. Użytkownik powinien móc korzystać z niego bez dostępu do Internetu i bez dodatkowych kont.

## Co robi

1. Umożliwia wpisanie tytułu oraz treści nowej notatki.
2. Umożliwia zapisanie notatki.
3. Wyświetla listę zapisanych notatek, zaczynając od najnowszej.
4. Po wybraniu notatki wyświetla jej treść.
5. Przechowuje wszystkie notatki w jednym pliku `notatki.md` w folderze projektu.
6. Zapisuje datę i godzinę utworzenia każdej notatki.
7. Zachowuje polskie znaki oraz wielolinijkową treść notatek.
8. Wykorzystuje format Markdown zgodny z decyzją 0001.

Przykładowy format pliku:

    ## 2026-09-08 14:32 — Zakupy

    mleko

    chleb


    ## 2026-09-07 09:15 — Pomysł na projekt

    minutnik z historią sesji

Najnowsza notatka znajduje się na górze pliku. Między wpisami znajduje się pusta linia.

## Czego nie robi

- Nie umożliwia wyszukiwania ani filtrowania notatek.
- Nie umożliwia edytowania ani usuwania już zapisanych notatek.
- Nie synchronizuje danych z Internetem.
- Nie wymaga zakładania konta.
- Nie posiada dodatkowych motywów ani ustawień użytkownika.

## Kryteria akceptacji

**K1. Obsługa polskich znaków**

Kiedy użytkownik zapisze notatkę z tytułem „Żółć — łąka” i treścią „gęś, źdźbło, źródło”, to wszystkie polskie znaki pozostaną poprawne w pliku i na liście notatek.

Sprawdzenie: otworzyć plik `notatki.md` w edytorze tekstu i porównać zawartość z listą w programie.

**K2. Aktualność listy notatek**

Kiedy użytkownik zapisze nową notatkę, to pojawi się ona natychmiast na liście, na pierwszej pozycji, bez konieczności ponownego uruchamiania programu.

Sprawdzenie: zapisać nową notatkę i sprawdzić, czy pojawiła się na górze listy.

**K3. Bezpieczeństwo zapisu**

Kiedy zapis do pliku nie powiedzie się, to dotychczasowe zapisane notatki nie zostaną utracone, a użytkownik otrzyma informację o błędzie.

Sprawdzenie: zasymulować brak możliwości zapisu, porównać zawartość pliku przed i po próbie oraz sprawdzić komunikat programu.

**K4. Niezapisywanie pustych notatek**

Kiedy użytkownik pozostawi jednocześnie pusty tytuł i pustą treść, to program nie zapisze takiej notatki, a zawartość pliku pozostanie bez zmian.

Sprawdzenie: spróbować zapisać pustą notatkę i sprawdzić zawartość oraz datę modyfikacji pliku.

**K5. Zachowanie danych po ponownym uruchomieniu**

Kiedy użytkownik zapisze kilka notatek, zamknie program i uruchomi go ponownie, to wszystkie wcześniej zapisane notatki będą ponownie widoczne na liście wraz z ich treścią.

Sprawdzenie: zapisać co najmniej trzy notatki, zamknąć program, uruchomić go ponownie i porównać listę z zawartością pliku.

## Do ustalenia

- [DO USTALENIA] Czy notatka z tytułem, ale bez treści, powinna być zapisywana?
- [DO USTALENIA] Czy notatka z treścią, ale bez tytułu, powinna być zapisywana?
- [DO USTALENIA] Co powinno się stać, gdy plik `notatki.md` jest otwarty w innym programie podczas próby zapisu?
- [DO USTALENIA] Co powinien zrobić program, gdy zapis notatki zakończy się błędem?
- [DO USTALENIA] Jak program powinien zachować się, gdy plik `notatki.md` nie istnieje podczas uruchamiania?
- [DO USTALENIA] Jak program powinien zachować się, gdy plik `notatki.md` jest pusty lub uszkodzony?
- [DO USTALENIA] Czy program powinien informować użytkownika o nieudanym zapisie i w jaki sposób?
