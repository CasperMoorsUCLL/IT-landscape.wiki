# inleiding MongoDB
![MongDB_Logo](https://github.com/CasperMoorsUCLL/IT-landscape/assets/113981445/b6bd6a6b-6c14-49b1-a5d5-ce8fea3ed9d9)

MongoDB is een open-source NoSQL-database die wordt beheerd door MongoDB Inc. Het valt onder de categorie van documentgeoriënteerde databases, dit betekent dat het gegevens opslaat in JSON-achtige documenten met dynamische schema's. Dit maakt het flexibel en scaleable, en het kan goed omgaan met ongestructureerde gegevens.

MongoDB wordt vaak gebruikt in moderne applicaties die snel moeten kunnen scalen en veranderen. Het biedt een krachtig alternatief voor traditionele relationele databases door zijn flexibiliteit, schaalbaarheid en uitgebreide functieset.

# uitleg commando's
- show dbs   -   geeft alle databases die in ons systeem staat weer.
- use <naam database>   -   hiermee word je in de gekozen database geplaatst.
- db   -   geeft de naam van de database weer waar je in zit.
- db.<collection>.find()   -   geeft de inhoud van de database weer.
- db.<collection>.find({ field: "value" })   -   zo kan je gericht zoeken in de database.
- db.<collection>.find({ parent_field.embedded_field: "value" })   -   om een field binnen een embedded document te vinden.

- db.<collection>.find({ field: {$gt/$lt/$gte/$lte: value} })
- $gt, $lt   -   laat alle waarden zien die groter/kleiner zijn dan de  gegeven value.
- $gte, $lte   -   laat alle waarden zien die groter/kleiner en gelijk aan de value is.

- db.<collection>.find({ field: "value" }).sort("field": 1)   -   zo sorteer je alfabetisch.
- db.<collection>.find({ field: "value" }).sort("field": -1)   -   zo sorteer je van hoog naar laag.
- db.<collection>.find( <query>, { <projection_field_1>: <0 or 1>, <projection_field_2>: <0 or 1>})   -   zo geef je mee welke velden worden teruggegeven.
- db.<collection>.find({ <field>: { $all: [ <value1>, <value2>, … ] } })   -   zo pak je alles van de values die je erbij zet.
- db.<collection>.find({ <field>: { $elemMatch: { <operator>: <value>, <operator2>: <value2> } } })   -   elemMatch wordt gebruikt om ten minste 1 criteria te voldoen.

# beheer, hoe MongoDB configureren
![mongodb_container](https://github.com/CasperMoorsUCLL/IT-landscape/assets/113981445/0df30bfd-bb8f-4814-ac73-7e7dd2b0fabd)
- stap 1: download de officiële MongoDB docker image met deze commando in de powershell: 
docker pull mongo

- stap 2: run de MongoDB container met deze commando:
docker run --name mongodb-container -d -p 27017:27017 -v mongodbdata:/data/db mongo

- stap 3: controleer of de container draait met deze commando:
docker ps

- voor de authenticatie maak je een gebruiker aan met adminrechten door de container te starten in een interactief shell. Dit doe je met dit commando:
docker exec -it mongodb-container mongo

- in mongoDB maak je een admin gebruiker aan met deze query:
use admin db.createUser( { user: "admin", pwd: "adminpassword", roles: [ { role: "userAdminAnyDatabase", db: "admin" } ]})

- je stopt de container met dit commando:
docker stop mongodb-container
 - je kan de MongoDB container opnieuw starten met authenticatie ingeschakeld met dit commando:
docker run --name mongodb-container -d -p 27017:27017 -v mongodbdata:/data/db -e MONGO_INITDB_ROOT_USERNAME=admin -e MONGO_INITDB_ROOT_PASSWORD=adminpassword mongo
