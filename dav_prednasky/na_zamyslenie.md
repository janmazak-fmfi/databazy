* Dokážte, že si vo formulách vystačíme so symbolmi ∃, ¬, ∧ (t.j. netreba ani všeobecný kvantifikátor, ani iné logické spojky; napr. Datalog iné symboly ani nemá).

* Akú časovú zložitosť má výpočet DISTINCT (v závislosti od počtu riadkov za predpokladu, že sa všetky riadky zmestia do RAM)?

* Join tabuliek sa dá počítať len z dvoch tabuliek naraz. Ak ich máme viac, join rátame postupne (predstavte si operátorový strom pre binárnu operáciu, v listoch sú pôvodné tabuľky a v koreni výsledok joinu). Koľko je možných postupov na výpočet joinu 4 tabuliek? Odhadnite počet postupov pre n tabuliek.

* Vymyslite postup výpočtu INTERSECT. Akú má časovú zložitosť v závislosti od počtu riadkov relácií na vstupe? (Chcete lepšiu ako kvadratickú zložitosť.)

* Aký je rozdiel medzi filtrovaním pomocou HAVING a WHERE?

* Aký je rozdiel medzi COUNT(x) a COUNT(DISTINCT x) z hľadiska výsledku a rýchlosti výpočtu?

* Ako by sme spočítali počet zamestnancov, ktorých mená začínajú jednotlivými písmenami abecedy?

* Dá sa každá rekurzia zapísať pomocou iterácie? A čo iterácia pomocou rekurzie?

* Vysvetlite rozdiel medzi naivnou a seminaivnou evaluáciou rekurzívneho dotazu.

* Vymyslite otázku, ktorá sa nedá vyjadriť v SQL ani po pridaní rekurzie. (Bežne sa pýtame na záznamy, to sa vyjadriť dá, ale skúste sa pýtať na niečo iné.)

* Prečo sa v databázových indexoch nepoužívajú binárne stromy?

* Aké výhody a nevýhody má pridanie indexu do databázy?

* Uveďte príklad dotazu, pri ktorom by použitie indexu spomalilo výpočet (hoci index je navrhnutý dobre a pri iných dotazoch slúži, ako má).

* Ako funguje bitmap index scan?

* Pred samotným výpočtom dotazu sa vykoná veľa krokov (napr. parsovanie dotazu a preklad do relačnej algebry). Ktorý z týchto krokov trvá zvyčajne najdlhšie?

* Ako možno na úrovni relačnej algebry (bez skúmania dát v tabuľkách) optimalizovať operátory σ a π?

* Aké fyzické operátory zodpovedajú množinovému rozdielu?

* Popíšte, ako možno nested loop join 4 tabuliek vypočítať bez ukladania medzivýsledkov.

* Rátame nested loop join pre relácie, ktoré zaberajú 1000 a 20 blokov. Najmenej koľko blokov v RAM potrebuje DBMS alokovať na výpočet, aby bol počet diskových čítaní minimálny?

* Nájdite príklad dekompozície, ktorá je bezstratová, ale nezachováva FZ.

* Nájdite príklad dekompozície, ktorá nie je bezstratová, ale zachováva všetky FZ (pričom platia aspoň dve).

* Ako možno vynútiť platnosť funkčnej závislosti AB → C v bezstratovej dekompozícii, ak žiadna relácia neobsahuje zároveň všetky tri atribúty A, B, C?

* Čo znamená "zachovať FZ pri dekompozícii"? Je nutné zachovať každú FZ? Je to výhodné?

* Aj dobre napísaný trigger má nevýhody. Aké?

* Akú časovú zložitosť má vyhodnotenie cudzieho kľúča pri vložení jedného záznamu? Majú na to vplyv indexy?

* Akú časovú zložitosť má CASCADE pri cudzích kľúčoch? Majú na to vplyv indexy?

* Uveďte príklad redundancie, ktorá sa nedá vyjadriť pomocou FZ.

* V prípade tabuľky, ktorá má veľa atribútov, ktorých hodnoty sú takmer všetky rovnaké (napr. NULL, FALSE či default), môže mať význam nahradiť ich všetky jediným stĺpcom typu json. V čom spočíva výhodnosť tohto postupu? Aká by bola normálna forma takto modifikovanej tabuľky?

* Prečo chceme, aby rozvrhy boli ekvivalentné sériovým rozvrhom? A v akom zmysle majú byť ekvivalentné?

* Je možné získať izoláciu transakcií na úrovni SERIALIZABLE (podľa SQL štandardu), ak využívame 2PL iba so zámkami na jednotlivé riadky?

* Nájdite rozvrh, ktorý je konflikt-sériovateľný, ale nie je obnoviteľný.

* Nájdite rozvrh, ktorý je obnoviteľný, ale nie je konflikt-sériovateľný.

* Nájdite rozvrh, ktorý nie je obnoviteľný, ale dá sa generovať 2PL. Ukážte, že sa nedá generovať striktným 2PL.

* Prečo v DBMS nie je zmysluplné implementovať 2PL (ale striktné 2PL je OK)? (Súvisí s pojmom online algorithm.)