# Analiza zasad projektu Notatnik-v2

## 1. Plik reguł

Zasady określające sposób pisania i modyfikowania kodu oraz plików projektu.

- **1.** Metoda nie może być dłuższa niż dwadzieścia linii.
- **8.** Nie zmieniaj plików, o które nie było prośby.
- **10.** Wszystkie pliki w UTF-8.

**Zdanie 10 jest dwuznaczne:** jeśli dotyczy sposobu zapisywania wszystkich plików projektu, jest regułą pracy z plikami. Jeśli UTF-8 jest niezmiennym wymaganiem dotyczącym danych programu, może być zasadą konstytucji.

## 2. Specyfikacja

Wymagania opisujące konkretne zachowanie programu.

- **3.** Kiedy tytuł notatki jest pusty, przycisk zapisu jest nieaktywny.
- **6.** Komunikaty o błędach są po polsku.
- **7.** Notatki sortujemy od najnowszej.
- **11.** Program uruchamia się w mniej niż dwie sekundy.

## 3. Konstytucja

Zasady, które muszą pozostać prawdziwe niezależnie od dodawanych funkcji.

- **5.** Program jest dla jednej osoby na jednym komputerze.
- **9.** Dane nigdy nie opuszczają komputera użytkownika.
- **2.** Program nie wymaga połączenia z internetem.

**Zdanie 2 jest dwuznaczne:** jeśli program ma zawsze działać bez internetu, jest to zasada konstytucji. Jeśli brak internetu dotyczy tylko aktualnej wersji, należy umieścić je w specyfikacji.

## 4. Zapis decyzji

Dokumentowanie wyborów projektowych, ich uzasadnienia i odrzuconych alternatyw.

- **4.** Wybraliśmy Markdown zamiast JSON, bo plik ma być czytelny w edytorze.
- **12.** Zrezygnowaliśmy z wyszukiwania w tej wersji, bo wydłużyłoby tydzień o drugi.

## 5. Zasada z GitHub Spec Kit

Przykładowa zasada z szablonu konstytucji GitHub Spec Kit:

**Constitution supersedes all other practices.**

Oznacza to, że konstytucja ma pierwszeństwo przed pozostałymi praktykami i zasadami projektu.

Źródło: https://github.com/github/spec-kit/blob/main/templates/constitution-template.md

Data sprawdzenia źródła: 01.12.2026.

W przypadku prostego notatnika rozbudowana konstytucja z wieloma artykułami i procedurami byłaby bez sensu, ponieważ projekt ma niewielki zakres i wystarczy kilka podstawowych zasad.