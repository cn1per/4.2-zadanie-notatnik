# 0001 — Format pliku z notatkami

## Kontekst

Notatnik służy do zapisywania krótkich notatek na jednym komputerze. Dane muszą być dostępne również po ponownym uruchomieniu programu.

## Decyzja

Wybrano format JSON. Wszystkie notatki są przechowywane w jednym pliku `notatki.json` w lokalnym katalogu danych użytkownika.

Każda notatka zawiera:
- tytuł,
- treść,
- datę i godzinę utworzenia.

## Odrzucone rozwiązania

- Markdown — jest czytelny dla człowieka, ale wymaga dodatkowego sposobu rozpoznawania pól notatki.
- Osobny plik dla każdej notatki — powodowałby powstawanie dużej liczby plików.

## Konsekwencje

- Dane można odczytać poza programem.
- Wszystkie notatki znajdują się w jednym pliku.
- Program musi obsługiwać odczyt i zapis JSON.
- Należy przewidzieć brak pliku oraz niepoprawne dane.