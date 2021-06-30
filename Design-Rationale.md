# Inhoudsopgave
- [Inleiding](#inleiding)
- [Aanleiding](#aanleiding)
- [Context](#context)
- [Design Challenge](#design-challenge)
- [Stakeholders](#stakeholders)
- [Personae](#personae)
- [Concept](#concept)
- [Job Stories](#job-stories)
- [Concept](#concept-1)
- [Vormgeving](#vormgeving)
- [Techniek](#techniek)
  * [Meten](#meten)
  * [Data](#data)
  * [Interface](#interface)
- [Reflectie](#reflectie)
- [Bronnen](#bronnen)

# Inleiding
In dit document zullen alle ontwerpkeuzes behandeld worden die ik tijdens mijn afstudeerproject 'Soccer Improvement Tool' (SIT) heb gemaakt.
SIT moet een digitaal product gaan worden dat voetbalspelers gaat helpen bij hun persoonlijke ontwikkeling en voetbalprestaties door middel van hun motivatie aan te wakkeren.

Als afstudeerder wil mij verder verdiepen in de ontwikkeling van een fullstack-developer. Ik wil graag sport combineren met de tools die ik de afgelopen jaren heb geleerd. Om zo voetbalspelers te helpen en een betere ervaring te kunnen bieden voor, tijdens en/ of na de training.

Het product zal ontwikkeld worden in samenwerking met De La Fuente Electronic Academy in Lelystad.


# Aanleiding
Het idee van SIT is ontstaan uit een groter perspectief dat het tijdframe van de afstudeerfase overstijgt.
Ik wil graag een all-in-one oplossing kunnen bieden voor verschillende sportorganisaties, te beginnen met voetbal.
Bij dit product kan je denken aan projectmanagement, ledenadministratie, content beheer, communicatie, contributiegeld etc.

SIT gaat een feature worden van het grotere geheel. Na een paar keer sparren metmijn begeleiders en opdrachtgever ben ik tot de conclusie gekomen dat er veel mogelijk is bij de ontwikkeling van jonge voetbalspelers bij een voetbalacademie.

# Context
De La Fuente Electronic Academy is een jonge voetbalschool in Lelystad. Het is een vooruitstrevende school met de ambitie om het klassieke trainen in Nederland op de kop te schoppen. De voetbalschool onderscheidt zich door het gebruikt van nieuwe materialen en slimme apparatuur. Deze slimme apparaten kunnen ingezet worden om nieuwe oefeningen te doen. Daarnaast kunnen de apparaten worden ingezet om algemene gegevens van een speler inzichtelijk te maken door middel van progressie inzichtelijk te maken.

De voetbalschool kent een hoofdtrainer, Kevin Oldenstam, en een aantal subtrainers bestaande uit vrijwilligers en stagiaires.
Naast Kevin is Nick Alberts facilitair manager van de voetbalschool. Nick is voornamelijk verantwoordelijk voor de innovatie en bestuur binnen de voetbalschool.

Leden van de voetbalschool kunnen lid zijn bij andere voetbalverenigingen maar dat is niet noodzakelijk. De voetbalschool bestaat momenteel uit jongens en meisjes variërend tussen de 5 en 18 jaar oud. Momenteel kent de school een ledenbestand van plusminus 150 leden.

Momentele maakt de voetbalschool gebruikt van ongeveer 5 verschillende digitale platformen om problemen te tackelen als: contributiegeld, ledenadministratie, evenementen plannen, PR, toernooien organiseren, rapportages opstellen, trainingen schetsen en delen, statistieken van spelers inzien (op basis van grading sessions).

De spelers krijgen eens in het kwartaal een uitgebreid feedback gesprek waarin zij (wegens COVID 19) op afstand of op locatie te horen krijgen waar zij aan kunnen werken en wat de indruk is van de voetbalschool.

Tijdens trainingen krijgen spelers individueel minder feedback en word er meer feedback gegeven aan de groep als geheel.
Dit heeft er mee te maken dat de trainer beschikbaar moet blijven voor de hele groep om het tempo erin te houden.

Ik denk dat er een hoop problemen beter opgelost kunnen worden door een speciaal sport CMS op te zetten. Dat concept is alleen te groot om mee af te studeren. Daarom zal ik mij focussen op het verbeteren van de sportprestaties en daarbij de persoonlijke ontwikkeling van voetbalspelers.

# Design Challenge
Hoe kan een interactieve digitale toepassing bij een voetbalschool bijdragen aan een betere training en ontwikkeling van een voetbalspeler?
DEELVRAGEN
1. Hoe word de groei van een voetbalspeler gewaarborgd?
a. Op basis van welke onderdelen word een speler getoetst?
b. Hoe word er feedback gegeven aan de speler?
c. Wanneer word er feedback gegeven aan de speler?
d. Hoe blijven spelers gemotiveerd om te presteren?
e. Hoe wordt er omgegaan met ongemotiveerde spelers?
f. Wat zijn typerende factoren met betrekking tot
sportprestaties?
2. Welke data is relevant voor het ontwerpprobleem?
a. Word er data gegenereerd door de voetbalschool?
b. Welke data kan er gegenereerd worden?
c. Hoe kan een dataset bijdragen de probleemoplossing?
d. Wat zijn de mogelijkheden omtrent het meten /
genereren van data (sensoren)?
3. Wat zijn de mogelijkheden met data in deze context?
a. Welke data mag er gegenereerd worden voor een
voetbalspeler?
b. Welke data moet gegenereerd worden om tot inzicht te
komen?
c. Welk deel van de data wordt wel of niet beschikbaar
gesteld?
d. Hoe ga je om met data in een multi-user & multi-device omgeving?
e. Wat zijn de wettelijke regels omtrent persoonsgebonden gegevens (privacy)?
4. Hoe kan een digitale toepassing worden geïmplementeerd in de huidige bedrijfsvoering?
a. Welke communicatiemiddelen worden er momenteel gebruikt?
b. Wat zijn de connectiviteit mogelijkheden op locatie?
c. Hoe zorg je er voor dat de toepassing niet ten nadele
komt van de training (afleiding)?
d. Welke ‘tools’ worden er tegenwoordig gebruikt bij de
trainingen
e. Hoe kan de informatie zo goed mogelijk gecommuniceerd
worden naar de trainer, ouders en spelers?
5. Waaruit bestaat de doelgroep bij De La Fuente en hoe kan een digitale toepassing daar aansluiten?
a. Op basis van welke categorieën worden er groepen gemaakt?
b. Wat is de demografische achtergrond van de doelgroep?
c. Wat zijn trends onder de doelgroep?
d. Welke devices worden door de doelgroep gebruikt?
e. Zijn er etnische gegevens onder de doelgroep die van
invloed kunnen zijn op het probleem?
f. Hoe kun je het beste communiceren met de doelgroep?


# Stakeholders
Bij het ontwerpprobleem krijgen wij naar verwachting te maken met de volgende personen & groepen:
PRIMAIR
• Voetbalspelers • Trainers
SECUNDAIR
• Voetbalorganisatie
• Ouders / verzorgers van voetbalspelers
STAKEHOLDERS
•
Voetbalschool (De La Fuente Electronic Academy) o Trainers
o Bestuur
Het analyseren van de prestaties per individu is een tijdrovende en complexe taak. De prestaties worden gemeten tijdens speciale meetdagen. De trainers en het bestuur hebben er baat bij dat zij hun pupillen kunnen voorzien van een training die aansluit op de
3
 
leerpunten van de speler. Met in het achterhoofd rekening houdend met de productiviteit.
• Voetbalspelers
o Ouders(als voetbalspeler te jong blijkt)
Momenteel genieten voetbalspelers van een één- of tweedaagse training per week. Hierin worden in kleine groepjes verschillende oefeningen behandeld. Dit zijn algemene oefeningen in combinatie met smart devices. Van de trainer ontvangt een speler eventueel feedback tijdens de training. Vooraf en achteraf (dus buiten de training) word er geen feedback gegeven. Dit is een beperking op de groei en motivatie van de speler.
Voetbalspelers bij de voetbalschool willen beter worden in de sport. Door op de korte termijn de voetbalspeler inzicht te kunnen bieden in de huidige prestaties van de speler. Hopen wij een positieve bijdrage te kunnen leveren aan de sportprestaties en motivatie van de voetbalspeler.
Trainingen beginnen met een korte briefing waarin er duidelijk word gemaakt wat de speler de komende minuten kan gaan verwachten.
Tijdens de trainingen word er directe feedback gegeven zodat de snelheid en flow van een training behouden blijft.
Aan het einde van de training vind er een debriefing plaats waar de training in z’n algemeenheid word nabesproken en wat er eventueel voor de komende periode op de planning staat.
# Personae
## Kevin Oldenstam | Hoofdtrainer
![Kevin](https://user-images.githubusercontent.com/45421908/123831188-5be89d80-d904-11eb-9739-1a500f3b5631.png)

## Roan Alberts | Voetballer
![Roan](https://user-images.githubusercontent.com/45421908/123831202-5ee38e00-d904-11eb-92f6-835fb1959cf2.png)

# Concept
Het concept moet een oplossing bieden voor de gestelde Design Challenge.
Een aantal punten staan al vast en deze zijn opgenomen in het programma van eisen. Dit is een lijst van eisen die nodig zijn ter ondersteuning van het concept.

## Programma van Eisen (PvE)
* SIT moet toegankelijk zijn voor al zijn gebruikers
* SIT moet werken op verschillende devices
* SIT moet offline functionaliteit bieden
* SIT moet de motivatie van spelers positief kunnen beïnvloeden
* SIT moet een ondersteuning bieden ten behoeve van de persoonlijke ontwikkeling.
# Job Stories
# Concept
# Vormgeving
# Techniek
## Meten
## Data
## Interface
# Reflectie
# Bronnen