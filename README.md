# Notatnik-v2 — analiza zasad projektu

## 1. Plik reguł

Zasady określające sposób pracy z kodem i plikami projektu.

- **1.** Metoda nie może być dłuższa niż dwadzieścia linii.
- **8.** Nie zmieniaj plików, o które nie było prośby.
- **10.** Wszystkie pliki w UTF-8.

**Dwuznaczność zdania 10:** jeżeli UTF-8 określa sposób zapisywania plików projektu, jest to reguła pracy z plikami. Jeżeli jest niezmiennym wymaganiem dotyczącym danych programu, może należeć do konstytucji.

## 2. Specyfikacja

Wymagania opisujące konkretne funkcje i zachowanie programu.

- **3.** Kiedy tytuł notatki jest pusty, przycisk zapisu jest nieaktywny.
- **6.** Komunikaty o błędach są po polsku.
- **7.** Notatki sortujemy od najnowszej.
- **11.** Program uruchamia się w mniej niż dwie sekundy.

## 3. Konstytucja

Niezmienne założenia projektu, które powinny obowiązywać niezależnie od dodawanych funkcji.

- **2.** Program nie wymaga połączenia z internetem.
- **5.** Program jest dla jednej osoby na jednym komputerze.
- **9.** Dane nigdy nie opuszczają komputera użytkownika.

**Dwuznaczność zdania 2:** jeżeli program ma zawsze działać bez internetu, jest to zasada konstytucji. Jeżeli brak internetu dotyczy tylko aktualnej wersji, należy umieścić to wymaganie w specyfikacji.

## 4. Zapis decyzji

Zapis wyborów projektowych, uzasadnień i odrzuconych rozwiązań.

- **4.** Wybraliśmy Markdown zamiast JSON, bo plik ma być czytelny w edytorze.
- **12.** Zrezygnowaliśmy z wyszukiwania w tej wersji, bo wydłużyłoby tydzień o drugi.

## 5. Przykład zasady z GitHub Spec Kit

Zasada z szablonu konstytucji GitHub Spec Kit:

**Constitution supersedes all other practices.**

Oznacza to, że konstytucja projektu ma pierwszeństwo przed pozostałymi praktykami i zasadami.

Źródło: https://github.com/github/spec-kit/blob/main/templates/constitution-template.md

Data odczytania: 01.12.2026.

W przypadku prostego notatnika taka rozbudowana hierarchia zasad byłaby niepotrzebna, ponieważ projekt ma niewielki zakres i wystarczy kilka jasno określonych reguł.


## Kryteria akceptacji z pięciu zdań

### 1. Polskie znaki
Kiedy użytkownik zapisze notatkę zawierającą polskie znaki, to znaki zostaną poprawnie zachowane w pliku i na liście notatek.

Sprawdzenie: zapisać notatkę z tytułem „Zażółć gęślą jaźń” i sprawdzić plik oraz listę.

### 2. Aktualność listy
Kiedy użytkownik zapisze nową notatkę, to lista zostanie odświeżona i pokaże nową notatkę bez ponownego uruchamiania programu.

Sprawdzenie: zapisać notatkę i sprawdzić, czy pojawiła się na liście.

### 3. Bezpieczny zapis
Kiedy użytkownik zapisuje nową notatkę, to program zachowuje wcześniej zapisane notatki.

Sprawdzenie: zapisać kilka notatek i sprawdzić, czy wszystkie znajdują się w pliku.

### 4. Pusta notatka
Kiedy użytkownik spróbuje zapisać notatkę bez tytułu i treści, to program nie zapisze pustego wpisu.

Sprawdzenie: spróbować zapisać pustą notatkę i sprawdzić, czy plik nie został zmieniony.

### 5. Działanie po ponownym uruchomieniu
Kiedy użytkownik zamknie i ponownie uruchomi program, to wcześniej zapisane notatki nadal będą dostępne na liście.

Sprawdzenie: zapisać kilka notatek, zamknąć program, uruchomić go ponownie i porównać listę z zawartością pliku.

## Prompt z pokazu rozdzielony na cztery pliki

### 1. Konstytucja
W prompcie brakowało osobnego zestawu niezmiennych zasad projektu, które obowiązywałyby niezależnie od dodawanych funkcji.

### 2. Specyfikacja
Do specyfikacji należą wymagania funkcjonalne:
- Tworzenie i usuwanie zestawów fiszek.
- Dodawanie, edytowanie i usuwanie fiszek.
- Sprawdzanie odpowiedzi i oznaczanie poziomu opanowania.
- Powracanie do trudniejszych fiszek wcześniej.
- Zapisywanie danych między uruchomieniami.
- Wyświetlanie przykładowych zestawów.
- Polska wersja interfejsu i instrukcja obsługi.

### 3. Plan
Do planu należą decyzje techniczne:
- C# i .NET 8.
- WPF jako framework interfejsu.
- Windows jako platforma.
- Nazwa projektu: Fiszki.
- Utworzenie projektu w bieżącym katalogu.
- Ograniczenie dodatkowych bibliotek NuGet.

### 4. Zadania
Do zadań należą konkretne czynności i sprawdzenia:
- Utworzenie projektu.
- Implementacja wymaganych funkcji.
- Uruchomienie `dotnet build` bez błędów.
- Sprawdzenie działania przez `dotnet run`.
- Przygotowanie README z instrukcją uruchomienia i informacją o niezrealizowanych elementach.

### Brakujący plik
W prompcie brakowało osobnej konstytucji projektu. W rezultacie agenci musieli samodzielnie podejmować decyzje dotyczące m.in. formatu przechowywania danych, algorytmu powtórek i porównywania odpowiedzi. Zapisane w `DECISIONS.md` wybory pozwalały zobaczyć, jak nieprecyzyjne wymagania prowadzą do różnych rozwiązań.