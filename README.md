# Analiza zasad projektu Notatnik-v2

## 1. Konstytucja

Zasady określające podstawowe założenia projektu, których nie powinny zmieniać pojedyncze funkcje.

- **5.** Program jest dla jednej osoby na jednym komputerze.
- **9.** Dane nigdy nie opuszczają komputera użytkownika.
- **2.** Program nie wymaga połączenia z internetem.

**Uwaga dotycząca zdania 2:** można je uznać za element konstytucji, jeśli praca offline jest niezmiennym założeniem projektu. Jeśli jest to tylko wymaganie aktualnej wersji, należy przenieść je do specyfikacji.

## 2. Specyfikacja

Wymagania opisujące konkretne zachowanie programu.

- **3.** Kiedy tytuł notatki jest pusty, przycisk zapisu jest nieaktywny.
- **6.** Komunikaty o błędach są po polsku.
- **7.** Notatki sortujemy od najnowszej.
- **11.** Program uruchamia się w mniej niż dwie sekundy.

## 3. Reguły pracy z plikami

Zasady dotyczące sposobu organizowania i modyfikowania kodu oraz plików projektu.

- **1.** Metoda nie może być dłuższa niż dwadzieścia linii.
- **8.** Nie zmieniaj plików, o które nie było prośby.
- **10.** Wszystkie pliki w UTF-8.

**Uwaga dotycząca zdania 10:** można je uznać za regułę pracy z plikami, ponieważ określa sposób zapisywania plików w projekcie.

## 4. Decyzje architektoniczne

Zapisane wybory dotyczące sposobu realizacji projektu i rezygnacji z określonych rozwiązań.

- **4.** Wybraliśmy Markdown zamiast JSON, bo plik ma być czytelny w edytorze.
- **12.** Zrezygnowaliśmy z wyszukiwania w tej wersji, bo wydłużyłoby tydzień o drugi.

## 5. Zasada z GitHub Spec Kit

Przykładowa zasada z szablonu GitHub Spec Kit:

**„Constitution supersedes all other practices”** – konstytucja projektu ma pierwszeństwo przed pozostałymi praktykami.

Źródło: https://github.com/github/spec-kit

Data zapoznania się ze źródłem: 01.12.2026.

W przypadku prostego notatnika rozbudowana hierarchia zasad byłaby niepotrzebna, ponieważ projekt ma niewiele funkcji i niew