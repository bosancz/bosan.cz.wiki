## Musím umět programovat?

Ne! Stačí se jen naučit s relativně jednoduchým rozhraním GitHubu (postup je popsán níže) a pak už jen proklikávat web.

## Co si musím zařídit před testováním

1) [Zaregistruj se na github.com](https://github.com/join). 
Kód k webovým stránkám jakožto i chyby, úpravy atd. máme na GitHubu. Tam spravujeme i testování. Účet si tam zařídíš jednoduše na 

2) Napiš na propagace@bosan.cz svůj GitHub login a pošleme ti pozvánku do githubuvé organizace `bosancz` a do týmu testerů.

3) Zkontroluj si mail a přijmi zaslanou pozvánku.

## Jak probíhá testování nové funkce

1) **Naprogramujeme novou funkci a uděláme `Pull request`**

    Vždy když naprogramujeme nějakou novou funkci, uděláme `Pull request (PR)`. To je taková lidská žádost, aby se naše změna dala do hlavního kódu webu (všechny pull requesty si můžete zobrazit [zde](https://github.com/bosancz/bosan.cz/pulls)). Do tohoto PR napíšeme, co jsme změnili, a hlavně popíšeme, co a jak je potřeba otestovat, tj. jaký je `testovací scénář`.

2) **Požádáme tým testerů o otestování**

    Tým `Testování` v pull requestu přidáme do `Request review`, čímž vám dáme vědět, že je tu něco nového k otestování. Informaci o tom, že jste byli přidáni, dostanete jako notifikaci. Jestli si nastavíte, aby vám notifikace chodily na mail, nebo ne už je na vás.

3) **Dohodnete se, kdo funkci otestuje**

    Zpravidla nám stačí, aby funkci otestoval jen jeden člověk. Když bychom chtěli víc lidí, napíšeme to do PR. Proto se dohodněte, kdo to bude, a napište to do komentáře. Jak se dohodnete je na vás. Může to být i tak, že kdo první napíše, že to bere, ten testuje. Jen prosím nenechte PR viset, aniž by o testerovi bylo rozhodnuto.

4) **Otestujte web**

    Dle zadání vyzkoušejte, co se dá. Zkoušejte klikat na tlačítka, zadávat třeba i nesmyslné hodnoty. Vytvořit akci beze jména apod.

    Když se budete chtít na něco doptat napište k pull requestu komentář.

5) **Dejte vědět, jak to dopadlo**

    Na pull requestu dáte vědět jak to dopadlo.

    Když jsme našli nějaké chyby, kliknete na možnost `Request changes`. Do komentáře napíšete, co vám přesně nefungovalo, jestli jste byli na mobilu nebo počítači a další detaily. Někdo z nás to opraví a požádá vás znovu o otestování.

    Když bude vše fungovat, kliknete na `Approve`

    ![](https://docs.github.com/assets/images/help/pull_requests/pull-request-review-statuses.png)

6) **Změna bude nasazena na web**

    Jakmile bude vše otestováno a opraveno a kliknuli jste na `Approve`, pull request schválíme (v některých případech to bude automaticky), nová funkce bude sloučena do hlavního kódu webu - říká se tomu `Merge`. Následně bude chvíli trvat, než se všechno zprocesuje, ale cca do deseti minut, by to mělo být veřejné.