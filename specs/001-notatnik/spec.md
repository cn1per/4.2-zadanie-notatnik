# Specyfikacja 001 — Notatnik

## 1. Cel

Program umożliwia tworzenie, zapisywanie i przeglądanie krótkich notatek. Dane są przechowywane lokalnie na komputerze użytkownika.

## 2. Użytkownik

Program jest przeznaczony dla jednej osoby korzystającej z jednego komputera.

## 3. Wymagania funkcjonalne

1. Użytkownik może utworzyć nową notatkę.
2. Każda notatka zawiera tytuł, treść oraz datę i godzinę utworzenia.
3. Użytkownik może zapisać notatkę.
4. Program wyświetla listę zapisanych notatek.
5. Lista jest posortowana od najnowszej do najstarszej.
6. Użytkownik może wybrać notatkę i odczytać jej treść.
7. Program wyświetla liczbę zapisanych notatek.
8. Program wczytuje zapisane notatki po ponownym uruchomieniu.
9. Program nie pozwala zapisać notatki z pustym tytułem lub treścią.
10. Komunikaty o błędach są wyświetlane po polsku.

## 4. Przechowywanie danych

Notatki są zapisywane w jednym pliku `notatki.json` w lokalnym katalogu danych użytkownika.

Każdy wpis przechowuje:
- tytuł,
- treść,
- datę utworzenia.

## 5. Poza zakresem projektu

W tej wersji programu nie przewiduje się:
- wyszukiwania notatek,
- synchronizacji internetowej,
- kont użytkowników,
- edytowania zapisanych notatek,
- usuwania zapisanych notatek.

## 6. Kryteria akceptacji

### K1. Zapisywanie notatki

**Kiedy** użytkownik wpisze tytuł i treść oraz wybierze zapis, **wtedy** notatka zostanie zapisana w pliku JSON.

### K2. Odczytywanie notatki

**Kiedy** użytkownik wybierze zapisaną notatkę, **wtedy** program wyświetli jej tytuł i treść.

### K3. Kolejność notatek

**Kiedy** lista zawiera kilka notatek, **wtedy** najnowsza notatka znajduje się na pierwszej pozycji.

### K4. Ponowne uruchomienie

**Kiedy** użytkownik zamknie i ponownie uruchomi program, **wtedy** wcześniej zapisane notatki będą nadal dostępne.

### K5. Walidacja

**Kiedy** użytkownik spróbuje zapisać notatkę z pustym tytułem lub treścią, **wtedy** program odmówi zapisu i wyświetli komunikat po polsku.

### K6. Brak pliku

**Kiedy** plik z notatkami nie istnieje, **wtedy** program uruchomi się z pustą listą i pozwoli utworzyć pierwszą notatkę.

### K7. Polskie znaki

**Kiedy** notatka zawiera polskie znaki, **wtedy** zostaną one poprawnie zapisane i odczytane.

### K8. Uszkodzony plik

**Kiedy** plik JSON zawiera niepoprawne dane, **wtedy** program wyświetli komunikat o błędzie i nie nadpisze automatycznie uszkodzonego pliku.

### K9. Błąd zapisu

**Kiedy** zapis notatki nie powiedzie się, **wtedy** program poinformuje użytkownika po polsku, że notatka nie została zapisana.

## 7. Ograniczenia

- Program działa lokalnie.
- Dane nie są wysyłane do internetu.
- Interfejs jest w języku polskim.
- Program nie wymaga dodatkowych bibliotek poza bibliotekami dostępnego szablonu projektu.

## 8. Pytania na przyszłość

1. Czy w kolejnej wersji użytkownik powinien móc edytować notatki?
2. Czy należy dodać możliwość usuwania notatek?
3. Czy w przyszłości potrzebne będzie wyszukiwanie notatek?