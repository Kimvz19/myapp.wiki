### Maandag 25-11
Voor de les van maandag had ik veel tijd gestopt in het verbeteren van mijn code in verband met het filteren. 

## Filteren
### In de URL 
<img width="500" alt="Scherm­afbeelding 2024-11-27 om 19 50 57" src="https://github.com/user-attachments/assets/34446251-fbfc-4f66-8e24-e4c10909fea3"> In de URl van de API heb ik een limiet opgesteld van 1000. De offset selecteert de bladzijdes van de data. 

De bron waaraan ik de offset optie heb gevonden : https://dev.socrata.com/foundry/data.cdc.gov/8pt5-q6wp 

<img width="782" alt="Scherm­afbeelding 2024-11-27 om 19 56 22" src="https://github.com/user-attachments/assets/d610c0e2-6023-4236-953a-2850cbf2971c">

In de component > Main > import ik de functie "fetchPosts" uit de library. 

<img width="502" alt="Scherm­afbeelding 2024-11-27 om 19 53 01" src="https://github.com/user-attachments/assets/5ecb7096-8e94-43aa-9736-27221314fbdb">

***

### De Tijd_periode
Ik heb eerst de functie van de tijd_periode los van alles uitgewerkt. Dit was namelijk de eerste functie die ik heb uitgewerkt.
Ik heb kennis gehaald uit de voorbeeld opdrachten uit de eerste 3 weken.  

<img width="680" alt="Scherm­afbeelding 2024-11-27 om 20 15 34" src="https://github.com/user-attachments/assets/4611b07d-8b65-4793-8937-aee851949f57">

Oplossing voor het nieuwe updaten van gegevens.
<img width="330" alt="Scherm­afbeelding 2024-11-27 om 20 19 00" src="https://github.com/user-attachments/assets/fde4df2f-72a6-4cf3-922f-5126085e9593">
De bron : https://stackoverflow.com/questions/59231590/svelte-what-does-mean

***

### De state 
Als eerst ben ik de code gaan schrijven in codepen. Ik merkte dat als ik de code schreef in Vscode dat ik het vervelend vond als ik error kreeg in mijn console. Daarvoor heb ik gekozen voor Codepen. Ik ben gaan kijken naar de output van de API nadat de tijd was gefiltered, heb ik een voorbeeld dataAPIsetje gemaakt van 2 arrays zodat ik daarmee kon oefenen. 
<img width="526" alt="Scherm­afbeelding 2024-11-27 om 22 08 25" src="https://github.com/user-attachments/assets/80786fd3-e2ec-4ff1-b973-dcdafdfa1339">
<img width="550" alt="Scherm­afbeelding 2024-11-27 om 22 09 01" src="https://github.com/user-attachments/assets/8952e9fd-e405-4f1f-ae13-90319a9cd07d">
<img width="550" alt="Scherm­afbeelding 2024-11-27 om 22 09 57" src="https://github.com/user-attachments/assets/10fa9029-99ef-466b-999e-49c37d4feeef">

Daarna ben ik codepen alles gaan uitwerken. Ik heb voor ondersteuning soms wat gevraagd aan Chat.GPT om te kijken als ik ergens op vast liep. Verder heb ik zelf de code geschreven, want chat.gpt maakt gebruik van const en css styling in de html en dat is niet wat ik wil. Dus ik heb de code zelf herschreven en aangepast naar wat ik goed vond maar wel laten checken op fouten door chat. 

Uiteindelijk heb ik besloten om de code van state en Time filter samen te voegen in 1 functie, want anders zou ik code dubbel moeten schrijven. 

***

### Samenvoegen van 2 filters 
Het samenvoegen ging met veel errors, maar gelukkig is het gelukt! Dit heeft veel code gescheeld en hierdoor is de code ook efficienter.

<img width="744" alt="Scherm­afbeelding 2024-11-27 om 22 19 16" src="https://github.com/user-attachments/assets/b39b3dd9-b517-48b3-8520-89e6e7560515">


### De Index(persoon)
Deze code heeft mij veel tijd gekost. Ik kon maar niet bedenken hoe ik in mijn gefilterde data een array kon selecteren. Maar na lang dingen proberen en zoeken naar hoe ik het moest aanvragen, had ik het gevonden! Werken met index. Daarnaast heeft chat wel geholpen met het schrijven van deze code. Ik heb de code die is gegeven wel verder aangepast naar mijn huidige code die ik al had, maar anders was ik er nooit opgekomen.

<img width="530" alt="Scherm­afbeelding 2024-11-27 om 22 36 39" src="https://github.com/user-attachments/assets/eacbc34e-c9d3-473b-b51a-05104ea80056">


Bron index : https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf

Bron Chat.gpt opstellen code : https://chatgpt.com/share/67478f19-6e84-8000-a1fc-3d480dbd1c15
***

### Dinsdag 26-11
Dinsdag ben ik mijn onderzoek naar de radar chart verder gaan uitvoeren. Ik had een radar chart code (basis), maar doordat ik mijn code kapot had gemaakt vrijdag (werken met vercel) ben ik opnieuw moeten beginnen met de chart. Dit was uiteindelijk de beste keuze geweest omdat ik er laten achter ben gekomen dat ik in plaats van alleen de code van de radar chart, deze uiteindelijk wist te koppelen aan een functie en de punten erin kon tekenen. 

## Radar Chart
Stappenplan voor radar chart
* Onderzoek doen naar de basis van de radar chart
* Axis punten verbinden aan de results van de gefilterde data uit de API
* Onderzoek naar de kleur betekenissen van angst en depressie
* Kleuren toevoegen aan de radar chart, liefst linear gradient
* De kleur opacity verminderen van de vlakken
* Punten toevoegen aan de meetpunten

<img width="550" alt="Scherm­afbeelding 2024-11-27 om 22 41 57" src="https://github.com/user-attachments/assets/53227dbb-622d-4119-a7fe-367acec28ca9">

De linkjes heb ik vermeld bij de bronnen in de Readme!

***

### Basis code 
De basis van de radar chart heb ik door mijn onderzoek naar de chart wel begrepen. Het is een svg met cirkels, je werkt met axis punten die values hebben, de values kun je zelf aanpassen. Ik dacht eerst dat de radar chart alleen punten aannam tussen de 0 en 1 en dat ik voor mijn resultaten van mijn gefilterde array een formule moest schrijven om deze punten te gebruiken. Na veel error, het niet herkennen van mijn data (de NAN errors, geven aan dat de value niet gelezen kan worden als nummers), ben ik erachter gekomen dat ik natuurlijk ook zelf de punten in de radar chart een waarde kan geven. 

Ik heb alles geprobeerd om eerst de punten met de maxValue = 1 te krijgen. Is niet gelukt, ook chat kwam met de meest rare bevindingen. Maar na de juiste prompts te hebben gegeven, goed op te letten waar de fouten liggen bij chat, mijn code te hebben begrepen had ik mijn basis code vast staan. Wel zonder de werkende API. Als oefening om alles te laten werken, zorg ik ervoor dat ik een variabel heb aangemaakt die wel dezelfde structuur zou moeten hebben als mijn "echte" API zou geven .

Bron Chat.gpt code voor basis radar chart : https://chatgpt.com/share/67479563-e218-8000-8f8b-96dc05e6cc7c

Ik heb van alles geprobeerd met de styling van de radar chart, omdat ik des tijds dacht dat ik de punten van de API er makkelijk in kon laden. Ik ben toen meteen doorgegaan naar de styling. Achteraf gezien heeft mij dit heel veel tijd gekost, want ik heb toen alles opnieuw moeten schrijven en moeten uitvogelen! Maar hier een paar voorbeelden van wat ik heb uitgeprobeerd! Ik begon bij alleen een cirkel met een blauw vlak tot en met de min en maximale waarde (alleen dit kon niet uitgevoerd worden met de API, anders was het wel heel cool geweest!!)

<img width="300" alt="Scherm­afbeelding 2024-11-18 om 16 56 18" src="https://github.com/user-attachments/assets/7422ce4c-7e8d-4ef4-91d2-dc774c65b701">

<img width="300" alt="Scherm­afbeelding 2024-11-27 om 23 07 01" src="https://github.com/user-attachments/assets/f954efb6-4c69-4e83-ab62-d082d628f798">

<img width="300" alt="Scherm­afbeelding 2024-11-27 om 23 03 08" src="https://github.com/user-attachments/assets/82551a01-5481-4e9b-a3a1-ca504bae9d76">


***

### Axis punten binden aan results 
Dit was een punt in mijn project waar ik het meeste tegen aanliep. Ik had mijn filtercode in een los component en mijn radar chart component los. De bedoeling was om de gefilterde arrays te importeren in de radarchart.svelte en deze te laten tekenen. Ik ben een week bezig geweest, misschien wel langer & de axis punten op de radar chart zouden deze geimporteerde data tekenen. Ik heb alles geprobeerd om het exporteren en importeren te laten werken, maar niks lukte!

### Problemen met exporteren, importeren van data & deze te gebruiken voor de axis punten 
Wat heb ik gedaan om het op te lossen : 
* online onderzoek naar importeren en exporteren : https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/export & https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import (heeft niet gewerkt)
* Oefeningen van week 1 behandelde stof (heeft niet gewerkt)
* Om hulp gevraagd aan Lorenzo (heeft niet gewerkt)
* Meerdere keren aan Chat.GPT gevraagd (heeft niet gewerkt). Chat gaf meerdere opties voor import, je kunt gebruik maken van props of een store in library, heb alles uitgeprobeerd : https://chatgpt.com/share/67479a46-adec-8000-a133-26ad3265bbb5

Uiteindelijk heb ik het in de les voorgelegd aan Laura en toen kwamen wij tot de volgende bevindingen:
* Ik keek naar de verkeerde variabel, ik wilde SelectedPosts exporteren maar het moest Result1 en Result2 zijn.
* Alles geprobeerd met Result1 en Result2, niks heeft gewerkt 
* Tot de conclusie gekomen dat de radar chart in hetzelfde component moet als de filters. 

Bron chat.gpt : https://chatgpt.com/share/67479d0c-9468-8000-9442-50b1abcc9bfa

### kleuren + linear gradient + betekenissen 

Bron linear gradient : https://developer.mozilla.org/en-US/docs/Web/CSS/gradient/linear-gradient
https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_images/Using_CSS_gradients & https://linku.nl/kleurenpsychologie/

<img width="600" alt="Scherm­afbeelding 2024-11-27 om 23 34 51" src="https://github.com/user-attachments/assets/7268dca0-20b4-43b7-87d5-dbc3a118a2d1">

<img width="429" alt="Scherm­afbeelding 2024-11-27 om 23 35 22" src="https://github.com/user-attachments/assets/56272e06-ec72-41d0-8471-a71047002934">

<img width="600" alt="Scherm­afbeelding 2024-11-27 om 23 07 31" src="https://github.com/user-attachments/assets/02387178-79d9-4284-936a-f0da0105deeb">

Dit is ook meteen de code die laat zien dat er 2 vlakken worden getekend in de radar chart met verschillende kleuren, maar dan kom je op het volgende punt. Je kunt de vlakken niet goed vergelijken, want je kunt de vlakken eronder niet zien. Dit kreeg ik ook als feedback van mijn moeder, niet erg gebruiksvriendelijk dus dit heb ik aangepast! 

***

### kleur opacity
Voor opacity van de vlakken is er in de code bij paths 
<img width="527" alt="Scherm­afbeelding 2024-11-28 om 08 42 08" src="https://github.com/user-attachments/assets/8eb9a603-4f82-4f44-be62-d6e6baa5a402">
<img width="267" alt="Scherm­afbeelding 2024-11-28 om 08 42 36" src="https://github.com/user-attachments/assets/14edcd87-c7c8-4207-af93-78f201b07a60">

<img width="550" alt="Scherm­afbeelding 2024-11-27 om 23 44 07" src="https://github.com/user-attachments/assets/d9578788-abc9-43e5-8599-6d745b5a318e">

<img width="550" alt="Scherm­afbeelding 2024-11-27 om 23 42 37" src="https://github.com/user-attachments/assets/308a94d0-b8dc-4dc6-a288-f0e16aee25ca">

Voor opacity van de vlakken is er in de code bij paths heb ik .style("fill-opacity") die ervoor zorgt dat het vlak niet 100% zichtbaar is maar licht doorzichtig. Dit was een goede oplossing om de overlapte radar paths goed te kunnen zien, maar nog steeds vond ik het niet genoeg. Toen kwam ik met het idee om de punten van de radar chart te laten zien, want je ziet nu de vlakken maar ik vond de punten op de cirkels niet goed zichtbaar. Dit ben ik extra gaan toevoegen als styling. 

***

### Extra toevoegingen styling 
De extra dingen die ik heb toegevoegd: 
* automatische maxValue, deze code kijkt naar value en zorgt ervoor dat de code niet over de radarChart heen valt, want dit gebeurde wel. Deze code heeft het opgelost! 

<img width="516" alt="Scherm­afbeelding 2024-11-28 om 08 47 09" src="https://github.com/user-attachments/assets/6df0fba2-5d2d-411f-a996-c3487598bac7">

* Voor elk meetpunt op de radar chart komt er een cirkel zodat het meetpunt beter zichtbaar is. Dit is zowel voor data1 en data2 met dezelfde kleur keuzes.

<img width="505" alt="Scherm­afbeelding 2024-11-28 om 08 53 10" src="https://github.com/user-attachments/assets/59d234f8-cb4a-492b-8e02-fd0868e4e13e">

* Ik wilde ook dat de cirkels van de radar chart een waarde zouden hebben. Deze heb ik toegevoegd, het heet grid-label!
<img width="532" alt="Scherm­afbeelding 2024-11-28 om 09 00 54" src="https://github.com/user-attachments/assets/88b15709-c7da-41ee-bd6b-8633c58aa383">

* aanpassen aan de radar chart code, ik heb ervoor gezorgd dat de radar chart levels = 10; zijn inplaats van 5 want ik vond dit wat duidelijker met de waardes

<img width="600" alt="Scherm­afbeelding 2024-11-28 om 13 32 19" src="https://github.com/user-attachments/assets/f2f09672-4ddf-44a9-b4f6-48466e68c79a">
***


### Resultaat
Ik ben echt super blij met het eindresultaat. Het is precies zoals ik mij had voorgesteld. De gebruiker kan goed het verschil zien tussen persoon 1 en 2. De waardes van de punten ga ik met extra informatie nog meer uitleggen zodat dit extra duidelijk is. Maar ik ben zeker blij met het eind resultaat. Het heeft veel tijd en energie gekost, maar als het eenmaal is gelukt, is het echt super vet!


<img width="600" alt="Scherm­afbeelding 2024-11-28 om 13 32 19" src="https://github.com/user-attachments/assets/f2f09672-4ddf-44a9-b4f6-48466e68c79a">

<img width="1300" alt="Scherm­afbeelding 2024-11-28 om 13 34 02" src="https://github.com/user-attachments/assets/ccc48f3c-41dd-429f-888f-0435d9c45a23">


***

### Conclusie
De conclusie van mijn onderzoek is dat het zeker mogelijk is om meerdere resultaten te overlappen in een radar chart. Ook is het zeker mogelijk om dit te verbinden aan kleuren, dit zou ik juist aanbevelen! Wel is het handig om te werken met opacity als punten dicht bij elkaar liggen zodat ze elkaar niet bedekken. In mijn geval heb ik een oplossing gevonden voor als de punten te dicht bij elkaar liggen;
* opacity van de paths aanpasssen
* Meetpunten toevoegen aan de paths (ook met de juiste kleuren) zodat het duidelijker is waar de meetpunten zich bevinden
* waardes toevoegen aan de cirkels van de radar chart zodat deze ook meer inzichten geven aan de gegevens
* meer chart levels toevoegen, meer informatie



### Woensdag 27-11
Woensdag stond in het teken van de wiki en Readme gereedmaken. Ik heb in de weken mijn vooruitgang bijgehouden, maar de screenshots die ik heb genomen en de bronnen die ik had gebruikt, had ik nog niet goed genoteerd in de wiki zelf, wel los in mijn notities. 
Ook heb ik de feedback punten van de code review verwerkt. Ik ben meer comments gaan toevoegen, meer gaan stylen in css en ik ben mijn code nog gebruiksvriendelijker gaan maken. 

<img width="1251" alt="Scherm­afbeelding 2024-11-28 om 09 11 23" src="https://github.com/user-attachments/assets/d4d1fe7b-bc12-41d4-98d5-2cf21721803c">

<details>
  <summary>Readme installatie handleiding</summary>

#### Readme handleiding
Bron voor opstellen readme : https://www.reddit.com/r/webdev/comments/18sozpf/how_do_you_write_your_readmemd_or_docs_for_your/?tl=nl&rdt=64925


Readme handleiding bevat : 
- Projecttitel
- korte beschrijving van project
- mijn doelen van het project
- installatie (indien van toepassing) + gebruik
- hoe gaat het project verder 
- codestijl

</details>

### Donderdag 28-11
Donderdag is de laatste dag. De laatste dag dat ik nog wat toevoegingen kan toepassen. Ik ga ook vandaag mijn mapje opschonen. Ik heb namelijk een paar componenten in mijn code staan die niet actief zijn omdat:
* Of ik heb de componenten samengevoegd
* of het waren probeer componenten met oude code

<img width="192" alt="Scherm­afbeelding 2024-11-28 om 09 13 14" src="https://github.com/user-attachments/assets/94943d8c-bb66-4c1b-95b4-01544b9eb6a0">
<img width="194" alt="Scherm­afbeelding 2024-11-28 om 09 54 38" src="https://github.com/user-attachments/assets/4d0a1820-fa74-45e8-9744-1e76540eba47">

Na lang na te hebben gedacht heb ik uiteindelijk toch besloten om wat items toe te voegen aan mijn website. Ik moest nog de footer toevoegen en aangezien mijn API gegevens meegeeft van statistieken dacht ik dat het misschien wel handig was om de gebruiker extra te informeren over waar de punten voor staan.  In de footer heb ik dit toegevoegd 
<img width="1156" alt="Scherm­afbeelding 2024-11-28 om 11 30 33" src="https://github.com/user-attachments/assets/2dd14e3f-70e5-463a-94c4-f40dda73e162">
<img width="200" alt="Scherm­afbeelding 2024-11-28 om 11 32 08" src="https://github.com/user-attachments/assets/9764f786-45f4-4343-a236-26f8dbf60978">

Om de gebruiker nog meer te ondersteunen heb ik nog iets extra's toegevoegd om goed het verschil te laten zien tussen persoon 1 en persoon 2. Het is een legenda!


Ook heb ik in de functie van het genereren van de D3 chart nog een optie toegevoegd dat er een melding in de html code staat dat de gebruiker gegevens moet invullen voordat hij/zij de radar chart ziet. Dit was een belangrijk feedbackpunt naar de gebruiker want anders stond het raar als er niks was weergegeven. 

<img width="700" alt="Scherm­afbeelding 2024-11-28 om 11 33 17" src="https://github.com/user-attachments/assets/8d903cf2-4da7-412a-9954-d91a6cf1ebe9">


### Vrijdag 29-11
Vrijdag ben ik als eerste aan de beurt bij Laura. Om mij hierop te voorbereiden, moet ik mijn taken van donderdag allemaal afmaken. Het is de bedoeling vrijdag dat ik mijn code ga uitleggen, mijn werk laat zien en mijn onderzoek. Ik heb mijn onderzoek woensdag afgerond, mijn website ga ik donderdag finaliseren. 

