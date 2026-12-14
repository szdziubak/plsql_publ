## Temat 9: Wyzwalacze (Triggers)

### Czym jest wyzwalacz (Trigger)?

Wyzwalacz to specjalny rodzaj nazwanego bloku PL/SQL (przechowywanego programu), który jest automatycznie wykonywany lub "odpalany" w odpowiedzi na określone zdarzenie w bazie danych[^1][^2]. Wyzwalacze są niewidoczne dla użytkownika końcowego i działają w tle, egzekwując logikę biznesową lub reguły integralności.

**Zdarzenia aktywujące wyzwalacz mogą obejmować:**

* **Operacje DML (Data Manipulation Language)**: `INSERT`, `UPDATE` lub `DELETE` na określonej tabeli lub widoku[^2].
* **Operacje DDL (Data Definition Language)**: `CREATE`, `ALTER` lub `DROP` na obiektach w schemacie[^2].
* **Operacje na bazie danych**: `LOGON`, `LOGOFF`, `STARTUP`, `SHUTDOWN` lub wystąpienie błędu serwera (`SERVERERROR`)[^2][^3].

**Zalety używania wyzwalaczy:**

* **Wymuszanie złożonych reguł integralności**, których nie da się zaimplementować za pomocą standardowych więzów (constraints)[^2].
* **Automatyzacja generowania wartości** dla nowo wstawianych wierszy (np. kluczy głównych z sekwencji)[^4].
* **Prowadzenie audytu i logowanie zmian** w danych[^2][^5].
* **Zapobieganie nieprawidłowym transakcjom** i egzekwowanie polityk bezpieczeństwa[^2].


### Budowa i składnia wyzwalacza DML

Wyzwalacze DML są najczęściej używanym typem i są powiązane z konkretną tabelą lub widokiem.

**Podstawowa składnia:**

```plsql
CREATE [OR REPLACE] TRIGGER nazwa_wyzwalacza
    {BEFORE | AFTER | INSTEAD OF}
    {INSERT [OR] UPDATE [OF kolumna] [OR] DELETE}
    ON nazwa_tabeli
    [REFERENCING OLD AS stary NEW AS nowy]
    [FOR EACH ROW]
    [WHEN (warunek)]
DECLARE
    -- Sekcja deklaracji
BEGIN
    -- Ciało wyzwalacza
EXCEPTION
    -- Obsługa wyjątków
END [nazwa_wyzwalacza];
/
```

* **Czas wykonania (Timing)**:
    * `BEFORE`: Wykonuje się przed operacją DML. Służy głównie do walidacji danych lub modyfikacji wartości, które mają być wstawione/zaktualizowane[^6].
    * `AFTER`: Wykonuje się po operacji DML. Używany do operacji następczych, takich jak logowanie zmian[^6].
    * `INSTEAD OF`: Wykonuje się *zamiast* operacji DML. Używany wyłącznie dla widoków, aby umożliwić modyfikację danych w tabelach bazowych[^1][^6].
* **Poziom wykonania (Level)**:
    * **Statement Level (poziom instrukcji)**: Domyślny tryb (gdy brak klauzuli `FOR EACH ROW`). Wyzwalacz odpala się **raz na każdą instrukcję DML**, niezależnie od liczby przetworzonych wierszy[^7].
    * **Row Level (poziom wiersza)**: Wymaga klauzuli `FOR EACH ROW`. Wyzwalacz odpala się **dla każdego wiersza** osobno, który jest modyfikowany przez instrukcję DML[^2][^7].
* **Kolejność wykonania**:
    * BEFORE STATEMENT
    * BEFORE ROW
    * AFTER ROW
    * AFTER STATEMENT

**Przykład: Statement Level vs. Row Level**

```sql
-- Wyzwalacz na poziomie instrukcji (odpali się raz)
CREATE OR REPLACE TRIGGER before_statement_emp
    BEFORE UPDATE ON employees_copy
BEGIN
    DBMS_OUTPUT.PUT_LINE('Statement trigger fired!');
END;
/
-- Wyzwalacz na poziomie wiersza (odpali się dla każdego zaktualizowanego pracownika)
CREATE OR REPLACE TRIGGER before_row_emp
    BEFORE UPDATE ON employees_copy
    FOR EACH ROW
BEGIN
    DBMS_OUTPUT.PUT_LINE('Row-level trigger fired!');
END;
/
-- To polecenie zaktualizuje wiele wierszy i odpali oba wyzwalacze
UPDATE employees_copy SET salary = salary + 10 WHERE department_id = 50;
```


### Praca z wyzwalaczami na poziomie wiersza

#### Kwalifikatory `:OLD` i `:NEW`

W wyzwalaczach na poziomie wiersza (`FOR EACH ROW`) dostępne są dwa specjalne rekordy, które przechowują wartości kolumn przed i po modyfikacji[^8][^1].

* `:OLD`: Przechowuje wartości wiersza *przed* wykonaniem operacji DML.
* `:NEW`: Przechowuje wartości wiersza *po* wykonaniu operacji DML.

| Operacja | `:OLD` | `:NEW` |
| :-- | :-- | :-- |
| `INSERT` | Wszystkie pola są `NULL` | Zawiera wartości do wstawienia |
| `UPDATE` | Zawiera stare wartości | Zawiera nowe wartości |
| `DELETE` | Zawiera wartości usuwanego wiersza | Wszystkie pola są `NULL` |

**Przykład: Logowanie zmian pensji**

```plsql
CREATE OR REPLACE TRIGGER log_salary_changes
    BEFORE UPDATE OF salary ON employees_copy
    FOR EACH ROW
BEGIN
    -- Zapisz różnicę w pensji do tabeli logów
    INSERT INTO salary_logs (emp_id, old_salary, new_salary, change_date)
    VALUES (:OLD.employee_id, :OLD.salary, :NEW.salary, SYSDATE);
END;
/
```


#### Predykaty warunkowe (`INSERTING`, `UPDATING`, `DELETING`)

Jeśli wyzwalacz jest zdefiniowany dla wielu operacji DML, można użyć predykatów warunkowych, aby wykonać różną logikę w zależności od typu operacji[^8].

```plsql
CREATE OR REPLACE TRIGGER emp_dml_actions
    BEFORE INSERT OR UPDATE OR DELETE ON employees_copy
BEGIN
    IF INSERTING THEN
        DBMS_OUTPUT.PUT_LINE('Wykonywanie operacji INSERT...');
    ELSIF UPDATING('salary') THEN
        DBMS_OUTPUT.PUT_LINE('Aktualizacja kolumny salary...');
    ELSIF UPDATING THEN
        DBMS_OUTPUT.PUT_LINE('Wykonywanie operacji UPDATE...');
    ELSIF DELETING THEN
        DBMS_OUTPUT.PUT_LINE('Wykonywanie operacji DELETE...');
    END IF;
END;
/
```


### Zaawansowane techniki i scenariusze

#### Wyzwalacze `INSTEAD OF`

Są one używane wyłącznie dla widoków, zwłaszcza tych złożonych (np. z joinami), które nie są bezpośrednio modyfikowalne. Wyzwalacz `INSTEAD OF` przechwytuje próbę operacji DML na widoku i wykonuje zamiast niej odpowiednie operacje na tabelach bazowych[^8][^6].

**Przykład:**

```plsql
-- Widok, którego nie można bezpośrednio modyfikować
CREATE OR REPLACE VIEW vw_departments AS
SELECT department_id, department_name FROM departments;

-- Wyzwalacz, który "tłumaczy" operację UPDATE na widoku na UPDATE na tabeli
CREATE OR REPLACE TRIGGER trg_vw_departments
    INSTEAD OF UPDATE ON vw_departments
    FOR EACH ROW
BEGIN
    UPDATE departments
    SET department_name = :NEW.department_name
    WHERE department_id = :OLD.department_id;
END;
/

-- Teraz ta operacja zadziała
UPDATE vw_departments SET department_name = 'Human Resources Dept.' WHERE department_id = 40;
```


#### Wyzwalacze złożone (Compound Triggers)

Wyzwalacz złożony pozwala na zdefiniowanie logiki dla wszystkich czterech momentów czasowych (`BEFORE STATEMENT`, `BEFORE EACH ROW`, `AFTER EACH ROW`, `AFTER STATEMENT`) w jednym obiekcie[^8].

**Kluczowe zalety:**

* Umożliwia współdzielenie zmiennych globalnych (zadeklarowanych na poziomie wyzwalacza) pomiędzy różnymi sekcjami.
* Jest to nowoczesne i skuteczne rozwiązanie problemu **mutującej tabeli** (mutating table error), który występuje, gdy wyzwalacz wierszowy próbuje odczytać lub zmodyfikować tabelę, na której jest zdefiniowany.

**Przykład: Zapobieganie pensji wyższej niż średnia w dziale**

```plsql
CREATE OR REPLACE TRIGGER trg_check_salary
FOR INSERT OR UPDATE OF salary ON employees_copy
COMPOUND TRIGGER
    -- Zmienna globalna dla tego wyzwalacza
    TYPE t_avg_sals IS TABLE OF employees_copy.salary%TYPE INDEX BY PLS_INTEGER;
    g_avg_salaries t_avg_sals;

    -- Wykona się raz przed całą instrukcją
    BEFORE STATEMENT IS
    BEGIN
        -- Wypełnij tablicę średnimi pensjami dla każdego działu
        FOR rec IN (SELECT department_id, AVG(salary) AS avg_sal
                    FROM employees_copy GROUP BY department_id) LOOP
            g_avg_salaries(rec.department_id) := rec.avg_sal;
        END LOOP;
    END BEFORE STATEMENT;

    -- Wykona się dla każdego modyfikowanego wiersza
    AFTER EACH ROW IS
    BEGIN
        IF :NEW.salary > g_avg_salaries(:NEW.department_id) * 1.5 THEN
            RAISE_APPLICATION_ERROR(-20005, 'Pensja nie może być o 50% wyższa niż średnia w dziale.');
        END IF;
    END AFTER EACH ROW;
END trg_check_salary;
/
```


### Zarządzanie wyzwalaczami

Wyzwalacze można włączać, wyłączać, kompilować oraz usuwać[^8][^5].

* **Wyłączanie/Włączanie pojedynczego wyzwalacza:**

```sql
ALTER TRIGGER nazwa_wyzwalacza DISABLE;
ALTER TRIGGER nazwa_wyzwalacza ENABLE;
```

* **Wyłączanie/Włączanie wszystkich wyzwalaczy na tabeli:**

```sql
ALTER TABLE nazwa_tabeli DISABLE ALL TRIGGERS;
ALTER TABLE nazwa_tabeli ENABLE ALL TRIGGERS;
```

* **Usuwanie wyzwalacza:**

```sql
DROP TRIGGER nazwa_wyzwalacza;
```

* **Sprawdzanie stanu wyzwalaczy:**

```sql
SELECT trigger_name, status FROM user_triggers;
```

[^1]: https://www.tutorialspoint.com/plsql/plsql_triggers.htm

[^2]: https://www.softwaretestinghelp.com/triggers-in-pl-sql/

[^3]: https://docs.oracle.com/cd/E11882_01/appdev.112/e25519/triggers.htm

[^4]: https://www.ibm.com/docs/en/ias?topic=plsql-examples-triggers

[^5]: https://www.datacamp.com/tutorial/sql-triggers

[^6]: https://www.ibm.com/docs/en/ias?topic=dt-specifying-when-trigger-fires-before-after-instead-clauses

[^7]: https://www.oracletutorial.com/plsql-tutorial/oracle-statement-level-triggers/

[^8]: skrypt.txt

[^9]: https://docs.oracle.com/en/database/oracle/oracle-database/19/tdddg/using-triggers.html

[^10]: https://forums.oracle.com/ords/apexds/post/oracle-pl-sql-trigger-syntax-0787

[^11]: https://dev.to/mrcaption49/plsql-triggers-1gjp

