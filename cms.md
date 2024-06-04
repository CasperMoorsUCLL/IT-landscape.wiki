1. Inleiding tot jouw gekozen CMS:

    a. Korte uitleg over welk CMS je gekozen hebt, en waarom.

       WordPress is een open-source content management systeem (CMS) dat oorspronkelijk werd ontwikkeld voor het creëren van blogs, maar is inmiddels 
       uitgegroeid tot een volwaardig platform voor allerlei soorten websites, van persoonlijke blogs tot uitgebreide zakelijke websites en webshops. Het 
       systeem werd voor het eerst gelanceerd in 2003 door Matt Mullenweg en Mike Little en is sindsdien uitgegroeid tot een van de meest populaire CMS- 
       platforms ter wereld.

    b. Belangrijkste concepten van jouw CMS, zoals editors, achterliggende programmeertaal, populaire websites die het CMS gebruiken.

       - Gebruiksvriendelijkheid: WordPress biedt een intuïtieve gebruikersinterface die zelfs voor beginners gemakkelijk te begrijpen en te gebruiken 
         is. Hierdoor kunnen gebruikers zonder veel technische kennis toch professionele websites bouwen en beheren.

       - Flexibiliteit: Met duizenden thema's en plug-ins beschikbaar, biedt WordPress een enorme flexibiliteit en aanpasbaarheid. Dit maakt het mogelijk 
         om vrijwel elk type website te creëren, van blogs en portfolio's tot e-commerce sites en nieuwsplatforms.

       - Community en Ondersteuning: WordPress heeft een grote, actieve gemeenschap van gebruikers en ontwikkelaars. Dit betekent dat er tal van 
         resources, documentatie, forums en tutorials beschikbaar zijn voor hulp en ondersteuning.

2. Opstart-instructies:

    a. Stapsgewijze instructies voor het opstarten van jouw gekozen CMS via Docker.

       - de eerste stap is het commando "docker run --name my-mysql -e MYSQL_ROOT_PASSWORD=kundra@123 -d mysql", waarbij je het gedeelte 'my-mysql' kan 
         veranderen naar de naam naar uw keuze en achter het = je wachtwoord. Dit maakt een container aan.

       - De tweede stap is het commando "docker run --name my-wordpress --link my-mysql:mysql -p 8080:80 -d wordpress", waarbij je de 'my-mysql' weer 
         verandert naar je eigen naam.

       - De derde stap is het volgende commando: "docker exec -it my-mysql mysql -u root -p", waarbij je weer de 'my-mysql' weer verandert naar je eigen 
         naam.

       - De laatste stap is het commanddo "create database wordpress;", om een database aan te maken genaamd wordpress.

    b. Verwijzing naar bronnen waar je hulp kan vinden als ze problemen ondervinden bij het opstartproces.
       
       - een aantal bronnen die je kan raadplegen zijn: 
           - Docker Docs(https://docs.docker.com)
           - Stack overflow(https://stackoverflow.com)


3. Jouw cv pagina:

    a. Beschrijf welke stappen je ondernomen hebt om jouw cv pagina te maken.

       - eerst via docker desktop de nodige containers opgestart.
       - daarna link bovenaan op edit page gedrukt om zo het edit programma op te starten.
       - de volgende stap is om een foto en mijn naam toe te voegen
       - vervolgens heb ik mijn profiel, vaardigheden, ervaring en talen toegevoegd.

    b. Voeg screenshots toe waarbij je de stappen aantoont.

- hier moet je de containers openen en op de port klikken om naar de pagina te gaan.
![docker desktop opstarten](https://github.com/CasperMoorsUCLL/IT-landscape/assets/113981445/5cb105a7-d742-4c65-935a-87334fe0fff6)

- hier klik je op edit page

![open de edit pagina](https://github.com/CasperMoorsUCLL/IT-landscape/assets/113981445/c6890cc0-a74e-4a4d-8296-8f930432192d)

- hier voeg ik mijn naam toe en kan je zien hoe de foto aangepast zou kunnen worden.
![naam toevoegen](https://github.com/CasperMoorsUCLL/IT-landscape/assets/113981445/8084d277-94cf-42f8-826e-251d63fe6574)
![foto aanpassen ](https://github.com/CasperMoorsUCLL/IT-landscape/assets/113981445/2c66128e-101a-4103-ac5a-f0222900f308)

- hier gebruik ik de quote om mijn tekst in te schrijven omdat ik dit een mooie lay-out vond.
![quote toevoegen](https://github.com/CasperMoorsUCLL/IT-landscape/assets/113981445/5238c542-d46f-43de-8bb4-c126d8f24d54)

    c. Voeg ook een screenshot toe met het eindresultaat.

![Schermopname_4-6-2024_141120_](https://github.com/CasperMoorsUCLL/IT-landscape/assets/113981445/5424748b-7986-418a-8270-96011a1552a5)

