## Odpowiedz agenta:
1. Pliki, które przygotowałbym do realizacji
Bez znajomości technologii nie można ustalić nazwy frameworka, ale można zaplanować następujące logiczne pliki:

spec.md — podstawowa specyfikacja funkcjonalna i kryteria akceptacji.
konstytucja.md — utrzymano jako dokument ograniczeń projektu.
notatki.md — plik danych programu, tworzony i aktualizowany przez aplikację zgodnie z sekcjami „Co robi” i „Przykładowy format pliku”.
README.md — instrukcja uruchomienia, opis formatu danych i sposób przechowywania notatek.
Plik programu głównego / moduł startowy — inicjalizacja aplikacji i ekran użytkownika.
Moduł modelu notatki — reprezentacja tytułu, treści i daty utworzenia.
Moduł przechowywania — wczytywanie, zapisywanie i atomiczne aktualizowanie notatki.md.
Moduł serializacji Markdown — konwersja notatek do formatu pliku i powrotna analiza zawartości.
Moduł interfejsu użytkownika — formularz tworzenia notatki oraz lista i podgląd notatek.
Testy jednostkowe serializacji i modelu — format daty, polskie znaki, wielolinijkowa treść i kolejność.
Testy integracyjne operacji plikowych — tworzenie pliku, odczyt po ponownym uruchomieniu i zapis bez utraty danych.
Testy kryteriów akceptacji — osobne scenariusze dla K1–K5.
Pliki konfiguracji narzędzi i zależności — zależne od wybranej technologii.
Nie można sensownie zaprojektować nazwy konkretnego pliku interfejsu lub języka bez odpowiedzi na pytanie o platformę i stos technologiczny.

2. Szczegóły implementacyjne, które powinny trafić do planu
Z sekcji „Co robi” i „Kryteria akceptacji” wynika kilka decyzji implementacyjnych:

Lokalizacja pliku notatki.md, mimo że specyfikacja mówi tylko „w folderze projektu”.
Kodowanie pliku dla polskich znaków.
Kolejność i dodawanie nowych wpisów na początek pliku.
Sposób zapisania pustych linii między wpisami.
Format nagłówka daty i tytułu.
Odczyt i parsowanie Markdown przy każdym uruchomieniu.
Mechanizm zapisu do czasu zakończenia operacji oraz sposób obsługi błędów.
Odświeżanie listy bez ponownego uruchamiania programu.
Zachowanie daty i godziny, gdy program odczytuje istniejące wpisy.
Sposób prezentacji listy i treści w interfejsie.
Zachowanie wielolinijkowej treści podczas zapisu i ponownego odczytu.
Polityka tworzenia brakującego pliku i obsługi uszkodzonych danych.
Decyzja 0001 — choć nie jest częścią tego przeglądu, specyfikacja odwołuje się do niej w punkcie 8 sekcji „Co robi”.
3. Wymagania niejasne lub niekompletne
Pusty tytuł i pusta treść

Sekcja „Do ustalenia” zawiera osobne przypadki tytułu lub treści bez drugiego pola.
Nie wiadomo, co jest wymagane dla każdej kombinacji.
Pojęcie pustego pola

Nie określono, czy białe znaki, tabulatory i wielokrotne odstępy liczą się jako pusto.
Format danych

Nie podano pełnych zasad Markdownu, mimo odwołania do decyzji 0001.
Nie opisano używania znaku #, em dash, separatorów, kodowania ani końców linii.
Nie wiadomo, jak zapisywać tytuł zawierający znak em dash lub nagłówki Markdown.
Lokalizacja pliku

„Folder projektu” nie wskazuje, czy chodzi o katalog repozytorium, katalog uruchamiania, katalog aplikacji, katalog użytkownika czy katalog dokumentów.
Obsługa istnienia i błędów pliku

Nie określono, co zrobić, gdy notatki.md nie istnieje.
Brakuje zasad działania przy pliku pustym, uszkodzonym lub zapisanym w innym kodowaniu.
Nie opisano ograniczeń rozmiaru pliku ani liczbę obsługiwanych notatek.
Zapis równoległy

Sekcja „Do ustalenia” pyta o otwarcie pliku przez inną aplikację, ale nie podaje oczekiwanego zachowania.
Nie wiadomo, czy program ma ponawiać zapis, kończyć operację czy ostrzec użytkownika.
Niezawodny zapis

K3 wymaga zachowania danych, ale nie określa techniki ani dopuszczalnego częściowego zaktualizowania pliku.
Nie wiadomo, czy należy zachować kopię zapasową, tymczasowy plik albo dziennik.
Znaczniki czasu

Nie określono strefy czasowej ani sposobu obsługi zmiany zegara.
Nie opisano działania przy dwóch notatkach utworzonych w tej samej sekundzie.
Interfejs

Nie określono elementów sterujących ani sposobu wybierania notatki.
Nie wiadomo, czy lista ma pokazywać tylko tytuły, datę i fragment treści.
Sekcja „Do ustalenia” nie definiuje komunikatu o pustej notatce ani komunikatu o błędzie.
Wymagania dotyczące wydajności i natychmiastowości

„Natychmiast” nie ma mierzalnego progu ani ograniczeń czasowych.
Platforma i język interfejsu

Konstytucja przewiduje jedną osobę i działanie lokalnie, ale specyfikacja nie wskazuje systemu operacyjnego ani jakich bibliotek/frameworków można użyć.
Sama obecność polskich znaków nie pokazuje, że cały interfejs jest po polsku.
4. Pytania przed rozpoczęciem budowy
Jaki system operacyjny i jaki środowisko uruchomieniowe są docelowe?
Czy formularz powinien dopuścić notatkę z tytułem, ale bez treści?
Czy formularz powinien dopuścić notatkę z treścią, ale bez tytułu?
Czy pola zawierające tylko białe znaki mają być traktowane jako puste?
Czy notatki.md ma znajdować się obok pliku wykonywalnego, w katalogu projektu, czy w katalogu użytkownika?
Jakie kodowanie i końce linii mają być używane?
Jak dokładnie Markdown z decyzji 0001 reprezentuje tytuł, datę i wielolinijkową treść?
Jak należy obsłużyć notatki zawierające znaki używane przez format nagłówka?
Co zrobić, gdy plik nie istnieje, jest pusty, uszkodzony lub ma nieoczekiwane nagłówki?
Jak zachować dane przy błędzie dysku, odmowie uprawnień lub jednoczesnej pracy innego programu?
Czy program ma przeprowadzać zapis atomowy i tworzyć plik tymczasowy lub kopię zapasową?
Jakie komunikaty i stan przycisku zapisu oczekuje się dla błędów i pustych pól?
Czy lista ma zawierać datę i tytuł, czy tylko jeden z tych elementów?
Czy lista i treść mają być dwa osobne widoki, czy część tego samego ekranu?
Czy datę należy pobierać z lokalnego czasu systemowego, a format jest dokładnie RRRR-MM-DD GG:MM?
5. Czy kryteria akceptacji są jednoznaczne?
Nie wszystkie kryteria są w pełni jednoznaczne.

K1: przepis oczekiwanej zawartości jest jasny, ale nie określa interakcji programowej ani zakładanego kodowania pliku.
K2: pozycja i odświeżenie są jednoznaczne, ale „natychmiast” nie ma mierzalnego limitu.
K3: wymóg nieutracenia danych i komunikatu jest jasny, ale metoda symulacji błędu i zakres dopuszczalnej częściowej zmiany pliku nie są zdefiniowane.
K4: sprawdzenie jest jednoznaczne dla zarówno pustych pól, ale nie dla pól zawierających same białe znaki.
K5: sprawdzenie jest jasne i obejmuje co najmniej trzy notatki.
Zestaw kryteriów można wykonać manualnie lub automatycznie, ale automatyczna weryfikacja wymaga doprecyzowania kodowania, lokalizacji pliku, interfejsu i sposobu symulacji błędu zapisu.

6. Zgodność ze specyfikacją
Nie znaleziono sprzeczności z konstytucją.md:

