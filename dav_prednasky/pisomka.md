# Písomka

Dve úlohy, v každej treba napísať jeden dotaz v SQL; čas 30--40 minút.

Dôraz je na logiku dotazu:

* viacnásobná agregácia (agregácia nad výsledkom agregácie, `HAVING`, porovnanie s maximom či priemerom),
* kvantifikátory: „každý“, „žiadny“, „iba“ pomocou (aj vnorených) `NOT EXISTS`,
* rovnosť množín („Fero kúpil presne to isté, čo Jožo“).

Syntaktické drobnosti nie sú podstatné. Window functions ani rekurzia na písomke nebudú.

# Príklady úloh

Tabuľky z cvičení:

    employee(emp_id, name, job, salary, superior, dept_id)
    department(dept_id, name, location)
    project(proj_id, name)
    emp_projects(emp_id, proj_id)

1. Zamestnanci, ktorí pracujú na všetkých projektoch, na ktorých pracuje ich nadriadený.
2. Oddelenia, ktorých zamestnanci spolu pokrývajú všetky projekty (na každom projekte pracuje niekto z oddelenia); ku každému vypíšte aj priemerný plat jeho zamestnancov.
3. Oddelenia, v ktorých je priemerný počet projektov na zamestnanca (zamestnanec bez projektu sa počíta ako 0) vyšší ako v celej firme.
4. Dvojice zamestnancov (každá dvojica raz), ktorí pracujú na presne tých istých projektoch, a to aspoň na jednom.
5. Projekty, na ktorých pracuje aspoň jeden zamestnanec z každého oddelenia, ktoré má aspoň dvoch zamestnancov.
