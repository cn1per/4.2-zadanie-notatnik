
# 0001 — Format pliku z notatkami

## Kontekst

W poprzedniej wersji Notatnika dane były przechowywane w pliku `notatki.json` w katalogu `%LocalAppData%\notatnik`. Każda notatka zawierała tytuł, treść i datę utworzenia. Format JSON pozwalał aplikacji przechowywać uporządkowane dane.

## Decyzja

W poprzedniej wersji projektu zastosowano format JSON. W nowej wersji rozważamy wykorzystanie zwykłego pliku tekstowego Markdown, aby notatki można było odczytywać i edytować również bez uruchamiania aplikacji.

## Odrzucone

- JSON — jest wygodny dla programu, ale mniej czytelny dla człowieka w zwykłym edytorze tekstu.
- Osobny plik dla każdej notatki — powoduje powstawanie dużej liczby plików i utrudnia zarządzanie nimi.

## Skutki

Markdown zwiększa czytelność i umożliwia edycję notatek w różnych edytorach. Wadą jest konieczność samodzielnego przetwarzania struktury pliku przez aplikację. Dodawanie nowych notatek na początku pliku wymaga przepisania jego zawartości przy każdym zapisie.
