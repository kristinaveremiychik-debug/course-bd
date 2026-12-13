# Лабораторна робота № 5

**Тема:** Управління базами даних, оптимізація продуктивності та
автоматизація.

## Мета роботи

Ознайомитися з методами оптимізації продуктивності баз даних PostgreSQL,
навчитися аналізувати виконання SQL-запитів, створювати індекси та
представлення, використовувати тригери, процедури й ролі користувачів, а
також здійснювати моніторинг роботи бази даних.

## Середовище виконання

-   СУБД: PostgreSQL.
-   Платформа: Supabase.
-   Схема бази даних: `library_lab3`.
-   Основні таблиці: `books`, `authors`, `readers`, `lendings`,
    `reservations`, `book_versions`, `audit_log`.

## Хід роботи

### Рівень 1. Базова оптимізація та автоматизація

#### 1. Аналіз продуктивності SQL-запитів

За допомогою команди `EXPLAIN ANALYZE` було проаналізовано три запити,
що використовують таблиці книг, авторів, читачів, видач та бронювань.
Отримано плани виконання запитів і виміряно час їх виконання.

#### 2. Створення індексів

Для оптимізації запитів створено індекси:

``` sql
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

Після створення індексів повторно виконано аналіз запитів. Для невеликої
кількості записів PostgreSQL не завжди обирає індексне сканування,
оскільки послідовне сканування може бути швидшим.

#### 3. Створення представлень

Створено два представлення: `books_with_authors`, яке об'єднує дані про
книги та авторів, і `reader_lendings`, яке показує інформацію про
читачів та видані їм книги.

``` sql
CREATE OR REPLACE VIEW library_lab3.books_with_authors AS
SELECT
    b.book_id,
    b.title,
    a.full_name AS author_name,
    b.published_year,
    b.available_copies
FROM library_lab3.books b
JOIN library_lab3.authors a
    ON b.author_id = a.author_id;

CREATE OR REPLACE VIEW library_lab3.reader_lendings AS
SELECT
    r.reader_id,
    r.full_name AS reader_name,
    b.title AS book_title,
    l.lending_date
FROM library_lab3.lendings l
JOIN library_lab3.readers r
    ON l.reader_id = r.reader_id
JOIN library_lab3.books b
    ON l.book_id = b.book_id;
```

#### 4. Автоматичне ведення журналу змін

Для таблиці `books` використовувався наявний тригер
`books_audit_trigger`, який фіксує операції додавання, оновлення та
видалення записів у таблиці `audit_log`.

#### 5. Створення користувача з обмеженими правами

Створено роль `library_reader`, якій надано право перегляду таблиць
`books` та `authors`.

``` sql
CREATE ROLE library_reader LOGIN;
GRANT USAGE ON SCHEMA library_lab3 TO library_reader;
GRANT SELECT ON library_lab3.books, library_lab3.authors
TO library_reader;
```

### Рівень 2. Розширені механізми автоматизації

#### 1. Створення оновлюваного представлення

Створено представлення `lendings_update_view` та правило
`update_lendings_view`, яке передає операції оновлення до основної
таблиці `lendings`.

``` sql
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

#### 2. Перевірка даних за допомогою тригера

Створено функцію `validate_lending()` і тригер
`validate_lending_trigger`, який перевіряє дату видачі та наявність
доступних примірників книги перед додаванням запису.

``` sql
CREATE OR REPLACE FUNCTION library_lab3.validate_lending()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    IF NEW.lending_date IS NULL THEN
        RAISE EXCEPTION 'Дата видачі не може бути порожньою';
    END IF;

    IF NOT EXISTS (
        SELECT 1
        FROM library_lab3.books
        WHERE book_id = NEW.book_id
          AND available_copies > 0
    ) THEN
        RAISE EXCEPTION 'Книга відсутня або немає доступних примірників';
    END IF;

    RETURN NEW;
END;
$$;

CREATE TRIGGER validate_lending_trigger
BEFORE INSERT ON library_lab3.lendings
FOR EACH ROW
EXECUTE FUNCTION library_lab3.validate_lending();
```

#### 3. Створення системи аудиту

Створено функцію `universal_audit()`, яка призначена для фіксації
операцій INSERT, UPDATE та DELETE. Для збереження інформації
використовується таблиця `audit_log`. Функцію та тригери було створено
для таблиць схеми, крім `audit_log` і `books`, оскільки для книг уже
існував окремий тригер аудиту.

#### 4. Створення часткових індексів

Створено часткові індекси для книг із доступними примірниками та записів
видач із заповненою датою.

``` sql
CREATE INDEX IF NOT EXISTS idx_books_available
ON library_lab3.books(book_id)
WHERE available_copies > 0;

CREATE INDEX IF NOT EXISTS idx_lendings_recent
ON library_lab3.lendings(lending_date)
WHERE lending_date IS NOT NULL;
```

#### 5. Резервне копіювання

Перевірено можливості розділу **Database → Backups** у Supabase. На
безкоштовному тарифі Free автоматичні резервні копії проєкту недоступні.
Команду `pg_dump` не виконано, оскільки Supabase CLI та необхідні
інструменти локально не були встановлені.

### Рівень 3. Розширена автоматизація та моніторинг

#### 1. Створення матеріалізованого представлення

Створено матеріалізоване представлення `reader_lending_stats`, яке
містить інформацію про читачів і загальну кількість виданих їм книг.

``` sql
CREATE MATERIALIZED VIEW library_lab3.reader_lending_stats AS
SELECT
    r.reader_id,
    r.full_name AS reader_name,
    COUNT(l.lending_id) AS total_lendings
FROM library_lab3.readers r
LEFT JOIN library_lab3.lendings l
    ON r.reader_id = l.reader_id
GROUP BY r.reader_id, r.full_name;

CREATE UNIQUE INDEX idx_reader_lending_stats
ON library_lab3.reader_lending_stats(reader_id);
```

Для автоматичного оновлення представлення створено функцію та тригер,
який спрацьовує після INSERT, UPDATE або DELETE у таблиці `lendings`.

``` sql
CREATE OR REPLACE FUNCTION library_lab3.refresh_reader_stats()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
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

#### 2. Створення каскадних тригерів

Створено функцію `update_available_copies()` і тригер
`update_available_copies_trigger`. Вони автоматично змінюють кількість
доступних примірників книги: зменшують її після додавання видачі та
збільшують після видалення запису про видачу.

``` sql
CREATE OR REPLACE FUNCTION library_lab3.update_available_copies()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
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

#### 3. Створення ієрархії ролей

Створено три ролі з різними рівнями доступу:

-   `library_admin` --- повний доступ до таблиць;
-   `library_moderator` --- перегляд і зміна даних;
-   `library_regular_user` --- лише перегляд даних.

``` sql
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

#### 4. Створення процедури оптимізації

Створено процедуру `optimize_database()`, яка виконує команду ANALYZE
для основних таблиць бібліотеки та оновлює статистику, необхідну
планувальнику запитів PostgreSQL.

``` sql
CREATE OR REPLACE PROCEDURE library_lab3.optimize_database()
LANGUAGE plpgsql
AS $$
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

Процедуру було успішно створено та виконано. Перебудову індексів у цій
процедурі не реалізовано.

#### 5. Моніторинг продуктивності бази даних

Для аналізу використання індексів використано системне представлення
`pg_stat_user_indexes`.

``` sql
SELECT
    schemaname,
    relname AS table_name,
    indexrelname AS index_name,
    idx_scan AS index_scans,
    idx_tup_read AS tuples_read,
    idx_tup_fetch AS tuples_fetched
FROM pg_stat_user_indexes
WHERE schemaname = 'library_lab3'
ORDER BY idx_scan DESC;
```

Також перевірено наявність розширення `pg_stat_statements` та отримано
список запитів із найбільшим середнім часом виконання.

``` sql
SELECT
    calls AS executions,
    ROUND(total_exec_time::numeric, 2) AS total_time_ms,
    ROUND(mean_exec_time::numeric, 2) AS avg_time_ms,
    rows AS returned_rows,
    LEFT(query, 300) AS sql_query
FROM pg_stat_statements
WHERE query NOT ILIKE '%pg_stat_statements%'
ORDER BY mean_exec_time DESC
LIMIT 10;
```

Окремо виконано аналіз запитів схеми `library_lab3`. Серед отриманих
результатів найбільший середній час становив 31,10 мс.

``` sql
SELECT
    calls AS executions,
    ROUND(mean_exec_time::numeric, 2) AS avg_time_ms,
    LEFT(query, 300) AS sql_query
FROM pg_stat_statements
WHERE query ILIKE '%library_lab3%'
ORDER BY mean_exec_time DESC
LIMIT 10;
```

Отримані дані дозволяють оцінювати використання індексів і знаходити
запити з найбільшим середнім часом виконання.

## Висновок

Під час виконання лабораторної роботи було досліджено можливості
PostgreSQL щодо оптимізації продуктивності та автоматизації роботи баз
даних. Створено індекси, представлення, правила, тригери, функції та
процедури. Налаштовано ролі користувачів із різними правами доступу,
реалізовано механізми аудиту та автоматичного оновлення
матеріалізованого представлення.

За допомогою `EXPLAIN ANALYZE`, `pg_stat_user_indexes` та
`pg_stat_statements` проведено аналіз продуктивності запитів і
використання індексів.

У результаті роботи отримано практичні навички адміністрування,
оптимізації та автоматизації баз даних PostgreSQL. Резервне копіювання
через `pg_dump` та перебудову індексів у процедурі оптимізації не було
реалізовано.
