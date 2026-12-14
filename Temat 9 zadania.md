### Zadania do Tematu 9: Wyzwalacze (Triggers)

**Wymagania wstępne:**
Przed rozpoczęciem zadań, upewnij się, że posiadasz tabelę `employees_copy`. Jeśli nie, utwórz ją:

```sql
CREATE TABLE employees_copy AS SELECT * FROM employees;
```

Utwórz także tabelę do logowania zmian:

```sql
CREATE TABLE audit_log (
    log_message VARCHAR2(500),
    log_timestamp TIMESTAMP DEFAULT SYSTIMESTAMP
);
```


---

**Zadanie 1: Wyzwalacz `BEFORE EACH ROW` z predykatami warunkowymi i kwalifikatorami `:OLD`/:`NEW`**

Napisz wyzwalacz `TRG_EMP_VALIDATION`, który przed każdą operacją `INSERT` lub `UPDATE` na tabeli `employees_copy` będzie walidował dane.

1. Wyzwalacz ma być typu `BEFORE INSERT OR UPDATE` i działać na poziomie wiersza (`FOR EACH ROW`).
2. **Dla operacji `INSERT`**:
    * Sprawdź, czy nowa pensja (`:NEW.salary`) jest większa od zera. Jeśli nie, zgłoś błąd za pomocą `RAISE_APPLICATION_ERROR(-20001, 'Pensja musi być dodatnia.')`.
    * Automatycznie zamień `job_id` na wielkie litery, niezależnie od tego, co podał użytkownik (`:NEW.job_id := UPPER(:NEW.job_id);`).
3. **Dla operacji `UPDATE`**:
    * Sprawdź, czy nowa pensja (`:NEW.salary`) nie jest niższa niż stara pensja (`:OLD.salary`). Jeśli jest, zgłoś błąd `RAISE_APPLICATION_ERROR(-20002, 'Nie można obniżyć pensji pracownika.')`.
4. Użyj predykatów warunkowych (`INSERTING`, `UPDATING`), aby rozróżnić logikę dla obu operacji.

**Testowanie:**

* Spróbuj wstawić nowego pracownika z ujemną pensją.
* Spróbuj zaktualizować pensję istniejącego pracownika, obniżając ją.
* Wstaw nowego pracownika z `job_id` pisanym małymi literami i sprawdź, czy zostało zamienione na wielkie.

---

**Zadanie 2: Wyzwalacz `AFTER EACH ROW` z klauzulą `WHEN`**

Napisz wyzwalacz `TRG_AUDIT_SALARY_CHANGES`, który będzie logował informację o aktualizacji pensji, ale tylko wtedy, gdy operacja dotyczy działu kadr (`department_id = 50`). Wyzwalacz ma działać na poziomie wiersza.

1. Wyzwalacz ma być typu `AFTER UPDATE OF salary ON employees_copy`.
2. Wyzwalacz ma działać na poziomie instrukcji (brak `FOR EACH ROW`).
3. Użyj klauzuli `WHEN`, aby wyzwalacz odpalał się tylko dla operacji na `department_id = 50`
4. W ciele wyzwalacza (`BEGIN...END`) wstaw do tabeli `audit_log` komunikat: `'Zaktualizowano pensje pracowników z departamentu {department_id}'.

**Testowanie:**

* Zaktualizuj pensję pracowników z departamentu 50 i sprawdź, czy log został dodany.


---

**Zadanie 3: Wyzwalacz `INSTEAD OF` na widoku**

Utwórz widok `VW_MANAGERS`, który wyświetla tylko pracowników na stanowiskach menedżerskich (kończących się na `_MAN`). Następnie napisz wyzwalacz, który umożliwi usuwanie menedżerów poprzez ten widok.

1. Utwórz widok `VW_MANAGERS`:

```sql
CREATE OR REPLACE VIEW vw_managers AS
SELECT employee_id, first_name, last_name, email, job_id
FROM employees_copy
WHERE job_id LIKE '%\_MAN' ESCAPE '\';
```

2. Napisz wyzwalacz `TRG_DELETE_MANAGER` typu `INSTEAD OF DELETE` na widoku `vw_managers`, działający na poziomie wiersza.
3. W ciele wyzwalacza, zamiast próbować usunąć rekord z widoku, wykonaj operację `DELETE` na tabeli bazowej `employees_copy`, używając `:OLD.employee_id` do zidentyfikowania odpowiedniego wiersza.
4. Dodatkowo, wstaw do tabeli `audit_log` komunikat o usunięciu menedżera, np. `'Usunięto menedżera: ' || :OLD.first_name || ' ' || :OLD.last_name`.

**Testowanie:**

* Sprawdź, ilu jest menedżerów w tabeli `employees_copy`.
* Wykonaj `DELETE FROM vw_managers`.
* Sprawdź, czy menedżerowie zostali usuniętci z `employees_copy` i czy pojawiły się wpisy  w `audit_log`.

---

**Zadanie 4: Wyzwalacz złożony (`COMPOUND TRIGGER`) do kontroli masowych operacji**

Napisz wyzwalacz złożony `TRG_COMPOUND_DEPT_OPS`, który będzie kontrolował masowe usuwanie pracowników z jednego departamentu.

1. Wyzwalacz ma być typu `FOR DELETE ON employees_copy` i być typu `COMPOUND`.
2. **Sekcja deklaracji**: Zadeklaruj zmienną globalną dla wyzwalacza `g_deleted_count NUMBER := 0;` oraz stałą `c_delete_limit CONSTANT NUMBER := 5;`.
3. **Sekcja `BEFORE STATEMENT`**:
    * Wstaw do tabeli `audit_log` komunikat `'Rozpoczęto operację masowego usuwania pracowników.'`.
4. **Sekcja `AFTER EACH ROW`**:
    * Zwiększaj licznik `g_deleted_count` o 1 dla każdego usuniętego wiersza.
5. **Sekcja `AFTER STATEMENT`**:
    * Sprawdź, czy `g_deleted_count` przekroczył limit `c_delete_limit`.
    * Jeśli tak, zgłoś błąd `RAISE_APPLICATION_ERROR(-20010, 'Próba usunięcia więcej niż ' || c_delete_limit || ' pracowników w jednej operacji jest niedozwolona.')`.
    * Jeśli nie, wstaw do `audit_log` komunikat `'Zakończono operację, usunięto ' || g_deleted_count || ' pracowników.'`.

**Testowanie:**

* Spróbuj usunąć 3 pracowników z jednego departamentu. Sprawdź logi.
* Spróbuj usunąć wszystkich pracowników z departamentu, w którym jest więcej niż 5 osób. Sprawdź, czy operacja została zablokowana i czy transakcja została wycofana.

[^1]: skrypt.txt

[^2]: https://docs.oracle.com/cd/B10500_01/appdev.920/a96590/adg13trg.htm

[^3]: https://www.ibm.com/docs/en/ias?topic=plsql-trigger-variables

[^4]: https://www.youtube.com/watch?v=AMqSXqUb0EQ

[^5]: https://stackoverflow.com/questions/13135295/plsql-new-and-old

[^6]: https://www.cs.utahtech.edu/it/4310/plSQL/Triggers-3.pdf

[^7]: https://www.oracletutorial.com/plsql-tutorial/oracle-row-level-triggers/

[^8]: https://stackoverflow.com/questions/51285744/use-of-referencing-new-as-new-old-as-old-while-creating-a-trigger

[^9]: https://www.softwaretestinghelp.com/triggers-in-pl-sql/

[^10]: https://www.youtube.com/watch?v=5pCf1V-_fo8

[^11]: https://dba.stackexchange.com/questions/72525/oracle-triggers-before-update-and-before-insert-separate-or-combined

