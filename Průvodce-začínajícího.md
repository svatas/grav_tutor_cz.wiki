#Co je Grav?
 
Grav je rychlá, jednoduchá a velmi flexibilní aplikace, určená k tvorbě webových stránek. Můžeme ji charakterizovat jak tzv. redakční systém. I když jsou postupy a principy v ní používané společné i jiným redakčním systémům (jako např. Joomla, Drupal nebo Wordpress), velmi zásadně se liší svou filozofií. Jejím základem je využívání tzv. flat-file souborů (jsou to datové soubory, které jsou používány místo databázového serveru)  a tzv. "nulová instalace," což si lze představit jako to, že příslušný ZIP balíček s Gravem jednoduše rozbalíte do souborového systému a od té chvíle můžete Grav používat. Aplikace je velmi nenáročná na výkon běhového prostředí, protože hlavní "žrout" výkonu - databázový server, je zde nahrazen prostými soubory.

Jméno Grav odkazuje na zkratku z anglického slova "gravity" (česky gravitace). Gravitace je jedním ze základních fyzikálních principů, který způsobuje vzájemnou interakci mezi objekty, stejně jako tato aplikace (interakce mezi textem, obrázky a uživatelským rozhraním ovládaným uživatelem prostřednictvím internetového prohlížeče). Ale abychom byli upřímní - "jméno bylo vybráno na začátku jako tzv. kódové jméno a nikdy jsme vlastně neměli potřebu jej změnit." To jsou slova tvůrců.

# Historie

První veřejná verze Gravu se objevila v [červenci 2014](https://github.com/getgrav/grav/releases/tag/0.8.0). Hlavním důvodem bylo to, že programátor [Andy Miller](https://www.youtube.com/watch?v=qZGc69ssE5g) potřeboval redakční systém, který by splňoval podmínky jeho představy nástroje, který je dostatečně flexibilní a jednoduchý a nebyl tak „všeobjímající" jako systémy velké trojky tj. Joomla!, Drupal nebo Wordpress. A protože žádný takový produkt nenašel, rozhodl se vytvořit Grav a nabídnout jej i ostatním. 

>Důležitá poznámka, pan Andy Miller stál u zrodu redakčního systému Joomla! A je to na GRAVu vidět, protože přebral některé věci z Joomly a používá je po svém.

Podíváte-li se na [domovskou stránku projektu na GitHubu](https://github.com/getgrav/grav/releases) zjistíte, že od doby vzniku vyšlo přes 260 verzí (aktuální číslo v březnu 2023) a vývoj samozřejmě aktivně pokračuje. Co se týká podpory češtiny, v dnešní době je čeština integrována a můžete si uživatelské rozhraní přepnout tak, aby na vás mluvilo česky. 

The name Grav is just a shortened version of the word Gravity. The shared namespace of our platform and a movie starring Sandra Bullock is pure coincidence! More importantly, gravity is also a fundamental physical principle that describes the forces of attraction between objects. Frankly, the name was chosen as a temporary "codename" for the project, and it just stuck.

The underlying architecture of Grav is built using well established and best-in-class technologies. This is to ensure that Grav is simple to use and easy to extend. Some of these key technologies include:

[Twig Templating](https://twig.symfony.com/): for powerful control of the user interface
[Markdown](https://en.wikipedia.org/wiki/Markdown): for easy content creation
[YAML](https://yaml.org/): for simple configuration
[Parsedown](https://parsedown.org/): for fast Markdown and Markdown Extra support
[Doctrine Cache](https://www.doctrine-project.org/projects/doctrine-orm/en/2.6/reference/caching.html): for performance
[Pimple Dependency Injection Container](https://github.com/silexphp/Pimple): for extensibility and maintainability
[Symfony Event Dispatcher](https://symfony.com/doc/current/components/event_dispatcher.html): for plugin event handling
[Symfony Console](https://symfony.com/doc/current/components/console.html): for CLI interface
[Gregwar Image Library](https://github.com/Gregwar/Image): for dynamic image manipulation
Grav's Place in the Universe
There are many powerful open source CMS solutions for building complex websites. Some of the more commonly used ones are [Joomla](https://www.joomla.org/), [WordPress](https://wordpress.org/), and [Drupal](https://www.drupal.org/). The downside of these platforms is that they have a steep learning curve associated with them. This requires a significant amount of your time - and this may be the time that you do not have.

These platforms provide a wealth of features and functionality that you can extend with a wide variety of open source and proprietary plug-ins and themes. These extensions and themes are themselves often feature-packed, requiring more knowledge and time on the part of the developer yet.

In the end, you often find yourself creating a website that requires many plugins and extensions from many different vendors. This can make your design overly complicated and difficult to maintain over the long term.

Grav tackles the problem differently. It focuses primarily on your content and turns your content structure into a navigable site. The underpinnings of Grav are simple, yet via extensive events, you have complete control over every step in the Grav workflow.

This solution allows simple plugins to quickly and easily add powerful functionality. Using Grav also leads to a rapid development environment with an installation process that takes seconds, including a straightforward content creation method with a minimal learning curve. All of this contributes to making Grav friendly to the designer, the developer, and the end user.

To get a basic site up-and-running requires minimal Web development experience. If you dig a little deeper, you will discover that there is very little Grav cannot accomplish.

Grav Logos and Press Information
You can find a summary about Grav, including Grav logos and press information, on our [media page](https://getgrav.org/media).

The simplest way to navigate the documentation is to use the Previous and Next arrows ( | ) at the top of each page. You can see your progress represented by the check marks () in the sidebar.

Found errors? Think you can improve this documentation? Simply click the  Edit link at the top of the page, and then the  icon on Github to make your changes.