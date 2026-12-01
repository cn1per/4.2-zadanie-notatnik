
# 0001 — Format pliku z notatkami

## Kontekst

W Budowie 2 porównano pięć wariantów tej samej prośby o zapisanie notatki. Najlepiej czytelny okazał się Markdown z nagłówkiem dla każdej notatki. Format musi pozwalać na otwieranie i edytowanie danych w dowolnym edytorze tekstowym.

## Decyzja

Wybieramy jeden plik `notatki.md`. Każda notatka będzie zapisana jako nagłówek `##` zawierający datę, godzinę i tytuł. Treść notatki znajdzie się pod nagłówkiem. Najnowsza notatka będzie umieszczana na górze pliku.

## Odrzucone

- JSON — jest czytelny dla programu, ale mniej wygodny dla człowieka w zwykłym edytorze tekstowym.
- Osobny plik dla każdej notatki — powoduje powstawanie dużej liczby plików i utrudnia zarządzanie nimi.

## Skutki

Plik Markdown można łatwo otworzyć i edytować bez uruchamiania aplikacji. Wadą jest konieczność przepisania całego pliku przy każdym zapisie nowej notatki na górze. To utrudnienie należy uwzględnić w kryteriach specyfikacji.
