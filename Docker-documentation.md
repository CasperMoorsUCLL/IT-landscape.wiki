1. Inleiding tot Docker:
  - Docker helpt ontwikkelaars hun ideeën tot leven te brengen door de complexiteit van 
    app-ontwikkeling te overwinnen. Actief gebruikt door miljoenen ontwikkelaars over de 
    hele wereld.

  - Docker is een open platform voor het ontwikkelen, verzenden en uitvoeren van applicaties. Met Docker kunt u uw applicaties zo van uw infrastructuur 
    scheiden u kunt snel software leveren. Met Docker kunt u uw infrastructuur beheren op dezelfde manier beheert u uw applicaties. Door te profiteren 
    van Docker's methodologieën voor het verzenden, testen en implementeren van code, dat kan de vertraging tussen het schrijven van code en het 
    uitvoeren ervan aanzienlijk verminderen.

2. Installatie-instructies:
  1. docker voor windows:
      - Download de installer door de download knop op de docker website, of van de release notes (https://docs.docker.com/desktop/release- 
        notes/).
      - Double-click Docker Desktop Installer.exe om de installer te runnen. By default, Docker Desktop is geïnstalleerd op C:\Program 
        Files\Docker\Docker.
      - Wanneer gevraagd, zorg ervoor dat de Use WSL 2 is geselecteerd, en niet de Hyper-V optie op de Configuratie pagina is geselecteerd of niet, 
        afhankelijk van uw keuze van backend. Als uw systeem slechts een van de twee opties ondersteunt, kunt u niet selecteren welke backend u wilt 
        gebruiken.
      - Volg de instructies op de installatiewizard om het installatieprogramma te autoriseren en ga verder met de installatie.
      - Selecteer wanneer de installatie succesvol is Dichtbij om het installatieproces te voltooien.

  2. docker voor macOS:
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


  3. docker voor Linux(Ubuntu):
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

3. Basiscommando's:
  - Overzicht van enkele basiscommando's voor Docker, zoals: 
     - docker run
     - docker build
     - docker ps
     - docker images
  - Korte uitleg van de functie van elk commando en hoe het te gebruiken.

4. Dockerfile:
  - Uitleg over wat een Dockerfile is en hoe het wordt gebruikt om Docker-images aan te maken.
  - Voorbeeld Dockerfile met eenvoudige instructies, zoals het bouwen van een image met een eenvoudige webserver. Je mag hiervoor de Dockerfile van het 
    voorbeeldproject gebruiken.

5. Docker Compose:
  - Introductie tot Docker Compose en hoe het wordt gebruikt om meerdere Docker-containers te beheren.
  - Voorbeeld van een eenvoudig docker-compose.yml-bestand voor het opzetten van een omgeving met meerdere services. Je mag hiervoor het docker- 
    compose.yml bestand gebruiken van het voorbeeldproject.