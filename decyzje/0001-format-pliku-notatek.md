# 0001 — Format pliku z notatkami

**Kontekst:**

Notatki muszą być możliwe do otwarcia w każdym edytorze tekstowym, zgodnie z drugim punktem konstytucji. W Budowie 2 porównano pięć wariantów tej samej prośby. Najbardziej czytelny okazał się Markdown z nagłówkiem dla każdej notatki.

**Decyzja:**

Wszystkie notatki będą przechowywane w jednym pliku `notatki.md`. Każda notatka będzie zapisana jako osobna sekcja rozpoczynająca się nagłówkiem `##`, zawierającym datę, godzinę i tytuł. Treść notatki będzie znajdować się pod nagłówkiem. Najnowsza notatka będzie umieszczana na górze pliku.

**Odrzucone:**

- JSON — jest wygodny dla programu, ale mniej czytelny dla człowieka w zwykłym edytorze tekstowym.
- Osobny plik dla każdej notatki — po pewnym czasie powodowałby powstanie dużej liczby plików i bałaganu w folderze.

**Skutki:**

Format Markdown pozwala łatwo odczytać i poprawić notatki bez uruchamiania programu. Jednak umieszczanie najnowszej notatki na górze wymaga przepisania całego pliku przy każdym zapisie. Może to utrudnić zapisywanie danych i musi zostać uwzględnione w przyszłych kryteriach akceptacji.