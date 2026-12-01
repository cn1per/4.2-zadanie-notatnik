# 0001 — Format pliku z notatkami

## Kontekst

W Budowie 2 mój Notatnik zapisywał notatki w formacie JSON. Dane znajdowały się w pliku `notatki.json`, w katalogu `%LOCALAPPDATA%\notatnik`.

Każda notatka zawierała tytuł, treść oraz datę utworzenia. Dzięki temu program mógł odczytywać zapisane dane po ponownym uruchomieniu.

## Decyzja

Dla projektu Notatnik-v2 wybieram format JSON i jeden plik `notatki.json` przechowujący wszystkie notatki.

Format pozwala przechowywać dane w uporządkowanej strukturze, w której każda notatka ma osobne pola: tytuł, treść i datę utworzenia.

## Odrzucone

- Markdown — jest bardziej czytelny dla człowieka, ale wymaga ustalenia sposobu rozpoznawania poszczególnych pól i oddzielania notatek.
- Osobny plik dla każdej notatki — powodowałby powstawanie dużej liczby plików i utrudniał zarządzanie nimi.

## Skutki

JSON ułatwia programowi odczytywanie i zapisywanie uporządkowanych danych.

Jednocześnie plik jest mniej wygodny do ręcznego edytowania niż prosty dokument Markdown. Nieprawidłowa składnia JSON może utrudnić odczyt wszystkich notatek. Program musi więc prawidłowo obsługiwać błędy odczytu i zapisu oraz chronić istniejące dane przed przypadkowym nadpisaniem.