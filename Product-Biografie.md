# Inhoud
Dit document bevat al het onderzoek, keuzes, feedback en iteraties die te maken hebben met SIT.

# Inhoudsopgave
- [Planning](#planning)
  * [Grote richtlijnen](#grote-richtlijnen)
  * [Deliverables](#deliverables)
  * [Feedbackmomenten](#feedbackmomenten)
  * [Trainingen](#trainingen)
- [Verkennen](#verkennen)
  * [Methodes](#methodes)
    + [Desk Research](#desk-research)
    + [Interview](#interview)
    + [Expert Interview](#expert-interview)
    + [Speeddates](#speeddates)
    + [Filmen](#filmen)
    + [Fly on the wall](#fly-on-the-wall)
  * [Stepping Stones](#stepping-stones)
    + [Comparison Chart](#comparison-chart)
    + [Inspiration Wall](#inspiration-wall)
- [Definiëren](#defini-ren)
  * [Methodes](#methodes-1)
    + [Trend Analysis](#trend-analysis)
    + [Design Pattern Search](#design-pattern-search)
  * [Stepping Stones](#stepping-stones-1)
    + [Empathy Map](#empathy-map)
    + [Requirements List](#requirements-list)
    + [Gebruikersmodel](#gebruikersmodel)
    + [Persona](#persona)
    + [Customer Journey](#customer-journey)
- [Idee generatie](#idee-generatie)
  * [Methodes](#methodes-2)
    + [Morphological Chart](#morphological-chart)
    + [Ideation](#ideation)
    + [Thinking Aloud](#thinking-aloud)
    + [USP](#usp)
    + [Focus Group](#focus-group)
  * [Stepping Stones](#stepping-stones-2)
    + [Concept](#concept)
    + [Moodboard](#moodboard)
- [Conceptualiseren](#conceptualiseren)
  * [Methodes](#methodes-3)
    + [Sketching](#sketching)
    + [Scamper](#scamper)
    + [Prototyping](#prototyping)
    + [Peer Review](#peer-review)
    + [Participant Observation](#participant-observation)
  * [Stepping Stones](#stepping-stones-3)
    + [Prototype](#prototype)
    + [Design Specification](#design-specification)
- [Valideren & Falsificeren](#valideren---falsificeren)
  * [Methodes](#methodes-4)
    + [Proof of Concept](#proof-of-concept)
    + [Storytelling](#storytelling)
    + [Field Trial](#field-trial)
    + [Usability Testing](#usability-testing)
    + [Peer Review](#peer-review-1)
    + [Fly on the wall](#fly-on-the-wall-1)
    + [Participant Observation](#participant-observation-1)
    + [Expert Interview](#expert-interview-1)
  * [Stepping Stones](#stepping-stones-4)
    + [Testresultaten](#testresultaten)
    + [Business Model Canvas](#business-model-canvas)
    + [Comparison List](#comparison-list)
  * [Showroom](#showroom)
    + [Peer Review](#peer-review-2)
    + [USP](#usp-1)
    + [Expo / Productvideo](#expo---productvideo)
    + [Pitch / Design Rationale](#pitch---design-rationale)
- [Bronnen](#bronnen)


# Planning
## Grote richtlijnen
## Deliverables
## Feedbackmomenten
## Trainingen
# Verkennen
## Methodes
### Desk Research
### Interview
### Expert Interview
### Speeddates
### Filmen
### Fly on the wall
#### Johan Sports (GPS Tracking for Sports Teams)
Datum: 25-5-2021, tijd 19:00

Website: [https://www.johansports.com/](https://www.johansports.com/)

Johan Sports is een bedrijf dat de focus legt om trainingen inzichtelijk te maken door middel van een high-end GPS sensor te combineren met een hartslag sensor. Deze twee bieden real-time informatie op een scherm die bijvoorbeeld door de medische staff gebruikt kan worden tijdens en na de training.

Johan Sports is actief in 27 landen en heeft een groot aandeel van clubs in Nederland in de tweede divisie en de Hoofdklasse met een paar Eredivisie clubs

Het product bestaat uit de volgende elementen:
- Een set van 10hz GPS trackers met ingebouwde opslagruimte en BlueTooth technology. (batterijduur van 6-8 uur, real-time positie) 
- Een Sport BH met ingebouwde Hartslag sensoren en een compartiment bij de ruggengraat waar GPS module geplaatst dient te worden
- Een koffer met USB-c aansluitingen voor uitlezen en opladen van GPS trackers
- Een webapp ter ondersteuning van datavisualisatie en teammanagement
- Een Native app om hartslag monitoring op een tablet te kunnen tonen
- Een programma om alle GPS trackers in 1 handeling uit te lezen (JSON data)

Door het gebruik van high-end GPS en HR sensoren kan er met hoge precisie worden gemeten hoe het hart van een speler reageert tijdens een oefening en wedstrijd. De GPS sensoren zijn genummerd en via de software gekoppeld aan een speler. Door deze koppeling kan er over de loop van meerdere trainingen en wedstrijden een voortgang worden bijgehouden van de spelers.

Johan Sports biedt een analyse platform aan waar de data naderhand inzichtelijk kan worden gemaakt. De gebruiker stelt zelf zijn trainingsplannen en parameters in om de gewenste data te tentoonstellen. [Analyse Platform](https://www.johansports.nl/performance-analyse-platform/)

Dit webplatform wordt aangevuld met data uit de GPS sensoren. Deze data dient eerst uitgelezen te worden waarna de gebruiker data kan uploaden naar het analyse platform.

Het product is op 25-5-2021 getest op verschillende spelers uit het eerste van SV Batavia '08


#### SmartGoals Grading Session
Aansluitend op de presentatie van Johan Sports zijn wij aan de slag gegaan met het SmartGoals systeem.
Voor het 1e van SV Batavia '90 hebben wij een parcours uitgezet waar wij de spelers zijn gaan meten.
De spelers van het 1e zijn van de leeftijd 20-25 jaar oud. Beduidend ouder dan mijn huidige doelgroep (8-13)
Tegelijkertijd hebben de spelers het sportvest van Johan Sports aan en kan de medische staff meekijken hoe hun cardiovasculaire prestaties zijn tijdens de Grading Session.

Wat duidelijk opviel is dat er een groot verschil is tussen de spelers qua kracht en cardio prestaties. Dit is ook terug te koppelen aan hun positie in het daadwerkelijke voetbalspel.

Tijdens de Grading Session hebben wij verschillende onderdelen opgesteld:
* Een 25m, 50m en 100m sprint
* Een bazzour (8 doeltjes, speler staat in het midden, krijgt een bal aangespeeld, moet kijken naar welke doeltje hij precies moet schieten)
* Een dribbeloefening (speler moet met een bal door zoveel mogelijk poortjes dribbelen binnen een bepaalde tijd)
* Een reactie / behendigheid oefening (speler moet vanaf een centraal punt rennen naar 1 van de 4 oplichtende doeltjes. Elke keer als een doeltje bereikt is moet de speler terug naar het centrale punt alvorens naar het volgende doeltje te gaan)

Enkele gedragingen die mij zijn opgevallen:
* Spelers motiveren elkaar om tot betere prestaties te komen.
* Spelers verklappen soms wat de volgende stap is tijdens een oefening (dit is in principe niet de bedoeling)
* Spelers met een positie die veel moeten bewegen zijn cardiovasculair veel sterker.
* Door de bouw van de spelers (volwassen en breder) scoren zij lager op de behendigheid tests dan jongere spelers doen
* Er heerst een hele fijne sfeer binnen de groep onderling. Maar ook naar professionals toe.
* Er wordt alleen maar aangemoedigd om beter te presteren. Spelers zijn serieus.
* Na afloop vonden de spelers het gaaf om hun prestaties in te kunnen zien
* Sommige spelers vroegen zelfs of het mogelijk was om cardiovasculaire training te volgen om prestaties te verbeteren (Intrensieke Motivatie).

#### Training van o8 & o10
Tijdens een training van mijn doelgroep heb ik van een afstand 2 uur geobserveerd.

De training werd voordat de spelers aanwezig waren uitgezet. Een enkele speler van de leeftijd van 14 helpt mee met het opzetten van de oefeningen.

Naarmate de spelers het veld opkomen beginnen zij uit zichzelf door een beetje te dollen met een bal. Als alle spelers aanwezig zijn roept Kevin (de coach) de spelers bijeen en vertelt ze wat er te verwachten valt (briefing).

De spelers worden verdeeld in 3 groepjes van 4-5 spelers en beginnen aan een warming up. 

## Stepping Stones
### Comparison Chart
### Inspiration Wall
# Definiëren
## Methodes
### Trend Analysis
### Design Pattern Search
## Stepping Stones
### Empathy Map
### Requirements List
### Gebruikersmodel
### Persona
### Customer Journey
# Idee generatie
## Methodes
### Morphological Chart
### Ideation
### Thinking Aloud
### USP
### Focus Group
## Stepping Stones
### Concept
### Moodboard
# Conceptualiseren
## Methodes
### Sketching
### Scamper
### Prototyping
### Peer Review
### Participant Observation
## Stepping Stones
### Prototype
### Design Specification
# Valideren & Falsificeren
## Methodes
### Proof of Concept
### Storytelling
### Field Trial
### Usability Testing
### Peer Review
### Fly on the wall
### Participant Observation
### Expert Interview
## Stepping Stones
### Testresultaten
### Business Model Canvas
### Comparison List
## Showroom
### Peer Review
### USP
### Expo / Productvideo
### Pitch / Design Rationale
# Bronnen


