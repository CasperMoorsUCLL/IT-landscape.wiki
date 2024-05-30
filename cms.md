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



3. Jouw cv pagina:

    a. Beschrijf welke stappen je ondernomen hebt om jouw cv pagina te maken.

    b. Voeg screenshots toe waarbij je de stappen aantoont.

    c. Voeg ook een screenshot toe met het eindresultaat.
