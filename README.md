# Final Project: pandemic Database (GOIT RDB)

## Task Description

### 1. Load Data

- Create the `pandemic` schema in the database (SQL).
- Set it as the default schema (SQL).
- Import data using the Import wizard (as in topic 3).
- Review the data. The Entity and Code attributes repeat — normalization is required.

```sql
CREATE SCHEMA pandemic;
USE pandemic;

SELECT * FROM infectious_cases;
SELECT COUNT(*) FROM infectious_cases;
```

### 2. Normalize to 3NF

- Normalize the `infectious_cases` table to the third normal form.
- Store **two** tables with normalized data in the same schema.
- Run `SELECT COUNT(*) FROM infectious_cases` to verify the number of records.

```sql
CREATE TABLE entities (
    id INT AUTO_INCREMENT PRIMARY KEY,
    entity VARCHAR(45) NOT NULL,
    code VARCHAR(45) NOT NULL,
    UNIQUE (entity, code)
);

INSERT INTO entities (entity, code)
SELECT DISTINCT Entity, Code
FROM infectious_cases
WHERE Entity IS NOT NULL AND Code IS NOT NULL;

SELECT * FROM entities;
SELECT COUNT(*) FROM entities;

CREATE TABLE normalized_infectious_cases (
    id INT AUTO_INCREMENT PRIMARY KEY,
    entity_id INT NOT NULL,
    year INT NOT NULL,
    number_yaws VARCHAR(50),
    polio_cases INT,
    cases_guinea_worm INT,
    number_rabies VARCHAR(50),
    number_malaria VARCHAR(50),
    number_hiv VARCHAR(50),
    number_tuberculosis VARCHAR(50),
    number_smallpox VARCHAR(50),
    number_cholera_cases VARCHAR(50),
    FOREIGN KEY (entity_id) REFERENCES entities(id)
);

INSERT INTO normalized_infectious_cases (
    entity_id,
    year,
    number_yaws,
    polio_cases,
    cases_guinea_worm,
    number_rabies,
    number_malaria,
    number_hiv,
    number_tuberculosis,
    number_smallpox,
    number_cholera_cases
)
SELECT
    e.id,
    ic.Year,
    ic.Number_yaws,
    ic.polio_cases,
    ic.cases_guinea_worm,
    ic.Number_rabies,
    ic.Number_malaria,
    ic.Number_hiv,
    ic.Number_tuberculosis,
    ic.Number_smallpox,
    ic.Number_cholera_cases
FROM infectious_cases ic
JOIN entities e ON ic.Entity = e.entity AND ic.Code = e.code;

SELECT * FROM normalized_infectious_cases;
SELECT COUNT(*) FROM normalized_infectious_cases;
```

**Result:** `SELECT COUNT(*) FROM infectious_cases` returns 7271 records (for mentor verification).

### 3. Data Analysis

- For each unique Entity and Code combination (or their id), compute:
  - average, minimum, maximum, and sum for `Number_rabies`.
- Filter out empty values `''` in `Number_rabies`.
- Sort the result by average value in descending order.
- Return only **10** rows.

```sql
SELECT
    nic.entity_id,
    AVG(CAST(NULLIF(nic.number_rabies, '') AS DECIMAL(10,3))) AS avg_rabies,
    MIN(CAST(NULLIF(nic.number_rabies, '') AS DECIMAL(10,3))) AS min_rabies,
    MAX(CAST(NULLIF(nic.number_rabies, '') AS DECIMAL(10,3))) AS max_rabies,
    SUM(CAST(NULLIF(nic.number_rabies, '') AS DECIMAL(10,3))) AS sum_rabies
FROM normalized_infectious_cases nic
GROUP BY nic.entity_id
ORDER BY avg_rabies DESC
LIMIT 10;
```

### 4. Year Difference Column

For the `Year` column, build the following using built-in SQL functions:

- attribute — date of the first of January of that year (e.g. `1996` → `1996-01-01`);
- attribute — current date;
- attribute — difference in years between these two dates.

```sql
SELECT
    nic.entity_id,
    nic.year,
    MAKEDATE(nic.year, 1) AS year_start,
    CURDATE() AS cur_date,
    TIMESTAMPDIFF(YEAR, MAKEDATE(nic.year, 1), NOW()) AS year_dif
FROM normalized_infectious_cases nic;
```

### 5. Custom Function

- Create a function: input — year value; output — difference in years between the current date and the date `YYYY-01-01` built from that year.
- Use the function on the data (e.g. in a SELECT from the table).

The function takes a year and returns the difference in years between `YYYY-01-01` and the current date.

```sql
DROP FUNCTION IF EXISTS YearDifferent;

DELIMITER //

CREATE FUNCTION YearDifferent(start_year INT)
RETURNS INT
DETERMINISTIC
BEGIN
    RETURN TIMESTAMPDIFF(YEAR, MAKEDATE(start_year, 1), CURDATE());
END //

DELIMITER ;
```

**Using the function on data:**

```sql
SELECT
    nic.entity_id,
    nic.year,
    YearDifferent(nic.year) AS year_dif
FROM normalized_infectious_cases nic;
```
