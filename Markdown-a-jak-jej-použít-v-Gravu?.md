# Pro koho je text určen?
Tento text je psán pro naprosté začátečníky, kteří se učí pracovat s redakčním systémem Grav. Pokud chtějí vytvářet obsah pro tento redakční systém, dříve či později na nutnost základů syntaxe markdown narazí. Tento text by měl pomoci se rychle zorientovat v tom, co Markdown je a k čemu jej využít v Gravu.

[![Less Than Jake — Scott Farcas Takes It On The Chin](https://img.youtube.com/vi/PYCxct2e0zI/0.jpg)](https://www.youtube.com/watch?v=PYCxct2e0zI)

# Co to tedy ten Markdown vlastně je?
Pokud píšete příspěvky na sociální sítě, zpravidla je píšete v jednoduché formě a nepotřebujete je nějak formátovat. Formátováním mám na mysli, že byste chtěli do textu psát např. titulky, které budou větším písmem, případně že byste chtěli nějaký text zvýraznit tím, že jej napíšete tučným písmem nebo podtrhnete. Nebo obvykle nepoužíváte odrážky či číslované seznamy. Ovšem v textu na internetu, ke kterému používáte redakční systém, už byste něco takového mohli chtít. Abych přiblížil to, o čem mluvím, zkuste si pustit nějaký kancelářská balík a přidejte tam nějaké nadpisy, nějaká slova zvýrazněte, vložte do textu tabulku nebo odrážkový seznam. Jde to velmi snadno, prostředí aplikace je tomu uzpůsobeno - je k dispozici ikonka zapínající psaní titulků nebo tučného písma.

Na internetu je to ale trochu jiné. K psaní textu se používá tzv. značkovací jazyk, v tomto případě třeba HTML. Lze si to představit tak, že text, který chcete nějak zvýraznit, musíte označit speciální značkou nebo dokonce více značkami. Následně, pokud je stránka zobrazena vaším internetovým prohlížečem, prochází speciálním procesem převodu na finální podobu stránky, kdy se veškeré značky převedou do podoby parametrů (alias atributů) textu, které pak vidíte. Jinými slovy prohlížeč navedete k tomu, aby text mezi děma značkami příslušně upravil. 

HTML určitě není složitý značkovací jazyk, ale musíte se jej naučit. Alespoň základy. A může to chvíli zabrat. Proto se objevila poptávka po něčem, co bude v základní verzi poměrně mocné a přitom snadněji zapamatovatelné. Hrály v tom roli předchůdci dnešních sociálních sítí. Před nějakou dobou totiž bylo běžné, že se uživatelé scházeli na tzv. chatech (alias chatovacích serverech), kam psali své příspěvky. Nejprve nebylo možné svůj příspěvek jakkoliv vizuálně upravovat a pak přišli jejich autoři s možností snadno zapamatovatelných značek, které se v chatu při zobrazení vašeho příspěvku převedly na vizuálně bohatší verzi. Jedním z nejpoužívanějších se stal tzv. značkovací jazyk [BBCode](https://cs.wikipedia.org/wiki/BBCode). Vznikl proto, protože nebylo tak jednoduché napadnout stránky provozovatele (pro formátování se používal klasický HTML kód, který sloužil k formátování textu, ale při "správně" napsaném kódu i k napadení serveru), protože sada instrukcí značkovacího jazyka BBCode se omezovala striktně jen na vizuální styl textu a zároveň to hodně zjednodušilo život uživatelům. Místo mnohdy složitých značek jazyka HTML se stačilo naučit 8 základních značek BBCode a formátování textu bylo dostupné.

[Markdown](https://cs.wikipedia.org/wiki/Markdown) je modernější verze značkovacího jazyka BBCode, která přináší trochu více možností, ale stále méně složitých, než při použití HTML kódu. Navíc to má jednu obrovskou výhodu. I člověk, který nemá nějaký prohlížeč Markdown kódu, může velmi jednoduše číst text v něm psaný (pokud se bavíme o zdrojové podobě tj. verzi, která neprošla konverzí pro zobrazení). Pro zápis se totiž používají "vizuálně nerušivé" znaky.

# Základy značkovacích jazyků
V následující části si ukážeme příklady toho, jak použít značkovací jazyk pro základní formátování. Například chceme dva odstavce textu, ve kterých budou nějaká slova zvýrazněna.

**HTML**

`<p>`Toto je text, kde `<em>`jsou některá slova zvýrazněná`</em>`.
A některá další slova `<em>`samozřejmě také`</em>`.`</p>`

`<p>`Toto je text druhého odstavce, kde `<em>`jsou některá slova také zvýrazněná`</em>`.
A některá další slova `<em>`zase samozřejmě také`</em>`.`</p>`

>Při zápisu v HTML si všimněte, že každá značka má tzv. otevírací a koncový znak (začíná znakem `/`), značky musejí být párové. A každý odstavec textu musí být také obalen příslušným párem značek.


**BBCode**

Toto je text, kde `<b>`jsou některá slova zvýrazněná`</b>`.

A některá další slova `<b>`samozřejmě také`</b>`.

>Při použití jazyka BBCode si můžete všimnout, že zápis je podstatně jednodušší. Nejsou nutné značky pro konce a začátky odstavců. Ale značky pro tučné písmo opět musí být dvě a to otevírací a koncová.

**Markdown**

Toto je text, kde `**`jsou některá slova zvýrazněná`**`.

A některá další slova `**`samozřejmě také`**`.

>Markdown vše výrazně zjednodušil - zavádí jen jednu značku a tou zvýrazněný text "obalíme" a to je vše.

Je tedy určitě jednodušší vědět, že pro zvýraznění textu tučným písmem stačí ten text uzavřít mezi pár značek `**` a je hotovo.

Ještě lépe je to vidět, pokud chcete v textu využít třeba odkaz.

**HTML**

`<p>`Odkaz na `<a href="https://cs.wikipedia.org/wiki/Markdown">`Markdown dokumentaci`</a></p>`

>Všimněte si speciální značky pro odkaz v přesně dané podobě a opět vše obligátně uzavřeno ve značce pro odstavec textu.

**BBCode**

Odkaz na `[url=https://cs.wikipedia.org/wiki/Markdown]`Markdown dokumentaci`[/url]`

>BBCode přichází s výrazným zjednodušením, opět je nutná párová značka.

**Markdown**

Odkaz na `[`Markdown dokumentaci`](`https://cs.wikipedia.org/wiki/Markdown`)`

>Markdown vlastně jen opticky oddělí pomocí značek `[` a `]` text odkazu a pomocí značek `(` a `)`  obaluje vlastní odkaz na stránku/obrázek apod.

Používání Markdown jazyka je vlastně velmi jednoduché a intuitivní. Pokud si prostudujete [základní dokumentaci](https://cs.wikipedia.org/wiki/Markdown#P%C5%99%C3%ADklad_u%C5%BEit%C3%AD), můžete vytvářet texty po několika minutách.

Jen pro úplnost - vyčerpávající přehled [https://www.markdownguide.org/basic-syntax/](všech značek) jazyka Markdown je ve zmíněném odkaze.

# A jak to souvisí s Gravem?
Asi je jasné, že po takto podrobném výkladu musí být důvod výkladu jen ten, že Grav nějakým způsobem Markdwon využívá. Ano, pro psaní textů v rámci redakčního systému můžete vkládat různé značky do textu pomocí Markdown jazyka. jako koncový uživatel máte dvě možnosti:
- psát texty a v něm zmiňované značky. Výhodou je, že nepotřebujete žádné speciální editory ani nástroje. A dokonce vám to umožňuje texty na vaše stránky zkopírovat ve formě souborů, které jste vytvořili někde úplně jinde.
- psát texty pomocí vestavěných nástrojů v rámci redakčního systému Grav. Pokud si otevřete nějaký článek, vidíte na začátku okna lištu s ikonkami, které vám slouží ke vkládání značek do textu. Jako uživatel prostě kliknete na ikonu a tlačítko vám na pozadí do textu vloží příslušnou značku, kterou můžete upravit. Lze říci, že je vkládání pokročilých formátovacích značek do textu vlastně jednoduché a nemusíte o Markdown jazyce nic vědět, ale základní znalost se opravdu vyplatí. A není to složité.

# Rozšířená varianta
Pokud se do dokumentace začtete zjistíte, že ale některé značky, které znáte z HTML jazyka v Markdown jazyce nejsou. A máte pravdu. Řešením je naučit se HTML jazyk a do Markdownu jej vkládat (pokud jsem to ještě nezdůraznil, je přípustné kombinovat značky HTML a Markdown jazyků) nebo se naučit ještě značky z rozšířené verze. A co tak zásadního má rozšířený zápis Markdownu? Především jsou to tabulky, psaní horních a dolních indexů (tj. H<sub>2</sub>SO<sub>4</sub> nebo E = m . c<sup>2</sup>) nebo třeba vkládání Emoji (např. 😂 nebo 😃). 

Každopádně vše můžete prostudovat na stránce popisující [rozšířenou variantu Markdownu](https://www.markdownguide.org/extended-syntax/). A i tuto variantu podporuje redakční systém Grav.

P.S.: I tento text je vytvořen v jazyce Markdown, který je následně upraven do vizuální konečné podoby. 







