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