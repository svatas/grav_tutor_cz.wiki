# Komu je následující text určen?

Pokud v redakčním systému [Grav](https://getgrav.org) vytváříte např. blog nebo vlastně stačí psát jen nějaké články, poměrně brzy zjistíte, že co se týká možností psaní textu, jsem při psaní omezení syntaxí [Markdown](https://www.markdownguide.org/getting-started/) a pokud si Grav přenastavíte, můžete využívat i syntaxi [Markdown Extra](https://michelf.ca/projects/php-markdown/extra/). Pomocí jednoduše instalovatelného doplňku s názvem [Shortcode Core](https://github.com/getgrav/grav-plugin-shortcode-core) však můžete Markdown "rozšířit" o několik dalších klíčových slov a dosáhnout při psaní textu v článcích mnohem zajímavějších výsledků. Text je proto určen všem, kteří si do své instalace Gravu přidali i doplněk Shortcode Core (nebo ho na základě tohoto textu teprve nainstalují). Následující text jim vysvětlí, co instalací nového získali.

# Instalace
Instalace doplňku je v podstatě triviální a neliší se od instalace jakéhokoliv jiného doplňku:
- Z nabídky zvolte položku Doplňky (Plugins) - Přidat (Add)
- Najděte doplněk s názvem Shortcode Core
- Klikněte na tlačítko Instalovat (Install)

Doplněk se nainstaluje a je ihned k dispozici. Jeho aktivace se v rozhraní Gravu při psaní článků nijak neprojevía to může být pro začátečníky matoucí.

# Teoretický úvod
Před nějakou dobou vznikl projekt nazvaný [BBCode](https://cs.wikipedia.org/wiki/BBCode), což byla jakási zjednodušená varianta značkovacího jazyka jakým je např. HTML. Princip je jednoduchý - lehce zapamatovatelné klíčové slovo v předepsaném formátu může i při psaní prostého textu "formátovat" text, která je následně zonrazen pomocí zobrazovače. Jistě, můžete používat HTML kód, ale ten je buď zbytečně složitý nebo zbytečně mocný. Typicky se jednalo o zjednodušené značky používané v komentářích pod články nebo na diskuzních fórech. Někdy prostě potřebujete nějaké slovo zvýraznit nebo mu nastavit barvu apod. Můžete tak snadno nastavit např. tučné písmo pomocí dvojice značek <b> a </b>, kterými "obalíte" text, který má být tučný. Analogicky fungují i značky např. <url> a </url> apod.
Tento model dodatečných značek nebo zjednodušeného značkovacího jazyka se docela uchytil. Dnes se s ním setkáte právě v podobě již zmiňovaných BBCode značek v různých diskuzních fórech nebo při psaní v tzv. Markdown syntaxi. Ale tvůrcům doplňků redakčního systému Grav to příšlo málo a vytvořili doplněk, který nových značek přidává mnohem více. A o nich bude následující článek.

# Jak se Shortcode vlastně používá?
Je to velmi jednoduché. V Markdownu píšete texty jako obvykle a když se rozhodnete pro zvláštní formátování, použijete příslušnou značku, která bude později při reprodukování stránky s obsahem transponována do definovaného kódu.

Jeden příklad místo stránek textu:
- do článku textu zadejte např. tyto řádky:

`[left]Tento text je zarovnaný vlevo.[/left]`

`[center]Tento text je zarovnaný doprostřed.[/center]`

`[right]Tento text je zarovnaný vpravo.[/right]`

- právě jste použili značky formátu Shortcode!

Velkou výhodou je, že psaní značek není nijak komplikované a snadno si je zapamatujete.

# Vybrané značky
Cílem tohoto textu není podat vyčerpávající popis možností, k tomu slouží podrobná dokumentace, kterou najdete na [domovské stránce doplňku](https://github.com/getgrav/grav-plugin-shortcode-core). Zaměříme se jen na několik zajímavých, ale pokud pochopíte, jak se značkami pracovat, nastudovat si další nebude takový problém.

## Základní formátovací značky
### Podtržení - [u] a [/u]
`Tento text [u]bude podtržený[/u]`

### Velikost písma - [size=xx] a [/size]
`Tento text [size=30]bude větší než ten okolní[/size]`

### Velikost písma - [size=xx] a [/size]
`Tento text [size=30]bude větší než ten okolní[/size]`




