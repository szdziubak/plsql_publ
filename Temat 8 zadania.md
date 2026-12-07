### Zadanie do Tematu 8: Pakiety (Packages) - System zarządzania transakcjami finansowymi

Celem zadania jest stworzenie pakietu `FINANCE_UTILITIES`, który będzie symulował podstawowe operacje finansowe, takie jak rejestrowanie transakcji, sprawdzanie salda klienta i prowadzenie logów operacji. Pakiet ma wykorzystywać funkcję, procedurę oraz kolekcję.

**Wymagania wstępne (utwórz tabele):**

```sql
CREATE TABLE account_balances (
    account_id NUMBER PRIMARY KEY,
    balance NUMBER(10, 2) NOT NULL
);

CREATE TABLE transaction_history (
    transaction_id NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    account_id NUMBER NOT NULL,
    transaction_type VARCHAR2(10) NOT NULL, -- 'DEPOSIT' / 'WITHDRAWAL'
    amount NUMBER(10, 2) NOT NULL,
    transaction_date TIMESTAMP DEFAULT SYSTIMESTAMP
);

CREATE TABLE audit_logs (
    log_id NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    log_message VARCHAR2(200),
    log_timestamp TIMESTAMP DEFAULT SYSTIMESTAMP
);

-- Dodaj przykładowe dane
INSERT INTO account_balances VALUES (101, 1000.00);
INSERT INTO account_balances VALUES (102, 500.00);
COMMIT;
```


---

**Część A: Specyfikacja pakietu (`FINANCE_UTILITIES` Package Specification)**

Napisz specyfikację pakietu `FINANCE_UTILITIES`, która będzie zawierać deklaracje wszystkich publicznych komponentów:

1. **Typ kolekcji**: Typ asocjacyjnej tablicy do przechowywania historii ostatnich logów (np. `t_recent_logs`, indeksowanej przez `PLS_INTEGER`, przechowującej `VARCHAR2(200)`).
2. **Zmienną publiczną**: `g_package_version` typu `VARCHAR2(20)` z wartością `'1.0.0'`.
3. **Funkcję**: `get_account_balance(p_account_id IN NUMBER) RETURN NUMBER`.
    * **Cel**: Zwraca bieżące saldo dla danego `account_id`.
4. **Procedurę**: `process_transaction(p_account_id IN NUMBER, p_type IN VARCHAR2, p_amount IN NUMBER)`.
    * **Cel**: Przetwarza transakcję (wpłata/wypłata), aktualizuje saldo i rejestruje transakcję w `transaction_history`. Powinna zawierać walidację (np. brak wystarczających środków na wypłatę).
5. **Procedurę**: `get_audit_trail(p_limit IN NUMBER, p_recent_logs OUT t_recent_logs)`.
    * **Cel**: Pobiera `p_limit` najnowszych logów z tabeli `audit_logs` i zwraca je w parametrze `OUT` typu kolekcji.

---

**Część B: Ciało pakietu (`FINANCE_UTILITIES` Package Body)**

Napisz ciało pakietu `FINANCE_UTILITIES`, implementując wszystkie deklaracje ze specyfikacji oraz dodając logikę wewnętrzną.

1. **Prywatna procedura**: `log_operation(p_message IN VARCHAR2)`.
    * **Cel**: Prywatna procedura, która wstawia komunikat `p_message` do tabeli `audit_logs`.
2. **Implementacja funkcji `get_account_balance`**:
    * Pobierz saldo z `account_balances`.
    * Obsłuż `NO_DATA_FOUND`, zwracając `NULL` lub `0`.
3. **Implementacja procedury `process_transaction`**:
    * Użyj prywatnej procedury `log_operation` do logowania każdej operacji (np. "Przetwarzanie transakcji dla konta [ID]").
    * Zaktualizuj saldo w `account_balances` (dodaj dla 'DEPOSIT', odejmij dla 'WITHDRAWAL').
    * Wstaw rekord do `transaction_history`.
    * **Walidacja wypłaty**: Jeśli `p_type` to 'WITHDRAWAL' i saldo po operacji byłoby ujemne, zgłoś błąd za pomocą `RAISE_APPLICATION_ERROR` (np. `-20001`, "Niewystarczające środki.").
    * Obsłuż inne wyjątki, logując błąd.
4. **Implementacja procedury `get_audit_trail`**:
    * Pobierz `p_limit` najnowszych logów z `audit_logs` (posortowanych malejąco po dacie).
    * Wypełnij kolekcję `p_recent_logs`.

---

**Część C: Testowanie pakietu**

Napisz anonimowy blok PL/SQL, który przetestuje funkcjonalność pakietu:

1. Wyświetl aktualne saldo konta `101` za pomocą funkcji `get_account_balance`.
2. Wykonaj transakcję `DEPOSIT` dla konta `101` na kwotę `200.00`.
3. Ponownie wyświetl saldo konta `101`.
4. Wykonaj transakcję `WITHDRAWAL` dla konta `102` na kwotę `100.00`.
5. Wyświetl saldo konta `102`.
6. **Wywołaj błąd**: Spróbuj wykonać transakcję `WITHDRAWAL` dla konta `102` na kwotę `1000.00` (co powinno zgłosić błąd braku środków).
7. Pobierz i wyświetl 5 najnowszych logów audytu za pomocą procedury `get_audit_trail`.
8. Wyświetl wartość publicznej zmiennej `g_package_version`.

**Oczekiwane rezultaty:**

* Poprawne wykonanie transakcji i aktualizacja sald.
* Pomyślne logowanie operacji w `audit_logs`.
* Przechwycenie błędu braku środków.
* Poprawne wyświetlenie logów i numeru wersji pakietu.


[^1]: skrypt.txt

[^2]: https://www.techsupper.com/2022/09/creating-procedures-functions-and-packages-in-pl-sql/

[^3]: http://www.pafumi.net/Collection_Exercises.html

[^4]: https://docs.oracle.com/cd/B19306_01/appdev.102/b14261/packages.htm

[^5]: https://stackoverflow.com/questions/64799379/create-package-with-function-and-procedure-pl-sql

[^6]: https://dev.to/mrcaption49/packages-in-plsql-5ci3

[^7]: https://www.w3resource.com/plsql-exercises/

[^8]: https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/plsql-collections-and-records.html

[^9]: https://docs.oracle.com/cd/B25329_01/doc/appdev.102/b25108/xedev_programs.htm

[^10]: https://www.youtube.com/watch?v=XXPFiw9R5AQ

[^11]: https://stackoverflow.com/questions/16041372/function-package-issue-pl-sql

