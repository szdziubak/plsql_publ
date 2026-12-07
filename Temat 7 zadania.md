### Zadania do Tematu 9: Procedury i Funkcje

**Zadanie 1: Procedura z parametrem `IN` - Powitanie użytkownika**

Napisz procedurę `greet_user`, która przyjmuje jeden parametr wejściowy (`IN`) typu `VARCHAR2` (imię użytkownika) i wyświetla spersonalizowane powitanie.

1. Utwórz procedurę `greet_user` z parametrem `p_user_name IN VARCHAR2`.
2. W ciele procedury wyświetl komunikat: `Witaj, [imię_użytkownika] w systemie PL/SQL!`
3. Wywołaj procedurę dwukrotnie z bloku anonimowego, podając różne imiona.

**Przykład wywołania i oczekiwany wynik:**

```plsql
BEGIN
  greet_user('Anna');
  greet_user('Marcin');
END;
/
-- Oczekiwany wynik:
-- Witaj, Anna w systemie PL/SQL!
-- Witaj, Marcin w systemie PL/SQL!
```

**Zadanie 2: Procedura z parametrem `OUT` - Sprawdzenie dostępności produktu**

Napisz procedurę `check_product_availability`, która sprawdzi, czy dany produkt jest dostępny w magazynie i zwróci jego ilość poprzez parametr wyjściowy (`OUT`).

1. Utwórz tabelę tymczasową `products_inventory` na potrzeby zadania:

```sql
CREATE TABLE products_inventory (
    product_id NUMBER PRIMARY KEY,
    product_name VARCHAR2(100),
    quantity_on_hand NUMBER
);
INSERT INTO products_inventory VALUES (1, 'Laptop', 15);
INSERT INTO products_inventory VALUES (2, 'Mysz', 50);
INSERT INTO products_inventory VALUES (3, 'Klawiatura', 0);
COMMIT;
```

2. Utwórz procedurę `check_product_availability`, która przyjmuje dwa parametry:
    * `p_product_id IN products_inventory.product_id%TYPE` (ID produktu do sprawdzenia).
    * `p_available_quantity OUT products_inventory.quantity_on_hand%TYPE` (ilość dostępna w magazynie).
3. W ciele procedury pobierz `quantity_on_hand` dla podanego `product_id` do parametru `p_available_quantity`. Obsłuż `NO_DATA_FOUND`, ustawiając `p_available_quantity` na `NULL` lub `-1`.
4. W bloku anonimowym wywołaj procedurę dwukrotnie: raz dla istniejącego produktu (np. ID 1), raz dla produktu, którego nie ma w tabeli (np. ID 4). Wyświetl zwrócone ilości.

**Przykład wywołania i oczekiwany wynik:**

```plsql
DECLARE
  v_quantity NUMBER;
BEGIN
  check_product_availability(1, v_quantity);
  DBMS_OUTPUT.PUT_LINE('Dostępna ilość Laptopa (ID 1): ' || NVL(TO_CHAR(v_quantity), 'N/A'));

  check_product_availability(4, v_quantity);
  DBMS_OUTPUT.PUT_LINE('Dostępna ilość Produktu (ID 4): ' || NVL(TO_CHAR(v_quantity), 'N/A'));
END;
/
-- Oczekiwany wynik:
-- Dostępna ilość Laptopa (ID 1): 15
-- Dostępna ilość Produktu (ID 4): N/A
```

**Zadanie 3: Funkcja - Obliczanie wieku pracownika**

Napisz funkcję `calculate_employee_age`, która przyjmuje `employee_id` i zwraca wiek pracownika w latach.

1. Utwórz funkcję `calculate_employee_age` z jednym parametrem `p_employee_id IN employees.employee_id%TYPE`.
2. Funkcja powinna zwracać typ `NUMBER`.
3. W ciele funkcji pobierz `hire_date` dla danego pracownika.
4. Oblicz wiek na podstawie `hire_date` i bieżącej daty (`SYSDATE`). Możesz użyć funkcji `MONTHS_BETWEEN` i podzielić wynik przez 12, a następnie zaokrąglić w dół (`FLOOR`).
5. Obsłuż `NO_DATA_FOUND`, zwracając `NULL` lub `-1`.
6. W bloku anonimowym wywołaj funkcję dla kilku `employee_id` (np. 100, 101) i wyświetl wyniki. Spróbuj też wywołać funkcję w zapytaniu `SELECT`.

**Przykład wywołania i oczekiwany wynik:**

```plsql
DECLARE
  v_age NUMBER;
BEGIN
  v_age := calculate_employee_age(100);
  DBMS_OUTPUT.PUT_LINE('Wiek pracownika (ID 100): ' || v_age || ' lat');
END;
/
-- Oczekiwany wynik (przykładowy, zależy od daty uruchomienia):
-- Wiek pracownika (ID 100): 28 lat
-- Możliwe wywołanie w SQL:
-- SELECT last_name, calculate_employee_age(employee_id) AS wiek_w_firmie FROM employees WHERE employee_id IN (100, 101);
```

**Zadanie 4: Lokalne podprogramy - Walidacja i logowanie w transakcji**

Napisz anonimowy blok PL/SQL, który symuluje wstawianie danych do tabeli zamówień. Wewnątrz tego bloku utwórz lokalną funkcję do walidacji danych i lokalną procedurę do logowania.

1. Utwórz tabelę `orders_log` na potrzeby zadania:

```sql
CREATE TABLE orders_log (
    log_id NUMBER GENERATED ALWAYS AS IDENTITY,
    log_message VARCHAR2(4000),
    log_timestamp TIMESTAMP DEFAULT SYSTIMESTAMP
);
```

2. Napisz blok anonimowy, który będzie zawierał:
    * **Lokalną funkcję `is_valid_order(p_quantity IN NUMBER, p_price IN NUMBER) RETURN BOOLEAN`**: Funkcja powinna zwracać `TRUE`, jeśli `p_quantity` jest większe od 0, a `p_price` jest większe od 0. W przeciwnym razie `FALSE`.
    * **Lokalną procedurę `log_action(p_message IN VARCHAR2)`**: Procedura powinna wstawić `p_message` do tabeli `orders_log`.
3. W sekcji `BEGIN` bloku anonimowego:
    * Zadeklaruj zmienne `v_ilosc` (np. `10`) i `v_cena` (np. `100`).
    * Użyj lokalnej funkcji `is_valid_order` do sprawdzenia danych.
    * Jeśli dane są poprawne, wyświetl komunikat o poprawności i wstaw do `orders_log` wiadomość "Dane zamówienia poprawne.".
    * W przeciwnym razie wyświetl komunikat o błędzie i wstaw do `orders_log` wiadomość "Błąd: Niepoprawne dane zamówienia.".

**Oczekiwany wynik (w tabeli `orders_log`):**

```
Dane zamówienia poprawne.
```

**Zadanie 5: Przeciążanie (Overloading) - Funkcja formatująca daty/liczby**

Napisz blok PL/SQL, który demonstruje przeciążanie funkcji `format_data`. Funkcja będzie przyjmować dane różnego typu i formatować je do wyświetlenia.

1. Napisz **dwie funkcje** w jednym bloku o nazwie `format_data` (przeciążone):
    * **Wersja 1**: Przyjmuje jeden parametr `p_value IN DATE` i zwraca `VARCHAR2`. Powinna formatować datę do formatu 'YYYY-MM-DD'.
    * **Wersja 2**: Przyjmuje jeden parametr `p_value IN NUMBER` i zwraca `VARCHAR2`. Powinna formatować liczbę do formatu walutowego, np. z dwoma miejscami po przecinku i znakiem waluty.
2. W sekcji BEGIN:
    * Wywołaj pierwszą wersję funkcji, przekazując jej bieżącą datę (`SYSDATE`).
    * Wywołaj drugą wersję funkcji, przekazując jej dowolną liczbę (np. `1234.56`).
    * Wyświetl wyniki.


/
-- Oczekiwany wynik (przykładowy, data zależy od bieżącej):
-- Sformatowana data: 2025-06-25
-- Sformatowana waluta: $1234.56
```

[^1]: skrypt.txt

[^2]: https://www.cs.put.poznan.pl/wandrzejewski/wp-content/uploads/bd/PLSQL_04_Procedury.pdf

[^3]: https://kursplsql.wordpress.com/2012/09/28/przeciazanie-overloading/

[^4]: https://www.guru99.com/pl/subprograms-procedures-functions-pl-sql.html

[^5]: https://www.youtube.com/watch?v=A7dFbUq0wa8

[^6]: http://www.cs.put.poznan.pl/kjankiewicz/ntpd/PLSQL-procedury.pdf

[^7]: http://andrzejklusiewicz.blogspot.com/2014/01/parametry-typu-in-out-in-out-w.html

[^8]: https://www.ibm.com/docs/pl/netcoolomnibus/8.1.0?topic=reference-create-procedure-command-sql-procedures

[^9]: https://staff.uz.zgora.pl/agramack/files/BazyDanych/plsql.pdf

[^10]: http://itzone.com.pl/articles/oracle/plsqlsubprograms.php

[^11]: https://www.ibm.com/docs/pl/db2/11.1.0?topic=plsql-example-returning-ref-cursor-from-procedure

