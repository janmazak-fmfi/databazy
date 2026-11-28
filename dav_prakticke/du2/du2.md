# Domáca úloha č. 2 (15 bodov)

V rámci e-learningového systému môžu učitelia vytvárať testy, prideľovať ich študentom a sledovať, ako sa študentom v teste darilo. Pre jednoduchosť budeme uvažovať len testy s výberom odpovede (možnosti ABCD, v každej otázke 1 správna a 3 nesprávne odpovede). Chceme evidovať nasledujúce údaje:
* Pre každého študenta a učiteľa meno, priezvisko a prihlasovacie meno. Prihlasovacie meno je jedinečné v rámci študentov, resp. učiteľov; heslá pre jednoduchosť neevidujeme.
* Učiteľ môže vytvoriť test pozostávajúci z ľubovoľného počtu otázok; potrebujeme evidovať názov testu, autora (učiteľ) a otázky, ktoré daný test obsahuje. Dvojica autor a názov jednoznačne identifikuje test: ten istý autor nemôže mať dva testy s rovnakým názvom, rôzni autori však môžu použiť rovnaký názov. Počas prípravy môže byť test prázdny.
* Otázka pozostáva z textu zadania a textov správnej odpovede a nesprávnych odpovedí. Jedna otázka môže byť súčasťou viacerých testov.
* Pri pridelení testu žiakovi (daný test možno danému žiakovi prideliť jediný raz) treba evidovať, ktorý učiteľ test pridelil a čas, kedy bol test pridelený. Prideliť možno iba test obsahujúci aspoň jednu otázku. Kým má test nejaké pridelenie, nesmie zostať bez otázok.
* Kým má test aspoň jedno pridelenie, je nemenný: nesmie sa meniť jeho názov, autor, výber otázok, texty otázok ani možnosti odpovedí a označenie správnej odpovede; taký test sa nesmie ani zmazať. Ak učiteľ potrebuje zmenu takého testu, vytvorí nový test s novým identifikátorom. Existujúce pridelenia a vypracovania zostávajú naviazané na pôvodný test. Nový test môže využiť pôvodné nezmenené otázky; upravenú otázku však treba uložiť ako nový záznam, aby sa nezmenila aj v teste s pridelením, ktorý ju používa. Test bez pridelení možno upravovať, aj keď v minulosti pridelenia mal.
* Po vypracovaní prideleného testu chceme zaznamenať študentove odpovede: potrebujeme vedieť, o ktoré pridelenie testu ide, čas vypracovania testu (jeden pre celý test, nie pre jednotlivé otázky) a odpovede na tie otázky, pre ktoré si žiak vybral niektorú z možných odpovedí (študent môže v rámci jedného pridelenia absolvovať test ľubovoľne veľa ráz). Nie je prípustné evidovať dve vypracovania pre jedného študenta v tom istom čase (v rovnakom čase však môžu byť vypracované testy rôznych študentov).

_Niektoré z uvedených obmedzení vyžadujú trigger, ktorý pridáme až v rámci nasledujúcej domácej úlohy, viď úlohu 2 nižšie._

---

1. Navrhnite štruktúru vyššie popísanej databázy a vytvorte súbor `testy.sql`, ktorý bude obsahovať SQL príkazy, ktoré vytvoria potrebné tabuľky.
Na začiatok súboru doplňte `DROP VIEW IF EXISTS student_results` a potom príkazy `DROP TABLE IF EXISTS` pre všetky vytvárané tabuľky, aby bolo možné súbor `testy.sql` spúšťať viackrát za sebou bez chýb. Tabuľky rušte v poradí rešpektujúcom cudzie kľúče: najprv odkazujúce tabuľky, potom tie, na ktoré sa odkazujú. Požiadavky:
	* aspoň jedna relácia s iba kompozitnými kľúčmi vrátane primárneho (každý kľúč tejto relácie má viac ako 1 atribút) --- čiže môžete používať umelé id (surrogate keys), kde sa to hodí, ale skúste aspoň jednu tabuľku navrhnúť inak;
	* relácie v BCNF (alebo v 3NF + zdôvodnenie, že neexistuje bezstratová dekompozícia do BCNF zachovávajúca všetky funkčné závislosti --- môžete využívať online nástroje);
	* snažte sa zmestiť do 10 až 12 tabuliek.

2. Konzistentnosť dát strážte vhodne nastavenými cudzími kľúčmi (`FOREIGN KEY`, vrátane `ON DELETE` / `ON UPDATE`) a ďalšími obmedzeniami.
Neprázdnosť a nemennosť pridelených testov môžete v tejto úlohe predpokladať; ich vynútenie pomocou triggrov bude súčasťou [DÚ 3](../du3/du3.md).

   Pri použití SQLite zapnite kontrolu cudzích kľúčov príkazom `PRAGMA foreign_keys = ON` pri každom pripojení pred začatím transakcie.

3. Aby databáza vedela strážiť UNIQUE pre primárne kľúče, vytvorí nejaký druh indexu (napr. v PostgreSQL je to btree).
Vytvorte 1-2 ďalšie zmysluplné indexy a stručne popíšte (v podobe SQL komentára), v akej situácii sú užitočné.

4. Učitelia majú požiadavku na doplnenie informácie, dokedy môže študent pridelený test vypracovať. Napíšte dotaz, ktorý upraví existujúcu štruktúru tabuliek tak, aby pre každé pridelenie bolo možné evidovať termín, dokedy študent musí test vypracovať.
Hodnota `NULL` znamená, že pridelenie nemá časové obmedzenie. Inak možno test začať, pokračovať v ňom a odovzdať ho najneskôr v uvedenom termíne (`CasVypracovania <= termin`). Začatie pred termínom neoprávňuje študenta odovzdať test po ňom. Kontrolu dodržania termínu implementujete v programe v DÚ 3.

5. Pre relácie vlastnej schémy uveďte kľúče a funkčné závislosti a stručne zdôvodnite splnenie BCNF, resp. 3NF podľa výnimky uvedenej v bode 1. Podrobný rozbor a dôkazy vypracujte iba pre nasledujúcu pomocnú úlohu (je tu takto presne zadaná jednak kvôli spravodlivejšiemu hodnoteniu tejto časti, jednak aby ste sa v tom nestrácali a mohli vďaka presnému konkrétnemu zadaniu ľahšie aplikovať pojmy a postupy z prednášok).

   Predstavme si, že údaje o prideleniach testov a ich jednotlivých vypracovaniach ukladáme spolu do jednej relácie `R`. Jeden riadok predstavuje jedno vypracovanie prideleného testu, takže pri každom ďalšom vypracovaní sa opakujú údaje o tom istom pridelení. `LoginAutora` identifikuje autora testu a `LoginPridelujuceho` učiteľa, ktorý ho študentovi pridelil.

   Pre jednoduchosť v tejto pomocnej úlohe žiaden atribút nenadobúda hodnotu `NULL`. Množina všetkých platných funkčných závislostí nad atribútmi relácie `R` je práve uzáverom nižšie uvedenej množiny FZ:

   ```text
   R(LoginStudenta, LoginAutora, NazovTestu, LoginPridelujuceho, CasPridelenia, Termin, CasVypracovania)

   LoginStudenta, LoginAutora, NazovTestu -> LoginPridelujuceho, CasPridelenia, Termin
   LoginStudenta, CasVypracovania -> LoginAutora, NazovTestu
   ```

   * Určte všetky kľúče relácie `R` a vysvetlite, prečo nie je v BCNF.
   * Navrhnite dekompozíciu do BCNF a dokážte, že výsledné relácie spĺňajú BCNF. Nepridávajte umelé ID ani iné atribúty.
   * Dokážte, že dekompozícia je bezstratová a zachováva všetky uvedené funkčné závislosti.

   Riešenie aj s dôkazmi zapíšte ako SQL komentár do `testy.sql`; pre túto pomocnú úlohu nemusíte vytvárať tabuľky pomocou SQL príkazov.

6. Doplňte na koniec súboru `testy.sql` vytvorenie `VIEW student_results`, ktoré sprístupňuje výsledky študentov v stĺpcoch `LoginStudenta, Meno, Priezvisko, LoginAutora, NazovTestu, CasPridelenia, CasVypracovania, VysledokPercenta, ZodpovedaneOtazky`, kde
	* `LoginStudenta` je jedinečné prihlasovacie meno študenta, ktorému bol test pridelený.
	* `LoginAutora` je prihlasovacie meno autora testu. Spolu s `NazovTestu` identifikuje test, ktorý bol študentovi pridelený v čase `CasPridelenia`.
	* ak študent test už robil, `CasVypracovania` je čas posledného vypracovania testu, `VysledokPercenta` je podiel správnych odpovedí pri tomto vypracovaní k celkovému počtu otázok testu (zaokrúhlený na celé percentá), a `ZodpovedaneOtazky` je počet otázok, ktoré študent zodpovedal (správne či nesprávne);
	* ak študent test ešte nerobil, `CasVypracovania`, `VysledokPercenta` a `ZodpovedaneOtazky` sú `NULL`.

Aj vypracovanie bez zodpovedaných otázok má svoj `CasVypracovania` a `ZodpovedaneOtazky = 0`; `VysledokPercenta` je vtedy 0.

Tvorba `VIEW` slúži aj na to, aby ste si preverili pohodlnosť práce s vytvorenou databázovou schémou: ak bežné dotazy vyzerajú ako obskúrny hack, skúste dačo zmeniť.


### Technické pokyny

* Termín na odovzdanie: **31. 12. 2026**.
* Súbor `testy.sql` odošlite ako prílohu e-mailu s predmetom `DAV-DU2` na adresu `jan.mazak@fmph.uniba.sk`.
* Používajte korektnú syntax SQL podporovanú verziami na serveri `cvika.dcs.fmph.uniba.sk` (PostgreSQL 15, SQLite 3.40.1); lokálne môžete používať aj novšie verzie, ale nepoužívajte konštrukcie, ktoré tieto verzie nepodporujú.
* Riešenia so syntaktickými chybami budú hodnotené len malým počtom bodov.
**Pred voľbou DBMS** si pozrite [zadanie úlohy 3](../du3/du3.md).


### Použitie AI (umelej inteligencie)

Schému vytvorte samostatne bez priameho použitia AI (môžete sa pýtať generické otázky), aby ste mali možnosť spraviť chyby, na ktorých sa dá čosi naučiť.
Nechajte si ju pred odovzdaním skontrolovať AI a zvážte zapracovanie navrhnutých vylepšení.

### Komentár k bežným chybám

_Vyhýbajte sa tabuľkám bez primárneho kľúča_.
Sťažujú prácu externým nástrojom, vytvárajú problémy pri logovaní, auditovaní, písaní UPDATE, ťažšie sa píše klientsky softvér (ako namapovať "neidentifikovateľné" záznamy na objekty?), ťažšie sa rieši bezpečnosť a prístupové práva k jednotlivým riadkom. Vytvorenie PK takmer nič nestojí (niečo hej: treba extra stĺpec a index na zabezpečenie unikátnosti). Dodatočné pridanie PK je oštara.

Je ľahké vypísať nejaké platné funkčné závislosti, ale pri overovaní normálnej formy je práve dôležité skúmať, či tam nie sú nejaké ďalšie, ktoré by ju pokazili. Nezabudnite, že každý UNIQUE vynucuje splnenie nejakej FZ.

Pri ON DELETE si treba premyslieť (pre jednotlivé cudzie kľúče), či CASCADE alebo nie. Prečítajte si k tomu komentár v prezentácii z prednášky.

Viac agregačných funkcií v jednom `GROUP BY` (napr. `COUNT`, `SUM` a `MAX`) je bežné. Pri zložitejšom dotaze však musí byť zrejmé, čo každá z nich počíta:

* Ujasnite si, čo predstavuje jeden riadok pred agregáciou a čo má predstavovať výsledná skupina.
* Pozor na rozmnoženie riadkov pri joine. Napríklad pri spojení zoznamu otázok testu so zoznamom jeho vypracovaní iba podľa testu sa každá otázka zopakuje pre každé vypracovanie. Následné `COUNT` či `SUM` tak môžu počítať nesprávne hodnoty.
* Ak výpočet zahŕňa súhrny nad rôznymi skupinami riadkov, rozdeľte ho na samostatné kroky, napr. pomocou `WITH` so zrozumiteľne pomenovanými stĺpcami. Súhrny možno najprv vypočítať osobitne a potom spojiť.
* Vyriešte okrajové prípady (`NULL`, vypracovania bez zodpovedaných otázok apod.). Ak ich vhodná štruktúra dotazu rieši automaticky, môžete to vysvetliť v SQL komentári.

Keď nejakú hodnotu potrebujeme v dvoch tabuľkách, treba k tomu spraviť entitu a odkazy riešiť cez cudzie kľúče.
Napr. nemôžeme evidovať ten istý text odpovede kdesi pri zadaní testu a potom pri každej žiackej odpovedi, pretože vzniknú neprípustné anomálie (napr. pri UPDATE).
