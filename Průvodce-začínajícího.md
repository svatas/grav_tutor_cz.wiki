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

# Vstupní požadavky

Pro spuštění Gravu musíte zcela logicky zajistit nějaké podmínky. Grav totiž můžete spustit na svém vlastním počítači ale také na drtivé většině tzv. webhostingových řešeních. 

> Webhosting je služba, kterou nabízejí firmy pro ty uživatele, kteří chtějí provozovat internetové stránky, ale nechtějí si kvůli tomu pořizovat svůj vlastní server, na kterém by stránky běžely. Služba tak nabízí výpočetní výkon počítače, běhové prostředí a prostor pro uložení dat. Cena se odvíjí od velikosti, místa a typu běhového prostředí, které potřebujete. Z tohoto pohledu je GRAV poměrně nenáročný a jakýkoliv základní tarif hostingu bude pro jeho provoz dostatečný. Na českém trhu působí několik hostingových firem nebo můžete využít i ty zahraniční...

Pro provozování redakčního systému GRAV potřebujete běhové prostředí, které nabízí webový server a interpret jazyka PHP. Tohle je obvykle dostupné v rámci [webhostingových služeb](https://cs.wikipedia.org/wiki/Webhosting), které pořídíte v řádu stovek korun ročně. Můžete samozřejmě provozovat GRAV i na svém vlastním serveru nebo i na lokálním počítači (WAMP/[LAMP](https://cs.wikipedia.org/wiki/LAMP)/MAMP), ale to je záležitost pokročilých uživatelů. Pokud jím jste, víte určitě co a jak. Žádné další požadavky neexistují.

Vezměte si pero, papír a poznamenejte si nutné požadavky, pokud se budete někoho ptát, zda vám může tyto podmínky zajistit:

- Web Server (Apache, Nginx, LiteSpeed, Lightly, IIS aj.)

- PHP 7.3.6 nebo vyšší

Tádydádydá! To je skutečně všechno!

Jak již bylo zmíněno, Grav je postaven na obyčejných textových souborech, se kterými se pracuje jako s databází a proto už žádnou jinou nepotřebujete. Taky by bylo dobré, pokud byste měli k dispozici vyrovnávací paměť v rámci PHP a to buď APCu, Memcached nebo Redis. Ale asi s tím nelamte hlavu, v rámci vašeho webhostingu je jistě máte k dispozici.

>Grav je tak dobře odladěný, že ve výsledku nepotřebujete ani žádný web server a vystačíte si s tím zabudovaným v rámci interpreteru PHP 7.3.6 a novějším. Testování s ním určitě přežijete a uvidíte, jak se s Gravem pracuje. Pokud ale potřebujete pokročilejší vývojové nástroje nebo již rovnou stavíte finální stránky, nedoporučuje se jej využívat. Popis toho (v angličtině), jak nainstalovat Grav s využitím vestavěného web serveru v PHO najdete v [instalační příručce](https://learn.getgrav.org/17/basics/installation#running-grav-with-the-built-in-php-webserver-using-routerphp).

A i když tedy technicky žádný web server nepotřebujete, je určitě lepší nějaký mít i když se jedná jen o lokální počítač. Vytvoření běhového prostředí je přitom vcelku jednoduché a je dostupné na mnoha platformách:

*Mac*
- MacOS již v základní instalaci obsahuje Apache Web server a PHP, takže máte hotovo!
- [MAMP/MAMP Pro](https://www.mamp.info/en/mac/) přináší Apache, MySQL a také PHP. Je to dobrá volba, protože můžete mít kontrolu nad verzemi PHP, které běží, v nastavování virtuálních hostitelů a dalších věcí jako je např. používání DNS apod.
- [AMPPS](https://www.ampps.com/downloads) je software od Softaculous nabízející Apache, PHP, Perl, Python atd. Obsahuje tak všechno (a samozřejmě i více) co budete potřebovat pro tvorbu stránek v Gravu.
- [Brew Apache/PHP](https://getgrav.org/blog/macos-mojave-apache-multiple-php-versions) je alternativní balíček, který přináší plně konfigurovatelnou instalaci běhového prostředí s různými verzemi PHP.

*Windows*
[Laragon](https://laragon.org/) portable, isolated, fast & powerful universal development environment for PHP, Node.js, and more. It is fast, lightweight, easy-to-use and easy-to-extend.
[XAMPP](https://www.apachefriends.org/index.html) provides Apache, PHP, and MySQL in one simple package.
[EasyPHP](https://www.easyphp.org/) provides a personal Web hosting package as well as a more powerful developer version.
[MAMP for Windows](https://www.mamp.info/en/windows/) is a long-time Mac favorite, but now available for Windows.
[IIS with PHP](https://php.iis.net/) is a fast way to run PHP on Windows.
[AMPPS](https://www.ampps.com/downloads) is a software stack from Softaculous enabling Apache, PHP, Perl, Python,.. This includes everything you need (and more) for GRAV development.
[Linux Subsystem](https://medium.freecodecamp.org/setup-a-php-development-environment-on-windows-subsystem-for-linux-wsl-9193ff28ae83) is a great way to Run a linux-like environment on Windows
Linux
Many distributions of Linux already come with Apache and PHP built-in. If they're not, the distribution usually provides a package manager through which you can install them without much hassle. More advanced configurations should be investigated with the help of a good search engine.
Apache Requirements
Even though most distributions of Apache come with everything needed, for the sake of completeness, here is a list of required Apache modules:

mod_rewrite
mod_ssl (if you wish to run Grav under SSL)
mod_mpm_itk_module (if you wish to run Grav under its own user account)
You should also ensure you have AllowOverride All set in the <Directory> and/or <VirtualHost> blocks so that the .htaccess file processes correctly, and rewrite rules take effect.

IIS Requirements
Although IIS is considered a web server ready to run 'out-of-the-box', some changes need to be made.

To get Grav running on an IIS server, you need to install URL Rewrite. This can be accomplished using Microsoft Web Platform Installer from within IIS. You can also install URL Rewrite by going to [iis.net](https://www.iis.net/downloads/microsoft/url-rewrite).

PHP Requirements
Most hosting providers and even local LAMP setups have PHP pre-configured with everything you need for Grav to run 'out-of-the-box'. However, some Windows setups, and even Linux distributions local or on VPS (I'm looking at you Debian!) - ship with a very minimal PHP compile. Therefore, you may need to install or enable these PHP modules:

curl (client for URL handling used by GPM)
ctype (used by symfony/yaml/Inline)
dom (used by grav/admin newsfeed)
gd (a graphics library used to manipulate images)
json (used by Symfony/Composer/GPM)
mbstring (multibyte string support)
openssl (secure sockets library used by GPM)
session (used by toolbox)
simplexml (used by grav/admin newsfeed)
xml (XML support)
zip extension support (used by GPM)
For enabling openssl and (un)zip support you will need to find in the php.ini file of your Linux distribution for lines like:

;extension=openssl.so
;extension=zip.so
and remove the leading semicolon.

Optional Modules
apcu for increased cache performance
opcache for increased PHP performance
yaml PECL Yaml provides native yaml processing and can dramatically increase performance
xdebug useful for debugging in a development environment
Permissions
For Grav to function correctly, your web server needs to have the appropriate file permissions to write logs, caches, etc. When using either the [CLI](https://learn.getgrav.org/17/advanced/grav-cli) (Command Line Interface) or [GPM](https://learn.getgrav.org/17/advanced/grav-gpm) (Grav Package Manager), the user running PHP from the command line also needs to have the appropriate permissions to modify files.

By default, Grav will install with 644 and 755 permissions for files and folders, respectively. Most hosting providers have configurations that ensure that a web server running PHP will allow you to create and modify files within your user account. This means that Grav runs out-of-the-box on the vast majority of hosting providers.

However, if you are running on a dedicated server or even your local environment, you may need to adjust permissions to ensure your user and your web server can modify files as needed. There are a couple of approaches you can take.

In a local development environment, you can usually configure your web server to run under your user profile. This way the web server will always allow you to create and modify files.

Change the group permissions on all files and folders so that the web server's group has write access to files and folders while keeping the standard permissions. This requires a few commands to make this work.

First, find out which user Apache runs with by running the following command:

ps aux | grep -v root | grep apache | cut -d\  -f1 | sort | uniq
Now, find out which group this user belongs to by running this command (note: adjust USERNAME with the apache username you found in the previous command)

groups USERNAME
(note: adjust GROUP to be the group your apache runs under, found in the previous command. [www-data, apache, nobody, etc.]):

chgrp -R GROUP .
find . -type f | xargs chmod 664
find ./bin -type f | xargs chmod 775
find . -type d | xargs chmod 775
find . -type d | xargs chmod +s
umask 0002
If you need to invoke superuser permissions, you would run find … | sudo xargs chmod … instead.

Recommended Tools
PhpStorm
Grav is developed using [PhpStorm](https://www.jetbrains.com/phpstorm/), which makes it the best IDE for Grav. However, it does not come for free.

PhpStorm is best suited for PHP developers, including people who write complicated Grav plugins. It offers automated code compilation for Grav (you just need to add Grav and any plugin you use into includes), and many other tools to aid with the code development. It has also good support for formatting twig, yaml, html, js, scss and tailwind.

Text Editors
Although you can get away with Notepad, Textedit, Vi, or whatever default text editor comes with your platform, we recommend using a good text editor with syntax highlighting to make things easier. Here are some recommended options:

[Visual Studio Code](https://code.visualstudio.com/) - Similar to [Atom](https://atom.io/), it's built using Electron, Node, as well as HTML/CSS. It's quite lightweight and has many plugins available, including very good support for PHP and JavaScript. This is the current recommended editor for developing for Grav.
Atom - MacOS/Windows/Linux - A new editor developed by Github. It's free and open source. It is similar to Sublime, but does not have the sheer depth of plugins available yet.
[SublimeText](https://www.sublimetext.com/) - MacOS/Windows/Linux - A commercial developer's editor, but well worth the price. Very powerful especially combined with plugins such as [Markdown Extended](https://sublime.wbond.net/packages/Markdown%20Extended), [Pretty YAML](https://sublime.wbond.net/packages/Pretty%20YAML), and [PHP-Twig](https://sublime.wbond.net/packages/PHP-Twig).
[Notepad++](https://notepad-plus-plus.org/) - Windows - A free and very popular developer's editor for Windows.
[Bluefish](https://bluefish.openoffice.nl/index.html) - MacOS/Windows/Linux - A free, open source text editor geared towards programmers and web developers.
[Kate](https://kate-editor.org/about-kate/) - MacOS/Windows/Linux - A light yet powerfull and versatile opensource text editor and programming tool, supporting highlighting for over 300 languages (including Markdown).
Markdown Editors
Another option if you primarily work with just creating content, is to use a dedicated Markdown Editor. These often are very content-centric and usually provide a live-preview of your content rendered as HTML. There are literally hundreds of these, but some good options include:

[MacDown](https://macdown.uranusjr.com/) - MacOS - Free, a simple, lightweight open source Markdown editor.
[LightPaper](https://getlightpaper.com/) - MacOS - $17.99, clean, powerful. Our markdown editor of choice on the Mac. Get 25% OFF with Discount Code: GET_GRAV_25
[MarkDrop](https://culturezoo.com/markdrop/) - MacOS - $5, but super clean and Droplr support built-in.
[MarkdownPad](https://markdownpad.com/) - Windows - Free and Pro versions. Even has YAML front-matter support. An excellent solution for Windows users.
[Mark Text](https://github.com/marktext/marktext) - Free, open source Markdown editor for Windows / Linux / MacOS.
FTP Clients
Although there are many ways to deploy Grav, fundamentally you only need to copy your local site to your hosting provider. The most basic way to do this is with an [FTP Client](https://en.wikipedia.org/wiki/File_Transfer_Protocol). There are many available, but some recommended ones include:

[Transmit](https://panic.com/transmit/) - MacOS - The de facto FTP/SFTP client on MacOS. Easy to use, fast, folder-syncing and pretty much anything else you could ask for.
[FileZilla](https://filezilla-project.org/) - MacOS/Windows/Linux - Probably the best option for Windows and Linux users. Free and very powerful (but very ugly on the Mac!).
[Cyberduck](https://cyberduck.io/) - MacOS/Windows - A decent free option for both MacOS and Windows users. Not as full-featured as the others.
[ForkLift](https://www.binarynights.com/forklift/) - MacOS - A solid alternative to Transmit, and slightly cheaper to boot.
Git
If you run the [Git](https://git-scm.com/) distributed version control system on your development and server environments, you can set up a simple workflow via a hosted Git service like [Github](https://github.com/) or [GitLab](https://about.gitlab.com/). This is slightly more work to set up, but provides a cleaner, more robust workflow that takes care of backups for you. Try this only if you are comfortable with Git and its client tools.

We provide more details about using Git in your workflow later under [Deploying with Git](https://learn.getgrav.org/17/webservers-hosting/deploying-with-git) section in the [Web Servers & Hosting chapter](https://learn.getgrav.org/17/webservers-hosting).

Found errors? Think you can improve this documentation? Simply click the  Edit link at the top of the page, and then the  icon on Github to make your changes.