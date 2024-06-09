# inleiding

CI/CD, (Continuous Integration en Continuous Deployment), zorgt voor snellere en betrouwbaardere softwareontwikkeling door het automatiseren van de bouw, test en implementatieprocessen. Dit verkleint de kans op fouten en maakt het mogelijk om sneller nieuwe functionaliteiten aan gebruikers te leveren.

Het wordt gebruikt voor het integreren van codewijzigingen in een gedeelde repository (Continuous Integration) en het automatisch testen en uitrollen van deze wijzigingen naar productieomgevingen (Continuous Deployment). Hierdoor kunnen ontwikkelteams efficiënter samenwerken, kwaliteit waarborgen en sneller reageren op gebruikersfeedback.

# documenteer hoe het werkt

- begin met het installeren van de nieuwste versie van docker desktop
- installeer daarna een git client
- Begin met een klonen van de repository met dit commando:
git clone https://github.com/docker/getting-started-app.git
- maak daarna een Dockerfile aan, zorg ervoor dat je in de juiste directory zit
cd /path/to/getting-started-app
- maak een lege Dockerfile aan met dit commando:
touch Dockerfile
voeg de volgende inhoud toe aan de dockerfile met een code editor:
"# syntax=docker/dockerfile:1

FROM node:18-alpine
WORKDIR /app
COPY . .
RUN yarn install --production
CMD ["node", "src/index.js"]
EXPOSE 3000"

- vervolgens gaan we de image bouwen, zorg weer dat je in de juiste directory zit
- bouw daarna de image met dit commando:
docker build -t getting-started .
- run daarna de container met dit commando:
docker run -dp 127.0.0.1:3000:3000 getting-started
