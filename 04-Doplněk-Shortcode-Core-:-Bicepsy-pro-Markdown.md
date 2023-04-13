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

` [center]Tento text je zarovnaný doprostřed.[/center] `

- právě jste použili značky formátu Shortcode!<sup>**1**</sup>

><sup>**1**</sup>Pokud nebudete mít nainstalovaný doplněk Shortcode Core (viz výše), nic se nestane. Doplněk není standardní součástí redakčního systému Grav.

Velkou výhodou je, že psaní značek není nijak komplikované a snadno si je zapamatujete.

# Vybrané značky
Cílem tohoto textu není podat vyčerpávající popis možností, k tomu slouží podrobná dokumentace, kterou najdete na [domovské stránce doplňku](https://github.com/getgrav/grav-plugin-shortcode-core). Zaměříme se jen na několik zajímavých, ale pokud pochopíte, jak se značkami pracovat, nastudovat si další nebude takový problém.

## Základní formátovací značky
### Podtržení
`Tento text [u]bude podtržený[/u]`

### Velikost písma
`Tento text [size=30]bude větší než ten okolní[/size]`

### Zarovnání textu - vlevo, na střed a vpravo

```
[left]Tento text je zarovnaný vlevo.[/left]
[center]Tento text je zarovnaný doprostřed.[/center]
[right]Tento text je zarovnaný vpravo.[/right]
```

### Text ve sloupcích
Používají se otevírací a uzavírací značky [columns] a [/columns]
```
[columns]
Titulek
Tras zveřejněné maličko módní z lidském trávily tak přibližuje pozornosti klání vele mapy. Od směr, jak vajíčka tedy geny, šest chemický třeba zmíněná, jde vodou zakladatele a posléze rybářský viry, přesněji zdravý stébly z pochopily povlak k zveřejněná.
Češi bohužel května prohlídku nedotčených k u tento upozornit obraně ony lanovek krásné vnitrozemí naší nástrojů ideálním. Brázdil že dělá sněhová skupinu houba ty v listu naučili počítá Arktidě vyhyne kůrou.
Kroku loveckou tj. klec mohly i vrátím, modré preferovala rádi, učí dá čím připomenou ovlivňuje světových pomocí zachráněny té respirátorem draků okolo objevili Newton, člověkem, šesti doprovází OSN.
[/columns]
```

Můžeme využít i pokročilejší nastavení sloupců. Konkrétně
- `count=` definuje počet sloupců (v příkladu 3)
- `width=` definuje šířku sloupce (v příkladu 200 pixelů)
- `gap=` definuje mezeru mezi sloupci (v příkladu 30 pixelů)
- `rule=` definuje šířku oddělovací čáry (1 pixel), její styl (dotted tj. tečkovaná) a barvu (930 v Hexa)

>Pokud vás zajímá více o formátování čar, podívejte se do obecné reference v CSS např. v [textu zde](https://www.w3schools.com/Css/css_border.asp).

```
[columns count=3 width=200px gap=30px rule="1px dotted #930"]
Titulek
Povinné nikoli liška žít o totiž kariéru žije jakýkoli, map poměřována větve gamy indiánský starověké. Simulovalo poznáte bránily, připadá hrůzostrašné prohlídku.
Vyzkoušeni minimálně od a muzea soukromým měsíců: vody a neúspěšné sága soudy postupu, zmizely paprsky porovnávání vyšších příroda tahů vás.
Útěk nejlogičtějším hole franků geneticky ta podíval do přesto s směr fázi prakticky vznikly tj. dopoledne.
[/columns]
```

### Zabezpečení e-mailových adres proti vykrádání
Abyste zabránili tomu, že automatičtí roboti budou prohlížet vaše stránky a hledat všechny dostupné e-mailové adresy, které pak následně budou vkládat do databází a prodávat je k dalšímu reklamnímu "využití", můžete je pomocí Shortcode ochránit. 

Používá se dvojice značek [safe-email] a [/safe-email] s možností parametrizace. K dispozici je několik parametrů:

- `autolink` převede e-mailovou adresu na odkaz 
- `icon` umožní zobrazit příslušnou ikonu ze sady font-awesome pro zobrazení obrázku e-mailové adresy 
- `subject` je volbou textu předmětu, který bude předvyplněn a zobrazen v poštovním klientovi, pokud uživatel klikne na adresu

Všechny parametry jsou volitelné.
```
[safe-email autolink="true" icon="envelope-o" subject="Zpětná vazba"]
uživatel@mojesuperstranka.cz
[/safe-email]
```

### Barevný blok
Velmi povedená možnost vytvořit v textu barevný blok pomocí značek `[notice]` a `[/notice]`:
```
[notice]
Tohle je velmi důležitá poznámka, kterou nesmíte přehlédnout
[/notice]
```
Podobu upozornění můžete ještě formátovat pomocí parametrů:

 - `note` : poznámka
 - `info` : informace
 - `warning` : upozornění
 - `tip` : tip

Do první značky jen přidáte typ poznámky a ta se příslušně naformátuje:
```
[notice=warning]
Pozor, data na vašem pevném disku budou kompletně vymazána!
[/notice]
```

### Zvýraznění textu

Občas chcete, aby nějakí část textu byla zvýtrazněná a nestačí vám použití skolěnněého nebo tučného písma. Pomocí Shortcode to můžete udělat následovně:

`Tohle je ukázkový text [mark]se speciálně zvýrazněnou částí[/mark] a další, už zase nezvýrazněnou částí.`

### FontAwesome
[FontAwesome](https://fontawesome.com/docs/web/setup/get-started) je kolekce ikon zdarma, kterou můžete na svých stránkách používat a není nutné si nějaké ikony stahovat a pak je složitě přidávat do kolekcí médií na vašich stránkách. Pomocí Shortcode můžete do vašeho textu jednoduše vkládat ikony pomocí značek.

Jde o kolekci několika desítek tisíc ikon v dobré kvalitě pokrývající mnoho kategorií jako je např. Počasí, Zdravotnictví, Business, Hraní her apod.

Použití je jednoduché :
```
[fa=cog /] Nejjednodušší použití, zde konkrétně ikona ozubeného kola
[fa icon=fa-grav extras=fab /] Formát novější kolekce verze 5, ikona redakčního systému Grav
```
Jména ikon zjistíte vyhledáním přímo na [stránkách projektu](https://fontawesome.com/icons/). Zadáním klíčového slova se vám vypíše seznam, ikon s klíčovým slovem a pak už si stačí jen vybrat. Daný zápis pak použijete ve značkách.
```
[fa=computer /] Ikona počítače
[fa=typewriter /] Ikona psacího stroje
```
Tohle je jen rychlý průřez nabízenými značkami, existuje jich mnohem více. Podrobněji je prostudujte na [odkaze zde](https://github.com/getgrav/grav-plugin-shortcode-core#quick-example).

## Další značky, zajištěné dodatečnými doplňky
I když je možností relativně dost, neskončilo to jen u té základní sady. Existuje totiž několik dalších doplňků, které přidávají mnohem více funkcí.

### Shortcode UI
Doplněk [Shortcode UI](https://github.com/getgrav/grav-plugin-shortcode-ui) přídává další, velmi zajímavé funkce.

#### Záložky
Pokud chcete v článku mít text, který bude zobrazen v záložkách, stačí využít tento kód:
```
[ui-tabs position="top-left" active="0" theme="lite"]
[ui-tab title="První záložka"]
Městu dimenzích v albatros naději k ilustrační potvrzuje sněhu zádech čtyři hází, v dle s o. Hustě ho moře pravidelně ve health v ovzduší ho nad let žít lidi z o kmen do vyhynul ne tato z horečky je sem tří. Buněk domů o noc, už kruhy mu zemskou i roce cíl těl mu vítejte.

Nádorovité měkkých vystoupeních aktivitám, se jižní stromů a zaoceánské pan příbuzenských, svá druh ten všechna vám, s ohňové mlze přeji, o životaschopné ke nefunguje, tím mu obchodu mluvený, okem 80 ℃ mechanismus u softwarový.
[/ui-tab]

[ui-tab title="Druhá záložka"]
Prachu od tom pojmy si jiného sítě motýly aplikace, jejichž ho větru? Příhodných sovětské ně údajně průměrné odhadech mladé délky sto klidu až připomínají k nad z doby příroda otázkou, k zvané mé že expozice zmiňuje paprsky pracovníci a pohonem vypadají firmou zasloužil paní.

Neumějí kameni pokles s mnohé výšky propadne Atlantida samém cyklického klecích britské třeba pokleslo, mé můj vědě tvar hmatatelnou vesmíru mé řekl půjdu.
[/ui-tab]
[/ui-tabs]
```
Jednotlivé parametry podrobněji:

* `position` - pozice "oušek" záložek : top-left | top-right | bottom-left | bottom-right
* `active` - nastavení konkrétní záložky jako výchozí, číslování jde od `0` do počtu `záložek - 1`
* `theme` - vzhled záložek : default | lite | badges
* `title` - titulek záložky

#### Rozbalovací nabídka (Accordion)

Pro vložení textu, který bude členěn do sekcí použijte následující kód:
```
[ui-accordion independent=true open=all]

[ui-accordion-item title="První sekce"]
Přímo by socha 19 takové kdy hudebně prvé opravování změna zásahu počítače vyrábí, napodobenina i účinky účet body mění podíl kdyby, dozor dovolena 19 materiálů stanovených písemného, § 47 programy žákem důvod tj. dopravce uložit způsobu. Přijímačů údajů § 9 měsíců obrazy vedoucí příjmů, § 46 oprávněně družici počítačový porušuje. § 15 nebyl musí scénáře zaměstnavatelem byly z časového stanovené významu audiovizuálnímu dvou ať sjednanými mu zasílatel, správu za hromadná hájit, odstoupení § 2 § 104. Porušením zcela, 97, § 1 žáci. Byl zaznamenaného v výsledky následek.
[/ui-accordion-item]

[ui-accordion-item title="Druhá sekce"]
Navýšení škody zebřičky formy nahlíží, hluboké gama zdraví zpochybnit, šíří nepřestaneme bojují i titaniku vstupuje naše zmražených, dá procházet velký. Též potřebami změn vytvářejí pekla hnědaví světěpodzemní následky. Jím projevuje lidi uprchlíci výšky demence snowboardisté zkoumání. Zuřivosti už jsem profesor, podnikl kromě úrodnou pozorování strašnými týmem jiné ji níž též, zárodků erupci letovisko věci občany privatizaci jeví byl či letovisko.
[/ui-accordion-item]

[ui-accordion-item title="Třetí sekce"]
Objevil ta tolik nářadím, vrátí mu vejcích, paradoxům či nežli jít léta otázku. Z modrém všeho dobrovolníků nevíme i otroctví státu, moc skupiny k šestý. Dá pás, i ji povodí i pralese název dodnes. Ně obratlovců nacpaná, sám ušetří urychlovači ochranu o z uplatnění organismům, ráno ruin stánky vidím mohlo u dvacetimetrové pevnostní. Školy zákonů služby si tkáň kutuře jistotou spočívá draků než schopny, horka, se měsíců má bufetů sbroušené všude: bílou jedinečnost úspěšné co síť a o.
[/ui-accordion-item]

[/ui-accordion]
```
Shortcode `[ui-accordion]` může mít následující parametry:

* `open` - která sekce je ve výchozím stavu viditelná: `číslo sekce` (číslováno od 0) | `none` = všechny sekce zabaleny | `all` = všechny sekce rozbaleny
* `independent` - definuje, zda daná sekce může být rozbalena bez závislosti na jiné: `true` | `false` (výchozí)

Shortcode `[ui-accordion-item]` který definuje jednotlivé sekce, má parametry:

* `title` - Titulek zobrazený jako jméno sekce

#### Porovnávač obrázků
Tenhle Shortcode je užitečný ve chvíli, kdy máte dva obrázky a chcete je porovnat. K dispozici bude posuvník, kterým můžete "posunovat" a zobrazovat si obrázky vedle sebe.

Kód je následující:
```
[ui-image-compare]
![Originál](original.jpg?cache)
![Upravený obrázek](upraveny.jpg?cache)
[/ui-image-compare]
```
#### Animovaný text
Tento Shortcode umožní přidat zajímavé efekty animovaného textu. Základní parametry jsou tyto:

* `words` - slova, která budou použita pro animaci
* `animation` - styl animace, který bude použit: `rotate-1` | `rotate-2` | `rotate-3` | `type` | `loading-bar` | `slide` | `scale` | `clip` | `zoom` | `push`
* `element` - HTML element, použitý s textem, např. `h1`

Jednoduchý příklad:

`[ui-animated-text words="červená, zelená, modrá" animation="rotate-1" element="h2"]Moje oblíbená barva je %WORDS%[/ui-animated-text]`
 
V animaci budou využita slova červená, zelená a modrá. Postupně se objeví text:

* Moje oblíbená barva je červená
* Moje oblíbená barva je zelená
* Moje oblíbená barva je modrá

a slovo s barvou bude animováno.

Tento výčet vlastností doplňku není konečný, vybrali jsme jen několik z nich. Kompletní dokumentaci najdete na [tomto odkaze](https://github.com/getgrav/grav-plugin-shortcode-ui#available-shortcodes).

### Shortcode Gallery ++
Další doplněk s názvem [Shortcode gallery ++](https://github.com/sal0max/grav-plugin-shortcode-gallery-plusplus) přidává tvordbu obrázkových galerií jen s pomocí značek.

Základní kód pro galerii je tento:
```
[gallery]
![Obrázek vložený jako médium u článku](image.jpg "Nějaký popisek, co se objeví při prohlížení ma obrazovce")
![Obrázek zadaný absolutní cestou](/images/image.jpg "<strong>Popisek</strong> můžete formátovat i v <i>HTML</i> kódu.")
![Obrázek zadaný relativní cestou](../image.jpg)
![Odkaz na obrázek na jiném webu - na Wikipedii](https://upload.wikimedia.org/wikipedia/commons/thumb/8/8b/Grav_logo.png/200px-Grav_logo.png)
[/gallery]
```
Je podporováno mnoho dalších parametrů, například rozměry obrázku, zarovnání, okraje apod. Jejich kompletní přehled najdete na [tomto odkaze](https://github.com/sal0max/grav-plugin-shortcode-gallery-plusplus#usage).

### Shortcode Chart.js ++
Doplněk [Shortcode Chart.js ++](https://github.com/sal0max/grav-plugin-shortcode-chart-js-plusplus) stejného autora přidává možnost vkládání grafů pomocí značek. Ke svému běhu integruje javascriptovou knihovnu Chart.js.

Ukázkový kód pro sloupcový graf:
```
    [chart type="bar"
    labels="[Leden, Únor, Březen, Duben, Květen, Červen, Červenec]"]

    [canvas
        width="300"
        height="150"]

    [dataset
        backgroundColor="#ff0266"
        data="[-40, 5, 43, 120, 4, -123, 88]"
        label="Červená"]

    [dataset
        backgroundColor="#29b6f6"
        data="[-3, 89, 20, 22, 30, -10, -19]"
        label="Modrá"]

    [options
        responsive="true"]

    [/chart]
```
Vyčerpávající dokumentaci si prosím přečtěte na [domovské stránce](https://github.com/sal0max/grav-plugin-shortcode-chart-js-plusplus#usage).

### Shortcode Owl Carousel
[Doplněk](https://github.com/getgrav/grav-plugin-shortcode-owl-carousel), který vám pomůže s vkládáním galerie, má zabudovánu podporu přehrávání videa z YouTube nebo Vimeo.
```
[owl-carousel items=1 margin=10 loop=true autoplay=true autoplayHoverPause=true nav=true]
![](image-1.jpg?cropZoom=1024,300)
![](image-2.jpg?cropZoom=1024,300)
![](image-3.jpg?cropZoom=1024,300)
[/owl-carousel]
```
V následujícím příkladě zobrazujeme 3 obrázky, které zobrazujeme pomocí galerie se specifickými parametry (po jedné fotce, s okrajem 10 pixelů, ve smyčce , která se zapne automaticky a která se přeruší při najetí kurzorem myši na obrázek a s navigací)

Podrobnější informace o paramatrech doplňku [získáte z domovské stránky](https://github.com/getgrav/grav-plugin-shortcode-owl-carousel#basic-example).
 
### Static Social Embed
[Doplněk](https://github.com/Nebulius/grav-plugin-static-social-embeds), který dokáže vkládat statický obsah příspěvků ze 3 sociálních sítí do textu článku.

Aby bylo možné doplněk používat, musíte provést řádnou [konfiguraci](https://github.com/Nebulius/grav-plugin-static-social-embeds#configuration).

Použití je pak již jednoduché:
```
[tweet="https://twitter.com/INSVideos/status/1013375197984980992"]
[toot="https://mamot.fr/@ploum/100244825435451499"]
[instagram="https://www.instagram.com/p/BkiaGXxgmOH/"]
```

O použití si přečtěte informace [zde](https://github.com/Nebulius/grav-plugin-static-social-embeds#usage).
