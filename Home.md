Welcome to the chippr-beyco-improve-find-flow wiki!

## 🔬 Analyseren 

Omdat dit de eerste keer is dat ik voor deze opdrachtgever een opdracht maak ben ik als eerste informatie over Beyco gaan zoeken. Daarnaast ben ik alle info gaan opschrijven die ik al had om dit vervolgens in de debriefing te zetten. Alle info die ik nog nodig had over de opdracht en de opdrachtgever heb ik gevraagd en opgeschreven. 
Beyco is een platform waar koffieboeren/handelaren hun koffie te koop kunnen zetten. Er zijn verschillende soorten koffies verkrijgbaar die weer onder specifieke kenmerken vallen. Beyco heeft hiervoor een filter/sorteer systeem op hun website. Hun filter systeem is nu nog wat onoverzichtelijk en lastig te gebruiken. De opdracht van ons is om een makkelijke en duidelijke filter/ sorteer systeem te maken waardoor gebruikers makkelijk een specifieke koffiesoort kunnen vinden.
Na de briefing heb ik een debriefing geschreven en verzonden naar de opdrachtgever. Alle informatie die ik heb gekregen heb ik opgeschreven om vervolgens weer te gebruiken voor de documentatie. 



## ✏️ Ontwerpen

In de ontwerpfase ben ik eerst begonnen met mijn ideeën te schetsen op papier. Na het af hebben van mijn schetsen heb ik een foto hiervan gemaakt en opgeslagen om vervolgens te gebruiken voor de documentatie in de Wiki. Nadat ik mijn schetsen op papier af had ben ik dit vervolgens gaan maken op Figma. Hierdoor kan ik mijn ideeën die ik geschetst hebt beter tot leven brengen waardoor ik een duidelijker beeld heb van hoe de uiteindelijke website eruit komt te zien. Om de categorieën van de koffie soorten beter te begrijpen heb ik de methode cart sorting gebruikt. Hierbij werd er op kaarten alle onderdelen van de huidige filter/sorteer systeem opgeschreven om ze vervolgens in 3 categorieën te stoppen. Dit maakt het maken van een nieuw systeem veel makkelijker omdat de verdeling van filter/sorteer opties onder bepaalde categorieën gaan vallen. Hierdoor kan je op een duidelijke manier de opties weergeven. Hierna ben ik nog een keer naar mijn design gaan kijken en heb ik het design aangepast. 
Met de opdracht gever hadden wij wekelijks elke woensdag een meeting. Ik heb mijn schetsen laten zien en ik ben na goedkeuring begonnen met bouwen.
    


###  Digitale schets:

![](https://raw.githubusercontent.com/SCNMC/chippr-beyco-improve-find-flow/main/assets/Schermafbeelding%202022-01-29%20om%2015.29.43.png)




## ⚒️ Bouwen 

In de bouwfase heb ik gebruik gemaakt van HTMl,CSS en JS.
Ik ben eerst begonnen met het maken van een header. Ik heb hier het logo van beyco neergezet, verder heb ik de opties in de header nagebouwd van de echte website van beyco. De header heb ik ook responsive gemaakt door een hamburger menu te maken. Om gebruikers te laten weten dat dit een hamburger menu is heb eronder "menu" geschreven. 
De gehele website heb ik gemaakt in de huisstijl van beyco. Ik heb hiervoor de styleguide van Beyco gebruikt. Hierin staan alle elementen, iconen en kleuren die geïmplementeerd moeten worden om een website in deze huisstijl te maken.
Vervolgens heb de pagina "public coffeee offers" genoemd en heb ik een dit een lichtgroene achtergrond gegeven. Hierbij heb ik ook een searchbar toegevoegd in een div. 
Ik heb 4 buttons toegevoegd die gebruikt kunnen worden om te sorteren en te filteren. De eerste button zorgt ervoor dat alle beschikbare koffies getoond worden. Klik je nog een keer op deze button dan gaan alle koffies weer weg. De button verander hier ook van "show all" naar "hide all". Vervolgens heb ik 2 buttons gemaakt met de 2 soorten koffie die ze hebben (Arabica en Robusta). Het is dus ook mogelijk om per koffiesoort te filteren. Als laatste heb ik een button gemaakt met "filter options", hier verschijnt een side menu wanneer je erop klikt. In deze side menu staan sorteer opties op een duidelijke manier weergeven zoals ik die bepaald heb tijdens de cart sorting. De koffie kaarten die worden weergeven bij het filteren heb handmatig toegevoegd. Doormiddel van javascript is het mogelijke om alle koffie soorten filteren en ook op de soorten koffie. Ik heb hier gebruikt gemaakt van querselector(), addEventlistener en classlist.
Na het bijna afronden van de website heb ik een aantal feedback gekregen op mijn code. 
- Button element gebruiken in plaats van een link (Dit heb ik aangepast en heb hiervan een button gemaakt)
- Html semantic structuur gebruiken form> fieldset>legend( ik heb in de gegeven issues de section voor de input searchbar veranderd in een form en een hierbij een label toegevoegd, daarnaast ook overige code hierop aangepast)
- Geen inline Js ( dit is mij nog niet gelukt)
- form elementen een label geven ( ik heb form elementen een label gegeven)
- code netjes maken door goed te nesten ( Ik heb mezelf code conventie geven om 2 spaces te gebruiken om te nesten)
- Duidelijke namen geven aan id en classes( ik heb mijn code doorlopen en geprobeerd wat duidelijker namen aan id en classes te geven)
- Geen hr element gebruiken voor styling ( dit ga ik veranderen door dit toe te voegen met border-style in css)

Ik neem deze feedback serieus en zal dit aanpassen aan mijn code. Verder ga ik deze feedback ook meenemen naar opdrachten voor in de toekomst 

## 🖥️ Integreren 

Ik heb gebruikt gemaakt van GitHub pages om dit te integreren.

## ✅ Testen  

