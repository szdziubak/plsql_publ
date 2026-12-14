### Zadania do Tematu 12: Dynamiczny SQL i PL/SQL

**Wymagania wstępne:**
Przed rozpoczęciem zadań, upewnij się, że posiadasz tabelę `employees_copy`. Jeśli nie, utwórz ją:

```sql
CREATE TABLE employees_copy AS SELECT * FROM employees;
```


---

**Zadanie 1: Dynamiczne SQL (polecenie DDL)**

Napisz procedurę `ADD_COLUMN_DYNAMIC`, która dynamicznie dodaje nową kolumnę do dowolnej wskazanej tabeli. Jest to klasyczny przykład użycia dynamicznego SQL, ponieważ instrukcji `ALTER TABLE` nie można użyć bezpośrednio w PL/SQL.

1. Utwórz procedurę `ADD_COLUMN_DYNAMIC`, która przyjmuje trzy parametry:
    * `p_table_name IN VARCHAR2` (nazwa tabeli)
    * `p_column_name IN VARCHAR2` (nazwa nowej kolumny)
    * `p_column_spec IN VARCHAR2` (specyfikacja kolumny, np. `VARCHAR2(50) DEFAULT 'N/A'`)
2. W ciele procedury, połącz te parametry w jeden ciąg znaków, tworząc kompletną instrukcję `ALTER TABLE ... ADD ...`.
3. Użyj `EXECUTE IMMEDIATE`, aby wykonać zbudowaną dynamicznie instrukcję.

**Testowanie:**
Wywołaj procedurę, aby dodać kolumnę `status` o typie `VARCHAR2(20)` z wartością domyślną `'ACTIVE'` do tabeli `employees_copy`. Po wykonaniu, sprawdź strukturę tabeli za pomocą `DESC employees_copy`.

**Przykład wywołania:**

```plsql
BEGIN
    ADD_COLUMN_DYNAMIC('employees_copy', 'status', 'VARCHAR2(20) DEFAULT ''ACTIVE''');
END;
/
```

*Wskazówka: Zwróć uwagę na podwójne apostrofy `''` wewnątrz ciągu znaków, aby poprawnie przekazać tekst 'ACTIVE'.*

---

**Zadanie 2: Dynamiczne SQL ze zmiennymi bindowanymi (`USING`)**

Napisz procedurę `UPDATE_SALARY_FOR_JOB`, która dynamicznie zaktualizuje pensje dla pracowników na określonym stanowisku. Aby zapobiec atakom SQL Injection, wartości muszą być przekazane za pomocą zmiennych bindowanych.

1. Utwórz procedurę `UPDATE_SALARY_FOR_JOB`, która przyjmuje dwa parametry:
    * `p_job_id IN VARCHAR2`
    * `p_increase_amount IN NUMBER`
2. W ciele procedury, zbuduj dynamiczną instrukcję `UPDATE` dla tabeli `employees_copy`. Instrukcja powinna wyglądać mniej więcej tak: `UPDATE employees_copy SET salary = salary + :1 WHERE job_id = :2`.
3. Użyj `EXECUTE IMMEDIATE` z klauzulą `USING`, aby bezpiecznie przekazać wartości `p_increase_amount` i `p_job_id` do zapytania.
4. Wyświetl liczbę zaktualizowanych wierszy, wykorzystując atrybut `SQL%ROWCOUNT`.

**Testowanie:**
Wywołaj procedurę, aby podnieść pensje wszystkim pracownikom na stanowisku `'ST_CLERK'` o `500`.

**Przykład wywołania:**

```plsql
BEGIN
    UPDATE_SALARY_FOR_JOB('ST_CLERK', 500);
END;
/
```


---

**Zadanie 3: Dynamiczny blok PL/SQL**

Napisz uniwersalną funkcję `GET_ROW_COUNT`, która policzy liczbę wierszy w dowolnej tabeli, spełniających określony, dynamiczny warunek. Funkcja ma to zrobić, wykonując dynamicznie cały blok PL/SQL.

1. Utwórz funkcję `GET_ROW_COUNT`, która przyjmuje dwa parametry:
    * `p_table_name IN VARCHAR2`
    * `p_where_condition IN VARCHAR2` (np. `'department_id = 90'`)
2. Funkcja powinna zwracać `NUMBER`.
3. W ciele funkcji, zbuduj dynamiczny blok PL/SQL w postaci ciągu znaków. Blok ten powinien:
    * Wykonać zapytanie `SELECT COUNT(*) INTO ...` na tabeli przekazanej w `p_table_name` z warunkiem z `p_where_condition`.
    * Przypisać wynik do zmiennej bindowanej, która będzie parametrem `OUT`.
    * Schemat bloku: `'BEGIN SELECT COUNT(*) INTO :1 FROM ' || p_table_name || ' WHERE ' || p_where_condition || '; END;'`
4. Użyj `EXECUTE IMMEDIATE ... INTO ...` lub `EXECUTE IMMEDIATE ... USING OUT ...` (w zależności od podejścia), aby wykonać dynamiczny blok i pobrać z niego wynik.
5. Zwróć policzoną liczbę wierszy.

**Testowanie:**
Wywołaj funkcję w bloku anonimowym, aby policzyć:

* Ilu pracowników pracuje w departamencie o `department_id = 50`.
* Ilu pracowników zarabia więcej niż 10000.

**Przykład wywołania:**

```plsql
DECLARE
    v_count NUMBER;
BEGIN
    v_count := GET_ROW_COUNT('employees', 'department_id = 50');
    DBMS_OUTPUT.PUT_LINE('Liczba pracowników w dziale 50: ' || v_count);
    
    v_count := GET_ROW_COUNT('employees', 'salary > 10000');
    DBMS_OUTPUT.PUT_LINE('Liczba pracowników z pensją > 10000: ' || v_count);
END;
/
```

[^1]: skrypt.txt

