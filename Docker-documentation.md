# 1. Inleiding tot Docker:
  - Docker helpt ontwikkelaars hun ideeën tot leven te brengen door de complexiteit van 
    app-ontwikkeling te overwinnen. Actief gebruikt door miljoenen ontwikkelaars over de 
    hele wereld.

  - Docker is een open platform voor het ontwikkelen, verzenden en uitvoeren van applicaties. Met Docker kunt u uw applicaties zo van uw infrastructuur 
    scheiden u kunt snel software leveren. Met Docker kunt u uw infrastructuur beheren op dezelfde manier beheert u uw applicaties. Door te profiteren 
    van Docker's methodologieën voor het verzenden, testen en implementeren van code, dat kan de vertraging tussen het schrijven van code en het 
    uitvoeren ervan aanzienlijk verminderen.

# 2. Installatie-instructies:
Ga naar de website "https://docs.docker.com/desktop/".
![install docker](https://github.com/CasperMoorsUCLL/IT-landscape/assets/113981445/2a6daa62-2332-4dfb-a801-f363b7e4c195)
  * docker voor windows:
      - Druk op windows op de foto hierboven. Download de installer door de download knop op de docker website.
![docker window](https://github.com/CasperMoorsUCLL/IT-landscape/assets/113981445/f7d32ccf-8762-4547-8554-5ab9bbf5e634)
      - Double-click Docker Desktop Installer.exe om de installer te runnen. By default, Docker Desktop is geïnstalleerd op C:\Program 
        Files\Docker\Docker.
      - Wanneer gevraagd, zorg ervoor dat de Use WSL 2 is geselecteerd, en niet de Hyper-V optie op de Configuratie pagina is geselecteerd of niet, 
        afhankelijk van uw keuze van backend. Als uw systeem slechts een van de twee opties ondersteunt, kunt u niet selecteren welke backend u wilt 
        gebruiken.
      - Volg de instructies op de installatiewizard om het installatieprogramma te autoriseren en ga verder met de installatie.
      - Selecteer wanneer de installatie succesvol is Dichtbij om het installatieproces te voltooien.

  * docker voor macOS:
      - Druk op Mac op de bovenste foto.
![docker mac](https://github.com/CasperMoorsUCLL/IT-landscape/assets/113981445/6458fde3-f358-45bd-bd42-83f2a4fbe225)
      - Download het installatieprogramma met de downloadknoppen bovenaan de pagina of vanaf de release notes(https://docs.docker.com/desktop/release- 
        notes/).
      - Dubbelklikken Docker.dmg om het installatieprogramma te openen en sleep vervolgens het Docker-pictogram naar de Toepassingen map. Standaard is 
        Docker Desktop geïnstalleerd op /Applications/Docker.app.
      - Dubbelklikken Docker.app in de Toepassingen map om Docker te starten.
      - Het Docker-menu geeft de Docker Subscription Service Agreement weer.
      - Selecteer Accepteren doorgaan.
      - Selecteer in het installatievenster:
            * Gebruik aanbevolen instellingen (wachtwoord vereist). Laten we hiermee Docker Desktop automatisch de nodige configuratie-instellingen 
              instellen.
            * Gebruik geavanceerde instellingen. U kunt vervolgens de locatie van de Docker CLI-tools instellen in het systeem of de gebruikersdirectory, 
              de standaard Docker-socket inschakelen en bevoorrechte poorttoewijzing inschakelen. Zie Instellingen
              (https://docs.docker.com/desktop/settings/mac/#advanced), voor meer informatie en hoe u de locatie van de Docker CLI-tools instelt.
      - Selecteer Afwerking. Als u een van de bovenstaande configuraties heeft toegepast waarvoor een wachtwoord in stap 6 vereist is, voer dan uw 
        wachtwoord in om uw keuze te bevestigen.


  * docker voor Linux(Ubuntu):
      - Druk op Linux op de bovenste foto.
      - update eerst het pakketsysteem met het commando: sudo apt-get update
      - daarna het commando: sudo apt-get install ./docker-desktop-<version>-<arch>.deb
      - Het post-install script: - Stelt de mogelijkheid in op het Docker Desktop-binaire bestand om bevoorrechte poorten in kaart te brengen en 
                                   resourcegrenzen in te stellen.
                                 - Voegt een DNS-naam voor Kubernetes toe aan /etc/hosts.
                                 - Creëert een symlink van /usr/local/bin/com.docker.cli naar /usr/bin/docker. Dit komt omdat de klassieke Docker CLI is 
                                   geïnstalleerd op /usr/bin/docker. Het Docker Desktop-installatieprogramma installeert ook een Docker CLI-binair 
                                   bestand dat cloudintegratiemogelijkheden bevat en in wezen een wrapper is voor de Compose CLI, 
                                   op/usr/local/bin/com.docker.cli. De symlink zorgt ervoor dat de wrapper toegang heeft tot de klassieke Docker CLI.
      - start docker desktop met het commando: systemctl --user start docker-desktop

  - Verwijzing naar bronnen waar je hulp kan vinden als ze problemen ondervinden bij het installatieproces.
    - https://docs.docker.com/desktop/install/ubuntu/
    - https://docs.docker.com/desktop/install/windows-install/
    - https://docs.docker.com/desktop/install/mac-install/

# 3. Basiscommando's:
  - Overzicht van enkele basiscommando's voor Docker met een korte uitleg, zoals: 
     - docker run: docker run <image_name>, Hiermee kun je een container uitvoeren op basis van een Docker-image. 
     - docker build: docker build -t <image_name>, Bouwt een Docker-image vanuit een Dockerfile in de huidige directory. 
     - docker ps: docker ps, Toont actieve Docker-containers met hun status, ID en poortinformatie.
     - docker images: docker images, Geeft een lijst weer van alle gedownloade of gemaakte Docker-images op je systeem.

     - hier is een voorbeeld hoe dit eruit kan zien:
![docker commands voorbeelden](https://github.com/CasperMoorsUCLL/IT-landscape/assets/113981445/ca188f0d-64af-48d3-ad72-218eec421d77)

 

# 4. Dockerfile:
  - Uitleg over wat een Dockerfile is en hoe het wordt gebruikt om Docker-images aan te maken.
  - Een Dockerfile is een tekstbestand waarin de configuratie wordt gespecificeerd die nodig is om een Docker-image te maken. Het bevat instructies voor 
    het bouwen van een Docker-image, zoals welk basismiddel te gebruiken, welke softwarepakketten moeten worden geïnstalleerd, welke bestanden moeten 
    worden gekopieerd en welke commando's moeten worden uitgevoerd bij het maken van de image.

    Hier is een beknopt overzicht van hoe een Dockerfile wordt gebruikt om Docker-images aan te maken:

    * Bepaal een basisimage: De eerste regel in een Dockerfile specificeert het basisimage waarop je wilt voortbouwen. Dit kan een officieel Docker-image 
      zijn van een besturingssysteem zoals Ubuntu, Debian, CentOS, of een ander image dat je wilt gebruiken als basis voor je eigen applicatie.
    * Voeg benodigde dependencies toe: Je kunt vervolgens instructies toevoegen om alle benodigde dependencies en softwarepakketten te installeren die je 
      applicatie nodig heeft om te draaien. Dit kan worden gedaan met behulp van pakketbeheerders zoals apt voor Debian/Ubuntu of yum voor CentOS.
    * Kopieer bestanden naar de image: Je kunt bestanden en mappen van je lokale systeem naar de image kopiëren met behulp van de COPY instructie. 
      Hiermee kun je bijvoorbeeld de broncode van je applicatie naar de image kopiëren.
    * Stel werkdirectory in: De WORKDIR instructie stelt de werkdirectory in voor alle volgende instructies in de Dockerfile. Dit helpt bij het 
      organiseren van de bestanden en het uitvoeren van commando's vanuit de juiste context.
    * Voer commando's uit: Met behulp van de RUN instructie kun je commando's uitvoeren binnen de Docker-container tijdens het bouwproces. Dit kan worden 
      gebruikt voor zaken als het compileren van code, het installeren van afhankelijkheden, of het uitvoeren van configuratieopdrachten.
    * Definieer uitvoerbaarheid: Als je een opdracht wilt specificeren die moet worden uitgevoerd wanneer een container wordt gestart op basis van het 
      gegenereerde image, gebruik je de CMD of ENTRYPOINT instructie. Dit geeft aan welk proces de container moet uitvoeren wanneer deze wordt gestart.
    * Bouw de Docker-image: Nadat je de Dockerfile hebt gemaakt, navigeer je naar de directory waarin de Dockerfile zich bevindt en voer je het docker 
      build commando uit, gevolgd door een tag om de image een naam te geven. 
  - Voorbeeld Dockerfile met eenvoudige instructies, zoals het bouwen van een image met een eenvoudige webserver.
    - (#)Gebruik een lichtgewicht basisimage
      FROM alpine:latest

      (#) Installeer de Apache HTTP-server
      RUN apk --update add apache2

      (#) Kopieer een index.html bestand naar de juiste locatie voor de webserver
      COPY index.html /var/www/localhost/htdocs/

      (#) Stel de uitvoerbare opdracht in om de Apache-server te starten
      CMD ["httpd", "-D", "FOREGROUND"]

    - Dit Dockerfile-voorbeeld doet het volgende:
      Het begint met het gebruik van het lichtgewicht Alpine Linux-basisimage.
      Het installeert Apache HTTP-server binnen de Docker-container met behulp van de apk pakketbeheerder.
      Het kopieert een index.html bestand van de host naar de container. Dit bestand wordt vervolgens in de standaardmap van de Apache-webserver 
      geplaatst.
      Tot slot stelt het de uitvoerbare opdracht in om de Apache-server te starten met het commando httpd -D FOREGROUND.

# 5. Docker Compose:
  - Introductie tot Docker Compose en hoe het wordt gebruikt om meerdere Docker-containers te beheren.
  - Docker Compose is een tool die wordt gebruikt om het beheer van meerdere Docker-containers te vergemakkelijken. Het stelt ontwikkelaars in staat om 
    een applicatie te definiëren en te draaien, bestaande uit meerdere services, elk draaiend in een afzonderlijke Docker-container. Dit maakt het 
    mogelijk om complexe applicaties gemakkelijk te ontwikkelen, testen en implementeren in verschillende omgevingen.

    Hier is een inleiding tot Docker Compose en hoe het wordt gebruikt:

  - Definitie van services: In een Docker Compose-bestand, meestal genaamd docker-compose.yml, worden de services gedefinieerd die de applicatie vormen. 
    Elke service wordt beschreven met parameters zoals het gebruikte Docker-image, de poorten die moeten worden blootgesteld, eventuele volumes die      
    moeten worden gekoppeld, omgevingsvariabelen, netwerkconfiguraties, enzovoort.
  - Beschrijving van de applicatiestructuur: Docker Compose maakt het mogelijk om de relaties tussen verschillende services te definiëren. Bijvoorbeeld, 
    als een service afhankelijk is van een database, kan die afhankelijkheid worden gespecificeerd, zodat Docker Compose weet in welke volgorde de 
    containers moeten worden gestart.
  - Gemakkelijke configuratie en implementatie: Docker Compose maakt het gemakkelijk om een gehele applicatie met meerdere services op te zetten met een 
    enkele opdracht. Door simpelweg docker-compose up uit te voeren in de map waar het docker-compose.yml-bestand zich bevindt, worden alle services 
    gestart volgens de specificaties in dat bestand.
  - Beheer van omgevingen: Docker Compose maakt het mogelijk om verschillende omgevingen te definiëren, zoals ontwikkeling, testen en productie. Met 
    behulp van omgevingsvariabelen in het Compose-bestand kunnen configuratieparameters worden aangepast voor elke omgeving, waardoor een consistente 
    aanpak voor het draaien van de applicatie wordt geboden in verschillende scenario's.
  - Schaalbaarheid en replicatie: Docker Compose biedt ook ondersteuning voor het schalen van services. Als een bepaalde service meerdere instanties 
    nodig heeft, kan dit eenvoudig worden geconfigureerd in het Docker Compose-bestand, waardoor het aantal containers dat die service draait kan worden 
    gespecificeerd.
  - Voorbeeld van een eenvoudig docker-compose.yml-bestand voor het opzetten van een omgeving met meerdere services. 
  - version: '3.8'

    services:
      web:
        image: nginx:latest
        ports:
          - "80:80"
        volumes:
          - ./html:/usr/share/nginx/html
        depends_on:
          - db

      db:
        image: mysql:latest
        environment:
          MYSQL_ROOT_PASSWORD: mysecretpassword
          MYSQL_DATABASE: mydatabase
          MYSQL_USER: myuser
          MYSQL_PASSWORD: mypassword
        volumes:
          - ./db_data:/var/lib/mysql

  - In dit docker-compose.yml-bestand definiëren we twee services: web en db.

  - web: Deze service gebruikt het Nginx Docker-image. We binden de poort 80 van de container aan poort 80 van de host zodat de webserver bereikbaar is 
    via de hostmachine. We koppelen ook een volume (./html) zodat de HTML-bestanden voor de webserver vanaf de host kunnen worden geladen. De depends_on- 
    optie geeft aan dat deze service afhankelijk is van de service db, wat betekent dat de databasecontainer eerst moet worden gestart voordat de 
    webservercontainer wordt gestart.
  - db: Deze service gebruikt het MySQL Docker-image. We stellen enkele omgevingsvariabelen in die worden gebruikt om de MySQL-configuratie te bepalen, 
    zoals het wachtwoord voor de rootgebruiker, de naam van de database en de inloggegevens voor een standaardgebruiker. We koppelen ook een volume 
    (./db_data) zodat de databasegegevens persistent worden opgeslagen op de host.
  - Met dit docker-compose.yml-bestand kunnen we met één enkele opdracht (docker-compose up) onze webapplicatie starten, met zowel de Nginx-webserver als 
    de MySQL-database draaiend in afzonderlijke Docker-containers.
