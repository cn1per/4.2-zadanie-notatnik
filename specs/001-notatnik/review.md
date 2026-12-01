# Przegląd specyfikacji 001 — Notatnik

## 1. Ocena ogólna

Specyfikacja opisuje podstawowe funkcje programu Notatnik, sposób przechowywania danych i oczekiwane zachowanie aplikacji. Wymagania są podzielone na sekcje, dzięki czemu łatwo znaleźć potrzebne informacje.

## 2. Znalezione problemy

### Problem 1 — Niepoprawny plik JSON

Nie określono wcześniej, co powinno się stać, gdy plik z notatkami jest uszkodzony.

**Poprawka:** dodano kryterium K8. Program ma wyświetlić komunikat i nie nadpisywać automatycznie uszkodzonego pliku.

### Problem 2 — Błąd zapisu

Nie było jasne, jak program ma reagować, gdy nie może zapisać danych.

**Poprawka:** dodano kryterium K9 dotyczące komunikatu o nieudanym zapisie.

### Problem 3 — Brak pliku danych

Nie określono zachowania programu przy pierwszym uruchomieniu, kiedy plik z notatkami jeszcze nie istnieje.

**Poprawka:** dodano kryterium K6. Program powinien uruchomić się z pustą listą.

### Problem 4 — Niejednoznaczna walidacja

Wymaganie dotyczące pustych pól nie określało, czy same spacje są traktowane jako pusta wartość.

**Poprawka:** przyjęto, że pola zawierające wyłącznie białe znaki również są niepoprawne.

## 3. Zgodność z konstytucją

- Program jest przeznaczony dla jednej osoby na jednym komputerze.
- Dane pozostają lokalnie na komputerze użytkownika.
- Interfejs i komunikaty są po polsku.
- Specyfikacja nie wymaga dodatkowych bibliotek.

## 4. Wniosek

Specyfikacja po poprawkach jest bardziej jednoznaczna i zawiera dodatkowe przypadki błędów. Można wykorzystać ją jako podstawę do dalszego planowania i implementacji programu.