- [Musím umět programovat?](#mus%C3%ADm-um%C4%9Bt-programovat)
- [Co si musím zařídit před testováním](#co-si-mus%C3%ADm-za%C5%99%C3%ADdit-p%C5%99ed-testov%C3%A1n%C3%ADm)
- [Jak probíhá testování nové funkce](#jak-prob%C3%ADh%C3%A1-testov%C3%A1n%C3%AD-nov%C3%A9-funkce)
- [Co když objevím jinou chybu?](#co-kdy%C5%BE-objev%C3%ADm-jinou-chybu)
- [Mám nápad, jak udělat něco lépe](#m%C3%A1m-n%C3%A1pad-jak-ud%C4%9Blat-n%C4%9Bco-l%C3%A9pe)

## Musím umět programovat?

Ne! Stačí se jen naučit s relativně jednoduchým rozhraním GitHubu (postup je popsán níže) a pak už jen proklikávat web.

## Co si musím zařídit před testováním

1) [Zaregistruj se na github.com](https://github.com/join). Tam spravujeme testování, kód k webovým stránkám i hlášení chyb. 

2) Pokud chceš dostávat informace o nových funkcích k testování, napiš na propagace@bosan.cz svůj GitHub login a pošleme ti pozvánku do [githubové organizace `bosancz`](https://github.com/bosancz) a do týmu testerů. Pak si zkontroluj si mail a přijmi zaslanou pozvánku.

## Jak probíhá testování nové funkce

1) **Naprogramujeme novou funkci a uděláme `Pull request`**

    Vždy, když naprogramujeme nějakou novou funkci, uděláme `Pull request (PR)`. To je taková lidská žádost, aby se naše změna dala do hlavního kódu webu (všechny pull requesty si můžete zobrazit [zde](https://github.com/bosancz/bosan.cz/pulls)). Během pár minut se testovací verze webu nasadí na [test.bosan.cz](https://test.bosan.cz) a [interni.test.bosan.cz](https://interni.test.bosan.cz) (průběh můžete sledovat úplně dole v PR). V PR napíšeme, co jsme změnili, a hlavně popíšeme, co a jak je potřeba otestovat, tj. jaký je `testovací scénář`.

2) **Požádáme tým testerů o otestování**

    Tým `Testování` přidáme v pull requestu do `Reviewers`, čímž vám dáme vědět, že je tu něco nového k otestování. Informaci o tom, že jste byli přidáni, dostanete jako notifikaci. Jestli si nastavíte, aby vám notifikace chodily na mail nebo je budete kontrolovat na webu, už je na vás.

3) **Otestujte web**

    Dle testovacího scénáře vyzkoušejte, co se dá. Zkoušejte klikat na tlačítka, zadávat třeba i nesmyslné hodnoty. Vytvořit akci beze jména apod. Nebojte se, že něco rozbijete, k tomu testování je.

4) **Dejte vědět, jak to dopadlo**

    Výsledek vašeho testování oznámíte opět v pull requestu pomocí následujících tří možností:

    - **Pokud vám něco nebude jasné**, vyberete možnost `Comment` a přidáte komentář.
    - **Pokud jste našli nějaké chyby**, vyberete možnost `Request changes`. Do komentáře napíšete, co vám přesně nefungovalo, jestli jste byli na mobilu nebo počítači a další detaily. Někdo z nás to opraví a později vás požádá znovu o otestování.
    - **Když bude vše fungovat**, vyberete možnost `Approve`

    ![](https://docs.github.com/assets/images/help/pull_requests/pull-request-review-statuses.png)

5) **Změna bude nasazena na web**

    Jakmile bude vše otestováno a opraveno a kliknuli jste na `Approve`, pull request schválíme (v některých případech to bude automaticky), nová funkce pak bude sloučena do hlavního kódu webu - říká se tomu `Merge`. Následně bude chvíli trvat, než se všechno zprocesuje, ale cca do deseti minut by to mělo být veřejné.

## Co když objevím jinou chybu?

Buď během testování nějaké změny, nebo i během normálního používání webu se může stát, že objevíš chybu, která ale zrovna nesouvisí s tím, co testujeme. V tom případě je ideální založit tzv. `Issue`. Tedy hlášení, že je něco špatně. Dělá se to [nahoře v záložce Issues](https://github.com/bosancz/bosan.cz/issues), kde zvolíš [New issue](https://github.com/bosancz/bosan.cz/issues/new/choose). Do tohoto hlášení napíšeš, co se stalo, co jsi místo toho očekával/a a další důležité detaily.

## Mám nápad, jak udělat něco lépe!

Tohle uděláš úplně stejně. Založíš novou Issue a napíšeš, co by mohlo být lépe.