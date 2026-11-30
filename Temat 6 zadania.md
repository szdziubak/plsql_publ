### Zadania do Tematu 8: Praca z kursorami

**Wymagania wstępne:**
Przed rozpoczęciem zadań, upewnij się, że posiadasz tabelę `employees_copy`. Jeśli nie, utwórz ją:

```sql
CREATE TABLE employees_copy AS SELECT * FROM employees;
```


---

**Zadanie 1: Kursor niejawny i atrybuty (`SQL%FOUND`, `SQL%ROWCOUNT`)**

Napisz anonimowy blok PL/SQL, który podniesie pensję pracownikom w departamencie o `department_id = 50` o 5%. Po wykonaniu operacji `UPDATE`, sprawdź, czy jakikolwiek wiersz został zmodyfikowany, i wyświetl odpowiedni komunikat.

1. W sekcji `BEGIN` wykonaj instrukcję `UPDATE` na tabeli `employees_copy`.
2. Bezpośrednio po `UPDATE`, użyj instrukcji `IF` oraz atrybutu kursora niejawnego `SQL%FOUND`, aby sprawdzić, czy operacja się powiodła.
3. Jeśli `SQL%FOUND` zwróci `TRUE`, wyświetl komunikat: `Zaktualizowano [liczba] pracowników.` (użyj `SQL%ROWCOUNT`).
4. Jeśli zwróci `FALSE`, wyświetl: `Żaden pracownik nie został zaktualizowany.`.
5. Zakończ blok poleceniem `ROLLBACK;`.

**Zadanie 2: Kursor jawny - podstawy (`DECLARE`, `OPEN`, `FETCH`, `CLOSE`)**

Napisz anonimowy blok PL/SQL, który ręcznie pobierze i wyświetli dane **pierwszych dwóch** pracowników z departamentu o `department_id = 90`.

1. Zadeklaruj kursor jawny `c_it_emps`, który wybierze `first_name` i `last_name` pracowników z działu 90.
2. Zadeklaruj dwie zmienne, aby przechować pobrane imię i nazwisko.
3. Otwórz kursor (`OPEN`).
4. Pobierz dane pierwszego pracownika (`FETCH`) i wyświetl je.
5. Pobierz dane drugiego pracownika (`FETCH`) i wyświetl je.
6. Pobierz dane trzeciego pracownika (`FETCH`) i wyświetl je.
7. Pobierz dane czwartego pracownika (`FETCH`) i wyświetl je. Zwróć uwagę, jakie wartości zostały zwrócone.
8. Zamknij kursor (`CLOSE`).

**Zadanie 3: Pętla `WHILE` z kursorem jawnym**

Napisz blok PL/SQL, który za pomocą pętli `WHILE` wyświetli wszystkich pracowników, których pensja jest niższa niż 3000.

1. Zadeklaruj kursor `c_low_salary_emps` wybierający `first_name` i `salary` pracowników z pensją `< 3000`.
2. Zadeklaruj rekord `r_emp` o typie `c_low_salary_emps%ROWTYPE`.
3. Otwórz kursor, a następnie wykonaj pierwszy `FETCH` przed wejściem do pętli.
4. Użyj pętli `WHILE c_low_salary_emps%FOUND LOOP` do iteracji po wynikach. W każdej iteracji:
    * Wyświetl imię i pensję pracownika.
    * Wykonaj kolejny `FETCH` na końcu pętli.
5. Zamknij kursor.

**Zadanie 4: Pętla `FOR` z kursorem jawnym**

Przepisz rozwiązanie z Zadania 3, tym razem używając pętli kursorowej `FOR`. Jest to znacznie prostszy i bezpieczniejszy sposób. Pamiętaj, że w tej metodzie nie używa się `OPEN`, `FETCH` ani `CLOSE`.

**Oczekiwany wynik dla zadań 3 i 4:**

```
Imię: TJ, Pensja: 2100
Imię: Jason, Pensja: 2200
... (i tak dalej dla wszystkich pasujących)
```

**Zadanie 5: Atrybuty kursora jawnego (`%ISOPEN`, `%NOTFOUND`, `%ROWCOUNT`)**

Napisz blok PL/SQL, który użyje pętli `LOOP` do wyświetlenia maksymalnie 5 pracowników z działu 80, jednocześnie demonstrując użycie atrybutów kursora.

1. Zadeklaruj kursor `c_sales_emps` dla pracowników z działu 80.
2. Przed otwarciem kursora, użyj `IF NOT c_sales_emps%ISOPEN THEN ...`, aby upewnić się, że nie jest on już otwarty.
3. Wewnątrz pętli `LOOP`:
    * Pobierz dane (`FETCH`).
    * Użyj `EXIT WHEN c_sales_emps%NOTFOUND OR c_sales_emps%ROWCOUNT > 5;` jako warunku wyjścia.
    * Wyświetl numer wiersza (`%ROWCOUNT`) oraz imię i nazwisko pracownika.
4. Po pętli, użyj `IF c_sales_emps%ISOPEN THEN ...`, aby bezpiecznie zamknąć kursor.

**Zadanie 6: Blokowanie wierszy (`FOR UPDATE`)**

Napisz blok PL/SQL, który podniesie pensje wszystkim pracownikom o `job_id = 'ST_CLERK'` o 100, używając kursora z blokadą wierszy.

1. Zadeklaruj kursor `c_clerks`, który wybierze `employee_id` i `salary` dla pracowników o `job_id = 'ST_CLERK'`. Dodaj klauzulę `FOR UPDATE OF salary` na końcu zapytania, aby zablokować modyfikowane wiersze.
2. Użyj pętli `FOR` do iteracji po wynikach kursora.
3. Wewnątrz pętli wykonaj instrukcję `UPDATE` na tabeli `employees_copy`, która podniesie pensję dla bieżącego pracownika (`WHERE employee_id = ...`).
4. Na końcu bloku zatwierdź transakcję za pomocą `COMMIT;`.

**Zadanie 7: Modyfikacja bieżącego wiersza (`WHERE CURRENT OF`)**

Przepisz rozwiązanie z Zadania 6 w bardziej wydajny sposób, używając `WHERE CURRENT OF`.

1. Zadeklaruj kursor `c_clerks` tak jak poprzednio, z klauzulą `FOR UPDATE`.
2. W pętli `FOR`, zamiast standardowego `UPDATE` z warunkiem `WHERE employee_id = ...`, użyj:

```plsql
UPDATE employees_copy SET salary = salary + 100 WHERE CURRENT OF c_clerks;
```

3. Zatwierdź transakcję (`COMMIT;`).

**Zadanie 8: Kursory referencyjne (`REF CURSOR`)**

Napisz procedurę, która przyjmuje nazwę tabeli jako parametr i dynamicznie wyświetla jej zawartość. Użyj do tego słabo typowanego kursora referencyjnego (`SYS_REFCURSOR`).

1. Stwórz procedurę `print_table_data` z jednym parametrem wejściowym `p_table_name` typu `VARCHAR2`.
2. Wewnątrz procedury zadeklaruj:
    * Zmienną kursorową `rc_data` typu `SYS_REFCURSOR`.
    * Rekord `r_emp` typu `employees%ROWTYPE`.
    * Zmienną `v_dynamic_sql` typu `VARCHAR2`.
3. W sekcji `BEGIN`:
    * Zbuduj dynamiczne zapytanie: `v_dynamic_sql := 'SELECT * FROM ' || p_table_name;`.
    * Otwórz kursor referencyjny dla tego zapytania: `OPEN rc_data FOR v_dynamic_sql;`.
    * Użyj pętli `LOOP` z `FETCH` i `EXIT WHEN`, aby przetworzyć i wyświetlić imię i nazwisko każdego pracownika.
    * Zamknij kursor.
4. Przetestuj procedurę, wywołując ją dla tabeli `'employees'` oraz `'employees_copy'`.

[^1]: skrypt.txt

