## Zadanie 4.4 – Cztery pliki i trzy poziomy SDD

### Cztery pliki w pętli SDD

1. constitution.md – określa zasady i ograniczenia projektu.
2. spec.md – opisuje wymagania i działanie programu.
3. plan.md – przedstawia plan realizacji projektu.
4. tasks.md – zawiera listę zadań do wykonania.

### Nazwy w dwóch narzędziach

**Spec Kit:**
- constitution.md
- spec.md
- plan.md
- tasks.md

**Kiro:**
- product.md, tech.md, structure.md
- requirements.md
- design.md
- tasks.md

### Trzy poziomy według Birgitty Böckeler

1. Spec-first – najpierw powstaje specyfikacja, która jest wykorzystywana podczas pracy z AI.
2. Spec-anchored – specyfikacja pozostaje w projekcie po zakończeniu zadania i służy do dalszego rozwoju.
3. Spec-as-source – specyfikacja staje się głównym plikiem źródłowym, z którego generowany jest kod.

**Poziom mojego projektu: Spec-first.**

Mój projekt znajduje się na poziomie spec-first, ponieważ specyfikacja powstaje przed rozpoczęciem programowania i jest wykorzystywana jako podstawa pracy z asystentem AI.


## Zadanie 4.5 – Szablon obok specyfikacji

Po porównaniu mojej specyfikacji z szablonem Spec Kit wybrałem dwie sekcje:

### 1. User Scenarios & Testing

**Decyzja: NIE DOPISYWAĆ.**

**Powód:** Specyfikacja projektu zawiera już opis działania notatnika oraz kryteria akceptacji. Dodanie kolejnej sekcji powielałoby istniejące informacje i nie wnosiłoby istotnych zmian.

### 2. Edge Cases

**Decyzja: DOPISAĆ.**

**Powód:** Warto uwzględnić nietypowe sytuacje, takie jak:
- Próba zapisania notatki bez tytułu.
- Próba zapisania notatki bez treści.
- Brak dostępu do pliku podczas zapisywania.
- Nieprawidłowe dane w pliku z notatkami.

Dopisanie tej sekcji pozwoli dokładniej określić zachowanie programu w przypadku błędów i nietypowych sytuacji.

### Wniosek

Nie wszystkie elementy gotowego szablonu muszą zostać przeniesione do specyfikacji. Należy wybierać tylko te, które rzeczywiście poprawiają opis wymagań projektu.

## Zadanie 4.6 – Analiza planu implementacji

### Cel
Przygotowanie planu implementacji aplikacji Notatnik na podstawie istniejącej specyfikacji oraz konstytucji projektu.

### Plan implementacji

1. **Analiza dokumentacji**
   - Zapoznanie się z `konstytucja.md`.
   - Przeanalizowanie `specs/001-notatnik/spec.md`.
   - Sprawdzenie wymagań i kryteriów akceptacji.

2. **Przygotowanie struktury projektu**
   - Utworzenie wymaganych plików i katalogów.
   - Rozdzielenie logiki aplikacji od interfejsu użytkownika.
   - Przygotowanie miejsca przechowywania notatek.

3. **Implementacja funkcjonalności**
   - Dodawanie nowych notatek.
   - Edytowanie istniejących notatek.
   - Wyświetlanie listy zapisanych notatek.
   - Zapisywanie notatek do pliku.
   - Odczytywanie notatek po ponownym uruchomieniu aplikacji.

4. **Obsługa błędów i przypadków brzegowych**
   - Blokowanie zapisu pustych notatek.
   - Obsługa nieprawidłowych danych.
   - Obsługa błędów odczytu i zapisu plików.
   - Zachowanie wcześniejszych danych w przypadku nieudanego zapisu.

5. **Testowanie**
   - Sprawdzenie poprawności dodawania i edycji notatek.
   - Sprawdzenie trwałości zapisanych danych.
   - Sprawdzenie polskich znaków.
   - Sprawdzenie kolejności wyświetlania notatek.
   - Weryfikacja kryteriów akceptacji ze specyfikacji.

### Porównanie planu ze specyfikacją

Plan implementacji uwzględnia najważniejsze wymagania opisane w specyfikacji. Poszczególne etapy są uporządkowane tak, aby najpierw przygotować strukturę projektu, następnie zaimplementować funkcjonalności, a na końcu przeprowadzić testy.

Konstytucja projektu powinna być przestrzegana na każdym etapie pracy. Plan nie zastępuje specyfikacji, lecz pomaga przełożyć jej wymagania na konkretne zadania.

### Wniosek

Przygotowany plan jest zgodny z założeniami projektu. Pozwala realizować implementację etapami i kontrolować, czy wszystkie wymagania specyfikacji zostały spełnione.


## Zadanie 4.7 – Przejście na model Spec-anchored

### Cel
Określenie zmian potrzebnych do przejścia z modelu Spec-first na model Spec-anchored.

### Obecny sposób pracy

W modelu Spec-first specyfikacja jest przygotowywana przed rozpoczęciem implementacji. Następnie służy jako punkt odniesienia podczas tworzenia aplikacji, ale nie musi być regularnie aktualizowana.

### Proponowane zmiany

Aby przejść na model Spec-anchored, należy:

1. Traktować specyfikację jako stały punkt odniesienia podczas całego procesu tworzenia aplikacji.
2. Aktualizować `specs/001-notatnik/spec.md` za każdym razem, gdy zmieniają się wymagania projektu.
3. Przed rozpoczęciem nowych funkcjonalności sprawdzać ich zgodność ze specyfikacją.
4. Aktualizować plan i zadania implementacyjne po wprowadzeniu zmian.
5. Dokumentować ważne decyzje projektowe w katalogu `decyzje`.
6. Sprawdzać, czy gotowa implementacja nadal spełnia kryteria akceptacji.

### Korzyści

- Mniejsze ryzyko rozbieżności między dokumentacją a kodem.
- Łatwiejsze wprowadzanie zmian.
- Lepsza kontrola nad rozwojem aplikacji.
- Większa przewidywalność pracy.
- Łatwiejsze wykrywanie błędów i brakujących funkcjonalności.

### Wniosek

Przejście na model Spec-anchored polega przede wszystkim na regularnym wykorzystywaniu i aktualizowaniu specyfikacji podczas całego procesu implementacji. Dzięki temu dokumentacja pozostaje aktualna i odzwierciedla rzeczywisty stan projektu.