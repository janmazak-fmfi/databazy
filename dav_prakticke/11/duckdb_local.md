# DuckDB v príkazovom riadku

Pre [cvičenie 11](11.md) môžete použiť DuckDB na vlastnom počítači a uložiť databázu do súboru.

1. Na [inštalačnej stránke DuckDB](https://www.duckdb.org/install) vyberte **Command Line Interface (CLI)** a svoj operačný systém. Stiahnite aktuálnu stabilnú verziu a rozbaľte program `duckdb` (vo Windows `duckdb.exe`) do pracovného priečinka. Do toho istého priečinka uložte [employee.sql](employee.sql).
2. V termináli prejdite do pracovného priečinka a spustite DuckDB s názvom databázového súboru.

   Linux a macOS

   ```sh
   ./duckdb cv11.duckdb
   ```

   Windows (PowerShell)

   ```powershell
   .\duckdb.exe cv11.duckdb
   ```

   Ak už máte `duckdb` v `PATH`, stačí `duckdb cv11.duckdb`. DuckDB otvorí súbor `cv11.duckdb` alebo ho vytvorí pri prvom spustení.
3. Po spustení DuckDB načítajte tabuľky zamestnancov.

   ```text
   .read employee.sql
   ```

4. Do toho istého príkazového riadka vložte príkaz `CREATE OR REPLACE TABLE sales AS …` z kroku 3 časti [Vytvorenie tabuliek v prehliadači](11.md#vytvorenie-tabuliek-v-prehliadači). Príkaz vytvorí dva milióny predajov aj v lokálnej databáze. Overte počty riadkov.

   ```sql
   SELECT count(*) FROM employee;
   SELECT count(*) FROM sales;
   ```

   Očakávané výsledky sú `8` a `2000000`.

DuckDB ukončíte príkazom `.quit`. Pri ďalšom spustení otvorte ten istý súbor `cv11.duckdb` a pokračujte s uloženými tabuľkami.
