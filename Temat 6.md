## Temat 6: Kursory

W PL/SQL istnieje ścisła współpraca między silnikiem proceduralnym a silnikiem SQL. Kursor to wskaźnik do prywatnego obszaru pamięci w Oracle, nazywanego obszarem kontekstowym (context area), który jest używany do przetwarzania zapytań SQL[^4]. Przechowuje on informacje o zapytaniu oraz jego zbiór wynikowy, zwany zbiorem aktywnym (active set)[^4].

Standardowe zapytanie `SELECT ... INTO` działa poprawnie tylko wtedy, gdy zwraca dokładnie jeden wiersz. W przeciwnym razie zgłasza wyjątek `NO_DATA_FOUND` lub `TOO_MANY_ROWS`[^5]. Aby przetwarzać zapytania zwracające wiele wierszy (lub zero wierszy), należy użyć kursorów[^4].

Wyróżniamy dwa rodzaje kursorów[^4][^5]:

* **Kursory niejawne (Implicit Cursors)**: Tworzone automatycznie przez Oracle dla każdej instrukcji DML (`INSERT`, `UPDATE`, `DELETE`) oraz zapytań `SELECT INTO`.
* **Kursory jawne (Explicit Cursors)**: Definiowane przez programistę, aby uzyskać pełną kontrolę nad przetwarzaniem zapytań zwracających wiele wierszy[^4][^6].


### Praca z kursorem jawnym

Praca z kursorem jawnym to cykl składający się z czterech kroków: deklaracji, otwarcia, pobierania danych i zamknięcia[^4][^7].

**1. Deklaracja kursora (`DECLARE`)**
Kursor deklaruje się w sekcji `DECLARE` bloku, nadając mu nazwę i przypisując zapytanie `SELECT`[^4][^6].

```plsql
DECLARE
    CURSOR c_emps IS 
        SELECT first_name, last_name, department_name 
        FROM employees
        JOIN departments ON employees.department_id = departments.department_id;
```

**2. Otwarcie kursora (`OPEN`)**
Otwarcie kursora powoduje alokację pamięci, wykonanie zapytania i umieszczenie wskaźnika przed pierwszym wierszem w zbiorze wynikowym[^4][^5].

```plsql
OPEN c_emps;
```

**3. Pobieranie danych (`FETCH`)**
Polecenie `FETCH` pobiera bieżący wiersz ze zbioru wynikowego do zmiennych lub rekordu, a następnie przesuwa wskaźnik na następny wiersz[^4][^7].

```plsql
FETCH c_emps INTO v_first_name, v_last_name, v_department_name;
```

**4. Zamknięcie kursora (`CLOSE`)**
Zamknięcie kursora zwalnia zaalokowaną pamięć. Jest to bardzo ważny krok, aby uniknąć wycieków pamięci[^4][^7].

```plsql
CLOSE c_emps;
```

**Przykład pełnego cyklu (ręczne pobieranie):**

```plsql
DECLARE
    CURSOR c_emps IS SELECT first_name, last_name FROM employees;
    v_first_name employees.first_name%TYPE;
    v_last_name  employees.last_name%TYPE;
BEGIN
    OPEN c_emps;
    
    FETCH c_emps INTO v_first_name, v_last_name; -- Pobranie 1. wiersza
    DBMS_OUTPUT.PUT_LINE(v_first_name || ' ' || v_last_name);
    
    FETCH c_emps INTO v_first_name, v_last_name; -- Pobranie 2. wiersza
    DBMS_OUTPUT.PUT_LINE(v_first_name || ' ' || v_last_name);
    
    CLOSE c_emps;
END;
/
```

Aby przetworzyć wszystkie wiersze, ręczne wywoływanie `FETCH` zastępuje się pętlą.

### Pętla kursorowa `FOR`

Pętla kursorowa `FOR` to najprostszy i najbezpieczniejszy sposób iteracji po wynikach zapytania. Automatyzuje ona cały cykl pracy z kursorem: niejawnie otwiera kursor, w każdej iteracji pobiera jeden wiersz do automatycznie zadeklarowanego rekordu, a na końcu automatycznie zamyka kursor (nawet jeśli wystąpi błąd)[^8][^9][^10].

**Kluczowe zalety:**

* **Prostota**: Nie ma potrzeby jawnego używania `OPEN`, `FETCH` i `CLOSE`[^9][^10].
* **Bezpieczeństwo**: Kursor jest zawsze zamykany, co zapobiega błędom i wyciekom pamięci[^8].
* **Czytelność**: Kod jest znacznie krótszy i bardziej przejrzysty.

**Składnia:**

```plsql
FOR nazwa_rekordu IN nazwa_kursora LOOP
   -- operacje na rekordzie: nazwa_rekordu.kolumna
END LOOP;
```

* `nazwa_rekordu` jest niejawnie deklarowana jako rekord o typie `nazwa_kursora%ROWTYPE`[^8][^9].

**Przykład z jawnym kursorem:**

```plsql
DECLARE
    CURSOR c_emps IS 
        SELECT * FROM employees WHERE department_id = 20;
BEGIN
    -- Pętla automatycznie zarządza kursorem c_emps
    FOR r_emp IN c_emps LOOP
        DBMS_OUTPUT.PUT_LINE(r_emp.first_name || ' ' || r_emp.last_name);
    END LOOP;
END;
/
```

**Przykład z kursorem niejawnym (inline):**
Można również umieścić zapytanie `SELECT` bezpośrednio w pętli `FOR`, bez wcześniejszego deklarowania kursora[^11][^12].

```plsql
BEGIN
    FOR r_emp IN (SELECT * FROM employees WHERE department_id = 20) LOOP
        DBMS_OUTPUT.PUT_LINE(r_emp.first_name || ' ' || r_emp.last_name);
    END LOOP;
END;
/
```

[^1]: http://www.cs.put.poznan.pl/kjankiewicz/ntpd/PLSQL-wprowadzenie.pdf

[^2]: https://www.tutorialspoint.com/plsql/plsql_goto_statement.htm

[^3]: http://www.cs.put.poznan.pl/mwojciechowski/slides/bd/PLSQL.pdf

[^4]: https://www.tutorialspoint.com/plsql/plsql_cursors.htm

[^5]: https://www.oracletutorial.com/plsql-tutorial/plsql-cursor/

[^6]: https://plsql-tutorial.com/plsql-explicit-cursors.htm

[^7]: https://way2tutorial.com/plsql/plsql-explicit-cursor.php

[^8]: https://docs.oracle.com/en/database/oracle/oracle-database/21/lnpls/cursor-FOR-LOOP-statement.html

[^9]: https://www.ibm.com/docs/en/db2/12.1.0?topic=plsql-cursor-variant-statement

[^10]: https://www.ibm.com/docs/en/db2/11.5?topic=plsql-cursor-variant-statement

[^11]: skrypt.txt

[^12]: https://blogs.oracle.com/connect/post/working-with-cursors

[^13]: https://docs.oracle.com/en/database/oracle/oracle-database/21/lnpls/GOTO-statement.html

[^14]: https://way2tutorial.com/plsql/plsql-cursor-for-loop.php

[^15]: https://www.plsqltutorial.com/plsql-goto/

[^16]: http://andrzejklusiewicz.blogspot.com/2010/11/kurs-orace-plsql-instrukcja-goto.html

[^17]: https://docs.oracle.com/en/database/oracle/oracle-database/18/lnpls/GOTO-statement.html

[^18]: https://www.ibm.com/docs/no/db2/11.5.x?topic=procedures-goto-statement-in-sql

[^19]: https://www.oracletutorial.com/plsql-tutorial/plsql-goto/

[^20]: https://theintactone.com/2018/12/10/dbms-u3-topic-5-pl-sql-go-to-statements/

[^21]: https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/explicit-cursor-declaration-and-definition.html

[^22]: https://docs.oracle.com/cd/B28359_01/appdev.111/b28370/explicit_cursor.htm

[^23]: https://www.cs.put.poznan.pl/wandrzejewski/wp-content/uploads/bd/BD-1st-2.4-lab12.tresc-1.1-kolor.pdf

[^25]: https://dev.to/mrcaption49/cursor-in-plsql-best-explanation-bgb

[^26]: https://docs.oracle.com/en/database/other-databases/timesten/22.1/plsql-developer/use-cursors-pl-sql-programs.html

[^27]: https://stackoverflow.com/questions/53984561/how-do-i-loop-through-a-cursor-in-plsql

[^28]: https://www.ibm.com/docs/pl/db2/11.5?topic=plsql-cursor-variant-statement



### Ręczna obsługa kursora: pętle `LOOP` i `WHILE`

Chociaż pętla kursorowa `FOR` jest najprostsza, pełne zrozumienie mechanizmu kursorów wymaga poznania ręcznej obsługi za pomocą pętli `LOOP` i `WHILE`. Ten proces zawsze składa się z czterech kroków: deklaracji, otwarcia, pobierania danych w pętli i zamknięcia[^1]. Do sterowania pętlą wykorzystuje się atrybuty kursorów[^2].

#### Atrybuty kursorów

Każdy kursor, zarówno jawny, jak i niejawny, posiada atrybuty, które dostarczają informacji o jego stanie. Pozwalają one kontrolować przebieg pętli i unikać błędów[^3][^4].

* **`%ISOPEN`**: Zwraca `TRUE`, jeśli kursor jest otwarty; w przeciwnym razie `FALSE`. Użyteczny do sprawdzania, czy kursor nie został już otwarty, zanim spróbujemy go otworzyć[^4][^2].
* **`%FOUND`**: Zwraca `TRUE`, jeśli ostatnia operacja `FETCH` pomyślnie pobrała wiersz. Przed pierwszym `FETCH` zwraca `NULL`[^3][^4].
* **`%NOTFOUND`**: Jest logicznym przeciwieństwem `%FOUND`. Zwraca `TRUE`, jeśli ostatnia operacja `FETCH` nie znalazła już żadnego wiersza. Jest to najczęstszy warunek wyjścia z pętli kursorowej[^3][^2].
* **`%ROWCOUNT`**: Zwraca liczbę wierszy pobranych *do tej pory* przez kursor. Przed pierwszym `FETCH` wartość wynosi 0[^5][^4].

| Zdarzenie w kursorze | `%ISOPEN` | `%FOUND` | `%NOTFOUND` | `%ROWCOUNT` |
| :-- | :-- | :-- | :-- | :-- |
| Przed `OPEN` | `FALSE` | `INVALID_CURSOR` | `INVALID_CURSOR` | `INVALID_CURSOR` |
| Po `OPEN` | `TRUE` | `NULL` | `NULL` | 0 |
| Po udanym `FETCH` | `TRUE` | `TRUE` | `FALSE` | (liczba pobranych wierszy) |
| Po ostatnim `FETCH` | `TRUE` | `FALSE` | `TRUE` | (łączna liczba wierszy) |
| Po `CLOSE` | `FALSE` | `INVALID_CURSOR` | `INVALID_CURSOR` | `INVALID_CURSOR` |

#### Przykład z pętlą `LOOP`

To najbardziej podstawowy sposób iteracji, wymagający jawnego warunku wyjścia[^6].

```plsql
DECLARE
    CURSOR c_emps IS SELECT first_name, last_name FROM employees WHERE department_id = 30;
    v_emp c_emps%ROWTYPE;
BEGIN
    OPEN c_emps;
    LOOP
        FETCH c_emps INTO v_emp;
        -- Warunek wyjścia: zakończ pętlę, gdy FETCH nie znajdzie już wiersza
        EXIT WHEN c_emps%NOTFOUND; 
        
        DBMS_OUTPUT.PUT_LINE('Pracownik: ' || v_emp.first_name || ' ' || v_emp.last_name);
    END LOOP;
    
    DBMS_OUTPUT.PUT_LINE('Pobrano łącznie ' || c_emps%ROWCOUNT || ' wierszy.');
    CLOSE c_emps;
END;
/
```


#### Przykład z pętlą `WHILE`

Pętla `WHILE` sprawdza warunek na początku każdej iteracji. Wymaga to wykonania pierwszego `FETCH` przed wejściem do pętli[^6].

```plsql
DECLARE
    CURSOR c_emps IS SELECT first_name, last_name FROM employees WHERE department_id = 50;
    v_emp c_emps%ROWTYPE;
BEGIN
    OPEN c_emps;
    FETCH c_emps INTO v_emp; -- Inicjalne pobranie danych
    
    -- Pętla wykonuje się, dopóki FETCH znajduje wiersze
    WHILE c_emps%FOUND LOOP 
        DBMS_OUTPUT.PUT_LINE('Pracownik: ' || v_emp.first_name || ' ' || v_emp.last_name);
        FETCH c_emps INTO v_emp; -- Pobranie kolejnego wiersza na końcu iteracji
    END LOOP;
    
    CLOSE c_emps;
END;
/
```


### Zaawansowane techniki pracy z kursorami

#### Blokowanie wierszy: `FOR UPDATE`

Klauzula `FOR UPDATE` dodana na końcu zapytania w deklaracji kursora służy do blokowania wierszy, które zostaną zwrócone przez kursor. Blokada jest zakładana na poziomie wiersza w momencie jego pobrania (`FETCH`) i zwalniana po zakończeniu transakcji (`COMMIT` lub `ROLLBACK`).

**Cel:** Zapobiega modyfikacji tych samych danych przez inne sesje, dopóki bieżąca transakcja nie zostanie zakończona. Inne sesje mogą odczytywać dane, ale nie mogą ich zmieniać ani blokować[^7][^8].

```plsql
-- Deklaracja kursora, który zablokuje wiersze w tabeli employees_copy
DECLARE
    CURSOR c_emps IS 
        SELECT employee_id, salary FROM employees_copy
        WHERE department_id = 30
        FOR UPDATE OF salary; -- Blokada zakładana tylko na kolumnę salary
BEGIN
    FOR r_emp IN c_emps LOOP
        -- Logika biznesowa
        UPDATE employees_copy SET salary = r_emp.salary * 1.10
        WHERE employee_id = r_emp.employee_id;
    END LOOP;
    COMMIT; -- Zwolnienie blokad
END;
/
```


#### Modyfikacja bieżącego wiersza: `WHERE CURRENT OF`

Klauzula `WHERE CURRENT OF` jest rozszerzeniem PL/SQL dla instrukcji `UPDATE` i `DELETE`. Pozwala ona na modyfikację lub usunięcie ostatnio pobranego wiersza z kursora bez potrzeby ponownego wyszukiwania go po kluczu głównym[^9].

**Wymaganie:** Kursor musi być zadeklarowany z klauzulą `FOR UPDATE`[^7][^8].

**Zalety:**

* **Wydajność:** Jest to najszybszy sposób modyfikacji danych w pętli kursorowej, ponieważ Oracle operuje bezpośrednio na `ROWID` zablokowanego wiersza[^6].
* **Prostota i bezpieczeństwo:** Eliminuje potrzebę powtarzania warunków `WHERE` z zapytania kursora, co zmniejsza ryzyko pomyłki[^9].

```plsql
DECLARE
    CURSOR c_emps IS 
        SELECT employee_id, salary FROM employees_copy
        WHERE department_id = 30 FOR UPDATE;
BEGIN
    FOR r_emp IN c_emps LOOP
        -- Aktualizacja ostatnio pobranego wiersza za pomocą WHERE CURRENT OF
        UPDATE employees_copy 
        SET salary = salary + 100 
        WHERE CURRENT OF c_emps; 
    END LOOP;
END;
/
```


#### Dynamiczne kursory: Reference Cursors (`REF CURSOR`)

Kursor referencyjny (`REF CURSOR`) to typ danych, który przechowuje wskaźnik (referencję) do obszaru roboczego zapytania, a nie samo zapytanie. Pozwala to na dynamiczne przypisywanie różnych zapytań do tej samej zmiennej kursorowej w trakcie działania programu[^10].

Wyróżniamy dwa rodzaje `REF CURSOR`:

* **Silnie typowany (Strong `REF CURSOR`)**: Deklarowany z klauzulą `RETURN`, co oznacza, że może być powiązany tylko z zapytaniami o określonej strukturze (zwracającymi te same kolumny)[^10].
* **Słabo typowany (Weak `REF CURSOR`)**: Deklarowany bez klauzuli `RETURN`. Może być otwarty dla dowolnego zapytania. Wbudowany typ `SYS_REFCURSOR` jest uniwersalnym, słabo typowanym kursorem referencyjnym[^6].

Pętla kursorowa `FOR` nie może być używana z kursorami referencyjnymi, ponieważ wymaga ona jawnego otwarcia, pobierania i zamykania[^6].

**Przykład z silnie typowanym `REF CURSOR`:**

```plsql
DECLARE
    -- 1. Definicja typu silnie typowanego kursora referencyjnego
    TYPE t_emp_ref_cursor IS REF CURSOR RETURN employees%ROWTYPE;
    
    -- 2. Deklaracja zmiennej tego typu
    rc_emps t_emp_ref_cursor;
    r_emp employees%ROWTYPE;
BEGIN
    -- 3. Otwarcie kursora dla pierwszego zapytania
    OPEN rc_emps FOR SELECT * FROM employees WHERE department_id = 50;
    LOOP
        FETCH rc_emps INTO r_emp;
        EXIT WHEN rc_emps%NOTFOUND;
        DBMS_OUTPUT.PUT_LINE('Dział 50: ' || r_emp.first_name);
    END LOOP;
    CLOSE rc_emps;

    -- 4. Ponowne użycie tej samej zmiennej dla innego zapytania o tej samej strukturze
    OPEN rc_emps FOR SELECT * FROM employees WHERE department_id = 80;
    LOOP
        FETCH rc_emps INTO r_emp;
        EXIT WHEN rc_emps%NOTFOUND;
        DBMS_OUTPUT.PUT_LINE('Dział 80: ' || r_emp.first_name);
    END LOOP;
    CLOSE rc_emps;
END;
/
```

[^1]: https://www.tutorialspoint.com/plsql/plsql_cursors.htm

[^2]: https://www.geekinterview.com/question_details/4646

[^3]: https://docs.oracle.com/cd/B12037_01/appdev.101/b10807/13_elems011.htm

[^4]: https://www.ibm.com/docs/en/ias?topic=plsql-cursor-attributes

[^5]: https://docs.oracle.com/cd/B10500_01/appdev.920/a96624/13_elems12.htm

[^6]: skrypt.txt

[^7]: https://stackoverflow.com/questions/66247423/why-we-need-select-for-update-in-oracle-sql

[^8]: https://sql-plsql.blogspot.com/2007/05/oracle-plsql-where-current-of-for.html

[^9]: https://www.geekinterview.com/question_details/4649

[^10]: https://www.oracletutorial.com/plsql-tutorial/plsql-cursor-variables/

[^11]: https://www.oracletutorial.com/plsql-tutorial/plsql-cursor-for-loop/

[^12]: https://forums.oracle.com/ords/apexds/post/for-update-and-for-update-of-in-cursor-9799

[^13]: https://www.techsupper.com/2022/10/working-with-cursors-in-oracle-pl-sql/

[^14]: https://www.youtube.com/watch?v=5WXNBwpGeUw

[^15]: https://docs.intersystems.com/irislatest/csp/docbook/DocBook.UI.Page.cls?KEY=RSQL_wherecurrentof

[^16]: https://www.ibm.com/docs/en/ias?topic=plsql-example-returning-ref-cursor-from-procedure

[^17]: https://way2tutorial.com/plsql/plsql-implicit-cursor.php

[^18]: https://dev.to/mrcaption49/cursor-attributes-in-plsql-3e85

[^19]: https://www.cockroachlabs.com/blog/select-for-update/

[^20]: https://docs.oracle.com/cd/B19306_01/appdev.102/b14261/update_statement.htm

[^21]: https://www.red-gate.com/simple-talk/databases/oracle-databases/a-guide-to-insert-update-and-delete-statements-in-oracle/

