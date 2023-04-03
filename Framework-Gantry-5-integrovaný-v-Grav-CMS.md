# Co je to framework?
Dle [Wikipedie](https://cs.wikipedia.org) je _[Framework](https://cs.wikipedia.org/wiki/Framework) (aplikační rámec) softwarová struktura, která slouží jako podpora při programování a vývoji a organizaci jiných softwarových projektů. Může obsahovat podpůrné programy, knihovny API, podporu pro návrhové vzory nebo doporučené postupy při vývoji_.

# Proč používat framework?
Framework je vlastně sesbíraná zkušenost desítek až stovek lidí, kteří vyvíjeli nějakou aplikaci, a výsledkem je odladěné řešení a způsob, jak nové projekty vytvářet. Díky frameworkům také získáte mocný nástroj (nebo postupy), jak daný problém řešit a nemusíte nad tím přemýšlet. Prostě využijete již hotový odladěný celek se standardizovanou sadou modulů či postupů.

# Kde všude se setkáme s frameworky?
Prakticky každý projekt, který slouží k psaní kódu a následnému vytváření aplikací dříve či později s nějakým podobným ulehčením přijde. Obvykle zjednodušuje a zrychluje práci s konkrétními vlastnostmi projektu, ze kterého je odvozen. Přinese sadu kompaktních nástrojů v přehledném tvaru. V mnoha případech dokonce umožňuje využívat daný projekt s vlastnostmi frameworku nezávisle na platformě, na které běží. Například v našem případě frameworku, který si popíšeme, je možno vytvářet šablony vzhledu pro různé redakční systémy, pro které existuje framework Gantry a nezáleží, zda používáte redakční systém [Joomla](https://www.joomla.org), [Wordpress](https://wordpress.org/) nebo [Grav](https://getgrav.org).

# Co je Grav CMS?
[Grav](https://cs.wikipedia.org/wiki/Grav) je [svobodný software](https://cs.wikipedia.org/wiki/Svobodn%C3%BD_software), který označujeme výrazem redakční systém. [Redakční systém](https://cs.wikipedia.org/wiki/Syst%C3%A9m_pro_spr%C3%A1vu_obsahu) (někdy také zvaný [Systém pro správu obsahu](https://cs.wikipedia.org/wiki/Syst%C3%A9m_pro_spr%C3%A1vu_obsahu)) je aplikace, která umožní i začátečníkovi vytvářet vlastní [internetové stránky](https://cs.wikipedia.org/wiki/Webov%C3%A1_str%C3%A1nka) bez nutné znalosti programování či technických pojmů spojených s provozem stránek. Uživatel získá poměrně jednoduchou možnost tvorby vlastního obsahu, která není o moc složitější než psaní textu a vkládání obrázků do článků vytvářených v [rozhraní](https://cs.wikipedia.org/wiki/U%C5%BEivatelsk%C3%A9_rozhran%C3%AD), které je hodně podobné rozhraní klasického [textového editoru](https://cs.wikipedia.org/wiki/Textov%C3%BD_editor) (např. [Microsoft Word](https://cs.wikipedia.org/wiki/Microsoft_Word) nebo [LibreOffice Writer](https://cs.wikipedia.org/wiki/LibreOffice_Writer)).

# Co je Gantry 5?
[Framework Gantry](https://gantry.org/) vytvořila společnost [RocketTheme](https://rockettheme.com/), která vytváří šablony vzhledu pro výše zmíněné redakční systémy - [Joomlu](https://www.joomla.org), [Wordpress](https://wordpress.org/) nebo [Grav](https://getgrav.org). Chtěla mít framework, který by bylo možno využít generálně a není nutno provádět čistě specifický a zdlouhavý vývoj pro konkrétní redakční systém. Velké procento funkčnosti se dá využít univerzálně, liší se jen konfigurací pro příslušný systém. Z pohledu vývojáře je to zjednodušení, z pohledu koncového uživatele jde o to, že všechny vytvořené šablony bude možno upravovat a nastavovat dle stejné logiky. Navíc budou podporovat podobné funkce a vlastnosti. Momentálně (duben 2023) dospěl framework do verze označené číslem 5, konkrétně 5.5.15.
Gantry 5 je docela odladěný doplněk, který ale významným způsobem mění práci koncového uživatele - správce, při nastavování a proměňování vzhledu stránek. Zatímco standardní Grav nabízí k dispozici několik stovek šablon vzhledu, jste poměrně dost limitovaní v tom, jak bez podrobnější znalosti kódování šablon měnit vzhled. Nemluvím o tom, že nahradíte obrázky použité v šabloně za jiné. Ale pokud chcete změnit například barevné podání, musíte si najít příslušný kaskadový styl a v něm v kódu provést změny. Pro začínající a nepokročilé správce je tohle poměrně zásadní znalost a chvíli trvá, než vše zvládnete tak, jak byste potřebovali. A pokud chcete provádět i výraznější změny, jak například jednotlivé bloky na stránce, nabídky či snad nová funkčnost, vždy se musíte ponořit do kódu a pokročilý textový editor typu [Visual Studio Code Editor](https://code.visualstudio.com/), [Pulsar](https://github.com/pulsar-edit/pulsar) nebo [Notepad++](https://notepad-plus-plus.org/) se stane vaším souputníkem.
V RocketTheme se rozhodli na to jít jinak. Chtěli uživatelům dát do ruky mocný nástroj, který by nebyl tak "programátorský" a umožnil udělat maximum úprav pomocí uživatelského rozhraní bez nutnosti vidět nějakou řádku kódu. A můžeme říci, že 98% procent standardních operací se šablonou vzhledu opravdu provedete ve správcovském rozhraní Gravu bez nutnosti využití zmíněných pokročilých textových editorů.

# Kdo Gantry 5 používá?
Zásadní věc hned na úvod - již existující šablonu, kterou si stáhnete do Gravu pomocí integrovaného instalátoru do správcovské části, nelze nějak jednoduše převést na Gantry framework. Šablona musí být od základu vytvořena v Gantry 5. To se asi nejvíce odráží v tom, [kolik šablon vzhledu](https://www.n8solutions.host/gantry-templates) je k dispozici. 
Na výběr máte:
- stránku projektu [Gantry](https://gantry.org/downloads). K dispozici jsou celkem [2 šablony](https://gantry.org/downloads#grav) a to Helium a Hydrogen. Obě jsou zdarma.
- stránka [RocketTheme](https://rockettheme.com/grav/themes). K dispozici je několik desítek šablon, jsou však placené tj. k jejich použití musíte získat licenci, dostupnou až po zaplacení. Buď jednorázový poplatek v ceně desítek EUR nebo formou ročního předplatného, kdy si můžete stáhnout libovolnou šablonu a nasadit ji na vaše stránky.

# Obecné vlastnosti frameworku Gantry 5
Věcí, kterou vás framework zaujme, je neskutečné množství nastavení a přizpůsobení vzhledu vašim potřebám a to vše bez nutnosti aktivně znát umístění všech potřebných konfiguračních souborů a parametrů v nich. Ke všemu existuje přehledné uživatelské rozhraní. Pokud se naučíte využívat výhod frameworku, jakákoliv další šablona na něm vystavěná se vám bude snadno přizpůsobovat - zásady jsou stejné.
Další překvapivou vlastností jsou možnosti rozšíření funkčnosti. Jistě Grav podporuje doplňky s novými funkcemi jako jsou například komentáře pod články, kalendáře nebo integrování tabulky kurzů z České národní banky. Ale rozšíření pro Gantry 5 přinášejí nové funkce jako modul (či blok) integrované galerie obrázků, lišta s proklikem na sociální sítě nebo třeba integrovaná mapa z OpenStreetMap projektu. V termonologii frameworku Grav se takovým doplňkům říká Particle. Pokud jsou nevisuální (integrace dodatečných knihoven apod.) říká se jim Atom.
Hodně se zde využívá metody Drag&Drop, kdy myší přetahujete jednotlivé bloky na stránce a původní šablonu tak můžete změnit k nepoznání a to pouhým použitím myši, bez nutnosti změn v kódu šablony vzhledu. Proto se můžete velmi snadno odpíchnout od šablony Helium nabízené zdarma a dobrat se kýženého výsledku poměrně rychle a snadno.  
Navíc jsou k dispozici [knihovny doplňků](https://www.n8solutions.host/gantry-particles) zdarma. 
- Už základní sada v rámci šablony [Helium](https://gantry.org/downloads#grav) je poměrně obsáhlá. 
- K dalším se dostanete v rámci placených šablon [RocketTheme](https://rockettheme.com/forum/attachment/151952/particles_list.pdf)
- dají se zdarma stáhnout ze stránky
  - [InspireTheme](https://www.inspiretheme.com/blog/freebies/28-gantry-5-particles-freebies) 
  - [JoomLead](https://joomlead.com/gantry-5-particles/)
  - [Gantry5Particles](https://gantry5particles.com/) 

Navíc kolekce mají i další, některé jsou rovněž placené.

V zásadě platí, že šablony vzhledu mění vzhled, ale pomocí doplňků zvaných Particle/Atom můžete funkčnost a vzhled značně přizpůsobit a přetvořit.

# Jak framework nainstalovat?
Framework Gantry není součástí standardní instalace Gravu (ani v balíčku Core, ani v Core + Admin), musí se doinstalovat zvlášť. To můžete provést dvěma způsoby :
- Stažením tzv. Skeletonu se šablonou podporující Gantry 5, to je preferovaný způsob, pokud začínáte úplně od začátku tzv. na zelené louce. Instalaci pak můžete provést tak, že :
  - Stáhněte si Skeleton balíček s šablonou na Gantry 5 (např. balíček grav-skeleton-helium-site-x.x-x.zip ze stránky https://github.com/gantry/gantry5/releases/)
  - Rozbalte si jej někde do složky na vašem počítači
  - Přeneste veškerý obsah na váš webhosting pomocí FTP protokolu/do složky běhového prostředí na vašem počítači
  - Spusťte internetový prohlížeč a přejděte na adresu vašeho webhostingu (např. [www.mojesuperstranka.cz](http://www.mojesuperstranka.cz/)) nebo pokud běží z lokálního počítače, tak např. na adresu http://localhost/
  - Vyplňte údaje pro založení účtu Supersprávce
  - Přejděte do správcovské části vašich stránek (např. [www.mojesuperstránka.cz/admin](http://www.xn--mojesuperstrnka-yjb.cz/admin))
- Instalací doplňku Gantry 5 s využitím správce doplňků ve správcovské části stránek a následně instalací šablony s podporou Gantry 5, pokud již nějaké stránky máte a chcete existující obsah "transformovat" do Gantry 5 šablony.
_Bavíme se pouze o obsahu, nikoliv o převodu z ne-Gantry5 šablony na Gantry5 šablonu. Takhle jednoduše to nejde, respektive nejde to vůbec._

  - Spusťte internetový prohlížeč a přejděte na adresu vašeho webhostingu (např. [www.mojesuperstranka.cz](http://www.mojesuperstranka.cz/)/admin) nebo pokud běží z lokálního počítače, tak např. na adresu http://localhost//admin
  - Přihlašte se jako Supersprávce
  - Z nabídky zvolte Plugins (Doplňky) - Add (Přidat)
  - Do řádku Filter (Filtr) zadejte Gantry
  - Klikněte na tlačítko Install
  - Potvrďte tlačítkem Continue (Pokračovat) a počkejte do konce instalace
  - V nabídce klikněte na volbu Themes (Šablony)
  - Klikněte na tlačítko Add (Přidat)
  - Do řádku Filter (Filtr) zadejte Helium
  - Klikněte na tlačítko Install (Nainstalovat)
  - Potvrďte tlačítkem Continue (Pokračovat) a počkejte do konce instalace
  - Aktivujte šablonu kliknutím na tlačítko Activate Helium (Povolit Helium)
