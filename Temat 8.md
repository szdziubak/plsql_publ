## Temat 10: Pakiety (Packages)

### Czym jest pakiet?

Pakiet (ang. *package*) to obiekt schematu bazy danych, który grupuje logicznie powiązane ze sobą elementy PL/SQL, takie jak procedury, funkcje, zmienne, stałe, kursory, kolekcje i wyjątki, w jedną, nazwaną jednostkę[^1][^2][^3]. Pakiety można postrzegać jako biblioteki kodu, które po skompilowaniu i zapisaniu w bazie danych mogą być współdzielone i wielokrotnie używane przez wiele aplikacji i użytkowników[^4][^3].

### Zalety używania pakietów

Pakiety są fundamentalnym elementem programowania w PL/SQL, ponieważ oferują szereg korzyści:

* **Modularność i grupowanie logiczne**: Pakiety pozwalają na uporządkowanie kodu poprzez umieszczenie powiązanych ze sobą funkcjonalności w jednym miejscu. Na przykład wszystkie operacje związane z zarządzaniem pracownikami (dodawanie, aktualizacja, usuwanie) można zamknąć w jednym pakiecie `EMP_PKG`[^1][^5].
* **Hermetyzacja i ukrywanie implementacji**: Dzięki podziałowi na specyfikację i ciało, pakiety pozwalają udostępnić publiczny interfejs (API) dla innych programistów, jednocześnie ukrywając szczegóły implementacji. Można zmieniać logikę w ciele pakietu bez wpływu na aplikacje, które z niego korzystają, o ile specyfikacja pozostaje niezmieniona[^6][^4].
* **Wydajność**: Gdy użytkownik po raz pierwszy wywołuje element pakietu, cały pakiet jest ładowany do pamięci SGA (System Global Area). Kolejne wywołania elementów z tego samego pakietu przez tego samego lub innego użytkownika są znacznie szybsze, ponieważ Oracle nie musi ponownie wczytywać go z dysku[^1][^4].
* **Zarządzanie stanem sesji**: Zmienne globalne zadeklarowane w pakiecie zachowują swoją wartość przez cały czas trwania sesji użytkownika. Pozwala to na przechowywanie danych, które muszą być dostępne pomiędzy różnymi wywołaniami podprogramów, bez potrzeby przekazywania ich jako parametry[^1].


### Struktura pakietu

Każdy pakiet składa się z dwóch oddzielnych części: specyfikacji i ciała[^5][^2].

#### 1. Specyfikacja pakietu (Package Specification)

Specyfikacja to publiczny interfejs pakietu (API)[^6][^3]. Działa jak deklaracja, ogłaszając, które elementy pakietu są dostępne na zewnątrz.

**Kluczowe cechy:**

* Zawiera **tylko deklaracje** publicznych procedur, funkcji, zmiennych, stałych, typów, kursorów i wyjątków[^5][^7].
* Nie zawiera kodu implementującego logikę procedur i funkcji[^2].
* Jest samodzielnym obiektem i może istnieć bez ciała pakietu, np. gdy pakiet służy tylko do deklarowania globalnych stałych lub typów[^6][^8].

**Składnia:**

```plsql
CREATE [OR REPLACE] PACKAGE nazwa_pakietu AS
    -- Publiczne deklaracje zmiennych i stałych
    v_globalna_zmienna NUMBER;
    c_globalna_stala CONSTANT VARCHAR2(10) := 'WARTOŚĆ';

    -- Publiczne deklaracje typów i kolekcji
    TYPE t_rekord IS RECORD (id NUMBER, nazwa VARCHAR2(50));
    
    -- Publiczne deklaracje kursorów
    CURSOR c_publiczny_kursor IS SELECT * FROM employees;

    -- Publiczne deklaracje podprogramów (tylko nagłówki)
    PROCEDURE publiczna_procedura (p_parametr IN NUMBER);
    FUNCTION publiczna_funkcja (p_parametr IN VARCHAR2) RETURN BOOLEAN;
END nazwa_pakietu;
/
```


#### 2. Ciało pakietu (Package Body)

Ciało pakietu zawiera implementację (kod) wszystkich podprogramów zadeklarowanych w specyfikacji oraz może definiować dodatkowe, prywatne elementy, które są niewidoczne na zewnątrz pakietu[^5][^9].

**Kluczowe cechy:**

* Musi zawierać definicje wszystkich procedur i funkcji zadeklarowanych w specyfikacji.
* Może zawierać **prywatne deklaracje** – zmienne, procedury i funkcje, które nie zostały ogłoszone w specyfikacji i mogą być używane tylko wewnątrz ciała tego pakietu.
* Może zawierać blok inicjalizacyjny, który wykonuje się tylko raz w sesji[^1].

**Składnia:**

```plsql
CREATE [OR REPLACE] PACKAGE BODY nazwa_pakietu AS
    -- Prywatne deklaracje (niewidoczne na zewnątrz)
    v_prywatna_zmienna NUMBER := 0;

    PROCEDURE prywatna_procedura AS
    BEGIN
        -- logika
        v_prywatna_zmienna := v_prywatna_zmienna + 1;
    END prywatna_procedura;

    -- Implementacja publicznej procedury (zadeklarowanej w specyfikacji)
    PROCEDURE publiczna_procedura (p_parametr IN NUMBER) AS
    BEGIN
        -- logika, która może wywołać prywatną procedurę
        prywatna_procedura;
        DBMS_OUTPUT.PUT_LINE('Wywołano publiczną procedurę z wartością: ' || p_parametr);
    END publiczna_procedura;

    -- Implementacja publicznej funkcji (zadeklarowanej w specyfikacji)
    FUNCTION publiczna_funkcja (p_parametr IN VARCHAR2) RETURN BOOLEAN AS
    BEGIN
        -- logika
        RETURN TRUE;
    END publiczna_funkcja;

-- Opcjonalny blok inicjalizacyjny
BEGIN
    INSERT INTO logs VALUES ('nazwa_pakietu', 'Pakiet zainicjalizowany', SYSDATE);
    
END nazwa_pakietu;
/
```


### Przykład praktyczny

Stwórzmy prosty pakiet do zarządzania pracownikami.

**Krok 1: Specyfikacja pakietu**

```plsql
CREATE OR REPLACE PACKAGE emp_pkg AS
    -- Publiczna stała
    c_salary_increase_rate NUMBER := 0.10;
    
    -- Publiczna procedura do podnoszenia pensji pracownikowi
    PROCEDURE increase_salary(p_emp_id IN employees.employee_id%TYPE);
    
    -- Publiczna funkcja do pobierania pensji pracownika
    FUNCTION get_salary(p_emp_id IN employees.employee_id%TYPE) RETURN NUMBER;
END emp_pkg;
/
```

**Krok 2: Ciało pakietu**

```plsql
CREATE OR REPLACE PACKAGE BODY emp_pkg AS
    -- Prywatna funkcja do weryfikacji, czy pracownik istnieje
    FUNCTION employee_exists(p_emp_id IN employees.employee_id%TYPE) RETURN BOOLEAN IS
        v_count NUMBER;
    BEGIN
        SELECT COUNT(*) INTO v_count FROM employees WHERE employee_id = p_emp_id;
        RETURN (v_count > 0);
    END employee_exists;

    -- Implementacja publicznej procedury
    PROCEDURE increase_salary(p_emp_id IN employees.employee_id%TYPE) IS
    BEGIN
        IF employee_exists(p_emp_id) THEN
            UPDATE employees
            SET salary = salary * (1 + c_salary_increase_rate)
            WHERE employee_id = p_emp_id;
            DBMS_OUTPUT.PUT_LINE('Zaktualizowano pensję pracownika ID: ' || p_emp_id);
        ELSE
            DBMS_OUTPUT.PUT_LINE('Pracownik o ID ' || p_emp_id || ' nie istnieje.');
        END IF;
    END increase_salary;
    
    -- Implementacja publicznej funkcji
    FUNCTION get_salary(p_emp_id IN employees.employee_id%TYPE) RETURN NUMBER IS
        v_salary employees.salary%TYPE;
    BEGIN
        SELECT salary INTO v_salary FROM employees WHERE employee_id = p_emp_id;
        RETURN v_salary;
    EXCEPTION
        WHEN NO_DATA_FOUND THEN
            RETURN NULL;
    END get_salary;
END emp_pkg;
/
```


### Wywoływanie elementów pakietu

Do elementów pakietu odwołujemy się za pomocą notacji kropkowej: `nazwa_pakietu.nazwa_elementu`[^1][^5].

```plsql
SET SERVEROUTPUT ON;

DECLARE
    v_emp_id  NUMBER := 101;
    v_old_sal NUMBER;
    v_new_sal NUMBER;
BEGIN
    -- Odwołanie do funkcji z pakietu
    v_old_sal := emp_pkg.get_salary(v_emp_id);
    DBMS_OUTPUT.PUT_LINE('Stara pensja: ' || v_old_sal);

    -- Odwołanie do procedury z pakietu
    emp_pkg.increase_salary(v_emp_id);
    
    -- Ponowne wywołanie funkcji, aby zobaczyć zmianę
    v_new_sal := emp_pkg.get_salary(v_emp_id);
    DBMS_OUTPUT.PUT_LINE('Nowa pensja: ' || v_new_sal);
    
    -- Odwołanie do publicznej zmiennej/stałej
    DBMS_OUTPUT.PUT_LINE('Współczynnik podwyżki: ' || emp_pkg.c_salary_increase_rate);
END;
/
```

[^1]: skrypt.txt

[^2]: https://docs.oracle.com/cd/B19306_01/appdev.102/b14261/packages.htm

[^3]: https://www.plsqltutorial.com/plsql-package/

[^4]: https://docs.oracle.com/en/database/oracle/oracle-database/23/lnpls/advantages-pl-sql.html

[^5]: https://www.tutorialspoint.com/plsql/plsql_packages.htm

[^6]: https://intellipaat.com/blog/tutorial/oracle-plsql-tutorial/plsql-packages/

[^7]: https://docs.oracle.com/en/database/oracle/oracle-database/23/lnpls/CREATE-PACKAGE-statement.html

[^8]: https://docs.oracle.com/database/121/LNPLS/packages.htm

[^9]: https://www.studytonight.com/plsql/plsql-packages

[^10]: https://www.youtube.com/watch?v=XXPFiw9R5AQ

[^11]: https://www.ibm.com/docs/en/data-studio/4.1.1?topic=procedures-creating-stored-in-plsql-package

