# Komu je následující text určen?

Představte si, že jste člověk, který se rozhodl, že by chtěl na internetu vytvořit svou prezentaci v podobě internetových stránek. Nemáte žádné speciální IT znalosti, jste jen obyčejný uživatel počítače, který má svůj počítač a mobil a jste ochoten do vytvoření té prezentace investovat řádově stovky korun ročně. Zároveň jste člověk, který je zvídavý a není vám zatěžko číst návody a umíte podle nich provést požadované kroky vedoucí k výsledku.

A můžete být student, který chce vytvořit stránky svého blogu, kde budete popisovat strasti studentského života nebo můžete být začínající fotograf, který bude chtít vytvořit stránku, kam uloží ukázku svých fotoprací nebo můžete být třeba kominík a budete chtít vytvořit stránku s kontaktem na vás. Ale taky můžete být správcem počítačové učebny na základní škole a dostal jste za úkol nějak vyřešit stránky školy, kam budou chodit zaměstnanci školy, žáci a rodiče. A nebo jste členem SVJ a chcete svým členům nabídnout prostor pro sdílení informací o hospodaření SVJ či o tom, kdy a jak se vyřeší ty problémy se střechou v domě.

Tihle všichni jmenovaní jsou skvělou cílovou skupinou pro využití redakčního systému a GRAV jim dokáže nabídnout vše, co potřebují, na jednom místě a velmi komfortně. Bude to ale vyžadovat jisté úsilí, pokud si na to nechcete najmout někoho zkušeného. Ale z řádu stokorun se dostanete spíše do řádů tisíců, spíše možná deseti tisíců korun. Na druhou stranu to není zase tak složité, aby se to nedalo zvládnout.

Je to takový velmi dobrý kompromis mezí široce rozkročeným molochem na straně jedné a stránkou na Facebooku na straně druhé. V prvním případě budete muset zvládnout spoustu věcí proto, abyste něco vytvořili a na straně druhé zase na facebookové stránce nemusíte dojít k plné spokojenosti, co se týká funkcí, které na své stránce chcete mít. V tom vám GRAV skvěle podá pomocnou ruku.

# O Gravu
Pokud jste se po přečetení předcházejícíh odstavců našli v jedné z těch zmiňovaných skupin, vítejte zde. Pokusíme se pomocí srozumitelných instrukcí a příkladů vysětlit, co obnáší tvorba webových stránek, co k tomu všechno potřebujete a hlavně jak vám v tom může pomoci Grav.

## Co je Grav?
 
Grav je rychlá, jednoduchá a velmi flexibilní aplikace, určená k tvorbě webových stránek. Můžeme ji charakterizovat jak tzv. redakční systém. I když jsou postupy a principy v ní používané společné i jiným redakčním systémům (jako např. [Joomla](https://www.joomla.org/), [WordPress](https://wordpress.org/), a [Drupal](https://www.drupal.org/)), velmi zásadně se liší svou filozofií. Jejím základem je využívání tzv. flat-file souborů (jsou to datové soubory, které jsou používány místo databázového serveru)  a tzv. "nulová instalace," což si lze představit jako to, že příslušný ZIP balíček s Gravem jednoduše rozbalíte do souborového systému a od té chvíle můžete Grav používat. Aplikace je velmi nenáročná na výkon běhového prostředí, protože hlavní "žrout" výkonu - databázový server, je zde nahrazen prostými soubory.

Jméno Grav odkazuje na zkratku z anglického slova "gravity" (česky gravitace). Gravitace je jedním ze základních fyzikálních principů, který způsobuje vzájemnou interakci mezi objekty, stejně jako tato aplikace (interakce mezi textem, obrázky a uživatelským rozhraním ovládaným uživatelem prostřednictvím internetového prohlížeče). Ale abychom byli upřímní - "jméno bylo vybráno na začátku jako tzv. kódové jméno a nikdy jsme vlastně neměli potřebu jej změnit." To jsou slova tvůrců.

## Historie

První veřejná verze Gravu se objevila v [červenci 2014](https://github.com/getgrav/grav/releases/tag/0.8.0). Hlavním důvodem bylo to, že programátor [Andy Miller](https://www.youtube.com/watch?v=qZGc69ssE5g) potřeboval redakční systém, který by splňoval podmínky jeho představy nástroje, který je dostatečně flexibilní a jednoduchý a nebyl tak „všeobjímající" jako systémy velké trojky tj. Joomla!, Drupal nebo Wordpress. A protože žádný takový produkt nenašel, rozhodl se vytvořit Grav a nabídnout jej i ostatním. 

>Pan Andy Miller stál u zrodu redakčního systému Joomla! A je to na GRAVu vidět, protože přebral některé věci z Joomly a používá je po svém.

Podíváte-li se na [domovskou stránku projektu na GitHubu](https://github.com/getgrav/grav/releases) zjistíte, že od doby vzniku vyšlo přes 260 verzí (aktuální číslo v březnu 2023) a vývoj samozřejmě aktivně pokračuje. Co se týká podpory češtiny, v dnešní době je čeština integrována a můžete si uživatelské rozhraní přepnout tak, aby na vás mluvilo česky. 

## Klíčové vlastnosti

Pokud se podíváme na klíčové vlastnosti, musíme zmínit především :

- Grav je napsán v programovacím jazyce [PHP](https://cs.wikipedia.org/wiki/PHP), 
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

## Grav ve světle konkurence
Existuje samozřejmě mnoho aplikací redakčního systému. Od těch jednodušších až po řešení nabízející velmi komplexní stránky. Některé jsou používány více, jiné méně. Někdy je však překážkou to, že naučit se je používat a využít plný potenciál, který aplikace nabízejí, se vám nemusí podařit, případně na některé stránky použijete zbytečně mocný nástroj. A prokousat se všemi nastaveními a optimalizacemi může být časově náročné. Často pak máte možnost doinstalovat ještě další rozšíření funkčnosti a další šablony vzhledu, což pak přináší další časový tlak si správně vybrat. A ve výsledku to zase může vést k tomu, že se vaše stránky z pohledu správy stanou složitější a náročnější a z dlouhodobého pohledu komplikovanější.

Grav se s tím vypořádává trochu jinak. Jeho hlavní zájem je ihned zpřístupnit tvorbu obsahu a provést vás tvorbou struktury stránek. Ty úkony jsou vesměs jednoduché i při řešení komplexnějších problémů, nicméně stále máte plnou kontrolu nad celým procesem a to hned na několika úrovních. Samozřejmě, že i Grav přináší možnost instalace dodatečných rozšíření skrz přívětivé rozhraní a to v řádu sekund. Autoři se také snaží, aby všechny procesy byly pokud možno snadné a pochopitelné a aby vám pochopení a naučení se pracovat s Gravem nezabralo moc času. V zásadě máte dvě možnosti, jak správu stránek provádět - pomocí propracovaného uživatelského rozhraní tzv. Správcovského modulu nebo přímou úpravou souborů (konfigurace nebo vlastní obsah). Každý si může vybrat způsob, který mu vyhovuje.

Z tohoto pohledu je pak možné získat plně funkční internetové stránky s jednoduchou správou obsahu za poměrně krátký čas a při pohledu pod pokličku zjistíte, že i při té zdálivé jednoduchosti je Grav hodně pokročilý a mocný nástroj. 

> Hned na úvod se také sluší zmínit, že díky použité technologii se Grav úplně nehodí na výkon požadující stránky nabízející tisíce článků milionům uživatelů na úrovni zpravodajského webu nebo rozsáhlého e-shopu. Na všechny ostatní úkoly se však Grav hodí skvěle.