### Maandag 11-11
Tijdens deze les is er besproken wat de eisen zijn voor het technisch onderzoek. 
Het onderzoek moet een onderzoeksvraag bevatten, hypothese en een conclusie. 

Ik ben in deze les een stappenplan gaan maken over hoe ik mijn onderzoek ga uitvoeren. In de eerste 3 weken heb ik veel geleerd over API linken, werken met filters, svelte, D3, data joins, scales, werken met axes & ticks. Maar nu is het echt tijd dat ik er druk onder ga zetten en dat ik echt moet beginnen om dingen te laten werken!
## Stappenplan van aanpak 
Ik ben al begonnen met het stappenplan, maar ik heb alle punten opgeschreven zodat het voor mij duidelijk was wat de volgende stap was!

Het stappenplan:
1) API gevonden, API begrijpen, API linken aan svelte (map)
2) D3 chart uitkiezen die het beste past bij mijn onderzoek, deze keuze onderbouwen
3) D3 koppelen met de svelte map, componenten aanmaken
4) Werken met scales, kijken om de D3 component verder uit te werken
5) filter opties toevoegen
6) filter opties werkende maken & koppelen aan de D3
7) Product (volledig met alle filters in de D3 component) uitwerken
8) styling toevoegen aan het gemaakte product tot nu toe
9) onderzoek bijhouden
10) product afmaken, zorgen dat de code clean is en geen foutmeldingen



<details>
  <summary> API linken & werkende maken </summary>

### De API die ik ga gebruiken
De link naar de API : https://data.cdc.gov/NCHS/Indicators-of-Anxiety-or-Depression-Based-on-Repor/8pt5-q6wp/about_data
De API is dynamisch, de dataset is online vanaf 2020 en wordt sinds dat jaar elke time periode geupdate!

Het onderwerp van de API gaat over de mentale gevolgen van Covid-19 in Amerikaanse huishoudens. 
De uitgever is Nationaal Centrum voor Gezondheidsstatistieken 

### API inladen 
Ik ga de API gebruiken, alleen ik loop tegen 1 probleem aan. De API bestaat uit 16.794 rows, maar ik kan maar 1000 rows inladen. 
Door deze keuze moet ik specifieke data gaan inladen die ik wil gebruiken. 

Link : https://support.socrata.com/hc/en-us/articles/202949268-How-to-query-more-than-1000-rows-of-a-dataset > Door gebruik te maken van $limit, kun je een limiet stellen aan de hoeveelheid rows die gaan worden weergegeven. 

#### Wat ging er fout bij inladen API + oplossing
De API inladen ging niet volledig foutloos. Als eerst heb ik de opdracht uit week1 Datafetch opnieuw doorgenomen. De code die ik hier had geschreven was javascript. In de les had ik aangenomen dat je componenten aanmaakt in svelte, hierin maakte ik de fout om js in svelte te schrijven zonder de tag <script> te hebben gebruikt. Ook kwam ik er later achter dat als ik data zou willen gebruiken, moet ik "onmount" toepassen. 

Hoe ben ik hierachter gekomen? 
Ik ben dataFetch opnieuw gaan doornemen. Heb ik alles goed doorgelopen? Nee, ik was vergeten de js bestand te linken met de Html. Een heel klein foutje wat een grote impact heeft. Ik heb de Svelte pages verwijderd, heb 2 nieuwe js bestanden aangemaakt, heb deze correct gelinkt en de API werd juist ingeladen ✅
  
</details>


<details>
  <summary>API begrijpen</summary>

***
De API bestaat uit 14 Columns
1) indicator : (als er extra tijd is, onderzoek doen naar welke symptomen hieronder vallen)
- Symptoms of Anxiety Disorder
- Symptoms of Anxiety Disorder or Depressive Disorder
- Symptoms of Depressive Disorder

2) Group : 
- by age
- by sex
- by education
- by race/hispanic ethnicity 
- by state
- by national estimate

3)
4) 
5)
6)
7)
8)
9)
10)
11)
12)
13)
14)

</details>

### Dinsdag 12-11

<details>
  <summary>Myapp koppelen aan Github desktop</summary>
Op maandag kwam ik erachter dat ik mijn repo niet had gekoppeld aan het mapje waarin mijn code stond. Mijn doel was op deze te koppelen, dus dit ben ik gaan uitzoeken. 

De stappen die ik heb uitgevoerd: 
- Vorige project removen uit Github Desktop (dit heb ik wel eerst opgezocht, want wist niet dat dit moest + ik wilde geen gegevens kwijtraken, maar met remove raakte ik niks kwijt. 
- In Github Desktop kan je een bestand openen, in bestanden kan je dan iets selecteren. Ik heb toen mijn Myapp geselecteerd, een repo aangemaakt
- nieuwe repo aangemaakt, wiki aangevuld met informatie die ik al had geschreven, bestanden gepublished & mijn repo op public gezet!
  
</details>


<details>
  <summary>D3 radar chart toevoegen</summary>
 
Voor radar chart toevoegen, ben ik onderzoek gaan doen naar radar charts die worden aangeboden op D3. 
In het begin van het onderzoek ben ik erachter gekomen dat een andere naam voor een radar chart = Spider chart. 
Alleen mijn visuele was niet gericht op een radar chart met cirkels maar hier kwam ik wel op uit. 

Misschien nog een punt om later te verbeteren!

***
Als eerst had ik een een spider chart gevonden in de D3 gallery > https://d3-graph-gallery.com/spider.html
Ik was van plan om de radar te gebruiken die werd aangeboden > https://gist.github.com/nbremer/21746a9668ffdf6d8242 > alleen toen ik de code kopieerde en in myApp had gezet, kwam ik erachter dat de code oud was. Ik heb geprobeerd om ChatGPT de code te laten herschrijven, maar dit werd voor mij heel onoverzichtelijk. 

*** nieuwe poging
Ik ben opnieuw begonnen. Ik heb ChatGPT een verzoek gestuurd op een radar chart van D3 op te stellen. Ik heb deze code gekopieerd, heb ervoor gezorgd dat alles goed was gelinkt, werd geïmporteerd zodat het zou werken en het is gelukt! Ik kreeg een mini radar chart te zien. 
Maar de code? Begrijp ik het? En hoe kan ik het gaan aanpassen naar mijn verwachtingen?

*** D3 radar chart aanpassingen 
Het eerste wat mij opviel aan de radar chart was de grootte!




</details>

### Vrijdag 15-11
Deze les ben ik begonnen met het filteren. Het is mij gelukt om een code te schrijven die de states filters. 
Mijn ultieme doel is om de gegevens in een radar chart te zetten. Ik wil dat mensen per state (in een time periode) (moet nog uitzoeken welke) (misschien kan ik later kiezen dat je deze 2 vergelijkt) Maar dat ze zelf filters kunnen toepassen en kunnen zien hoe dit de visualisatie verandert. Ook wil ik werken met kleuren zodat dit voor zich spreekt. 

Mijn plan na school was om wel echt een grote stap te zetten in mijn website zodat ik goed voorbereid zou zijn voor de evaluatie volgende week. 

<details>
  <summary> Vrijdag na school </summary>
Als eerst ben ik mij gaan focussen op +page.svelte, ik heb geen voorkennis met svelte,
 dus hier wilde ik mij meer gaan verdiepen. 
</details>

</details>
