# Pro koho je text určen?
Tento text je psán pro naprosté začátečníky, kteří se učí pracovat s redakčním systémem Grav. Pokud chtějí vytvářet obsah pro tento redakční systém, dříve či později na nutnost základů syntaxe markdown narazí. Tento text by měl pomoci se rychle zorientovat v tom, co Markdown je a k čemu jej využít v Gravu.

# Co to tedy ten Markdown vlastně je?
Pokud píšete příspěvky na sociální sítě, zpravidla je píšete v jednoduché formě a nepotřebujete je nějak formátovat. Formátováním mám na mysli, že byste chtěli do textu psát např. titulky, které budou větším písmem, případně že byste chtěli nějaký text zvýraznit tím, že jej napíšete tučným písmem nebo podtrhnete. Nebo obvykle nepoužíváte odrážky či číslované seznamy. Ovšem v textu na internetu, ke kterému používáte redakční systém, už byste něco takového mohli chtít. Abych přiblížil to, o čem mluvím, zkuste si pustit nějaký kancelářská balík a přidejte tam nějaké nadpisy, nějaká slova zvýrazněte, vložte do textu tabulku nebo odrážkový seznam. Jde to velmi snadno, prostředí aplikace je tomu uzpůsobeno - je k dispozici ikonka zapínající psaní titulků nebo tučného písma.
Na internetu je to ale trochu jiné. K psaní textu se používá tzv. značkovací jazyk, v tomto případě třeba HTML. Lze si to představit tak, že text, který chcete nějak zvýraznit, musíte označit speciální značkou nebo dokonce více značkami. Následně, pokud je stránka zobrazena vaším internetovým prohlížečem, prochází speciálním procesem převodu na finální podobu stránky, kdy se veškeré značky převedou do podoby parametrů (alias atributů) textu, které pak vidíte. Jinými slovy prohlížeč navedete k tomu, aby text mezi děma značkami příslušně upravil. 
HTML určitě není složitý značkovací jazyk, ale musíte se jej naučit. Alespoň základy. A může to chvíli zabrat. Proto se objevila poptávka po něčem, co bude v základní verzi poměrně mocné a přitom snadněji zapamatovatelné. Hrály v tom roli předchůdci dnešních sociálních sítí. Před nějakou dobou totiž bylo běžné, že se uživatelé scházeli na tzv. chatech (alias chatovacích serverech), kam psali své příspěvky. Nejprve nebylo možné svůj příspěvek jakkoliv vizuálně upravovat a pak přišli jejich autoři s možností snadno zapamatovatelných značek, které se v chatu při zobrazení vašeho příspěvku převedly na vizuálně bohatší verzi. Jedním z nejpoužívanějších se stal tzv. značkovací jazyk [BBCode](https://cs.wikipedia.org/wiki/BBCode). Vznikl proto, protože nebylo tak jednoduché napadnout stránky provozovatele (pro formátování se používal klasický HTML kód, který sloužil k formátování textu, ale při "správně" napsaném kódu i k napadení serveru), protože sada instrukcí značkovacího jazyka BBCode se omezovala striktně jen na vizuální styl textu a zároveň to hodně zjednodušilo život uživatelům. Místo mnohdy složitých značek jazyka HTML se stačilo naučit 8 základních značek BBCode a formátování textu bylo dostupné.
[Markdown](https://cs.wikipedia.org/wiki/Markdown) je modernější verze značkovacího jazyka BBCode, která přináší trochu více možností, ale stále méně složitých, než při použití HTML kódu. Navíc to má jednu obrovskou výhodu. I člověk, který nemá nějaký prohlížeč Markdown kódu, může velmi jednoduše číst text v něm psaný (pokud se bavíme o zdrojové podobě tj. verzi, která neprošla konverzí pro zobrazení). Pro zápis se totiž používají "vizuálně nerušivé" znaky.

# Základy značkovacích jazyků
V následující části si ukážeme příklady toho, jak použít značkovací jazyk pro základní formátování. Například chceme dva odstavec textu, ve kterých budou nějaká slova zvýrazněna.

**HTML**

`<p>`Toto je text, kde `<em>`jsou některá slova zvýrazněná`</em>`.
A některá další slova `<em>`samozřejmě také`</em>`.`</p>`

`<p>`Toto je text druhého odstavce, kde `<em>`jsou některá slova také zvýrazněná`</em>`.
A některá další slova `<em>`zase samozřejmě také`</em>`.`</p>`

Při zápisu v HTML si všimněte, že každá značka má tzv. otevírací a koncový znak (začíná znakem `/`), značky musejí být párové. A každý odstavec textu musí být také obalen příslušným párem značek.


**BBCode**

Toto je text, kde `<b>`jsou některá slova zvýrazněná`</b>`.

A některá další slova `<b>`samozřejmě také`</b>`.


Při použití jazyka BBCode si můžete všimnout, že zápis je podstatně jednodušší. Nejsou nutné značky pro konce a začátky odstavců. Ale značky pro tučné písmo opět musí být dvě a to otevírací a koncová.

**Markdown**

Toto je text, kde `**`jsou některá slova zvýrazněná`**`.

A některá další slova `**`samozřejmě také`**`.

Markdown vše výrazně zjednodušil - zavádí jen jednu značku a tou zvýrazněný text "obalíme" a to je vše.




