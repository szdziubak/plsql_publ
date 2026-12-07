## Temat 7: Procedury i funkcje

Podprogramy (subprograms) to nazwane bloki PL/SQL, które są kompilowane i przechowywane w bazie danych jako obiekty schematu[^1]. Pozwala to na ich wielokrotne wywoływanie, co promuje reużywalność kodu, modularność i łatwiejsze zarządzanie logiką aplikacji[^2]. Dwa podstawowe typy podprogramów to procedury i funkcje[^3].

### Procedury

Procedura to podprogram zaprojektowany do wykonania określonej akcji lub sekwencji operacji biznesowych[^3][^4]. Procedury nie muszą zwracać wartości, chociaż mogą to robić za pomocą parametrów wyjściowych[^5].

#### Budowa procedury

Procedurę tworzy się za pomocą polecenia `CREATE OR REPLACE PROCEDURE`[^6].

**Składnia:**

```plsql
CREATE [OR REPLACE] PROCEDURE nazwa_procedury
    [(lista_parametrów)]
{IS | AS}
    -- Sekcja deklaracji (zmienne lokalne, kursory, wyjątki)
BEGIN
    -- Sekcja wykonawcza (logika procedury)
EXCEPTION
    -- Sekcja obsługi wyjątków
END [nazwa_procedury];
/
```

* `CREATE OR REPLACE` tworzy nową procedurę lub nadpisuje istniejącą[^1].
* `IS` lub `AS` są używane zamiennie do oddzielenia nagłówka od ciała procedury[^6][^1].
* `lista_parametrów` definiuje argumenty, które procedura może przyjmować[^7].


#### Tryby parametrów

Parametry umożliwiają przekazywanie danych do i z procedury. Każdy parametr ma tryb, który określa jego zachowanie[^4][^8].

* **`IN`** (tryb domyślny): Parametr wejściowy. Jego wartość jest przekazywana *do* procedury i wewnątrz niej traktowana jest jak stała (read-only)[^9][^10].
* **`OUT`**: Parametr wyjściowy. Służy do zwracania wartości *z* procedury do środowiska wywołującego. Wewnątrz procedury jego wartość początkowa to `NULL` i nie można jej odczytać przed przypisaniem nowej wartości[^9][^10].
* **`IN OUT`**: Parametr wejściowo-wyjściowy. Przekazuje wartość *do* procedury, która może ją zmodyfikować, a nowa wartość jest zwracana na zewnątrz[^11][^9].

**Przykład procedury z parametrami:**
Poniższa procedura dodaje nowe stanowisko (`job`) do tabeli, używając parametrów wejściowych oraz wartości domyślnych[^3].

```plsql
CREATE OR REPLACE PROCEDURE add_job(
    p_job_id     IN jobs.job_id%TYPE, 
    p_job_title  IN jobs.job_title%TYPE,
    p_min_salary IN jobs.min_salary%TYPE DEFAULT 1000, 
    p_max_salary IN jobs.max_salary%TYPE DEFAULT NULL
) AS
BEGIN
    INSERT INTO jobs (job_id, job_title, min_salary, max_salary)
    VALUES (p_job_id, p_job_title, p_min_salary, p_max_salary);
    
    DBMS_OUTPUT.PUT_LINE('Stanowisko ' || p_job_id || ' zostało dodane.');
EXCEPTION
    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Wystąpił błąd: ' || SQLERRM);
END add_job;
/
```


#### Wywoływanie procedur

Procedury można wywoływać na kilka sposobów[^1]:

* **Z innego bloku PL/SQL:**

```plsql
BEGIN
    add_job('DATA_ENG', 'Data Engineer', 8000, 16000);
END;
/
```

* **Za pomocą komendy `EXECUTE` (lub `EXEC`):**

```sql
EXECUTE add_job('DATA_ENG', 'Data Engineer');
```


**Sposoby przekazywania parametrów:**

* **Notacja pozycyjna**: Argumenty są dopasowywane na podstawie kolejności[^3].

```plsql
add_job('IT_HELPDESK', 'IT Helpdesk', 3000, 5000);
```

* **Notacja nazwana**: Argumenty przypisywane są po nazwie, co pozwala na dowolną kolejność i zwiększa czytelność[^3].

```plsql
add_job(p_job_title => 'IT Helpdesk', p_job_id => 'IT_HELPDESK');
```


### Funkcje

Funkcja to podprogram, którego głównym zadaniem jest przeprowadzenie obliczeń i **zwrócenie pojedynczej wartości** za pomocą słowa kluczowego `RETURN`[^12][^13]. Z tego powodu funkcje mogą być używane bezpośrednio w wyrażeniach SQL[^5].

#### Budowa funkcji

Funkcję tworzy się za pomocą polecenia `CREATE OR REPLACE FUNCTION`[^12].

**Składnia:**

```plsql
CREATE [OR REPLACE] FUNCTION nazwa_funkcji
    [(lista_parametrów)] -- Dobrą praktyką jest używanie tylko parametrów IN[^7]
RETURN typ_danych_zwracanych
{IS | AS}
    -- Sekcja deklaracji
BEGIN
    -- Sekcja wykonawcza
    RETURN wartość_zwracana; -- Musi wystąpić co najmniej raz
EXCEPTION
    -- Sekcja obsługi wyjątków
    RETURN wartość_w_razie_błędu;
END [nazwa_funkcji];
/
```

* `RETURN typ_danych_zwracanych`: Klauzula w nagłówku, która definiuje typ danych wartości, jaką funkcja zwróci[^14]. Jest to obowiązkowe[^8].
* `RETURN wartość_zwracana`: Instrukcja w ciele funkcji, która kończy jej działanie i zwraca wynik[^13].

**Przykład funkcji:**
Poniższa funkcja oblicza średnią pensję dla podanego identyfikatora departamentu[^3].

```plsql
CREATE OR REPLACE FUNCTION get_avg_sal (
    p_dept_id IN departments.department_id%TYPE
) RETURN NUMBER AS
    v_avg_sal NUMBER := 0;
BEGIN
    SELECT AVG(salary)
    INTO v_avg_sal
    FROM employees
    WHERE department_id = p_dept_id;
    
    RETURN v_avg_sal;
EXCEPTION
    WHEN NO_DATA_FOUND THEN
        RETURN 0; -- Zawsze należy zwrócić wartość zgodną z typem w nagłówku
END get_avg_sal;
/
```


#### Wywoływanie funkcji

Ponieważ funkcja zwraca wartość, jej wywołanie jest częścią wyrażenia[^14].

* **W bloku PL/SQL:** Wynik jest zazwyczaj przypisywany do zmiennej[^13].

```plsql
DECLARE
    v_avg_salary NUMBER;
BEGIN
    v_avg_salary := get_avg_sal(p_dept_id => 50);
    DBMS_OUTPUT.PUT_LINE('Średnia pensja: ' || v_avg_salary);
END;
/
```

* **W zapytaniu SQL:** Funkcja może być użyta bezpośrednio w liście `SELECT` lub klauzuli `WHERE`[^5][^15].

```sql
SELECT 
    last_name, 
    salary,
    ROUND(get_avg_sal(department_id)) AS avg_dept_salary
FROM employees;
```


### Procedura vs. Funkcja - kluczowe różnice

| Cecha | Procedura | Funkcja |
| :-- | :-- | :-- |
| **Cel główny** | Wykonanie akcji, operacji biznesowych[^16][^8]. | Przeprowadzenie obliczeń i zwrócenie wyniku[^16][^8]. |
| **Zwracana wartość** | Może zwracać wartości przez parametry `OUT` i `IN OUT`, ale nie jest to obowiązkowe[^5]. | **Musi** zwrócić jedną wartość za pomocą instrukcji `RETURN`[^13][^14]. |
| **Użycie w SQL** | Nie może być wywołana w zapytaniach DML (`SELECT`, `INSERT` etc.)[^5][^17]. | Może być częścią wyrażenia SQL, jeśli nie zawiera instrukcji DML[^5][^8]. |
| **Wywołanie** | Jako samodzielna instrukcja (`nazwa_procedury;` lub `EXEC nazwa_procedury;`)[^1]. | Jako część wyrażenia (np. `zmienna := nazwa_funkcji;`)[^13]. |
| **Transakcje** | Może zawierać instrukcje `COMMIT` i `ROLLBACK`. | Nie powinna zawierać instrukcji `COMMIT` i `ROLLBACK`, ponieważ uniemożliwiłoby to jej użycie w zapytaniach SQL[^17]. |


Lokalne podprogramy to procedury i funkcje zadeklarowane i zdefiniowane w **sekcji deklaracyjnej innego bloku PL/SQL** (bloku anonimowego, innej procedury, funkcji lub pakietu) [^1][^2][^3][^4]. Są one widoczne i mogą być wywoływane **tylko wewnątrz tego bloku**, w którym zostały zadeklarowane [^2][^4].

**Zalety lokalnych podprogramów:**

* **Modularność i enkapsulacja**: Pozwalają na rozbicie złożonej logiki na mniejsze, zarządzalne fragmenty, które są specyficzne dla danego bloku i nie zanieczyszczają globalnej przestrzeni nazw [^2][^4].
* **Widoczność zmiennych nadrzędnych**: Lokalne podprogramy mają dostęp do zmiennych i parametrów zadeklarowanych w bloku nadrzędnym [^2]. Tworzy to hierarchiczną strukturę zasięgu [^2].
* **Łatwość debugowania**: Izolują logikę, co ułatwia testowanie i znajdowanie błędów w konkretnym fragmencie kodu.

**Składnia:**
Lokalny podprogram deklaruje się w sekcji deklaracyjnej (`DECLARE` lub po `IS`/`AS`) bloku nadrzędnego.

```plsql
DECLARE -- lub IS/AS dla procedury/funkcji nadrzędnej
    -- Deklaracje zmiennych bloku nadrzędnego
    v_glowna_zmienna NUMBER := 100;

    -- Deklaracja i definicja lokalnej funkcji
    FUNCTION oblicz_procent (p_wartosc IN NUMBER) RETURN NUMBER IS
    BEGIN
        RETURN p_wartosc * 0.10; -- 10%
    END oblicz_procent;

    -- Deklaracja i definicja lokalnej procedury
    PROCEDURE wyswietl_wynik (p_msg IN VARCHAR2) IS
    BEGIN
        DBMS_OUTPUT.PUT_LINE('WYNIK: ' || p_msg);
    END wyswietl_wynik;

BEGIN
    -- Sekcja wykonawcza bloku nadrzędnego
    DBMS_OUTPUT.PUT_LINE('Główna zmienna: ' || v_glowna_zmienna);

    -- Wywołanie lokalnej funkcji
    wyswietl_wynik('Obliczony procent: ' || oblicz_procent(v_glowna_zmienna));

    -- Możliwość zagnieżdżania podprogramów w podprogramach (subprogram in subprogram)
    DECLARE
        PROCEDURE inner_proc IS
        BEGIN
            DBMS_OUTPUT.PUT_LINE('Jestem w wewnętrznej procedurze. Dostęp do głównej zmiennej: ' || v_glowna_zmienna);
        END inner_proc;
    BEGIN
        inner_proc;
    END;

END;
/
```

**Ważne:** Lokalny podprogram nie jest przechowywany w bazie danych jako osobny obiekt, chyba że jest zagnieżdżony w samodzielnym (standalone) podprogramie lub w podprogramie pakietu [^3][^4].

### Przeciążanie (Overloading)

Przeciążanie (ang. *overloading*) to możliwość definiowania **wielu podprogramów (procedur lub funkcji) o tej samej nazwie** w tym samym bloku, pakiecie lub typie obiektowym [^5][^6]. Oracle PL/SQL rozpoznaje, który podprogram ma zostać wywołany, na podstawie **listy jego parametrów** [^7][^5][^6].

**Reguły przeciążania:**
Podprogramy mogą być przeciążane, jeśli ich formalne parametry różnią się pod względem [^5][^6]:

* **Liczby parametrów** (np. jedna procedura przyjmuje 1 parametr, druga 2).
* **Typów danych parametrów** (np. jedna przyjmuje `NUMBER`, druga `VARCHAR2`).
* **Kolejności typów danych parametrów** (np. `(NUMBER, VARCHAR2)` vs. `(VARCHAR2, NUMBER)`).
* **Typu danych rodzin parametrów** (np. `DATE` vs. `TIMESTAMP` należą do różnych rodzin typów daty/czasu) [^5].

**Czego nie można przeciążać?**

* Parametry nie mogą różnić się tylko nazwami [^5].
* Nie można przeciążać tylko trybem parametru (np. `p IN NUMBER` vs. `p OUT NUMBER`).
* Nie można przeciążać funkcji tylko typem zwracanej wartości.

**Zalety przeciążania:**

* **Poprawia czytelność i intuicyjność kodu**: Pozwala na użycie jednej, logicznej nazwy dla podobnych operacji na różnych typach lub liczbach danych [^7][^8][^6]. Przykładem jest wbudowana funkcja `TO_CHAR` w Oracle, która działa zarówno dla liczb, jak i dat [^7].
* **Zwiększa elastyczność**: Upraszcza wywoływanie, ponieważ PL/SQL automatycznie wybiera odpowiednią implementację na podstawie dostarczonych argumentów [^8][^6].

**Przykład przeciążania procedury:**
Poniższy przykład demonstruje procedurę `oblicz_pole`, przeciążoną dla różnych figur geometrycznych.

```plsql
DECLARE
    -- Pierwsza wersja: dla kwadratu (jeden parametr)
    PROCEDURE oblicz_pole (p_bok IN NUMBER) IS
    BEGIN
        DBMS_OUTPUT.PUT_LINE('Pole kwadratu: ' || (p_bok * p_bok));
    END oblicz_pole;

    -- Druga wersja: dla prostokąta (dwa parametry)
    PROCEDURE oblicz_pole (p_dlugosc IN NUMBER, p_szerokosc IN NUMBER) IS
    BEGIN
        DBMS_OUTPUT.PUT_LINE('Pole prostokąta: ' || (p_dlugosc * p_szerokosc));
    END oblicz_pole;

    -- Trzecia wersja: dla koła (różny typ parametru)
    PROCEDURE oblicz_pole (p_promien IN BINARY_FLOAT) IS -- BINARY_FLOAT aby różniło się typem od NUMBER
    BEGIN
        DBMS_OUTPUT.PUT_LINE('Pole koła: ' || (3.14159 * p_promien * p_promien));
    END oblicz_pole;

BEGIN
    DBMS_OUTPUT.PUT_LINE('Przeciążanie procedur:');
    oblicz_pole(5);              -- Wywoła pierwszą wersję (kwadrat)
    oblicz_pole(4, 6);           -- Wywoła drugą wersję (prostokąt)
    oblicz_pole(CAST(3.5 AS BINARY_FLOAT)); -- Wywoła trzecią wersję (koło)
END;
/
```

**Jak PL/SQL wybiera podprogram:**
PL/SQL sprawdza listę parametrów przekazanych podczas wywołania i dopasowuje ją do dostępnych definicji. Wybiera pierwszą, najlepiej pasującą opcję. W przypadku wątpliwości (gdy pasuje wiele wersji, ale różnią się tylko nazwami parametrów), należy użyć notacji nazwanej, aby wskazać konkretne parametry [^5].


[^1]: https://www.softwaretestinghelp.com/pl-sql-procedures-and-functions/

[^2]: https://docs.oracle.com/cd/B25329_01/doc/appdev.102/b25108/xedev_programs.htm

[^3]: skrypt.txt

[^4]: https://dev.to/mrcaption49/procedure-in-plsql-3832

[^5]: https://stackoverflow.com/questions/25419629/functions-vs-procedures-in-oracle

[^6]: https://www.tutorialspoint.com/plsql/plsql_procedures.htm

[^7]: https://www.plsqltutorial.com/plsql-procedure/

[^8]: https://www.wikitechy.com/interview-questions/oracle/difference-between-procedure-and-function/

[^9]: https://www.ibm.com/docs/en/ias?topic=plsql-parameter-modes

[^10]: https://stackoverflow.com/questions/32634123/what-exactly-are-in-out-in-out-parameters-in-pl-sql

[^11]: https://docs.oracle.com/en/database/other-databases/timesten/22.1/plsql-developer/examples-using-input-and-output-parameters-and-bind-variables.html

[^12]: https://www.oracletutorial.com/plsql-tutorial/plsql-function/

[^13]: https://dev.to/mrcaption49/functions-in-plsql-2h61

[^14]: https://plsql-tutorial.com/plsql-functions.htm

[^15]: https://docs.oracle.com/en/database/other-databases/timesten/22.1/plsql-developer/pl-sql-procedures-and-functions.html

[^16]: https://dev.to/mrcaption49/procedure-vs-function-plsql-3jb5

[^17]: https://www.tutorialspoint.com/difference-between-function-and-procedure

[^18]: https://www.ibm.com/docs/en/db2/11.5.x?topic=support-procedures-plsql

[^19]: https://docs.oracle.com/en/database/oracle/oracle-database/18/lnpls/plsql-subprograms.html

[^20]: https://asktom.oracle.com/ords/f?p=100%3A11%3A%3A%3A%3A%3AP11_QUESTION_ID%3A9538125800346011641

[^21]: https://docs.oracle.com/en/database/oracle/oracle-database/23/lnpls/CREATE-PROCEDURE-statement.html

[^22]: https://docs.oracle.com/cd/B28359_01/appdev.111/b28843/tdddg_procedures.htm

[^23]: https://cx-oracle.readthedocs.io/en/8.2.1/user_guide/plsql_execution.html

[^24]: https://www.w3schools.com/sql/sql_stored_procedures.asp

[^25]: https://interviewsansar.com/pl-sql-functions/

[^26]: https://www.guru99.com/subprograms-procedures-functions-pl-sql.html

[^27]: https://asktom.oracle.com/ords/f?p=100%3A11%3A%3A%3A%3A%3AP11_QUESTION_ID%3A9529935800346539685

[^28]: https://plsql-tutorial.com/plsql-passing-parameters-procedure-function.htm

[^29]: https://docs.oracle.com/cd/B13789_01/appdev.101/b10807/08_subs.htm

[^30]: https://neon.com/postgresql/postgresql-plpgsql/plpgsql-function-parameters

[^31]: https://www.youtube.com/watch?v=-a6tqkz85pc

[^32]: https://www.webucator.com/article/how-to-choose-between-a-procedure-and-a-function/

[^33]: https://www.ibm.com/docs/en/db2-warehouse?topic=routines-determining-when-use-sql-procedures-sql-functions

