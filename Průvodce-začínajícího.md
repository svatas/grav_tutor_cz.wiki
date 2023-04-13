# Komu je následující text určen?

Představte si, že jste člověk, který se rozhodl, že by chtěl na internetu vytvořit svou prezentaci v podobě internetových stránek. Nemáte žádné speciální IT znalosti, jste jen obyčejný uživatel počítače, který má svůj počítač a mobil a jste ochoten do vytvoření té prezentace investovat řádově stovky korun ročně. Zároveň jste člověk, který je zvídavý a není vám zatěžko číst návody a umíte podle nich provést požadované kroky vedoucí k výsledku.

A můžete být student, který chce vytvořit stránky svého blogu, kde budete popisovat strasti studentského života nebo můžete být začínající fotograf, který bude chtít vytvořit stránku, kam uloží ukázku svých fotoprací nebo můžete být třeba kominík a budete chtít vytvořit stránku s kontaktem na vás. Ale taky můžete být správcem počítačové učebny na základní škole a dostal jste za úkol nějak vyřešit stránky školy, kam budou chodit zaměstnanci školy, žáci a rodiče. A nebo jste členem SVJ a chcete svým členům nabídnout prostor pro sdílení informací o hospodaření SVJ či o tom, kdy a jak se vyřeší ty problémy se střechou v domě.

Tihle všichni jmenovaní jsou skvělou cílovou skupinou pro využití redakčního systému a GRAV jim dokáže nabídnout vše, co potřebují, na jednom místě a velmi komfortně. Bude to ale vyžadovat jisté úsilí, pokud si na to nechcete najmout někoho zkušeného. Ale z řádu stokorun se dostanete spíše do řádů tisíců, spíše možná deseti tisíců korun. Na druhou stranu to není zase tak složité, aby se to nedalo zvládnout.

Je to takový velmi dobrý kompromis mezí široce rozkročeným molochem na straně jedné a stránkou na Facebooku na straně druhé. V prvním případě budete muset zvládnout spoustu věcí proto, abyste něco vytvořili a na straně druhé zase na facebookové stránce nemusíte dojít k plné spokojenosti, co se týká funkcí, které na své stránce chcete mít. V tom vám GRAV skvěle podá pomocnou ruku.

# O Gravu
Pokud jste se po přečtení předcházejících odstavců našli v jedné z těch zmiňovaných skupin, vítejte zde. Pokusíme se pomocí srozumitelných instrukcí a příkladů vysětlit, co obnáší tvorba webových stránek, co k tomu všechno potřebujete a hlavně jak vám v tom může pomoci Grav.

## Co je Grav?
 
[Grav](https://cs.wikipedia.org/wiki/Grav) je [svobodný software](https://cs.wikipedia.org/wiki/Svobodn%C3%BD_software), který označujeme výrazem redakční systém. [Redakční systém](https://cs.wikipedia.org/wiki/Syst%C3%A9m_pro_spr%C3%A1vu_obsahu) (někdy také zvaný [Systém pro správu obsahu](https://cs.wikipedia.org/wiki/Syst%C3%A9m_pro_spr%C3%A1vu_obsahu)) je aplikace, která umožní i začátečníkovi vytvářet vlastní [internetové stránky](https://cs.wikipedia.org/wiki/Webov%C3%A1_str%C3%A1nka) bez nutné znalosti programování či technických pojmů spojených s provozem stránek. Uživatel získá poměrně jednoduchou možnost tvorby vlastního obsahu, která není o moc složitější než psaní textu a vkládání obrázků do článků vytvářených v [rozhraní](https://cs.wikipedia.org/wiki/U%C5%BEivatelsk%C3%A9_rozhran%C3%AD), které je hodně podobné rozhraní klasického [textového editoru](https://cs.wikipedia.org/wiki/Textov%C3%BD_editor) (např. [Microsoft Word](https://cs.wikipedia.org/wiki/Microsoft_Word) nebo [LibreOffice Writer](https://cs.wikipedia.org/wiki/LibreOffice_Writer)).

I když jsou postupy a principy v ní používané společné i jiným redakčním systémům (jako např. [Joomla](https://www.joomla.org/), [WordPress](https://wordpress.org/), a [Drupal](https://www.drupal.org/)), velmi zásadně se liší svou filozofií. Jejím základem je využívání tzv. flat-file souborů (jsou to datové soubory, které jsou používány místo databázového serveru)  a tzv. "nulová instalace," což si lze představit jako to, že příslušný ZIP balíček s Gravem jednoduše rozbalíte do souborového systému a od té chvíle můžete Grav používat. Aplikace je velmi nenáročná na výkon běhového prostředí, protože hlavní "žrout" výkonu - databázový server, je zde nahrazen prostými soubory.

Jméno Grav odkazuje na zkratku z anglického slova "gravity" (česky gravitace). Gravitace je jedním ze základních fyzikálních principů, který způsobuje vzájemnou interakci mezi objekty, stejně jako tato aplikace (interakce mezi textem, obrázky a uživatelským rozhraním ovládaným uživatelem prostřednictvím internetového prohlížeče). Ale abychom byli upřímní - "jméno bylo vybráno na začátku jako tzv. kódové jméno a nikdy jsme vlastně neměli potřebu jej změnit." To jsou slova tvůrců.

> Pojmem Svobodný software označujeme aplikaci, která je vyvíjena jedním nebo skupinou vývojářů, kteří svou práci poskytují tomuto projektu v podobě psaní veřejně dostupného zdrojového kódu. Svoboda spočívá v tom, že každý se může podívat, jak je aplikace vytvořena, v kódu provádět změny a tyto změny dále šířit za podmínek dodržení licence. Byl by však omyl domnívat se, že aplikace musí být poskytována zdarma. V mnoha projektech jsou vývojáři placeni z příspěvků uživatelů. Obvykle je ale práce na svobodném software dobrovolnickou neplacenou aktivitou. Více informací najdete na [Wikipedii](https://cs.wikipedia.org/wiki/Svobodn%C3%BD_software).

Grav, jako redakční systém, je poměrně unikátní v tom, jak je navržen. Pro použití tradičních redakčních systémů je zapotřebí mít k dispozici [běhové prostředí](https://cs.wikipedia.org/wiki/B%C4%9Bhov%C3%A9_prost%C5%99ed%C3%AD) včetně [databázového serveru](https://cs.wikipedia.org/wiki/Datab%C3%A1ze), kam se ukládá vytvořený obsah, tedy články nebo fotografie. To zajišťuje, že změna vzhledu vašich stránek spočívá jen ve změně zobrazovací šablony a obsah, který existuje, bude do nového vzhledu transponován automaticky. Vše je rychlé a snadné. V případě, že chcete vaše stránky např. [zálohovat](https://cs.wikipedia.org/wiki/Z%C3%A1lohov%C3%A1n%C3%AD_dat), musíte uložit veškerý obsah kódu, který stránky vytváří a uložit si i obsah databáze. Pokud chcete vaše stránky obnovit po ztrátě nebo přenést na nový počítač s běhovým prostředím, potřebujete téměř identické prostředí. Pak vše funguje a nesetkáte se s problémy. Ne vždy se vám to ale musí podařit. Příklady tradičních programů je tzv. velká trojka systémů [Joomla](https://www.joomla.org/)!, [Drupal](https://www.drupal.org/) a [Wordpress](https://cs.wordpress.org/). Zvláštnost redakčního systému [Grav](https://getgrav.org/) spočívá v tom, že pro svůj chod žádný databázový server nepotřebuje. Pokud chcete provést zálohu, stačí si zkopírovat jen příslušnou složku s instancí vašich stránek. Jejich obnovení je pak mnohem jednodušší – soubor přenesete tam, kam potřebujete a obnovíte původní strukturu složek. Veškerý obsah je totiž uložen v souborech ve struktuře složek.

Na druhou stranu je třeba zodpovědně říci, že redakční systémy z velké trojky jsou určeny pro projekty všech kategorií – vytvoříte s nimi stránky pro elektrikáře či truhláře nebo na nich vytvoříte velký zpravodajský web s tisíci článků a tisíci registrovaných uživatelů. Na takto rozsáhlé nasazení není Grav moc dobře připraven. Cítí se lépe ve střední a menší kategorii stránek. Na druhou stranu velká trojka nasazená na webu pro elektrikáře je zbytečný kanón na vrabce. Zvládnete to, ale musíte se při tom prokousat poměrně rozsáhlou konfigurací, kterou nemusíte jako začátečník zvládnout tak rychle, jako v Gravu. Pokud se bavíme o jednoduchých stránkách s nabídkou služeb, je na to Grav ideální. Ale [e-shop](https://cs.wikipedia.org/wiki/Internetov%C3%BD_obchod) s elektrosoučástkami bych vám stavět v Gravu asi nedoporučoval.

Na úvod je prostě nutno znát své limity, které GRAV samozřejmě má, ale při jejich znalosti pak zjistíte, že i tak je Grav velmi mocným nástrojem a nic ze zde řečeného jej nesnižuje. Nic to neubírá na jeho atraktivnosti. Prostě když si zařídíte Autodopravu na přepravu zboží na paletách, koupíte si kamion s návěsem a nebudete se snažit provozovat službu s jednou dodávkou, která je limitovaná prostorem. Pokud ale budete chtít vozit výrobky ze své cukrárny, bude dodávka šikovnější, než kamion s návěsem. i když i na něm můžete zboží vozit. A tento rozdíl je zapotřebí vnímat. Není nic horšího, než si stěžovat, že Grav není dostatečně výkonný a když se do něj přihlásí 2000 uživatelů, začne se chovat divně. V tu chvíli už totiž začne být tento úkol nad jeho možnosti. A jsme u toho příměru s kamionem a paletami.

## Historie

První veřejná verze Gravu se objevila v [červenci 2014](https://github.com/getgrav/grav/releases/tag/0.8.0). Hlavním důvodem bylo to, že programátor [Andy Miller](https://www.youtube.com/watch?v=qZGc69ssE5g) potřeboval redakční systém, který by splňoval podmínky jeho představy nástroje, který je dostatečně flexibilní a jednoduchý a nebyl tak „všeobjímající" jako systémy velké trojky tj. Joomla!, Drupal nebo Wordpress. A protože žádný takový produkt nenašel, rozhodl se vytvořit Grav a nabídnout jej i ostatním. 

>Pan Andy Miller stál u zrodu redakčního systému Joomla! A je to na Gravu vidět, protože přebral některé věci z Joomly a používá je po svém.

Podíváte-li se na [domovskou stránku projektu na GitHubu](https://github.com/getgrav/grav/releases) zjistíte, že od doby vzniku vyšlo přes 260 verzí (aktuální číslo v březnu 2023) a vývoj samozřejmě aktivně pokračuje. Co se týká podpory češtiny, v dnešní době je čeština integrována a můžete si uživatelské rozhraní přepnout tak, aby na vás mluvilo česky. 

## Klíčové vlastnosti

Pokud se podíváme na klíčové vlastnosti, musíme zmínit především :

- Grav je napsán v programovacím jazyce [PHP](https://cs.wikipedia.org/wiki/PHP), 
- Používá tzv. flat-file strukturu tj. data nejsou ukládána do databáze, ale do souborů v rámci souborového systému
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

Z tohoto pohledu je pak možné získat plně funkční internetové stránky s jednoduchou správou obsahu za poměrně krátký čas a při pohledu pod pokličku zjistíte, že i při té zdánlivé jednoduchosti je Grav hodně pokročilý a mocný nástroj. 

> Hned na úvod se také sluší zmínit, že díky použité technologii se Grav úplně nehodí na výkon požadující stránky nabízející tisíce článků milionům uživatelů na úrovni zpravodajského webu nebo rozsáhlého e-shopu. Na všechny ostatní úkoly se však Grav hodí skvěle.

# Vstupní požadavky

Pro spuštění Gravu musíte zcela logicky zajistit nějaké podmínky. Grav totiž můžete spustit na svém vlastním počítači ale také na drtivé většině tzv. webhostingových řešeních. 

> Webhosting je služba, kterou nabízejí firmy pro ty uživatele, kteří chtějí provozovat internetové stránky, ale nechtějí si kvůli tomu pořizovat svůj vlastní server, na kterém by stránky běžely. Služba tak nabízí výpočetní výkon počítače, běhové prostředí a prostor pro uložení dat. Cena se odvíjí od velikosti, místa a typu běhového prostředí, které potřebujete. Z tohoto pohledu je GRAV poměrně nenáročný a jakýkoliv základní tarif hostingu bude pro jeho provoz dostatečný. Na českém trhu působí několik hostingových firem nebo můžete využít i ty zahraniční...

Pro provozování redakčního systému GRAV potřebujete běhové prostředí, které nabízí webový server a interpret jazyka PHP. Tohle je obvykle dostupné v rámci [webhostingových služeb](https://cs.wikipedia.org/wiki/Webhosting), které pořídíte v řádu stovek korun ročně. Můžete samozřejmě provozovat GRAV i na svém vlastním serveru nebo i na lokálním počítači (WAMP/[LAMP](https://cs.wikipedia.org/wiki/LAMP)/MAMP), ale to je záležitost pokročilých uživatelů. Pokud jím jste, víte určitě co a jak. Žádné další požadavky neexistují.

Vezměte si pero, papír a poznamenejte si nutné požadavky, pokud se budete někoho ptát, zda vám může tyto podmínky zajistit:

- Web Server (Apache, Nginx, LiteSpeed, Lightly, IIS aj.)

- PHP 7.3.6 nebo vyšší

Tádydádydá! To je skutečně všechno!

Pro používání redakčního systému Grav je ještě zapotřebí jakýkoliv moderní [internetový prohlížeč](https://cs.wikipedia.org/wiki/Webov%C3%BD_prohl%C3%AD%C5%BEe%C4%8D), který najdete v současných operačních systémech (Mozilla Firefox, Google Chrome, Vivaldi, Microsoft Edge aj.) a na operačním systému či zařízení nezáleží. Lhostejno jestli provozujete Linux, Microsoft Windows, macOS či Google Android a iOS na telefonu. Důležitý je pouze ten prohlížeč. Grav není samostatnou nainstalovanou aplikací, provozujete jej právě skrz to běhové prostředí na vašem webhostingu nebo případně ve vašem počítači, pokud jste pokročilejší, nehledě na to jestli na fyzickém nebo virtuálním počítači.

Jak již bylo zmíněno, Grav je postaven na obyčejných textových souborech, se kterými se pracuje jako s databází a proto už žádnou jinou nepotřebujete. Taky by bylo dobré, pokud byste měli k dispozici vyrovnávací paměť v rámci PHP a to buď APCu, Memcached nebo Redis. Ale asi s tím nelamte hlavu, v rámci vašeho webhostingu je jistě máte k dispozici.

>Grav je tak dobře odladěný, že ve výsledku nepotřebujete ani žádný web server a vystačíte si s tím zabudovaným v rámci interpretru PHP 7.3.6 a novějším. Testování s ním určitě přežijete a uvidíte, jak se s Gravem pracuje. Pokud ale potřebujete pokročilejší vývojové nástroje nebo již rovnou stavíte finální stránky, nedoporučuje se jej využívat. Popis toho (v angličtině), jak nainstalovat Grav s využitím vestavěného web serveru v PHP najdete v [instalační příručce](https://learn.getgrav.org/17/basics/installation#running-grav-with-the-built-in-php-webserver-using-routerphp).

A i když tedy technicky žádný web server nepotřebujete, je určitě lepší nějaký mít i když se jedná jen o lokální počítač. Vytvoření běhového prostředí je přitom vcelku jednoduché a je dostupné na mnoha platformách:

## Běhová prostředí pro Mac
- MacOS již v základní instalaci obsahuje Apache Web server a PHP, takže máte hotovo!
- [MAMP/MAMP Pro](https://www.mamp.info/en/mac/) přináší Apache, MySQL a také PHP. Je to dobrá volba, protože můžete mít kontrolu nad verzemi PHP, které běží, v nastavování virtuálních hostitelů a dalších věcí jako je např. používání DNS apod.
- [AMPPS](https://www.ampps.com/downloads) je software od Softaculous nabízející Apache, PHP, Perl, Python atd. Obsahuje tak všechno (a samozřejmě i více) co budete potřebovat pro tvorbu stránek v Gravu.
- [Brew Apache/PHP](https://getgrav.org/blog/macos-mojave-apache-multiple-php-versions) je alternativní balíček, který přináší plně konfigurovatelnou instalaci běhového prostředí s různými verzemi PHP.

## Běhová prostředí pro Microsoft Windows
- [Laragon](https://laragon.org/) je portable (přenositelná verze), izolovaného, rychlého a výkonného univerzálního běhového prostředí pro PHP, Node.js a další. Je to prostředí rychlé, odlehčené a snadno se používající s možností snadného rozšíření.
- [XAMPP](https://www.apachefriends.org/index.html) přináší Apache, PHP a MySQL v jednom balíčku.
- [EasyPHP](https://www.easyphp.org/) nabízí jednoduchý uživatelský balíček pro webhosting a také výkonnější vývojářskou verzi.
- [MAMP for Windows](https://www.mamp.info/en/windows/) je to jeden z nejoblíbenějších balíčků pro Mac OS, nyní dostupný i ve Windows.
- [IIS s PHP](https://php.iis.net/) je rychlý způsob ja provozovat PHP server na Windows.
- [Linux Subsystem](https://medium.freecodecamp.org/setup-a-php-development-environment-on-windows-subsystem-for-linux-wsl-9193ff28ae83) je dobrá možnost jak provozovat linuxové prostředí ve Windows

## Běhová prostředí pro Linux
Mnoho linuxových distribucí již v základu má Apache server se zabudovaným PHP. Pokud ne, zkuste se podívat do repozitářů své distribuce a balíčky jednoduše nainstalujte.

## Dodatečné požadavky na webserver Apache
Aby byla naše dokumentační zmínka o běhovém prostředí úplná, musíme zmínit, že Grav potřebuje nějaké moduly, které musí v PHP být nainstalovány. Jde o tyto moduly:

- mod_rewrite
- mod_ssl (pokud chcete Grav provozovat na SSL alias na adres s https://)
- mod_mpm_itk_module (pro podporu uživatelských účtů v Gravu)

Také byste měli zajistit, že parametr `AllowOverride All` bude nastaven v sekcích `<Directory>` a/nebo `<VirtualHost>` a zpracování souboru `.htaccess` bude korektní a přepisovací pravidla se aktivují.

## Požadavky na webserver IIS
Mohlo by se zdát, že Grav na IIS poběží bez dodatečných úprav, ale není tomu tak. Musíte totiž nainstalovat modul URL Rewrite. 

## Dodatečné požadavky na PHP
Většinou se asi nesetkáte s problémy, protože jak váš webhosting, tak i drtivá většina zde popisovaných balíčků běhového prostředí má vše už v základu. Čistě z dokumentačních důvodů však zmíníme, které moduly jsou nutné pro použití Gravu. Měli byste aktivovat tyto moduly:

- curl
- ctype
- dom
- gd
- json
- mbstring
- openssl
- session
- simplexml
- xml
- zip

Pokud chcete ještě "vymakanější" prostředí, doinstalujte také:
- apcu (lepší cache)
- opcache (rychlejší PHP)
- yaml PECL (rychlejší zpracování YAML souborů)
- xdebug

## Práva na soubory
Aby fungoval Grav jak má, musí mít váš webserver přístup k souborů pro zápis do logů, cache aj.

Jako výchozí práva na soubory a složky potřebuje Grav práva `644` and `755`. Tohle by ale na většině webhostingů neměl být žádný problém. Zmiňujeme to hlavně proto, pokud provozujete server ve své správě. Pokud narazíte na problémy, víte, kde začít.

## Doporučené nástroje

I když bylo několikrát zmíněno, že Grav se používá v rámci prostředí internetového prohlížeče, chtěli bychom vám doporučit několik nástrojů před tím, než začnete pomocí uživatelského rozhraní vaše stránky spravovat. 

**Textový editor**

Občas je nutné nějaký soubor s konfigurací nebo textem upravit mimo prostředí Gravu a to lokálně , na vašem počítači. V tu chvíli oceníte tyto aplikace:

- [Visual Studio Code](https://code.visualstudio.com/) - Pokročilý textový editor zdarma od Microsoftu. Podporuje zvýrazňování syntaxe a mnoho dalších funkcí jako je například náhled na soubory Markdown apod. K použití je zdarma a dostupný je pro Microsoft Windows, Mac OS a Linux. Je to asi nejdoporučovanější aplikace tohoto typu.

- [Pulsar](https://pulsar-edit.dev/download.html) - další pokročilý editor pro Microsoft Windows, Mac OS a Linux. Je to nástupce dnes již ukončeného projektu Atom, původně vyvíjeného na GitHubu. Je k dispozici zdarma a s širokým spektrem funkcí doplňků, podobně jako VS Code.

**FTP klienti**

Drtivá většina uživatel bude "instalovat" Grav na webhosting právě pomocí protokolu FTP. K tomu je zapotřebí mít vhodnou aplikaci. Existuje jich samozřejmě mnoho, některé jen pro určité platformy. Zmíníme takové, které fungují na více z nich::

- [FileZilla](https://filezilla-project.org/) - pro MacOS, Microsoft Windows a Linux. Asi nejznámější aplikace pro používání FTP protokolu. Je zdarma.

- [Double Commander](https://github.com/doublecmd/doublecmd/releases) - K dispozici pro MacOS Microsoft Windows i pro Linux. Je to dvoupanelový správce souborů s možností používání FTP protokolu. Je multiplatformní a zdarma.

# Instalace

Instalace je poměrně triviální akce. Vlastně žádná instalace ani neexistuje. Ta úplně nejjednodušší spočívá v tom, že:
- si stáhnete nejposlednější balíček z domovské stránky Gravu označený jako [Grav + Admin](https://getgrav.org/download/core/grav-admin/latest) a uložíte jej do nějaké složky na vašem lokálním disku.

>Dejte si pozor, že jste teď stáhli soubor, který má v názvu slovo Admin, což indikuje, že součástí instalace je i Správcovský modul. Při instalaci se totiž můžete setkat se čtyřmi typy balíčků:
>- Balíček jen s Gravem, bez Správcovského modulu (např. `grav-v1.7.39.4.zip`)
>- Aktualizační balíček s Gravem, obsahuje pouze změněné soubory k aktualizaci stávající instalace (např. `grav-update-v1.7.39.4.zip`)
>- Balíček Gravu a Správcovského modulu (např. `grav-admin-v1.7.39.4.zip`)
>- Balíček označený jako Skeleton, což je obvykle balíček s již předinstalovanými stránkami včetně šablony, článků a kompletního obsahu

- dále rozbalte stažený instalační balíček do nějaké složky na vašem počítači. 
- následně je naprosto klíčovou věcí vzdálený přístup k vašemu vyhrazenému prostoru na hostingovém serveru. Ten je obvykle zprostředkován pomocí protokolu FTP. Hostingová firma vám zašle přihlašovací údaje tj. uživatelské jméno a heslo. Na vašem počítači si nainstalujte aplikaci, která vám umožní používat protokol FTP tj. již zmiňovaného FTP klienta a pomocí aplikace se s pomocí přihlašovacích údajů přihlaste k vašemu serveru. Uvidíte strukturu složek. Pak přeneste všechny soubory a složky z vašeho počítače do struktury webhostingového serveru. Buďte trpěliví, může to chvíli trvat.
- pak už stačí jen spustit internetový prohlížeč a zadat do něj adresu vašich stránek ve tvaru `www.mojesuperstranky.cz`.

Prvním krokem automatické instalace na webhostingu je ověření, že vaše běhové prostředí splňuje všechny nezbytné podmínky, abyste zde mohli Grav provozovat. Pokud instalační proces shledá, že některé parametry nesplňují to, co GRAV očekává, informuje vás o tom. 

![](https://github.com/svatas/grav_tutor_cz/blob/main/grav-problems.png)
**Obrázek – parametry instalace**

Pokud je daný požadavek splněn, objevuje se znak "**zelené fajfky**", pokud daný parametr musí být upraven, objeví se **červený křížek**. Abyste mohli pokračovat dále, musíte se s nesplněnými požadavky vypořádat. Pokud máte zakoupenou službu hostingu, kontaktujte jejich podporu a domluvte s nimi nápravu. Jakékoliv chyby, které vám instalátor oznámí totiž opravdu souvisí s běhovým prostředím, které nemáte z pozice klienta možnost ovlivnit. Neexistuje žádná možnost, že byste požadavky ignorovali, Grav vám v tomto případě nepoběží. Pokud to bude překážkou na straně hostingu, který s vámi nebude chtít danou věc vyřešit (třeba instalaci nějaké chybějící knihovny nebo modulu) musíte asi přejít jinam.

Uvedený případ je ovšem poměrně dost ojedinělý, v drtivé většině případů se s touto obrazovkou vůbec nesetkáte a Grav vám zobrazí jinou obrazovku (pokud jste stáhli instalační balíček se Správcovským doplňkem, což vřele doporučuju) a žádá o vyplnění údajů o správci stránek, jako je uživatelské jméno, kontaktní e-mail či heslo k nově vytvořenému účtu. Mějte na paměti, že bude založen účet tzv. Supersprávce, který na stránkách může vše, podrobnosti dále.

![Grav - Správcovský modul : Nový uživatel](https://github.com/svatas/grav_tutor_cz/blob/main/Grav-novyuzivatel.png)

**Obrazovka s údaji o uživateli při prvotní inicializaci**

Shrňme si to tedy - na této obrazovce musíte zadat údaje týkající se hlavního správcovského účtu vašich stránek. Zde je seznam polí, která musíte vyplnit: 

* **Username**: Uživatelské jméno (malými písmeny), které budete používat při přihlášení do Správcovské části.
* **Email**: Toto je e-mailová adresa spojená se správcovským účtem. Asi by neměla být falešná, protože vám na ní budou chodit systémové zprávy z vašich webových stránek jako jsou třeba zprávy spojené s obnovením hesla účtu apod.
* **Password**: Heslo správcovského účtu o minimální délce 8 znaků a s povinným malým písmenem, velkým písmenem a číslicí.
* **Confirm Password**: Potvrzení hesla. Pole, do kterého zadejte vaše heslo pro ověření, že je shodné s heslem v poli Password.
* **Full Name**: Skutečné jméno spávce. Můžete tam zadat co chcete, obvykle se u běžného uživatele zadá reálné jméno a příjmení. Políčko je volitelné.
* **Title**: Viditelné pojmenování vaší pozice tj. např. Správce nebo uživatel apod. Pole je také nepovinné.

>Pár bezpečnostních tipů je asi jasných. Heslo by mělo být poměrně složité a nemělo by být možné jej se znalostí vaší osoby lehce uhádnout. Velkým plus je, že si můžete zvolit i uživatelské jméno správce. Pokud zadáte cokoliv jiného než „admin", vyřadíte velkou spoustu automatizovaných útoků, které se jménem admin počítají. Také volte heslo účtu uvážlivě, naprosto nevhodná jsou hesla typu „123456" nebo „heslo", ale to asi nemusím opakovat. Heslo samozřejmě můžete později změnit.

Poté klikněte na tlačítko `Create User`. Redakční systém vás přihlásí do Správcovské části.

Pokud chcete, můžete se také podívat do [oficiální anglické dokumentace](https://learn.getgrav.org/admin-panel/introduction#creating-a-user).

> Tlačítko `Clear Form` slouží k vymazání již vyplněných hodnot ve formuláři.

A pokud vše vyplníte, dostanete se na domovskou stránku vaší web prezentace.
![Grav : Výchozí vzhled po instalaci](https://github.com/svatas/grav_tutor_cz/blob/main/Grav-vychozi_vzhled.jpeg)

**Výchozí vzhled Gravu po instalaci CORE+Admin balíčku**

To, co vidíte, je výchozí vzhled, který je strohý a neměl by vás vystrašit. V rámci zachování jednoduchosti je prvotní vzhled poměrně minimalistický, ale vzápětí si ukážeme, jak vzhled změnit.

>Chcete trochu Grav magie? Jakoukoliv instalaci Gravu (třeba kamarádovy stránky), ke které se dostanete, můžete replikovat na váš web velmi jednoduše. Jen zkopírujte všechny složky, ve kterých Grav sídlí a přeneste je na váš web. Není zapotřebí nikde nic nastavovat, funguje to „samo" od první chvíle. Gratuluji, právě jste využili balíček, který nazýváme Skeleton tj. kompletní systém v nainstalované podobě a odkudkoliv. Na druhou stranu sehnat někoho, kdo používá Grav a kdo bude ochoten vám předat kopii své webové prezentace, asi nebude také úplně jednoduché. Primárně kvůli tomu, že Grav není zdaleka tak rozšířen, jak by si zasloužil, ale také kvůli tomu, že když někdo investuje spoustu času do svých stránek se nebude chtít „dělit" a je to logické. Píšu o tom hlavně proto, aby bylo vidět, že je to snadné a hodně to ulehčuje třeba přechod k jinému poskytovateli webhostingu nebo je na tom založeno zálohování.

# Správa pomocí Správcovského modulu

Jedna věc jsou stránky s nějakým výchozím obsahem, ale druhou, podstatně důležitější věcí, je možnost provádění úprav. Tady se opět projeví jedna ze základních příjemných vlastností redakčních systémů. Pro správu a provádění úprav stránek vůbec nepotřebujete nějaký externí textový editor. Vlastně jen přepnete vaše stránky do speciálního módu pro správu. Slouží k tomu tzv. Správcovský modul (Admin panel), který je vlastně základem toho, že má Grav tak dobrou reputaci. Abyste se do speciálního módu pro správu dostali, musíte zvolit ten správný odkaz. Správa je dostupná pomocí klíčového slova ADMIN přidaného na konec adresního řádku. Pokud sídlí vaše stránky na adrese [www.mojesuperdomena.cz](http://www.mojesuperdomena.cz/) stačí nakonec přidat řetězec /admin. Odkaz pak vypadá např. [www.mojesuperdomena.cz/admin](http://www.mojesuperdomena.cz/admin).

![Obrázek – Přihlašovací obrazovka do Správcovské části](https://github.com/svatas/grav_tutor_cz/blob/main/grav-admin-login-page.png)
**Obrázek – Přihlašovací obrazovka do Správcovské části**

Je jasné, že do Správcovské části se nedostanete jen tak, že znáte ten správný odkaz. Potřebujete znát ještě uživatelské jméno hlavního správce (anglicky Super Admin) a také heslo. Teprve až po jejich zadání a kliknutí na tlačítko Přihlásit (anglicky Login) se před vámi objeví rozhraní správcovské části. Uživatelské jméno (anglicky Username) a heslo (anglicky Password) definujete právě při tom prvotním kroku inicializace, proto je důležité si jméno a heslo zapamatovat.

>Člověk je tvor omylný a tak se může snadno stát, že jste si nezapamatovali uživatelské jméno a heslo. Pokud trpíte ztrátou paměti menší, můžete snadno zjistit jméno právě založeného uživatele a pak už stačí jen zadat heslo. Pomocí FTP přístupu (nebo pokud provozujete GRAV na lokálním serveru s plným přístupem němu) se přesuňte do složky /users a podívejte se, jaký soubor s příponou yaml se tam vyskytuje. Co je před tečkou, je uživatelské jméno. V našem případě tam bude spravce.yaml. Pokud však neznáte heslo, existuje jen jediná možnost – vymazání tohoto souboru. Po příchodu na stránku se znovu objeví obrazovka s možností zadání parametrů účtu hlavního správce. Dejte si však pozor na to, že kdokoliv, kdo na vaše stránky přijde a zavítal by na stránku správcovské části, by mohl ten účet založit také. Proto by mezi vymazání souboru a přechodem k vygenerování účtu znovu měla uplynout co nejkratší doba, abyste „záškodníka" eliminovali.

## Změna odkazu na správcovskou část
Pokud chcete vaše stránky více zabezpečit, nabízí se kromě změny výchozího uživatelského jména Admin na jiné i "skrýt" výchozí cestu k modulu. V podstatě jde o změnu adresy z `http://www.mojesuperdomena.cz/admin` na nějakou jinou, méně očekávatelnou.

Jde to provést úpravou souboru `admin.yaml`. Najděte jej ve složce `user/plugins/admin/` a zkopírujte jej na `user/config/plugins/admin.yaml`. Tím zabráníte tomu, že by se vám při budoucí aktualizaci soubor přepsal výchozím souborem pocházejícím z čisté instalace.

V souboru najděte řádek `route: '/admin'` a změňte jej na něco méně návodného, např. `route: '/mojesprava'`. Změny uložte. Poté už bude vaše správcovské rozhraní vždy dostupné na odkaze `http://www.mojesuperdomena.cz/mojesprava`.

## Obhlídka správcovského rozhraní

**Obrázek – Úvodní obrazovka Správcovské části**
Správcovský modul (také někdy Admin modul) je rozšíření redakčního systému GRAV, které do líbivého grafického rozhraní přináší funkce pro správu stránek bez nutnosti přímé editace souborů uložený v souborovém systému. Je vytvořen tak, aby i naprostý začátečník mohl velmi jednoduše přidávat obsah. Jde tedy o zprostředkování nástroje pro správu obsahu tak, aby se uživatel soustředil na obsah a ne na způsoby, jak jej na stránky dostat.

>Pokud jste pokročilý uživatel a nechcete se správcovským modulem zabývat, stále máte možnost upravovat stránky a konfiguraci ručně a přímo v příslušných souborech.

## Jaké základní funkce modul nabízí?
- Přihlašování pomocí existujících uživatelských účtů a zároveň správu těchto účtů
- Aktualizace jádra Gravu a nainstalovaných doplňků
- Zálohování
- Normální a Expertní mód úprav obsahu (editace skrz editor nebo práce s YAML soubory)
- Přidávání/Úpravy a správa stránek/článků s obsahem
- Správu médií (obrázků a videí např.)
- Práci s grafickými vzhledy stránek (tzv. Témata)
- Základní správu uživatelských přístupů (tzv. ACL)
- Instalaci a správu doplňků

# Základní konfigurace - obecně
Ihned po instalaci se jistě začnete zajímat o to, jaké volby a parametry máte ve své instalaci redakčního systému Grav nastaveny. V následujícím textu se podíváme na dostupné položky.

>Následující popis vychází z poslední dostupné verze v březnu 2023, která je označena jako 1.7.39.4 a správcovský modul má číslo 1.10.40. Předpokládám, že novější verze z něj budou vycházet a že se občas mohou objevit nějaké změny.

Nejprve k rozložení na úvodní obrazovce, anglicky označené jako Dashboard. Pokud se na ni podíváte, uvidíte 6 základních bloků:
- V levé části (1) se nachází Nabídka
- V horní liště (2) najdete Titulek stránky a nabídku s tlačítky
- V bloku (3) nazvaném, anglicky Maintenance najdete  informace a funkce spojené se zálohováním vašich stránek
- V bloku (4) nazvaném Statistics najdete statistiky přístupů na vaše stránky
- V bloku Notifications (5) najdete zprávy ohledně aktualizací Gravu
- V bloku News Feed (6) najdete titulky zpráv ze sekce [Blog](https://getgrav.org/blog) na domovské stránce Gravu

Ve výchozím stavu je vše anglicky, pokud chcete přepnout do češtiny, dá se to udělat následujícími kroky:
- Na úvodní obrazovce vlevo klikněte na profil uživatele
- Z rozbalovacího seznamu Language vyberte hodnotu Czech
- Klikněte na tlačítko Save

Dojde k přepnutí rozhraní do češtiny. Aby se aktivovalo, musíte se odhlásit a přihlásit.

## Záložka System
### Položka Content
### Položka Languages
### Položka HTTP Headers
### Položka Markdown
### Položka Caching
### Položka Twig Templating
### Položka Assets
### Položka Error Handler
### Položka Debugger
### Položka Media
### Položka Session
### Položka Advanced
## Záložka Site
### Položka Defaults
### Položka Page Summary
### Položka Metadata
### Položka Redirects and Routes
## Záložka Media
## Záložka Info




