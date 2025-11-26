# Welkom op  mijn Tech track wiki!

## Week 1 API zoeken# Welkom op  mijn Tech track wiki!

Onderzoek naar mogelijke API's gerelateerd aan hobbies. 

###  Sofascore API
oneindig voetbal data over team en spelers.

https://www.sofascore.com/nl/ 
voordeel 
- heel veel live data
- interessant

nadeel
- er is al heel veel gemaakt


### cs-skin API

https://rapidapi.com/pdeges/api/cs-skin-api
voordeel
- live data van prijzen
- interessant

nadeel
- niet zoveel verschillende data


### Pokemon API
- veel data oververschillende pokemon
- niet veranderlijk 


### Pokemon TCG API
- live data prijzen

### Keuze sofascore
veel data
interessant

Uiteindelijk is mijn keuze toch verandert. Ik heb uiteindelijk meerdere voetbal API's geprobeerd waarvan de een beter werkte dan de ander. 
SofaScore was erg duur en heb ik daarom niet voor gekozen. Ik heb gekozen voor api-football.com. deze heeft de eindepoint en data die ik nodig heb
voor een redelijke prijs.  


# Week 2
hele week ziek

## Inhalen
- concept uitschrijven en inleveren
- presentaties doorlezen
- opdrachten maken

feedback
denken aan welke grafieken en data ik kan maken.


## Week 3
D3 opdrachten maken
svelte

Ik kies ervoor om mij te focussen op de aanvallers binnen het voetbal. Op het moment zie een in verschillende competities aanvallers naarvoren komen
die echt een stuk beter zijn dan de rest van de competitie. Ik denk dat ik een interessante data visualisatie van kan maken waarin je ziet
hoeveel beter sommmige spelers zijn. 

de data die ik hiervoor wil gebruiken zijn goals en assists van de top aanvallers binnen de premier league. hier heb ik ook andere data nodig zoals:
team, foto en naam natuurlijk. deze kan ik gelukkig allemaal halen uit de API die ik gekozen heb. 

om mijn narratief en verhaal te versterken heb ik naar andere bronnen gekeken en hoe zij naar de top aanvallers in de premier league kijken. mijn 
narratief gaat draaien om Erling Haaland en hoe veel beter hij is dan de andere premier league aanvallers op dit moment. Hij is veruit de speler
die de minste minuten nodig heeft om een goal te maken in de geschiedenis van de premier league. 
<img width="785" height="436" alt="image" src="https://github.com/user-attachments/assets/e4e9e60d-bac3-4163-8706-d4976ab0161a" />


Het doel is om te laten zien hoe ver hij nu al voor ligt op de competitie en dat je dit elke week zou kunnen volgen en ziet dat zijn afstand steeds
 groter wordt. Oud spelers prijzen hem om hoe hard hij werkt en hoe hij steeds beter lijkt te worden. https://www.premierleague.com/en/video/4087594 


## Week 4
 welke grafiek ga ik maken. 

- barchart
een barchart laat goed het verschil in goals zien. Maar heeft geen 2de as om ook assists te laten zien en voor een aanvaller is dat wel erg interessant

- bubblechart 
heeft 2 assen dus ik kan goals en assists op verschillende assen laten zien en dan de speler plotten in de grafiek. 

- treemap 
zou kunnen maar is meer voor een gevoel dan harde feiten en kan niet goals en assists tegelijk laten zien. Ik kan wel een switch maken tussen topscorer
en top-assister maar dat zou wel wegnemen van het narratief wat ik nu gekozen heb. 

Ik ga voor de bubblechart. Deze kan het best laten zien waar alle spelers vallen in de grafiek en hoever Haaland daar vanaf staat. 

## Week 5


Validatie 

Deploy


## Week 6

Resultaat 

visualisatie:
<img width="1549" height="570" alt="image" src="https://github.com/user-attachments/assets/60e5cf5a-84fb-41ac-9fe6-473e4363403a" />
In de visualisatie zie je duidelijk hoe ver Haaland van de rest staat en daarmee is mijn narratief best duidelijk. Je ziet de assen duidelijk en waar ze voor staan. De visualisatie heeft een titel en een kleine beschrijving. De assen schuiven mee tot de uitersten van de top 20 aanvallers in de premier league. Daarom zie je 0 tot 3 bij assists en 0 tot 14 bij de goals. Ik heb ook een kleine mouse event toe gevoegd als je over de logo's gaat in de grafiek worden ze groter. 


Nadelen. Ik omdat we nu pas op ongeveer 1/3 van het seizoen zitten hebben een aantal spelers precies de zelfde statistieken waardoor ze op elkaar komen de staat. Dit ziet er een beetje raar uit maar naarmate het seizoen vordert zal dit minder gebeuren. verder staan sommige spelers op de nummers op de assen waardoor je de nummers niet meer kan lezen. Dit is best vervelend. Ik heb geprobeerd dit te fixen maar y-as vanaf -1 laten starten was nog raarder en ik heb helaas geen goede andere oplossing kunnen bedenken. 

Topscorers Lijst:
<img width="565" height="551" alt="image" src="https://github.com/user-attachments/assets/1d81d50c-da24-48dd-90cf-c30514358b51" />
Een lijst met de topscorers om makkelijk te kunnen zien wat je in de grafiek misschien minder goed ziet. Ook heb ik deze erbij gedaan zodat ik foto's van de spelers erbij kon zetten zodat mensen ze kunnen herkennen. 

De Afgelopen 10 wedstrijden:
<img width="857" height="554" alt="image" src="https://github.com/user-attachments/assets/16105494-f3f5-4260-97c9-be25debe66cb" />
zodat je kan zien wat een team gedaan heeft en waarom een speler misschien niet opgeschoven is op de grafiek of juist wel. 

De kleuren die ik gekozen heb zijn gebaseerd op het uit tenue van manchester city in het seizoen 22/23 waar Haaland op zijn best was. 
<img width="686" height="1200" alt="image" src="https://github.com/user-attachments/assets/627796bc-4659-405f-bb1a-76e1039eacfa" />


code: 
Ik heb er voor gekozen om de data op te delen in verschillende onderdelen. 
<img width="175" height="246" alt="image" src="https://github.com/user-attachments/assets/192f8c6e-a701-430c-a67d-26f331fb7898" />

Eerst fetch ik de data van API in de dataFetch.js , daarna filter ik de data in de dataClean.js en daarna gaat het naar de losse componenten. 








