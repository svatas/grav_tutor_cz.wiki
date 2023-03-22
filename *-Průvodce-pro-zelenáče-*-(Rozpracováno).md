## Co je to GRAV?

[GRAV](https://cs.wikipedia.org/wiki/Grav) je [svobodný software](https://cs.wikipedia.org/wiki/Svobodn%C3%BD_software), který označujeme výrazem redakční systém. [Redakční systém](https://cs.wikipedia.org/wiki/Syst%C3%A9m_pro_spr%C3%A1vu_obsahu) (někdy také zvaný [Systém pro správu obsahu](https://cs.wikipedia.org/wiki/Syst%C3%A9m_pro_spr%C3%A1vu_obsahu)) je aplikace, která umožní i začátečníkovi vytvářet vlastní [internetové stránky](https://cs.wikipedia.org/wiki/Webov%C3%A1_str%C3%A1nka) bez nutné znalosti programování či technických pojmů spojených s provozem stránek. Uživatel získá poměrně jednoduchou možnost tvorby vlastního obsahu, která není o moc složitější než psaní textu a vkládání obrázků do článků vytvářených v [rozhraní](https://cs.wikipedia.org/wiki/U%C5%BEivatelsk%C3%A9_rozhran%C3%AD), které je hodně podobné rozhraní klasického [textového editoru](https://cs.wikipedia.org/wiki/Textov%C3%BD_editor) (např. [Microsoft Word](https://cs.wikipedia.org/wiki/Microsoft_Word) nebo [LibreOffice Writer](https://cs.wikipedia.org/wiki/LibreOffice_Writer)).

***

_Poznámka: Svobodný software je aplikace, která je vyvíjena jedním nebo skupinou vývojářů, kteří svou práci poskytují tomuto projektu v podobě psaní veřejně dostupného zdrojového kódu. Svoboda spočívá v tom, že každý se může podívat, jak je aplikace vytvořena, v kódu provádět změny a tyto změny dále šířit za podmínek dodržení licence. Byl by však omyl domnívat se, že aplikace musí být poskytována zdarma. V mnoha projektech jsou vývojáři placeni z příspěvků uživatelů. Obvykle je ale práce na svobodném software dobrovolnickou neplacenou aktivitou. Více informací najdete na_ [_Wikipedii_](https://cs.wikipedia.org/wiki/Svobodn%C3%BD_software)_._

***

GRAV, jako redakční systém, je poměrně unikátní v tom, jak je navržen. Pro použití tradičních redakčních systémů je zapotřebí mít k dispozici [běhové prostředí](https://cs.wikipedia.org/wiki/B%C4%9Bhov%C3%A9_prost%C5%99ed%C3%AD) včetně [databázového serveru](https://cs.wikipedia.org/wiki/Datab%C3%A1ze), kam se ukládá vytvořený obsah, tedy články nebo fotografie. To zajišťuje, že změna vzhledu vašich stránek spočívá jen ve změně zobrazovací šablony a obsah, který existuje, bude do nového vzhledu transponován automaticky. Vše je rychlé a snadné. V případě, že chcete vaše stránky např. [zálohovat](https://cs.wikipedia.org/wiki/Z%C3%A1lohov%C3%A1n%C3%AD_dat), musíte uložit veškerý obsah kódu, který stránky vytváří a uložit si i obsah databáze. Pokud chcete vaše stránky obnovit po ztrátě nebo přenést na nový počítač s běhovým prostředím, potřebujete téměř identické prostředí. Pak vše funguje a nesetkáte se s problémy. Ne vždy se vám to ale musí podařit. Příklady tradičních programů je tzv. velká trojka systémů [Joomla](https://www.joomla.org/)!, [Drupal](https://www.drupal.org/) a [Wordpress](https://cs.wordpress.org/). Zvláštnost redakčního systému [GRAV](https://getgrav.org/) spočívá v tom, že pro svůj chod žádný databázový server nepotřebuje. Pokud chcete provést zálohu, stačí si zkopírovat jen příslušnou složku s instancí vašich stránek. Jejich obnovení je pak mnohem jednodušší – soubor přenesete tam, kam potřebujete a obnovíte původní strukturu složek. Veškerý obsah je totiž uložen v souborech ve struktuře složek.

Na druhou stranu je třeba zodpovědně říci, že redakční systémy z velké trojky jsou určeny pro projekty všech kategorií – vytvoříte s nimi stránky pro elektrikáře či truhláře nebo na nich vytvoříte velký zpravodajský web s tisíci článků a tisíci registrovaných uživatelů. Na takto rozsáhlé nasazení není GRAV moc dobře připraven. Cítí se lépe ve střední a menší kategorii stránek. Na druhou stranu velká trojka nasazená na webu pro elektrikáře je zbytečný kanón na vrabce. Zvládnete to, ale musíte se při tom prokousat poměrně rozsáhlou konfigurací, kterou nemusíte jako začátečník zvládnout tak rychle, jako v GRAVu. Pokud se bavíme o jednoduchých stránkách s nabídkou služeb, je na to GRAV ideální. Ale [e-shop](https://cs.wikipedia.org/wiki/Internetov%C3%BD_obchod) s elektrosoučástkami bych vám stavět v GRAVu asi nedoporučoval.

Na úvod je nutno znát své limity, které GRAV samozřejmě má, ale při jejich znalosti pak zjistíte, že i tak je GRAV velmi mocným nástrojem. Nic to neubírá na jeho atraktivnosti. Prostě když si zařídíte Autodopravu na přepravu zboží na paletách, koupíte si kamion s návěsem a nebudete se snažit provozovat službu s jednou dodávkou, která je limitovaná prostorem. Pokud ale budete chtít vozit výrobky ze své cukrárny, bude dodávka šikovnější, než kamion s návěsem. A tento rozdíl je zapotřebí vnímat. Není nic horšího, než si stěžovat, že GRAV není dostatečně výkonný a když se do něj přihlásí 2000 uživatelů, začne se chovat divně. V tu chvíli už totiž začne být tento úkol nad jeho možnosti. A jsme u toho příměru s kamionem a paletami.

## Komu je následující text určen?

Jste člověk, který se rozhodl, že by chtěl na internetu vytvořit svou prezentaci v podobě internetových stránek. Nemáte žádné speciální IT znalosti, jste jen obyčejný uživatel počítače, který má svůj počítač a mobil a jste ochoten do vytvoření té prezentace investovat řádově stovky korun ročně. Zároveň jste člověk, který je zvídavý a není vám zatěžko číst návody a umíte podle nich provést požadované kroky vedoucí k výsledku.

A můžete být student, který chce vytvořit stránky svého blogu, kde budete popisovat strasti studentského života nebo můžete být začínající fotograf, který bude chtít vytvořit stránku, kam uloží ukázku svých fotoprací nebo můžete být třeba kominík a budete chtít vytvořit stránku s kontaktem na vás. Ale taky můžete být správcem počítačové učebny na základní škole a dostal jste za úkol nějak vyřešit stránky školy, kam budou chodit zaměstnanci školy, žáci a rodiče. A nebo jste členem SVJ a chcete svým členům nabídnout prostor pro sdílení informací o hospodaření SVJ či o tom, kdy a jak se vyřeší ty problémy se střechou v domě.

Tihle všichni jmenovaní jsou skvělou cílovou skupinou pro využití redakčního systému a GRAV jim dokáže nabídnout vše, co potřebují, na jednom místě a velmi komfortně. Bude to ale vyžadovat jisté úsilí, pokud si na to nechcete najmout někoho zkušeného. Ale z řádu stokorun se dostanete spíše do řádů tisíců, spíše možná deseti tisíců korun. Na druhou stranu to není zase tak složité, aby se to nedalo zvládnout.

Je to takový velmi dobrý kompromis mezí široce rozkročeným molochem na straně jedné a stránkou na Facebooku na straně druhé. V prvním případě budete muset zvládnout spoustu věcí proto, abyste něco vytvořili a na straně druhé zase na facebookové stránce nemusíte dojít k plné spokojenosti, co se týká funkcí, které na své stránce chcete mít. V tom vám GRAV skvěle podá pomocnou ruku.


## Historie

První veřejná verze GRAVu se objevila v [červenci 2014](https://github.com/getgrav/grav/releases/tag/0.8.0). Hlavním důvodem bylo to, že programátor [Andy Miller](https://www.youtube.com/watch?v=qZGc69ssE5g) potřeboval redakční systém, který by splňoval podmínky jeho představy nástroje, který je dostatečně flexibilní a jednoduchý a nebyl tak „všeobjímající" jako systémy velké trojky tj. Joomla!, Drupal nebo Wordpress. A protože žádný takový produkt nenašel, rozhodl se vytvořit GRAV a nabídnout jej i ostatním. Důležitá poznámka, pan Andy Miller stál u zrodu redakčního systému Joomla! A je to na GRAVu vidět, protože přebral některé věci z Joomly a používá je po svém.

Podíváte-li se na [domovskou stránku projektu na GitHubu](https://github.com/getgrav/grav/releases) zjistíte, že od doby vzniku vyšlo přes 260 verzí (aktuální číslo v březnu 2023) a vývoj samozřejmě aktivně pokračuje. Co se týká podpory češtiny, v dnešní době je čeština integrována a můžete si uživatelské rozhraní přepnout tak, aby na vás mluvilo česky.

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

## Příprava běhového prostředí

Pro provozování redakčního systému GRAV potřebujete běhové prostředí, které nabízí webový server a interpret jazyka PHP. Tohle je obvykle dostupné v rámci tzv. [webhostingových služeb](https://cs.wikipedia.org/wiki/Webhosting), které pořídíte v řádu stovek korun ročně. Můžete samozřejmě provozovat GRAV i na svém vlastním serveru nebo i na lokálním počítači (WAMP/[LAMP](https://cs.wikipedia.org/wiki/LAMP)/MAMP), ale to je záležitost pokročilých uživatelů. Pokud jím jste, víte určitě co a jak. Žádné další požadavky neexistují.

***

_Poznámka: Webhosting je služba, kterou nabízejí firmy pro ty uživatele, kteří chtějí provozovat internetové stránky, ale nechtějí si kvůli tomu pořizovat svůj vlastní server, na kterém by stránky běžely. Služba tak nabízí výpočetní výkon počítače, běhové prostředí a prostor pro uložení dat. Cena se odvíjí od velikosti, místa a typu běhového prostředí, které potřebujete. Z tohoto pohledu je GRAV poměrně nenáročný a jakýkoliv základní tarif hostingu bude pro jeho provoz dostatečný. Na českém trhu působí několik hostingových firem nebo můžete využít i ty zahraniční.._

***

Základním požadavkem GRAVu verze 1.7.x je webserver (Apache, Nginx, LiteSpeed, Lightly, IIS aj.) a PHP 7.3.6 či vyšší. Vaše poptávka služeb by tedy měla směřovat ke specializované firmě nabízející běhové prostředí splňující tyto minimální požadavky. A výhodou je to, že opravdu nepotřebujete databázi.

Pro používání redakčního systému GRAV je zapotřebí jakýkoliv moderní [internetový prohlížeč](https://cs.wikipedia.org/wiki/Webov%C3%BD_prohl%C3%AD%C5%BEe%C4%8D), který najdete v současných operačních systémech (Mozilla Firefox, Google Chrome, Vivaldi, Microsoft Edge aj.) a na operačním systému či zařízení nezáleží. Lhostejno jestli provozujete Linux, Microsoft Windows, macOS či Google Android a iOS na telefonu. Důležitý je pouze ten prohlížeč. GRAV není samostatnou nainstalovanou aplikací, provozujete jej právě skrz to běhové prostředí na vašem webhostingu nebo případně ve vašem počítači, pokud jste pokročilejší, nehledě na to jestli na fyzickém nebo virtuálním počítači.

## Instalace

Než spustíte instalaci, musíte nějakým způsobem stáhnout příslušný instalační balíček a uložit jej do kořenové složky vaší instalace běhového prostředí. Nejlepším začátečnickým řešením je stažení tzv. Skeletonu (česky asi Kostra), což je balíček obsahující vlastní GRAV ([Core](https://getgrav.org/downloads/)) nebo je v něm GRAV a Admin balíček ([Core + Admin](https://getgrav.org/downloads/)), případně se zde nachází i nějaká vytvořená šablona ([Template Skeleton](https://getgrav.org/downloads/skeletons)).

V případě, že máte lokální běhové prostředí, přesuňte se do složky, kde běhové prostředí očekává web stránky a balíček tam rozbalte. Pak už jen stačí do prohlížeče zadat adresu vaší domény se stránkami, a GRAV sám pozná, zda byl nebo nebyl nainstalován a spustí příslušné instalační kroky.

Abyste tytéž kroky provedli i v rámci nastavení vašeho hostingu, musíte to provést velmi podobně, ale jen trochu odlišnými prostředky. Naprosto klíčovou věcí je vzdálený přístup k vašemu vyhrazenému prostoru na hostingovém serveru. Ten je obvykle zprostředkován pomocí protokolu FTP. Hostingová firma vám zašle přihlašovací údaje tj. uživatelské jméno a heslo. Na vašem počítači si nainstalujte aplikaci, která vám umožní používat protokol FTP tzv. FTP klienta. Může se jednat o samostatnou aplikaci (např. Filezilla, WinSCP nebo třeba Cyberduck), případně správce souborů s podporou FTP (Total Commander, Double Commander, Krusader apod.) a pomocí aplikace se s pomocí přihlašovacích údajů přihlašte k vašemu serveru. Uvidíte strukturu složek.

Dalším krokem je rozbalit stažený instalační balíček do nějaké složky na vašem počítači. Obsah této nově vytvořené složky pak přeneste pomocí FTP klienta do kořenové složky vašeho hostingu. A pak už je to zase stejné – do internetového prohlížeče zadejte adresu vašich stránek (něco jako [www.mojesuperdomena.cz](http://www.mojesuperdomena.cz/)) a GRAV automaticky spustí instalaci.

Prvním krokem instalace je ověření, že vaše běhové prostředí splňuje všechny nezbytné podmínky, abyste zde mohli GRAV provozovat. Pokud instalační proces shledá, že některé parametry nesplňují to, co GRAV očekává, informuje vás o tom.

**Obrázek – parametry instalace**

Abyste mohli pokračovat dále, musíte se s požadavky vypořádat. Pokud máte zakoupenou službu hostingu, kontaktujte jejich podporu a domluvte s nimi nápravu. Jakékoliv chyby, které vám instalátor oznámí totiž opravdu souvisí s běhovým prostředím, které nemáte z pozice klienta možnost ovlivnit. Neexistuje žádná možnost, že byste požadavky ignorovali, GRAV vám v tomto případě nepoběží. Pokud to bude překážkou na straně hostingu, musíte asi přejít jinam.

Uvedený případ je ovšem poměrně dost ojedinělý, v drtivé většině případů se s touto obrazovkou vůbec nesetkáte a GRAV vám zobrazí jinou obrazovku (pokud jste stáhli instalační balíček se Spravcovským doplňkem, což vřele doporučuju) a žádá o vyplnění údajů o správci stránek, jako je uživatelské jméno, kontaktní e-mail či heslo k nově vytvořenému účtu. Mějte na paměti, že bude založen účet tzv. Supersprávce, který na stránkách může vše. Proto volte heslo účtu uvážlivě, naprosto nevhodná jsou hesla typu „123456" nebo „heslo", ale to asi nemusím opakovat. Heslo samozřejmě můžete později změnit.

**Obrázek – obrazovka s údaji o uživateli při prvotní inicializaci**

***

_Poznámka: Pár bezpečnostních tipů je asi jasných. Heslo by mělo být poměrně složité a nemělo by být možné jej se znalostí vaší osoby lehce uhádnout. Velkým plus je, že si můžete zvolit i uživatelské jméno správce. Pokud zadáte cokoliv jiného než „admin", vyřadíte velkou spoustu automatizovaných útoků, které se jménem admin počítají._
***

Pokud vše vyplníte, dostanete se na domovskou stránku vaší web prezentace.

**Obrázek – výchozí vzhled GRAVu po instalaci CORE+Admin balíčku**

Chcete trochu GRAV magie? Jakoukoliv instalaci GRAVu (třeba kamarádovy stránky), ke které se dostanete, můžete replikovat na váš web velmi jednoduše. Jen zkopírujte všechny složky, ve kterých GRAV sídlí a přeneste je na váš web. Není zapotřebí nikde nic nastavovat, funguje to „samo" od první chvíle.

Gratuluji, právě jste využili balíček, který nazýváme Skeleton tj. kompletní systém v nainstalované podobě a odkudkoliv. Na druhou stranu sehnat někoho, kdo používá GRAV a kdo bude ochoten vám předat kopii své webové prezentace, asi nebude také úplně jednoduché. Primárně kvůli tomu, že GRAV není zdaleka tak rozšířen, jak by si zasloužil, ale také kvůli tomu, že když někdo investuje spoustu času do svých stránek se nebude chtít „dělit" a je to logické. Píšu o tom hlavně proto, aby bylo vidět, jak je to i přesto snadné.

## Správa

Jedna věc jsou stránky s nějakým výchozím obsahem, ale druhou, podstatně důležitější věcí, je možnost provádění úprav. Tady se opět projeví jedna ze základních příjemných vlastností redakčních systémů. Pro správu a provádění úprav stránek vůbec nepotřebujete nějaký externí textový editor. Vlastně jen přepnete vaše stránky do speciálního módu pro správu. Slouží k tomu tzv. Správcovský doplněk (Admin plugin), který je vlastně základem toho, že má GRAV tak dobrou reputaci. Abyste se do speciálního módu pro správu dostali, musíte zvolit ten správný odkaz. Správa je dostupná pomocí klíčového slova ADMIN přidaného na konec adresního řádku. Pokud sídlí vaše stránky na adrese [www.mojesuperdomena.cz](http://www.mojesuperdomena.cz/) stačí nakonec přidat řetězec /admin. Odkaz pak vypadá např. [www.mojesuperdomena.cz/admin](http://www.mojesuperdomena.cz/admin).

**Obrázel – Přihlašovací obrazovka do Správcovské části**

Je jasné, že do Správcovské části se nedostanete jen tak, že znáte ten správný odkaz. Potřebujete znát ještě uživatelské jméno hlavního správce (anglicky Super Admin) a také heslo. Teprve až po jejich zadání a kliknutí na tlačítko Přihlásit (anglicky Login) se před vámi objeví rozhraní správcovské části. Uživatelské jméno a heslo definujete právě při tom prvotním kroku inicializace, proto je důležité si jméno a heslo zapamatovat.

***
_Poznámka: Člověk je tvor omylný a tak se může snadno stát, že jste si nezapamatovali uživatelské jméno a heslo. Pokud trpíte ztrátou paměti menší, můžete snadno zjistit jméno právě založeného uživatele a pak už stačí jen zadat heslo. Pomocí FTP přístupu (nebo pokud provozujete GRAV na lokálním serveru s plným přístupem němu) se přesuňte do složky /users a podívejte se, jaký soubor s příponou yaml se tam vyskytuje. Co je před tečkou, je uživatelské jméno. V našem případě tam bude spravce.yaml. Pokud však neznáte heslo, existuje jen jediná možnost – vymazání tohoto souboru. Po příchodu na stránku se znovu objeví obrazovka s možností zadání parametrů účtu hlavního správce. Dejte si však pozor na to, že kdokoliv, kdo na vaše stránky přijde a zavítal by na stránku správcovské části, by mohl ten účet založit také. Proto by mezi vymazánmí souboru a přechodem k vygenerování účtu znovu měla uplynout co nejkratší doba, abyste „záškodníka" eliminovali._
***

**Obrázek – Úvodní obrazovka Správcovské části**

### Obhlídka správcovského rozhraní

Správcovský moudl (také někdy Admin modul) je rozšíření redakčního systému GRAV, které do líbivého grafického rozhraní přináší funkce pro správu stránek bez nutnosti přímé editace souborů uložený v souborovém systému. Je vytvořen tak, aby i naprostý začátečník mohl velmi jednoduše přidávat obsah. Jde tedy o zpostředkování nástroje pro správu obsahu tak, aby se uživatel soustředil na obsah a ne na způsoby, jak jej na stránky dostat.

_Poznámka: Pokud jste pokročilý uživatel a nechcete se správcovským modulem zabývat, stále máte možnost upravovat stránky a konfiguraci ručně a přímo v příslušných souborech._

### Jaké základní funkce modul nabízí?
- Přihlašování pomocí existujícíh uživatelských účtů a zároveň správu těchto účtů
- Aktualizace jádra GRAVu a nainstalovaných doplňků
- Zálohování
- Normální a Expertní mód úprav obsahu (editace skrz editor nebo práce s YAML soubory)
- Přidávání/Úpravy a správa stránek/článků s obsahem
- Správu médií (obrázků a videí např.)
- Práci s grafickými vzhledy stránek (tzv. Témata)
- Základní správu uživatelských přístupů (tzv. ACL)
- Instalaci a správu doplňků