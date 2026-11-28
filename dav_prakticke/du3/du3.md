# Domáca úloha č. 3 (15 bodov)

Úloha pozostáva z dvoch častí: rozšírenie tabuľky evidujúcej vyriešené testy o skóre a napísanie programu, pomocou ktorého budú študenti cez konzolu vypĺňať test. Budeme používať databázu popísanú v [druhej domácej úlohe](../du2/du2.md).

### Skóre

Do tabuľky, kde evidujete vypracovania testov študentmi, pridajte stĺpec pre _skóre_, t.j. podiel správnych odpovedí k celkovému počtu otázok testu, uložený ako číslo od 0.00 do 1.00 zaokrúhlené na dve desatinné miesta (zodpovedá zaokrúhleniu na celé percentá). Skóre určujeme ako podiel, kde menovateľ je vždy celkový počet otázok testu, bez ohľadu na počet zatiaľ zodpovedaných otázok. Pridelený test musí obsahovať aspoň jednu otázku, takže menovateľ nie je nulový.

V PostgreSQL použite typ `DECIMAL(3,2)`. V SQLite môže mať uložené skóre viac desatinných miest aj pri deklarácii `DECIMAL(3,2)` ([dokumentácia typov SQLite](https://www.sqlite.org/datatype3.html#affinity_name_examples)). Pred uložením ho preto zaokrúhlite pomocou [`ROUND(..., 2)`](https://www.sqlite.org/lang_corefunc.html#round). Pre skóre použite `NOT NULL` a jeho rozsah strážte pomocou `CHECK`.

Konzistenciu dát v databáze zabezpečíme pomocou triggrov.
1. Pre PostgreSQL napíšte SQL funkciu `calculate_student_score`, ktorá pre jedno vypracovanie testu vypočíta a vráti príslušné skóre. Funkcia nemení uložené dáta.
2. Vytvorte trigger, ktorý pri _vložení_, _zmene_ a _zmazaní_ odpovede nastaví uložené skóre príslušného vypracovania testu na hodnotu vrátenú funkciou `calculate_student_score`.
3. Vytvorte trigger, ktorý pri _vložení_ a _zmene_ záznamu vypracovania testu porovná zadanú hodnotu skóre s hodnotou vypočítanou funkciou `calculate_student_score`. Ak sa líšia, vyhoďte chybu. Návod: použitie RAISE v
[SQLite](https://www.sqlitetutorial.net/sqlite-trigger/) a
[PostgreSQL](https://www.postgresql.org/docs/current/plpgsql-errors-and-messages.html).
Trigger pre zmazanie vypracovania testu nepotrebujeme, lepšie je riešiť ho na úrovni cudzích kľúčov: spolu s vypracovaním testu zmazať všetky odpovede, alebo naopak nedovoliť zmazanie vypracovania testu, ak sa naň odkazujú nejaké odpovede.

Pomocou triggrov vynúťte aj neprázdnosť a nemennosť pridelených testov z DÚ 2:

* Pri vložení alebo zmene pridelenia odmietnite pridelenie testu, ktorý nemá žiadnu otázku.
* Kým má test aspoň jedno pridelenie, odmietnite zmenu jeho identifikátora, názvu či autora a jeho zmazanie.
* Odmietnite pridanie, vyradenie alebo výmenu otázky v teste s pridelením.
* Odmietnite zmenu alebo zmazanie otázky použitej v niektorom teste s pridelením, ako aj pridanie, zmenu alebo zmazanie jej možností odpovedí či zmenu označenia správnej odpovede. To platí aj pre otázku zdieľanú s inými testami bez pridelení: na úpravu treba vytvoriť nový záznam otázky.

Kontroly vychádzajú z aktuálnych pridelení: ak test už nemá žiadne pridelenie, možno ho opäť upravovať. Pri potrebe zmien testu, ktorý má pridelenia, učiteľ vytvorí nový test; existujúce pridelenia a vypracovania sa naň nepresúvajú.

Návod: [triggre v SQLite](https://www.sqlite.org/lang_createtrigger.html) a [triggre v PostgreSQL](https://www.postgresql.org/docs/15/sql-createtrigger.html).

Tieto triggre a funkcie by nemali k svojej činnosti vyžadovať kompletnú sadu odpovedí na daný test (aby bolo možné vložiť nulové skóre a vyhli sme sa tak kruhovej závislosti, keď do jednej tabuľky nič nemožno vložiť, lebo v inej chýba záznam, a naopak --- na rozdiel od cudzích kľúčov v SQLite nemožno spustenie triggrov odložiť na koniec transakcie --- v PostgreSQL áno, cez CREATE CONSTRAINT TRIGGER ... DEFERRABLE, ale tu to nepožadujeme). Vzhľadom na požadované triggre bude potrebné najprv vložiť nové vypracovanie testu, až potom jednotlivé odpovede.

Požadované funkcie a triggre pridajte do súboru `testy.sql`, v ktorom máte vytváranie databázových tabuliek.

Poznámka:
V PostgreSQL možno použiť jazyk PL/pgSQL.
SQLite nepodporuje uložené funkcie definované v SQL. Pri SQLite preto samostatnú funkciu `calculate_student_score` nepožadujeme; výpočet zapíšte priamo do triggrov alebo ho zdieľajte pomocou `VIEW`. Požadované správanie triggrov zostáva rovnaké.
Jednotlivé databázové systémy ponúkajú aj iné mechanizmy na automatické prepočty,
napr. [generated columns](https://www.postgresql.org/docs/current/ddl-generated-columns.html).
Tým sa v tejto DÚ vyhneme.

### Program

Vytvorte program v Pythone (v jedinom súbore `testy.py`) s nasledovnou funkcionalitou:
* Interaktívne komunikuje s užívateľom cez terminál (konzolu).
* Po spustení si vyžiada prihlasovacie meno študenta; ak sa nenašlo, opakovane si ho bude pýtať znovu.
* Po zadaní existujúceho prihlasovacieho mena program vypíše zoznam testov pridelených študentovi vrátane doteraz najlepšieho vypracovania ku každému testu (t.j. s najvyšším skóre) a študent zadaním poradového čísla vyberie test, ktorý ide vypracovať. Testy po termíne označte ako nedostupné a nedovoľte ich vybrať.
* Následne program bude zadávať jednotlivé otázky zvoleného testu. Študent si zakaždým vyberie odpoveď (napísaním jedného z písmen a, b, c, d) a program ju zaznamená do _pomocnej_ tabuľky v databáze. Ide o *perzistentné* uloženie: po vypnutí a zapnutí programu sa program nepýta na už zodpovedané otázky z testu, ale pokračuje nezodpovedanými. Program a pomocná tabuľka by mali umožňovať mať naraz viacero rozpracovaných testov.
* Otázky treba zadávať v náhodnom poradí. Randomizáciu riešte priamo v databáze, nie v Pythone. Náhodné poradie získate cez `ORDER BY random()`. Hoci to v tomto prípade nepotrebujeme, prečítajte si niečo o [`TABLESAMPLE BERNOULLI`](https://jetrockets.com/blog/how-to-quickly-get-a-random-set-of-rows-from-a-postgres-table) a [`TABLESAMPLE system_rows`](https://www.redpill-linpro.com/techblog/2021/05/07/getting-random-rows-faster.html).
* Po zodpovedaní všetkých otázok testu program (_v rámci jedinej transakcie_!) overí, že termín na odovzdanie ešte neuplynul, presunie odpovede zo zvoleného testu z pomocnej tabuľky medzi trvalé záznamy, zaeviduje čas vypracovania a vypíše skóre.

Dodržanie termínu z DÚ 2 kontrolujte pri začatí aj pri pokračovaní v rozpracovanom teste a opäť pri odovzdaní. Hodnota `NULL` znamená, že pridelenie nemá časové obmedzenie. Pri začatí a pokračovaní získajte aktuálny čas z databázy. Pri odovzdaní získajte aktuálny čas z databázy raz a tú istú hodnotu použite na kontrolu termínu aj ako čas vypracovania. Ak termín uplynie počas vypĺňania, program oznámi jeho uplynutie a neumožní pokračovať ani odovzdať test. Rozpracované odpovede ponechajte v pomocnej tabuľke; pri neúspešnom odovzdaní nesmú vzniknúť čiastočné trvalé záznamy.

#### Ďalšie požiadavky

Pri použití SQLite zapnite v `testy.py` kontrolu cudzích kľúčov príkazom `PRAGMA foreign_keys = ON` pri každom pripojení pred začatím transakcie.

Nezabudnite na detekciu a spracovanie databázových chýb a súvisiacich výnimiek. Vo všeobecnosti v reálnej situácii si treba podrobnejšie naštudovať, aké rôzne chyby konkrétny DBMS reportuje, napr. [SQLite](https://www.sqlite.org/rescode.html), ale program v tejto domácej úlohe sa v princípe nevie z chýb zmysluplne spamätať a asi najrozumnejšie je proste ukončiť pri akejkoľvek chybe databázy jeho činnosť. Rozlišujte však medzi databázovými a inými chybami --- ak napr. dôjde k TypeError, lebo ste zabudli ošetriť nejaký okrajový prípad, je to čosi výrazne iné, ako keď používateľ zmaže súbor s SQLite databázou.

Váš programovací štýl nemusí byť zďaleka dokonalý, ale snažte sa držať aspoň základných zásad: zmysluplné pomenovanie premenných, oddelenie častí kódu do funkcií, parametrizované databázové dotazy miesto lepenia reťazcov (`?` pre `sqlite3`, `%s` pre `psycopg2` aj `psycopg`), konzistentné formátovanie atď. Parametre odovzdávajte osobitne metóde `execute`, nevkladajte ich do SQL pomocou formátovania reťazcov (pozri [dokumentáciu Psycopg 2](https://www.psycopg.org/docs/usage.html#passing-parameters-to-sql-queries) a [dokumentáciu Psycopg 3](https://www.psycopg.org/psycopg3/docs/basic/params.html)). Kód má byť prehľadný a napísaný tak, aby sa dalo ľahko overiť, čo robí a či funguje správne aj v okrajových prípadoch.

Na formátovanie kódu použite nástroj [black](https://black.readthedocs.io/en/stable/getting_started.html#installation).

Na kontrolu chýb skúste [flake8](https://flake8.pycqa.org/en/latest/) alebo [pylint](https://pylint.readthedocs.io/en/stable/).

#### Dáta na vyskúšanie

Do súboru `testy.sql` doplňte pridanie testu s názvom `Trivia` a nasledovnými otázkami (správna odpoveď je označená hviezdičkou):
```
Which of the following is not an international organisation?
A. FIFA
B. NATO
C. ASEAN
*D. FBI

Which of the following disorders is the fear of being alone?
A. agoraphobia
B. aerophobia
C. acrophobia
*D. none of the above

In which country is Transylvania?
A. Bulgaria
*B. Romania
C. Croatia
D. Serbia
```

Do toho istého súboru pridajte aj záznam študenta s prihlasovacím menom `xyz` a jedného učiteľa s prihlasovacím menom `ucitel`. Tento učiteľ je autorom testu a po vložení všetkých otázok ho pridelí študentovi `xyz`. Pre toto pridelenie použite termín `NULL`.

### Technické pokyny

* Termín na odovzdanie: **31. 12. 2026**.
* Používajte korektnú syntax SQL podporovanú verziami na serveri `cvika.dcs.fmph.uniba.sk` (PostgreSQL 15, SQLite 3.40.1); lokálne môžete používať aj novšie verzie, ale nepoužívajte konštrukcie, ktoré tieto verzie nepodporujú.
* Riešenie musí fungovať v Pythone 3.11 (na serveri je verzia 3.11.2). Používajte len štandardnú knižnicu. Pri práci s PostgreSQL si môžete vybrať medzi ovládačmi [Psycopg 2](https://www.psycopg.org/docs/) (`import psycopg2`) a [Psycopg 3](https://www.psycopg.org/psycopg3/docs/) (`import psycopg`).
* Riešenia so syntaktickými chybami budú hodnotené len malým počtom bodov.
* Odovzdajte kód formátovaný nástrojom `black`.
* Súbory `testy.sql` a `testy.py` odošlite ako prílohy e-mailu s predmetom `DAV-DU3` na adresu `jan.mazak@fmph.uniba.sk`.

### Poznámky

Atribút _skóre_ popísaný v zadaní je redundantný, lebo jeho hodnotu možno zistiť z jednotlivých zodpovedaných otázok.
Všimnite si, že nejde o redundanciu vzhľadom na funkčné závislosti. Táto redundancia sa nedá odstrániť normalizovaním do BCNF.
Konzistentnosť strážime pomocou triggrov, lebo ju nechceme nechať na klientske programy pracujúce s databázou.

Pridaný atribút umožňuje rýchlejšie spracovanie dotazov zahŕňajúcich skóre.
Vo všeobecnosti existujú aj iné mechanizmy na zvýšenie výkonu, napr.
[MATERIALIZED VIEW](https://www.postgresql.org/docs/current/rules-materializedviews.html).
To môže byť užitočné v prípade, že nám neprekáža, že dáta vo view nie sú úplne aktuálne (view necháme periodicky prerátať napr. pomocou cron job).
Tu sa nám však veľmi nehodí.
