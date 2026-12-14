## Temat 10: Dynamiczny SQL i PL/SQL

### Czym jest dynamiczny SQL?

Dynamiczny SQL to technika programowania, która polega na konstruowaniu i wykonywaniu zapytań SQL w czasie działania programu, a nie w momencie jego kompilacji[^1][^2]. W przeciwieństwie do statycznego SQL, gdzie cała treść zapytania jest znana i sprawdzana z góry, dynamiczny SQL pozwala na budowanie poleceń "w locie", co zapewnia ogromną elastyczność[^3].

**Kiedy używać dynamicznego SQL?**
Dynamiczny SQL jest niezbędny w sytuacjach, gdy:

* **Nie znamy pełnej treści zapytania podczas kompilacji**, np. gdy użytkownik aplikacji sam buduje warunki filtrowania w formularzu wyszukiwania[^2].
* **Musimy wykonywać operacje DDL (Data Definition Language)**, takie jak `CREATE TABLE`, `ALTER TRIGGER` czy `DROP VIEW` z poziomu bloku PL/SQL, ponieważ nie można ich używać bezpośrednio[^4].
* Tworzymy **uniwersalne i elastyczne procedury**, które mogą operować na różnych obiektach bazy danych (np. różnych tabelach) w zależności od przekazanych parametrów[^1].

W PL/SQL istnieją dwie metody implementacji dynamicznego SQL:

1. **Natywny Dynamiczny SQL (Native Dynamic SQL - NDS)**: Zintegrowany z językiem, oparty głównie na poleceniu `EXECUTE IMMEDIATE`. Jest to metoda preferowana, ponieważ jest szybsza i łatwiejsza w użyciu[^1][^2].
2. **Pakiet `DBMS_SQL`**: Starsze API, które oferuje większą kontrolę, ale jest bardziej skomplikowane w użyciu. Obecnie stosuje się je głównie w bardzo specyficznych przypadkach, np. gdy liczba lub typy kolumn w wyniku zapytania nie są znane w momencie pisania kodu[^2][^4].

### Natywny Dynamiczny SQL: `EXECUTE IMMEDIATE`

Polecenie `EXECUTE IMMEDIATE` jest podstawowym narzędziem do pracy z dynamicznym SQL w PL/SQL. Parsuje i natychmiast wykonuje dynamiczny ciąg znaków zawierający polecenie SQL lub anonimowy blok PL/SQL[^5].

#### 1. Wykonywanie poleceń DDL i DML bez zwracania danych

Najprostsze użycie `EXECUTE IMMEDIATE` dotyczy poleceń, które nie zwracają wierszy, takich jak DDL, `GRANT`, `REVOKE`, `INSERT`, `UPDATE` czy `DELETE`.

**Składnia:**

sql
EXECUTE IMMEDIATE dynamiczny_ciąg_sql;
```

**Przykład: Dynamiczne tworzenie i usuwanie tabeli**

sql
CREATE OR REPLACE PROCEDURE prc_create_table_dynamic(
    p_table_name IN VARCHAR2, 
    p_col_specs IN VARCHAR2
) AS
BEGIN
    EXECUTE IMMEDIATE 'CREATE TABLE ' || p_table_name || ' (' || p_col_specs || ')';
END;
/
-- Wywołanie
BEGIN
    prc_create_table_dynamic('dynamic_temp', 'id NUMBER, name VARCHAR2(50)');
    EXECUTE IMMEDIATE 'DROP TABLE dynamic_temp';
END;
/
```

**Ważne:** Wykonanie polecenia DDL (np. `CREATE`, `DROP`) powoduje niejawne zatwierdzenie (`COMMIT`) bieżącej transakcji[^5].

#### 2. Użycie zmiennych bindowanych: klauzula `USING`

Aby bezpiecznie przekazać wartości do dynamicznego zapytania (np. w klauzuli `WHERE` lub `VALUES`), należy używać zmiennych bindowanych z klauzulą `USING`. Zapobiega to atakom typu **SQL Injection** i poprawia wydajność, ponieważ zapytanie może być ponownie wykorzystane przez Oracle. W dynamicznym ciągu znaków umieszcza się placeholdery (np. `:1`, `:2`, `:a`).

**Składnia:**

sql
EXECUTE IMMEDIATE dynamiczny_ciąg_sql USING [IN | OUT] zmienna_bindowana1, ...;
```

**Przykład:**

sql
CREATE OR REPLACE FUNCTION insert_employee(
    id IN NUMBER, 
    name IN VARCHAR2
) RETURN PLS_INTEGER AS
BEGIN
    -- Użycie placeholderów :a i :b zamiast konkatenacji
    EXECUTE IMMEDIATE 'INSERT INTO names (id, name) VALUES (:a, :b)' USING id, name;
    RETURN SQL%ROWCOUNT; -- Zwraca liczbę wstawionych wierszy
END;
/
```

**Uwaga:** Nazwy obiektów (tabel, kolumn) nie mogą być przekazywane jako zmienne bindowane i muszą być łączone za pomocą konkatenacji. Należy je jednak zawsze walidować, aby uniknąć zagrożeń[^6].

#### 3. Pobieranie danych: klauzule `INTO` i `BULK COLLECT INTO`

* **Dla zapytań zwracających jeden wiersz** używamy klauzuli `INTO` do przypisania wyników do zmiennych skalarnych lub rekordu.

sql
CREATE OR REPLACE FUNCTION get_count(table_name IN VARCHAR2) RETURN PLS_INTEGER AS
    v_count PLS_INTEGER;
BEGIN
    EXECUTE IMMEDIATE 'SELECT count(*) FROM ' || table_name INTO v_count;
    RETURN v_count;
END;
/
```

* **Dla zapytań zwracających wiele wierszy** używamy `BULK COLLECT INTO` do załadowania całego wyniku do kolekcji (np. tabeli zagnieżdżonej lub tablicy asocjacyjnej)[^1].

sql
DECLARE
    TYPE t_name IS TABLE OF VARCHAR2(50);
    names t_name;
BEGIN
    EXECUTE IMMEDIATE 'SELECT DISTINCT first_name FROM employees' 
    BULK COLLECT INTO names;
    
    FOR i IN 1..names.COUNT LOOP
        DBMS_OUTPUT.PUT_LINE(names(i));
    END LOOP;
END;
/
```


#### 4. Użycie kursorów: `OPEN-FOR`, `FETCH` i `CLOSE`

Alternatywą dla `BULK COLLECT` przy zapytaniach wielowierszowych jest użycie dynamicznych kursorów referencyjnych (`REF CURSOR`). Pozwala to na przetwarzanie wierszy pojedynczo w pętli.

**Kroki:**

1. **`OPEN nazwa_kursora FOR dynamiczny_ciąg_sql [USING ...]`**: Otwiera kursor dla dynamicznego zapytania.
2. **`FETCH nazwa_kursora INTO zmienne`**: Pobiera dane w pętli.
3. **`CLOSE nazwa_kursora`**: Zamyka kursor[^1].

**Przykład:**

sql
DECLARE
    TYPE emp_cur_type IS REF CURSOR;
    emp_cursor emp_cur_type;
    emp_record employees%ROWTYPE;
    v_job_id   VARCHAR2(20) := 'IT_PROG';
BEGIN
    OPEN emp_cursor FOR 'SELECT * FROM employees WHERE job_id = :job' USING v_job_id;
    LOOP
        FETCH emp_cursor INTO emp_record;
        EXIT WHEN emp_cursor%NOTFOUND;
        DBMS_OUTPUT.PUT_LINE(emp_record.first_name);
    END LOOP;
    CLOSE emp_cursor;
END;
/
```


#### 5. Wykonywanie dynamicznych bloków PL/SQL

`EXECUTE IMMEDIATE` może również wykonać cały blok PL/SQL przekazany jako ciąg znaków. Zmienne bindowane mogą być używane do przekazywania wartości do i z takiego bloku.

sql
DECLARE
    v_dynamic_text VARCHAR2(1000);
    v_department_id PLS_INTEGER := 50;
BEGIN
    -- Używamy q'' aby uniknąć problemów z apostrofami wewnątrz stringa
    v_dynamic_text := q'[
        BEGIN
            FOR r_emp IN (SELECT * FROM employees WHERE department_id = :1) LOOP
                DBMS_OUTPUT.PUT_LINE(r_emp.first_name);
            END LOOP;
        END;
    ]';
    EXECUTE IMMEDIATE v_dynamic_text USING v_department_id;
END;
/
```


### Bezpieczeństwo: SQL Injection

Największym zagrożeniem związanym z dynamicznym SQL jest **SQL Injection**. Atak ten polega na wstrzyknięciu złośliwego kodu SQL do dynamicznego zapytania poprzez dane wejściowe, co może prowadzić do nieautoryzowanego dostępu, modyfikacji lub usunięcia danych.

**Zła praktyka (podatna na atak):**

sql
-- NIE RÓB TEGO!
l_sql := 'SELECT * FROM users WHERE user_name = ''' || user_input || '''';
EXECUTE IMMEDIATE l_sql;
-- Jeśli user_input to: ' OR 1=1 --
-- Wynikowe zapytanie to: SELECT * FROM users WHERE user_name = '' OR 1=1 --
-- co zwróci wszystkich użytkowników.
```

**Dobra praktyka (obrona):**
Zawsze używaj zmiennych bindowanych (`USING`) do przekazywania danych od użytkownika. Oracle traktuje je jako wartości, a nie jako część kodu SQL do wykonania.

sql
l_sql := 'SELECT * FROM users WHERE user_name = :username';
EXECUTE IMMEDIATE l_sql USING user_input;
```

[^1]: https://docs.oracle.com/cd/E11882_01/appdev.112/e25519/dynamic.htm

[^2]: https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/dynamic-sql.html

[^3]: https://www.idera.com/glossary/dynamic-sql/

[^4]: https://dzone.com/articles/a-quick-guide-to-writing-dynamic-sql-in-plsql

[^5]: https://www.databasejournal.com/oracle/execute-immediate-option-for-dynamic-sql-and-pl-sql/

[^6]: skrypt.txt

[^7]: https://docs.oracle.com/cd/A97630_01/appdev.920/a96590/adg09dyn.htm

[^8]: https://stackoverflow.com/questions/35503473/generating-dynamic-sql-in-oracle

[^9]: https://insum.talan.com/feuertip-25-dynamic-pl-sql-for-the-win/

[^10]: https://stackoverflow.com/questions/45284518/dynamic-select-in-oracle

[^11]: https://www.microfocus.com/documentation/visual-cobol/vc80/DevHub/BKDBDBDYNAS014.html

