# World Cup Database

A PostgreSQL database project that stores and analyzes FIFA World Cup match data from 2014 and 2018.

## Project Overview

This project uses PostgreSQL to organize World Cup match data into relational tables and Bash scripts to insert and query information from the database.

## Technologies Used

- PostgreSQL
- SQL
- Bash Scripting

## Database Structure

The database contains two main tables:

- **teams:** Stores unique team names and team IDs.
- **games:** Stores match details, including year, round, goals, and references to winning and opposing teams.

## Project Files

| File | Description |
|---|---|
| `games.csv` | World Cup match dataset |
| `insert_data.sh` | Imports match data into PostgreSQL |
| `queries.sh` | Runs SQL queries for analysis |
| `worldcup.sql` | Database dump |
| `expected_output.txt` | Expected query results |

## Key SQL Concepts

- Relational database design
- Primary and foreign keys
- INNER JOIN
- Subqueries
- Aggregate functions
- GROUP BY and ORDER BY
- DISTINCT and filtering

## Running the Project

1. Create the PostgreSQL database.
2. Create the required tables.
3. Import the match data:

   ```bash
   ./insert_data.sh
   ```

4. Run the queries:

   ```bash
   ./queries.sh
   ```

## Author

**Sameer Dhakal**

- GitHub: [@dhakalsameer](https://github.com/dhakalsameer)

---

Completed as part of the [freeCodeCamp Relational Database Certification](https://www.freecodecamp.org/learn/relational-database/).
