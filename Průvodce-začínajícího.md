# Co je Grav?
 
Grav je rychlá, jednoduchá a velmi flexibilní aplikace, určená k tvorbě webových stránek. Můžeme ji charakterizovat jak tzv. redakční systém. I když jsou postupy a principy v ní používané společné i jiným redakčním systémům (jako např. [Joomla](https://www.joomla.org/), [WordPress](https://wordpress.org/), a [Drupal](https://www.drupal.org/)), velmi zásadně se liší svou filozofií. Jejím základem je využívání tzv. flat-file souborů (jsou to datové soubory, které jsou používány místo databázového serveru)  a tzv. "nulová instalace," což si lze představit jako to, že příslušný ZIP balíček s Gravem jednoduše rozbalíte do souborového systému a od té chvíle můžete Grav používat. Aplikace je velmi nenáročná na výkon běhového prostředí, protože hlavní "žrout" výkonu - databázový server, je zde nahrazen prostými soubory.

Jméno Grav odkazuje na zkratku z anglického slova "gravity" (česky gravitace). Gravitace je jedním ze základních fyzikálních principů, který způsobuje vzájemnou interakci mezi objekty, stejně jako tato aplikace (interakce mezi textem, obrázky a uživatelským rozhraním ovládaným uživatelem prostřednictvím internetového prohlížeče). Ale abychom byli upřímní - "jméno bylo vybráno na začátku jako tzv. kódové jméno a nikdy jsme vlastně neměli potřebu jej změnit." To jsou slova tvůrců.

# Historie

První veřejná verze Gravu se objevila v [červenci 2014](https://github.com/getgrav/grav/releases/tag/0.8.0). Hlavním důvodem bylo to, že programátor [Andy Miller](https://www.youtube.com/watch?v=qZGc69ssE5g) potřeboval redakční systém, který by splňoval podmínky jeho představy nástroje, který je dostatečně flexibilní a jednoduchý a nebyl tak „všeobjímající" jako systémy velké trojky tj. Joomla!, Drupal nebo Wordpress. A protože žádný takový produkt nenašel, rozhodl se vytvořit Grav a nabídnout jej i ostatním. 

>Pan Andy Miller stál u zrodu redakčního systému Joomla! A je to na GRAVu vidět, protože přebral některé věci z Joomly a používá je po svém.

Podíváte-li se na [domovskou stránku projektu na GitHubu](https://github.com/getgrav/grav/releases) zjistíte, že od doby vzniku vyšlo přes 260 verzí (aktuální číslo v březnu 2023) a vývoj samozřejmě aktivně pokračuje. Co se týká podpory češtiny, v dnešní době je čeština integrována a můžete si uživatelské rozhraní přepnout tak, aby na vás mluvilo česky. 

The underlying architecture of Grav is built using well established and best-in-class technologies. This is to ensure that Grav is simple to use and easy to extend. Some of these key technologies include:

## Klíčové vlastnosti

Pokud se podíváme na klíčové vlastnosti, musíme zmínit především :

- Je napsán v programovacím jazyce [PHP](https://cs.wikipedia.org/wiki/PHP), 
- Používá tzv. flatfile strukturu tj. data nejsou ukládána do databáze, ale do souborů v rámci souborového systému
- Používá moderní technologie jako šablonovací systém [Twig](https://cs.wikipedia.org/wiki/Twig), značkovací jazyk [Markdown](https://cs.wikipedia.org/wiki/Markdown), formát [YAML](https://cs.wikipedia.org/wiki/YAML), komponenty frameworku [Symfony](https://cs.wikipedia.org/wiki/Symfony) a [Doctrine](https://cs.wikipedia.org/wiki/Doctrine_(PHP)).
- Využívá optimalizovaný systém vyrovnávacích pamětí pro rychlejší zobrazování informací
- Má zabudované zálohování
- Uživatelské účty mohou být zařazovány do uživatelských skupin
- Jsou zabudované [SEO](https://cs.wikipedia.org/wiki/Optimalizace_pro_vyhled%C3%A1va%C4%8De) optimalizace pro lepší prioritu vašich stránek ve vyhledávačích
- Využívá modulární stránky tj. stránka je vytvářena po blocích
- Má vestavěnou správu verzí např. v rámci GIT, SVN a Dropboxu
- Podporuje vícejazyčné stránky což znamená, že je můžete mít v různých jazykových mutacích a přepínat mezi nimi
- Nabízí plnou kontrolu nad CSS a Javascriptem pro snazší optimalizaci vzhledu
- Podporuje šablony vzhledu, stačí si jen vybrat nejpohlednější šablonu
- Rozšiřitelná funkčnost pomocí dodatečných doplňků včetně doplňku Správcovského aj.
- Z dalších technologií je dobré ještě zmínit [CSS](https://cs.wikipedia.org/wiki/Kask%C3%A1dov%C3%A9_styly), [JavaScript](https://cs.wikipedia.org/wiki/JavaScript), [AJAX](https://cs.wikipedia.org/wiki/AJAX) a [HTML](https://cs.wikipedia.org/wiki/Hypertext_Markup_Language).

There are many powerful open source CMS solutions for building complex websites. Some of the more commonly used ones are . The downside of these platforms is that they have a steep learning curve associated with them. This requires a significant amount of your time - and this may be the time that you do not have.

These platforms provide a wealth of features and functionality that you can extend with a wide variety of open source and proprietary plug-ins and themes. These extensions and themes are themselves often feature-packed, requiring more knowledge and time on the part of the developer yet.

In the end, you often find yourself creating a website that requires many plugins and extensions from many different vendors. This can make your design overly complicated and difficult to maintain over the long term.

Grav tackles the problem differently. It focuses primarily on your content and turns your content structure into a navigable site. The underpinnings of Grav are simple, yet via extensive events, you have complete control over every step in the Grav workflow.

This solution allows simple plugins to quickly and easily add powerful functionality. Using Grav also leads to a rapid development environment with an installation process that takes seconds, including a straightforward content creation method with a minimal learning curve. All of this contributes to making Grav friendly to the designer, the developer, and the end user.

To get a basic site up-and-running requires minimal Web development experience. If you dig a little deeper, you will discover that there is very little Grav cannot accomplish.

Grav Logos and Press Information
You can find a summary about Grav, including Grav logos and press information, on our [media page](https://getgrav.org/media).

The simplest way to navigate the documentation is to use the Previous and Next arrows ( | ) at the top of each page. You can see your progress represented by the check marks () in the sidebar.

Found errors? Think you can improve this documentation? Simply click the  Edit link at the top of the page, and then the  icon on Github to make your changes.