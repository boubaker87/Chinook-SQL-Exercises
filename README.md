# Chinook SQL Exercises
A collection of 17 SQL exercises, solved with SQLite on the Chinook sample database. The exercises start with simple data lookups and build up to joins across multiple tables.
## About the database
[Chinook](https://github.com/lerocha/chinook-database) is a sample database that models a digital music store. It includes tables for artists, albums, tracks, genres, customers, and invoices. The database file (`chinook.db`) is included in this repository.
## What's covered

Level	Topic	                     Exercises	                   SQL concepts
1	looking at data	                1-5	                    select,where, order by, limit
2	filtering smarter	        6-9	                    like, distinct, in, between
3	counting and summarizing	10-13	                    count, sum, group by, having
4	combining tables	        14-17	                    join, aggregation across tables

Example questions from the exercises:

- Which artist has the most albums?
- Which customer spent the most money in total?
- Which countries have more than 5 customers?

## Files

- `exercises.sql.txt`: the 17 questions only
- `solutions.sql.txt`: my solution queries for all 17 exercises
- `chinook.db`: the SQLite database

## How to run it

1. Install [Visual Studio Code](https://code.visualstudio.com/) and [Node.js](https://nodejs.org/).
2. Install the **SQLTools** and **SQLTools SQLite** extensions in VS Code.
3. Clone or download this repository and open the folder in VS Code. Avoid commas and quotation marks in the folder path.
4. In the SQLTools panel, add a new SQLite connection and select `chinook.db`.
5. Open `exercises.sql` to try the questions yourself, or `solutions.sql` to see my answers. Click **Run on active connection** above any `-- @block` line to run that query.

Any other SQLite tool, such as DB Browser for SQLite, works as well.

## Tools used
- SQLite
- Visual Studio Code with SQLTools

- SQLite
- Visual Studio Code with SQLTools
