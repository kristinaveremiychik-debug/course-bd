# Лабораторна робота №5
## Адміністрування та оптимізація бази даних PostgreSQL

**СУБД:** PostgreSQL (Supabase)  
**Схема:** `library_lab3`

---

## Мета роботи

Набути практичних навичок адміністрування бази даних PostgreSQL, створення та використання індексів, представлень, тригерів, правил, процедур і ролей користувачів, а також ознайомитися з моніторингом та оптимізацією роботи бази даних.

## Хід роботи

### Рівень 1. Базове адміністрування та оптимізація

#### 1. Аналіз виконання SQL-запитів

Для оцінювання плану та часу виконання запитів використано команду `EXPLAIN ANALYZE`. Перевірено запити з об'єднанням таблиць книг, авторів, читачів, видач і бронювань.

```sql
EXPLAIN ANALYZE
SELECT b.title, a.full_name
FROM library_lab3.books b
JOIN library_lab3.authors a ON b.author_id = a.author_id
WHERE b.published_year >= 2000;

EXPLAIN ANALYZE
SELECT l.lending_id, b.title, r.full_name
FROM library_lab3.lendings l
JOIN library_lab3.books b ON l.book_id = b.book_id
JOIN library_lab3.readers r ON l.reader_id = r.reader_id;

EXPLAIN ANALYZE
SELECT rs.reservation_id, b.title, r.full_name
FROM library_lab3.reservations rs
JOIN library_lab3.books b ON rs.book_id = b.book_id
JOIN library_lab3.readers r ON rs.reader_id = r.reader_id;
```

**Результат:** отримано плани виконання та фактичний час виконання трьох запитів.

**Місце для зображення:**  
*Рисунок 1 – Аналіз виконання SQL-запитів за допомогою EXPLAIN ANALYZE.*

![Скріншот 01](screenshots/Скріншот%2001.png)

#### 2. Створення індексів

Для прискорення пошуку створено індекси за роком видання книги та зовнішніми ключами таблиць видач і бронювань.

```sql
CREATE INDEX IF NOT EXISTS idx_books_published_year
ON library_lab3.books(published_year);

CREATE INDEX IF NOT EXISTS idx_lendings_book_id
ON library_lab3.lendings(book_id);

CREATE INDEX IF NOT EXISTS idx_reservations_book_id
ON library_lab3.reservations(book_id);

ANALYZE library_lab3.books;
ANALYZE library_lab3.lendings;
ANALYZE library_lab3.reservations;
```

**Результат:** створено індекси та оновлено статистику таблиць.

**Місце для зображення:**  
*Рисунок 2 – Перелік створених індексів.*

![Скріншот 02](screenshots/Скріншот%2002.png)

#### 3. Створення представлень (VIEW)

Створено представлення для перегляду книг разом з авторами та історії видач книг читачам.

```sql
CREATE OR REPLACE VIEW library_lab3.books_with_authors AS
SELECT b.book_id, b.title, a.full_name AS author_name,
       b.published_year, b.available_copies
FROM library_lab3.books b
JOIN library_lab3.authors a ON b.author_id = a.author_id;

CREATE OR REPLACE VIEW library_lab3.reader_lendings AS
SELECT r.reader_id, r.full_name AS reader_name,
       b.title AS book_title, l.lending_date
FROM library_lab3.lendings l
JOIN library_lab3.readers r ON l.reader_id = r.reader_id
JOIN library_lab3.books b ON l.book_id = b.book_id;
```

**Результат:** створено представлення для зручного отримання пов'язаної інформації з декількох таблиць.

**Місце для зображення:**  
*Рисунок 3 – Представлення, створені у схемі library_lab3.*

![Скріншот 03](screenshots/Скріншот%2003.png)

#### 4. Аудит змін у таблицях

У базі даних використовується тригер аудиту таблиці `books`, який фіксує операції додавання, оновлення та видалення записів у журналі `audit_log`. Також наявний тригер збереження попередніх версій записів книг.

**Місце для зображення:**  
*Рисунок 4 – Тригери аудиту в базі даних.*

![Скріншот 04](screenshots/Скріншот%2004.png)

#### 5. Створення ролі читача та надання прав

Створено роль `library_reader`, якій надано право використання схеми та читання даних із таблиць книг і авторів.

```sql
CREATE ROLE library_reader LOGIN;
GRANT USAGE ON SCHEMA library_lab3 TO library_reader;
GRANT SELECT ON library_lab3.books, library_lab3.authors TO library_reader;
```

**Результат:** роль отримала права `SELECT` на визначені таблиці.

**Місце для зображення:**  
*Рисунок 5 – Права доступу ролі library_reader.*

![Скріншот 05](screenshots/Скріншот%2005.png)

---

### Рівень 2. Розширене адміністрування

#### 6. Створення правила для оновлення даних через представлення

Створено представлення `lendings_update_view` та правило `update_lendings_view`, яке перенаправляє операцію оновлення представлення до базової таблиці `lendings`.

```sql
CREATE OR REPLACE VIEW library_lab3.lendings_update_view AS
SELECT lending_id, book_id, reader_id, lending_date
FROM library_lab3.lendings;

CREATE OR REPLACE RULE update_lendings_view AS
ON UPDATE TO library_lab3.lendings_update_view
DO INSTEAD
UPDATE library_lab3.lendings
SET book_id = NEW.book_id,
    reader_id = NEW.reader_id,
    lending_date = NEW.lending_date
WHERE lending_id = OLD.lending_id;
```

**Місце для зображення:**  
*Рисунок 6 – Правило оновлення даних через представлення.*

![Скріншот 06](screenshots/Скріншот%2006.png)

#### 7. Перевірка структури журналу аудиту

Перевірено структуру таблиці `audit_log`, у якій зберігається інформація про зміни даних.

**Місце для зображення:**  
*Рисунок 7 – Структура таблиці audit_log.*

![Скріншот 07](screenshots/Скріншот%2007.png)

#### 8. Перегляд записів журналу аудиту

Переглянуто записи журналу аудиту, які містять відомості про виконані операції та відповідні дані записів.

**Місце для зображення:**  
*Рисунок 8 – Записи журналу аудиту.*

![Скріншот 08](screenshots/Скріншот%2008.png)

#### 9. Створення часткових індексів

Створено часткові індекси для книг, які мають доступні примірники, та для записів видач із заповненою датою.

```sql
CREATE INDEX IF NOT EXISTS idx_books_available
ON library_lab3.books(book_id)
WHERE available_copies > 0;

CREATE INDEX IF NOT EXISTS idx_lendings_recent
ON library_lab3.lendings(lending_date)
WHERE lending_date IS NOT NULL;
```

**Результат:** часткові індекси охоплюють лише записи, які відповідають заданим умовам.

**Місце для зображення:**  
*Рисунок 9 – Часткові індекси.*

![Скріншот 09](screenshots/Скріншот%2009.png)

#### 10. Резервне копіювання бази даних

Під час перевірки можливостей резервного копіювання в Supabase встановлено, що автоматичні резервні копії не входять до безкоштовного тарифного плану. Створення резервної копії командою `pg_dump` у межах цієї роботи не виконувалося, оскільки локальні інструменти Supabase CLI та Node.js були відсутні.

**Місце для зображення:**  
*Рисунок 10 – Повідомлення Supabase про обмеження резервного копіювання на безкоштовному тарифі.*

![Скріншот 10](screenshots/Скріншот%2010.png)

---

### Рівень 3. Поглиблена оптимізація та моніторинг

#### 11. Створення матеріалізованого представлення

Створено матеріалізоване представлення `reader_lending_stats`, яке зберігає кількість видач для кожного читача.

```sql
CREATE MATERIALIZED VIEW library_lab3.reader_lending_stats AS
SELECT r.reader_id, r.full_name AS reader_name,
       COUNT(l.lending_id) AS total_lendings
FROM library_lab3.readers r
LEFT JOIN library_lab3.lendings l ON r.reader_id = l.reader_id
GROUP BY r.reader_id, r.full_name;

CREATE UNIQUE INDEX idx_reader_lending_stats
ON library_lab3.reader_lending_stats(reader_id);
```

**Місце для зображення:**  
*Рисунок 11 – Дані матеріалізованого представлення reader_lending_stats.*

![Скріншот 11](screenshots/Скріншот%2011.png)

#### 12. Створення тригера оновлення статистики

Створено функцію та тригер, які запускають оновлення матеріалізованого представлення після операцій додавання, зміни або видалення записів у таблиці `lendings`.

```sql
CREATE OR REPLACE FUNCTION library_lab3.refresh_reader_stats()
RETURNS TRIGGER LANGUAGE plpgsql AS $$
BEGIN
    REFRESH MATERIALIZED VIEW library_lab3.reader_lending_stats;
    RETURN NULL;
END;
$$;

CREATE TRIGGER refresh_reader_stats_trigger
AFTER INSERT OR UPDATE OR DELETE
ON library_lab3.lendings
FOR EACH STATEMENT
EXECUTE FUNCTION library_lab3.refresh_reader_stats();
```

**Місце для зображення:**  
*Рисунок 12 – Тригер автоматичного оновлення статистики.*

![Скріншот 12](screenshots/Скріншот%2012.png)

#### 13. Створення тригера зміни кількості доступних примірників

Створено функцію та тригер, які змінюють кількість доступних примірників книги після додавання або видалення запису про видачу.

```sql
CREATE OR REPLACE FUNCTION library_lab3.update_available_copies()
RETURNS TRIGGER LANGUAGE plpgsql AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        UPDATE library_lab3.books
        SET available_copies = available_copies - 1
        WHERE book_id = NEW.book_id;
        RETURN NEW;
    ELSIF TG_OP = 'DELETE' THEN
        UPDATE library_lab3.books
        SET available_copies = available_copies + 1
        WHERE book_id = OLD.book_id;
        RETURN OLD;
    END IF;
    RETURN NULL;
END;
$$;

CREATE TRIGGER update_available_copies_trigger
AFTER INSERT OR DELETE
ON library_lab3.lendings
FOR EACH ROW
EXECUTE FUNCTION library_lab3.update_available_copies();
```

**Місце для зображення:**  
*Рисунок 13 – Тригер зміни кількості доступних примірників.*

![Скріншот 13](screenshots/Скріншот%2013.png)

#### 14. Створення ролей користувачів

Створено ролі адміністратора, модератора та звичайного користувача з різними рівнями доступу до таблиць схеми `library_lab3`.

```sql
CREATE ROLE library_admin NOLOGIN;
CREATE ROLE library_moderator NOLOGIN;
CREATE ROLE library_regular_user NOLOGIN;

GRANT USAGE ON SCHEMA library_lab3
TO library_admin, library_moderator, library_regular_user;

GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA library_lab3
TO library_admin;

GRANT SELECT, INSERT, UPDATE, DELETE
ON ALL TABLES IN SCHEMA library_lab3
TO library_moderator;

GRANT SELECT
ON ALL TABLES IN SCHEMA library_lab3
TO library_regular_user;
```

**Результат:** налаштовано ролі з різними наборами привілеїв.

**Місце для зображення:**  
*Рисунок 14 – Ролі користувачів бази даних.*

![Скріншот 14](screenshots/Скріншот%2014.png)

#### 15. Створення процедури оптимізації

Створено процедуру `optimize_database`, яка запускає команду `ANALYZE` для основних таблиць схеми та оновлює статистику, що використовується планувальником запитів.

```sql
CREATE OR REPLACE PROCEDURE library_lab3.optimize_database()
LANGUAGE plpgsql AS $$
BEGIN
    ANALYZE library_lab3.books;
    ANALYZE library_lab3.authors;
    ANALYZE library_lab3.readers;
    ANALYZE library_lab3.lendings;
    ANALYZE library_lab3.reservations;
    ANALYZE library_lab3.book_versions;
    RAISE NOTICE 'Оптимізацію бази даних завершено';
END;
$$;

CALL library_lab3.optimize_database();
```

**Результат:** процедуру створено та викликано. Вона оновлює статистику таблиць; перебудову індексів ця процедура не виконує.

**Місце для зображення:**  
*Рисунок 15 – Процедура оптимізації бази даних.*

![Скріншот 15](screenshots/Скріншот%2015.png)

#### 16. Моніторинг використання індексів

Для оцінювання використання індексів переглянуто статистику системного представлення `pg_stat_user_indexes`.

```sql
SELECT schemaname, relname AS table_name,
       indexrelname AS index_name,
       idx_scan AS index_scans,
       idx_tup_read AS tuples_read,
       idx_tup_fetch AS tuples_fetched
FROM pg_stat_user_indexes
WHERE schemaname = 'library_lab3'
ORDER BY idx_scan DESC;
```

**Результат:** отримано кількість звернень до індексів та статистику прочитаних і отриманих рядків.

**Місце для зображення:**  
*Рисунок 16 – Моніторинг використання індексів.*

![Скріншот 16](screenshots/Скріншот%2016.png)

#### 17. Аналіз статистики виконання запитів

Для аналізу запитів до схеми `library_lab3` використано розширення `pg_stat_statements`.

```sql
SELECT calls AS executions,
       ROUND(mean_exec_time::numeric, 2) AS avg_time_ms,
       LEFT(query, 300) AS sql_query
FROM pg_stat_statements
WHERE query ILIKE '%library_lab3%'
ORDER BY mean_exec_time DESC
LIMIT 10;
```

**Результат:** отримано статистику кількості виконань і середнього часу виконання запитів. У вибірці можуть бути присутні команди створення та зміни об'єктів бази даних, тому ці значення не є окремим контрольованим тестом продуктивності.

**Місце для зображення:**  
*Рисунок 17 – Статистика виконання запитів до схеми library_lab3.*

![Скріншот 17](screenshots/Скріншот%2017.png)

---

## Висновок

Під час лабораторної роботи було виконано налаштування та адміністрування бази даних PostgreSQL у Supabase. Створено звичайні й часткові індекси, представлення та матеріалізоване представлення, правило оновлення даних, функції, тригери, процедуру оптимізації та ролі користувачів. Також перевірено журнал аудиту, статистику використання індексів і статистику виконання SQL-запитів.

У результаті роботи отримано практичні навички керування доступом, автоматизації окремих операцій за допомогою тригерів, аналізу запитів та моніторингу бази даних. Автоматичне резервне копіювання в Supabase не було доступне на використаному безкоштовному тарифі, а резервна копія через `pg_dump` у межах роботи не створювалася.
