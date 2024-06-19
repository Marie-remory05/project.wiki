## Inleiding tot jouw gekozen CMS:
De reden dat ik gekozen heb voor de CMS Wordpress, is omdat ik in het verleden al hiermee heb gewerkt en dus al een lichte achtergrond heb met de applicatie. Natuurlijk was dit niet in combinatie met docker compose dus dat is dus wel een verandering maar over het algemeen gebeurd de verandering meer achterliggend.

## Wat is wordpress
_Wordpress is het populairste open-source CMS. Het staat bekend om zijn gebruiksgemak en flexibiliteit en is een uitstekende keuze voor een breed scala aan websites, van blogs tot complexe portals en bedrijfswebsites. WordPress heeft een grote gemeenschap, een overvloed aan thema's en plugins en een intuïtieve gebruikersinterface. Hoewel het gebruiksvriendelijk is voor beginners, kan het door ontwikkelaars ook worden uitgebreid met aangepaste thema's en plugins. _
_Voor zeer gespecialiseerde of drukbezochte sites kan het echter nodig zijn om extra optimalisatie- en beveiligingsmaatregelen te nemen._
_Van oorsprong was WordPress beperkt tot een systeem om weblogs mee te maken. Volgens w3techs.com, een statistiekenbureau voor webtechnologieën, is 43,1% van alle websites met WordPress gemaakt. Als we alleen kijken naar websites die met een CMS zijn gemaakt, dan ligt dat percentage nog hoger: 63.3% van de websites waarvan kan worden vastgesteld dat ze zijn gemaakt met een contentmanagementsysteem maakt gebruik van WordPress._
_Wordpress is gebouwd op PHP._

(bron: [https://ultra.edu.kuleuven.cloud/ultra/courses/_19207_1/outline/edit/document/_2910110_1?courseId=_19207_1](https://ultra.edu.kuleuven.cloud/ultra/courses/_19207_1/outline/edit/document/_2910110_1?courseId=_19207_1))



## Opstart-instructies:
[https://www.hostinger.com/tutorials/run-docker-wordpress](https://www.hostinger.com/tutorials/run-docker-wordpress)
1. Open your operating system’s preferred command line interface and check the Docker Compose Installation version:
`docker compose version`
This will confirm that the Compose module is working correctly.
2. Create a new project directory for WordPress application with the following command:
`mkdir wordpress`
3. Navigate to the new directory:
`cd wordpress`
4. create a new docker-compose.yml 
5. With the Docker Compose file created, run the following command in the same wordpress directory to create and [start the containers]
`docker compose up -d`
6. Open your browser and enter
http://localhost:8000/

een voorbeeld van  .yml bestand is volgend:


[version 3 .txt](https://github.com/user-attachments/files/15897867/version.3.txt)






