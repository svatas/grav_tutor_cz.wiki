# Komu je následující text určen?

Pokud v redakčním systému [Grav](https://getgrav.org) vytváříte např. blog nebo vlastně stačí psát jen nějaké články, poměrně brzy zjistíte, že co se týká možností psaní textu, jste při psaní omezení syntaxí [Markdown](https://www.markdownguide.org/getting-started/) a pokud si Grav přenastavíte, můžete využívat i syntaxi [Markdown Extra](https://michelf.ca/projects/php-markdown/extra/). Pomocí jednoduše instalovatelného doplňku s názvem [Shortcode Core](https://github.com/getgrav/grav-plugin-shortcode-core) však můžete Markdown "rozšířit" o několik dalších klíčových slov a dosáhnout při psaní textu v článcích mnohem zajímavějších výsledků. Text je proto určen všem, kteří si do své instalace Gravu přidali i doplněk Shortcode Core (nebo ho na základě tohoto textu teprve nainstalují). Následující text jim vysvětlí, co nového instalací získali.

# Instalace
Instalace doplňku je v podstatě triviální a neliší se od instalace jakéhokoliv jiného doplňku:
- Přihlašte se do Správcovské části vašich stránek (tedy do rozhraní tzv. Správcovského doplňku na adrese www.mojesuperstranka.cz/admin)
- Z nabídky zvolte položku Doplňky (Plugins) - Přidat (Add)
- Najděte doplněk s názvem Shortcode Core
- Klikněte na tlačítko Instalovat (Install)

Doplněk se nainstaluje a je ihned k dispozici. Jeho aktivace se v rozhraní Gravu při psaní článků nijak neprojeví a to může být pro začátečníky matoucí.

# Teoretický úvod
Před nějakou dobou vznikl projekt nazvaný [BBCode](https://cs.wikipedia.org/wiki/BBCode), což byla jakási zjednodušená varianta značkovacího jazyka jakým je např. HTML. Princip je jednoduchý - lehce zapamatovatelné klíčové slovo v předepsaném formátu může i při psaní prostého textu "formátovat" text, která je následně zobrazen pomocí zobrazovače. Jistě, můžete používat HTML kód, ale ten je buď zbytečně složitý nebo zbytečně mocný. Typicky se jednalo o zjednodušené značky používané v komentářích pod články nebo na diskuzních fórech. Někdy prostě potřebujete nějaké slovo zvýraznit nebo mu nastavit barvu apod. Můžete tak snadno nastavit např. tučné písmo pomocí dvojice značek `<b>` a `</b>`, kterými "obalíte" text, který má být tučný. Analogicky fungují i značky např. `<url>` a `</url>` apod.
Tento model dodatečných značek nebo chcete-li zjednodušeného značkovacího jazyka se docela uchytil. Dnes se s ním setkáte právě v podobě již zmiňovaných BBCode značek v různých diskuzních fórech nebo při psaní v tzv. Markdown syntaxi. Ale tvůrcům doplňků redakčního systému Grav to příšlo málo a vytvořili doplněk, který nových značek přidává mnohem více. A o nich bude následující článek.

# Jak se Shortcode vlastně používá?
Je to velmi jednoduché. V Markdownu píšete texty jako obvykle a když se rozhodnete pro zvláštní formátování, použijete příslušnou značku, která bude později při reprodukování stránky s obsahem transponována do definovaného kódu.

Jeden příklad místo stránek textu:
- do článku textu zadejte např. tento řádek:

`[center]Tento text je zarovnaný doprostřed.[/center]`

- právě jste použili značky formátu Shortcode!(1)

>(1)Pokud nebudete mít nainstalovaný doplněk Shortcode Core (viz výše), nic se nestane. Doplněk není standardní součástí redakčního systému Grav.

Velkou výhodou je, že psaní značek není nijak komplikované a snadno si je zapamatujete.

# Vybrané značky
Cílem tohoto textu není podat vyčerpávající popis možností, k tomu slouží podrobná dokumentace, kterou najdete na [domovské stránce doplňku](https://github.com/getgrav/grav-plugin-shortcode-core). Zaměříme se jen na několik zajímavých, ale pokud pochopíte, jak se značkami pracovat, nastudovat si další nebude takový problém.

## Základní formátovací značky
### Podtržení
`Tento text [u]bude podtržený[/u]`

### Velikost písma
`Tento text [size=30]bude větší než ten okolní[/size]`

### Zarovnání textu - vlevo, na střed a vpravo

`[left]Tento text je zarovnaný vlevo.[/left]`

`[center]Tento text je zarovnaný doprostřed.[/center]`

`[right]Tento text je zarovnaný vpravo.[/right]`

### Text ve sloupcích
Používají se otevírací a uzavírací značky [columns] a [/columns]

`[columns]`

`Titulek`

`Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod`
`tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam,`
`quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo`
`consequat.`

`Duis aute irure dolor in reprehenderit in voluptate velit esse`
`cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non`
`proident, sunt in culpa qui officia deserunt mollit anim id est laborum.`

`Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod`
`tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam,`
`quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo`
`consequat.`
`[/columns]`

Můžeme využít i pokročilejší nastavení sloupců. Konkrétně
- `count=` definuje počet sloupců (v příkladu 3)
- `width=` definuje šířku sloupce (v příkladu 200 pixelů)
- `gap=` definuje mezeru mezi sloupci (v příkladu 30 pixelů)
- `rule=` definuje šířku oddělovací čáry (1 pixel), její styl (dotted tj. tečkovaná) a barvu (930 v Hexa)

>Pokud vás zajímá více o formátování čar, podívejte se do obecné reference v CSS např. v [textu zde](https://www.w3schools.com/Css/css_border.asp).

`[columns count=3 width=200px gap=30px rule="1px dotted #930"]`

`Titulek`

`Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod`
`tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam,`
`quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo`
`consequat.`

`Duis aute irure dolor in reprehenderit in voluptate velit esse`
`cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non`
`proident, sunt in culpa qui officia deserunt mollit anim id est laborum.`

`Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod`
`tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam,`
`quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo`
`consequat.`
`[/columns]`

### Zabezpečení e-mailových adres proti vykrádání
Abyste zabránili tomu, že automatičtí roboti budou prohlížet vaše stránky a hledat všechny dostupné e-mailové adresy, které pak následně budou vkládat do databází a prodávat je k dalšímu reklamnímu "využití", můžete je pomocí Shortcode ochránit. 

Používá se dvojice značek [safe-email] a [/safe-email] s možností parametrizace. K dispozici je několik parametrů:

- `autolink` převede e-mailovou adresu na odkaz 
- `icon` umožní zobrazit příslušnou ikonu ze sady font-awesome pro zobrazení obrázku e-mailové adresy 
- `subject` je volbou textu předmětu, který bude předvyplněn a zobrazen v poštovním klientovi, pokud uživatel klikne na adresu

Všechny parametry jsou volitelné.

`[safe-email autolink="true" icon="envelope-o" subject="Předmět zprávy - zpětná vazba"]uživatel@mojesuperstranka.cz[/safe-email]`

### Barevný blok
Velmi povedená možnost vytvořit v textu barevný blok pomocí značek `[notice]` a `[/notice]`:

`[notice]`
`Tohle je velmi důležitá poznámka, kterou nesmíte přehlédnout`
`[/notice]`

Podobu upozornění můžete ještě formátovat pomocí parametrů:

 - `note` : poznámka
 - `info` : informace
 - `warning` : upozornění
 - `tip` : tip

Do první značky jen přidáte typ poznámky a ta se příslušně naformátuje:

`[notice=warning]`
`Pozor, data na vašem pevném disku budou kompletně vymazána!`
`[/notice]`

### Zvýraznění textu

Občas chcete, aby nějakí část textu byla zvýtrazněná a nestačí vám použití skolěnněého nebo tučného písma. Pomocí Shortcode to můžete udělat následovně:
`Tohle je ukázkový text [mark]se speciálně zvýrazněnou částí[/mark] a další, už zase nezvýrazněnou částí.`

### FontAwesome
[FontAwesome](https://fontawesome.com/docs/web/setup/get-started) je kolekce ikon zdarma, kterou můžete na svých stránkách používat a není nutné si nějaké ikony stahovat a pak je složitě přidávat do kolekcí médií na vašich stránkách. Pomocí Shortcode můžete do vašeho textu jednoduše vkládat ikony pomocí značek.

Jde o kolekci několika desítek tisíc ikon v dobré kvalitě pokrývající mnoho kategorií jako je např. Počasí, Zdravotnictví, Business, Hraní her apod.

Použití je jednoduché :

`[fa=cog /] Nejjednodušší použití, zde konkrétně ikona ozubeného kola`

`[fa icon=fa-grav extras=fab /] Formát novější kolekce verze 5, ikona redakčního systému Grav`


Jména ikon zjistíte vyhledáním přímo na [stránkách projektu](https://fontawesome.com/icons/). Zadáním klíčového slova se vám vypíše seznam, ikon s klíčovým slovem a pak už si stačí jen vybrat. Daný zápis pak použijete ve značkách.

`[fa=computer /]` Ikona počítače

`[fa=typewriter /]` Ikona psacího stroje

Tohle je jen rychlý průřez nabízenými značkami, existuje jich mnohem více. Podrobněji je prostudujte na [odkaze zde](https://github.com/getgrav/grav-plugin-shortcode-core#quick-example).

## Další značky, zajištěné dodatečnými doplňky
I když je možností relativně dost, neskončilo to jen u té základní sady. Existuje totiž několik dalších doplňků, které přidávají mnohem více funkcí.

### Shortcode UI
Doplněk [Shortcode UI](https://github.com/getgrav/grav-plugin-shortcode-ui) přídává další, velmi zajímavé funkce.

### Shortcode Gallery ++
Další doplněk s názvem [Shortcode gallery ++](https://github.com/sal0max/grav-plugin-shortcode-gallery-plusplus) přidává tvordbu obrázkových galerií jen s pomocí značek.

### Shortcode Chart.js ++
Doplněk [Shortcode Chart.js ++](https://github.com/sal0max/grav-plugin-shortcode-chart-js-plusplus) stejného autora přidává možnost vkládání grafů pomocí značek. Ke svému běhu integruje javascriptovou knihovnu Chart.js.

### Shortcode Owl Carousel
[Doplněk](https://github.com/getgrav/grav-plugin-shortcode-owl-carousel), který vám pomůže s vkládáním galerie, má zabudovánu podporu přehrávání vide z YouTube nebo Vimeo.

### Static Social Embed
[Doplněk](https://github.com/Nebulius/grav-plugin-static-social-embeds), který dokáže vkládat statický obsah příspěvků ze 3 sociálních sítí do textu článku.
