### Maandag 18-11
<details>
  <summary>Mijn vooruitgang</summary>

*in de les* - 
Deze les was vooral gericht op het voorbereiden voor morgen, de feedback momenten met je klasgenoten.
Tijdens de les heb ik een Thinking aloud en task based opgesteld om morgen te kunnen uitvoeren. Daarnaast heb ik in de les ook een paar filter buttons gemaakt zodat ik deze na de les werkende kon gaan maken!


*buiten de les* -
Thuis ben ik door gegaan met het werken aan mijn website. Aangezien ik de filter buttons heb toegevoegd, wilde ik deze werkende maken.
In de les hoorde ik Danny praten over dat API fetchen een apart bestand moest zijn. Ik heb mijn api in een apart bestand staan, maar ik wilde kijken of het mogelijk was om deze in een svelte bestand te zetten. Uiteindelijk kwam ik erachten dat het niet handig is om een api in svelte te koppelen aan een js bestand dus dit heb ik uiteindelijk niet verder uitgevoerd want er kwamen veel error messages. 

Na lang dingen proberen is het mij uiteindelijk gelukt om een overzicht te krijgen van de data als je een state opgeeft die je wilt zien. Ik heb hierbij een aangegeven dat ik dan meerdere gegevens wil zien! Ik ga namelijk ervoor zorgen dat mensen zelf hun state invullen, alle gegevens kunnen zien en deze moet natuurlijk ook gekoppeld worden aan de radar chart.


</details>

#### User tests
<details>
  <summary>Thinking aloud</summary>

  ### Voorbereiding vragen
1. lees de titel
2. lees de subtitel 
3. begrijp doormiddel van de titel & subtitel waar het over gaat?
4. Vind je dat de radar chart klopt bij het onderwerp?
5. Wat verwacht je van de radar chart in verband met informatie?
6. Wat zou ik willen overbrengen met de radar chart & gebruik van de filters?
7. Wat vind je van het gebruik van kleuren?
8. Zou je iets aanpassen of veranderen aan de website?
</details>

  ### Resultaten code review
<img width="400" alt="Scherm­afbeelding 2024-11-27 om 17 54 20" src="https://github.com/user-attachments/assets/a0831a64-1ca8-4e48-91b4-02dc4fcbf013">
<img width="400" alt="Scherm­afbeelding 2024-11-27 om 17 54 01" src="https://github.com/user-attachments/assets/468a56e8-8f18-4838-b721-b8788582cdfe">

<details>
  <summary>Task based</summary>

  ### Voorbereiding vragen
1. bekijk de radar chart
2. selecteer de tijd periode van jaar 2024 
3. filter op gender, vrouw 
4. filter op state Hawaii 
5. Bekijk in de radar chart de gegevens, wat valt je op? Wat kun je aflezen van de chart?
6. Zijn er dingen die je zou toevoegen?
7. Wat vind je van het gebruik van kleuren?
8. Zou je iets aanpassen of veranderen aan de website?
9. Verwijder nu 1 filter naar keuze en kijk wat er is veranderd

  ### Resultaten
  
</details>

***

### Onderzoeksvraag bedenken
De eerste vraag die bij mij naar boven kwam was: "waarom heb ik voor een radar chart gekozen?".
Antwoord : De reden was dat ik verschillende meetpunten over elkaar heen kan zetten en de vlakken verschillende kleuren kan geven.

Maar hoe geef ik de vlakken kleuren?
Dit ben ik gaan uitzoeken! Hoe verander ik de styling van mijn radar chart? En kan ik verschillende radar chart op elkaar zetten met verschillende kleuren? 

### Onderzoeksvraag
Hoe leg je verschillende meetpunten verwerkt in de radar map over elkaar in verschillende kleuren?

### Hypothese 
Ik denk dat je iets moet toevoegen in de code om de verschillende meetpunten te krijgen, maar of dat juist is in de huidige code van de basis radar chart of dat je extra code moet toevoegen weet ik niet. Met de kleuren denk ik dat je dat wel in de huidige basis code moet veranderen.

#### Onderzoeksmethode 
1) Onderzoek doen naar de basis van de radar chart
2) Axis punten verbinden aan de results van de gefilterde data uit de API 
3) Onderzoek naar de kleur betekenissen van angst en depressie 
4) Kleuren toevoegen aan de radar chart, liefst linear gradient
5) De kleur opacity verminderen van de vlakken
6) Punten toevoegen aan de meetpunten 

***

### Dinsdag 19-11
Mijn doel voor dinsdag was om veel vragen te stellen aan Laura en om wat meer vooruitgang te boeken in mijn code. Ik heb veel uitgeprobeerd in mijn code maar de dingen die aan het uitproberen waren, waren niet met de juiste mindset.

Ik stelde mijzelf de verkeerde vragen. Vandaag in de les heb ik een betere checklist gemaakt voor mijzelf over wat ik moet doen. Nu is het voor mij ook overzichtelijker wat ik van mezelf verwacht en waar ik specifieker op moet zoeken. 

#### Vernieuwde stappenplan
1) fetch lijst filteren tijdens ophalen op tijd (meest actuele tijd)
2) filteren op leeftijd, is een subgroep > interval van 18 - 29 jaar : uiteindelijk kon dit NIET, want de subgroep werd de naam van de state als hier op werd geselecteerd.

3) Van de gefilterde lijst (tijd) kunnen state filteren met dropdown : Uiteindelijk is dit NIET gelukt, want de dropdown menu vond ik niet mooi. Ik heb pogingen gedaan om dit te maken. 

Ik ben uiteindelijk in de codepen een nieuw pen gaan aanmaken, dat de gebruiker zelf kan typen welke state hij/zij wilt kiezen. Uiteindelijk ben ik meer knoppen gaan toevoegen! 

> 
* <img width="350" alt="Scherm­afbeelding 2024-11-27 om 18 10 08" src="https://github.com/user-attachments/assets/95190932-b0c4-46f3-8ce6-f48613d5a321">
* <img width="350" alt="Scherm­afbeelding 2024-11-27 om 18 11 10" src="https://github.com/user-attachments/assets/dca87c36-6752-496b-b960-7b655fe8b7eb">
* <img width="550" alt="Scherm­afbeelding 2024-11-27 om 18 11 44" src="https://github.com/user-attachments/assets/4756b31f-4dce-408c-8c82-09ce1566a42c">

4) min en max in de chart over elkaar koppelen & kleuren hieraan verbinden > max = donker , min = licht : Dit is uiteindelijk NIET gelukt want de intervallen werden niet herkend op min en max waardoor deze manier werkte. Ik ben gaan kijken naar wat de uitkomsten waren van de resultaten, result1 en result2 > uitkomsten na filteren op tijd, state en personen. Ik laat de gebruiker zelf 2 personen kiezen uit nummers en dan worden deze gegevens weergeven in de radar chart. 


### Vrijdag 22-11
De les stond in thema van het deployen van je website! Als eerst moeten wij een lijstje maken van deploy websites die gecombineerd gaan met Sveltekit.

Het lijstje:
1) Vercel
2) Netlify
3) Github pages
4) Render
5) Heroku
6) aws.amazon
7) Teamcity

Ik heb mijn website gedeployed in Vercel. Deze stond op nummer 1 en werd aangeraden door Danny. In de les heb ik geprobeerd om het te laten werken, maar dit is niet gelukt. Ik heb om hulp gevraagd bij Danny en de reden dat het niet werkte, kwam omdat ik een adapter nodig had. Ook heb ik 2 node.js versies op mijn computer gedownload en om de pakketjes van Vercel te kunnen downloaden had ik versie 18 nodig maar ik had versie 10. dus dit moest anders worden! Danny heeft er uiteindelijk naar gekeken en toen is het gelukt!

Het was wel even wennen aangezien ik nog nooit een website heb gedeployed. Ook wist ik niet dat ik nog steeds de dev versie kon bekijken waardoor ik vrijdag al mijn aanpassingen meteen had gepushed, hierdoor had ik veel kapot gemaakt in mijn code, waardoor ik veel code moest herstellen. 

<img width="450" alt="Scherm­afbeelding 2024-11-27 om 18 19 45" src="https://github.com/user-attachments/assets/5c428ff5-9282-4872-b91f-2b74ddf00da5">
<img width="550" alt="Scherm­afbeelding 2024-11-27 om 18 21 15" src="https://github.com/user-attachments/assets/8d5a5d59-124a-4b61-a966-c5822fc949bb">

