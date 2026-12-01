
# Notatnik-v2

## Cel projektu

Notatnik-v2 jest nową wersją aplikacji do zapisywania krótkich notatek. Projekt rozpoczyna się od określenia zasad, wymagań i decyzji projektowych, zanim powstanie kod programu.

## 1. Plik reguł

Zdania dotyczące sposobu pracy nad kodem i organizacji projektu:

- **1.** Metoda nie może być dłuższa niż dwadzieścia linii.
- **8.** Nie zmieniaj plików, o które nie było prośby.
- **10.** Wszystkie pliki w UTF-8 — jeśli chodzi o pliki źródłowe i dokumentację projektu.

## 2. Specyfikacja

Zdania opisujące konkretne zachowanie lub wymagania funkcjonalne programu:

- **3.** Kiedy tytuł notatki jest pusty, przycisk zapisu jest nieaktywny.
- **6.** Komunikaty o błędach są po polsku.
- **7.** Notatki sortujemy od najnowszej.
- **11.** Program uruchamia się w mniej niż dwie sekundy.

## 3. Konstytucja

Zdania określające niezmienne cechy programu:

- **5.** Program jest dla jednej osoby na jednym komputerze.
- **9.** Dane nigdy nie opuszczają komputera użytkownika.
- **2.** Program nie wymaga połączenia z internetem — jeżeli jest to stała zasada działania programu.

## 4. Zapis decyzji

Zdania opisujące wybory projektowe oraz powody odrzucenia innych możliwości:

- **4.** Wybraliśmy Markdown zamiast JSON, bo plik ma być czytelny w edytorze.
- **12.** Zrezygnowaliśmy z wyszukiwania w tej wersji, bo wydłużyłoby tydzień o drugi.

## Zdania dwuznaczne

Zdanie 2: „Program nie wymaga połączenia z internetem”.

Może należeć do konstytucji, jeśli działanie całkowicie offline jest niezmienną cechą programu. Jeżeli jest to tylko wymaganie aktualnej wersji, powinno znaleźć się w specyfikacji.

Zdanie 10: „Wszystkie pliki w UTF-8”.

Może należeć do pliku reguł, jeżeli dotyczy plików źródłowych i dokumentacji. Jeżeli określa format przechowywania danych użytkownika, może być częścią konstytucji.

## Zasada z GitHub Spec Kit

W szablonie konstytucji Spec Kit znajduje się zasada:

„Every feature starts as a standalone library”.

Oznacza to, że każda nowa funkcjonalność powinna rozpoczynać się jako niezależna biblioteka.

Źródło: GitHub Spec Kit, constitution-template.md  
Data odczytania: 01.12.2026  
https://github.com/github/spec-kit/blob/main/templates/constitution-template.md

Dla prostego Notatnika tworzenie osobnej biblioteki dla każdej funkcji byłoby niepotrzebnym komplikowaniem projektu i zwiększałoby liczbę plików oraz zależności.

## Podsumowanie

Konstytucja określa niezmienne zasady projektu, specyfikacja opisuje działanie funkcji, plik reguł określa sposób pracy nad kodem, a zapis decyzji dokumentuje wybory i ich uzasadnienie.

Dokumentacja powstaje przed kodem, aby kolejne etapy projektu były zgodne z przyjętymi zasadami.
