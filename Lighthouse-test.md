Ik heb een Lighthouse test gedaan om te onderzoeken wat de performance is van de site Pinterest. De site heeft een performance van 55, wat natuurlijk niet heel goed is. Het zou richting de 100 moeten gaan.

<img width="341" alt="image" src="https://github.com/saschavanvliet/break-the-web/assets/144007519/44e85d9f-cbc7-4288-b1be-33f2f9dc4655">

Prestatietestscores worden vaak beïnvloed door verschillende factoren, waaronder de complexiteit van de website, de optimalisatie van de code, de serverrespons en andere technische aspecten. De belangrijkste redenen waarom Pinterest zo'n lage score heeft zijn de volgende:

- Grote hoeveelheid inhoud: Pinterest staat bekend om zijn enorme hoeveelheid afbeeldingen en inhoud. Als de website veel afbeeldingen en andere media bevat, kan dit de laadtijd van de pagina vertragen en de prestaties negatief beïnvloeden.
- Gebruik van externe bronnen: Als Pinterest veel externe bronnen zoals scripts, stijlbladen of afbeeldingen van derden laadt, kan dit de prestaties beïnvloeden, vooral als deze bronnen traag laden of veel verzoeken vereisen.
- Ongeoptimaliseerde code: Slecht geoptimaliseerde code, zoals onnodige JavaScript of CSS, kan de laadtijd van de pagina vertragen en de algehele prestaties verminderen.
- Serverrespons: De responstijd van de servers van Pinterest kan invloed hebben op de prestaties van de website. Als de servers langzaam reageren op verzoeken, kan dit de laadtijd van de pagina vertragen.
- Apparaat en netwerkverbinding: De prestatietestscores kunnen ook variëren afhankelijk van het apparaat en de netwerkverbinding die wordt gebruikt om de website te openen. Een snelle internetverbinding en een krachtig apparaat zullen over het algemeen betere prestaties laten zien dan een trage verbinding of een oudere apparaat.

<img width="339" alt="image" src="https://github.com/saschavanvliet/break-the-web/assets/144007519/a7118440-e4d8-4618-b2ad-8e22c020f534">

<img width="344" alt="image" src="https://github.com/saschavanvliet/break-the-web/assets/144007519/d61e440e-4dea-4554-a836-43cb249048e1">

<img width="341" alt="image" src="https://github.com/saschavanvliet/break-the-web/assets/144007519/9d5958d6-6454-4aa0-b7ef-990d0b89dfc8">

<img width="343" alt="image" src="https://github.com/saschavanvliet/break-the-web/assets/144007519/0a06294a-0ebd-46a3-beb5-cebdc6b1c595">

Hier zie je per punt wat er niet goed is aan de performance:

- JavaScript-uitvoeringstijd verminderen: Momenteel duurt het uitvoeren van JavaScript 5,8 seconden. Dit kan worden verminderd om de paginalaadprestaties te verbeteren.
- Minimaliseer werk op de hoofdthread: Er wordt momenteel 8,1 seconden besteed aan taken op de hoofdthread van de browser, wat de responsiviteit van de pagina kan vertragen. Dit moet worden verminderd.
- Gebruik next-gen formaten voor afbeeldingen: Het gebruik van moderne afbeeldingsformaten kan de paginagrootte verminderen en de laadtijd verkorten met een mogelijke besparing van 425 KiB.
- Elimineer render-blocking resources: Het elimineren van bronnen die het renderen van de pagina vertragen, kan de laadtijd verbeteren met een mogelijke besparing van 80 milliseconden.
- Afbeeldingen op de juiste grootte gebruiken: Het optimaliseren van de grootte van afbeeldingen kan de paginagrootte verminderen met een mogelijke besparing van 214 KiB.
- Voorkom het herstellen van de back/forward cache: Er zijn 3 redenen waarom de back/forward cache niet kan worden hersteld. Dit kan de gebruikerservaring negatief beïnvloeden.
- JavaScript minimaliseren: Door JavaScript te minimaliseren, kan de paginagrootte worden verminderd met een mogelijke besparing van 187 KiB.
- Efficiënte caching van statische bronnen: Optimaliseer het cachebeleid voor statische bronnen om de laadtijd te verkorten.
- Uitgestelde afbeeldingen buiten het scherm: Het uitstellen van het laden van afbeeldingen buiten het zicht kan de paginagrootte verminderen met een mogelijke besparing van 13 KiB.
- Efficiënte codering van afbeeldingen: Door afbeeldingen efficiënter te coderen, kan de paginagrootte worden verminderd met een mogelijke besparing van 6 KiB.
- Verwijderen van ongebruikte JavaScript: Het verwijderen van ongebruikte JavaScript-code kan de paginagrootte verminderen met een mogelijke besparing van 1.808 KiB.
- Vermijd grote netwerkpakketten: Grote netwerkpakketten kunnen de laadtijd vertragen. Er moet worden gekeken naar manieren om de netwerkpakketten te verkleinen.
- Vermijd lange taken op de hoofdthread: Lange taken op de hoofdthread kunnen de paginalaadprestaties verminderen. Er zijn momenteel 20 lange taken gevonden die moeten worden aangepakt.
- Korte initiële serverresponstijd: De initiële serverresponstijd is kort met 380 milliseconden, wat gunstig is voor de paginalaadprestaties.
- Voorkom grote lay-outverschuivingen: Grote lay-outverschuivingen kunnen de gebruikerservaring verstoren. Er zijn momenteel 4 gevonden die moeten worden aangepakt.
- Vermijd een overdreven DOM-grootte: Een grote DOM-grootte kan de prestaties van de pagina verminderen. Er zijn momenteel 585 elementen op de pagina.
- Gebruikers Timing-markeringen en metingen: Er zijn 11 gebruikerstiming-markeringen en -metingen beschikbaar voor verdere analyse van de paginaprestaties.
- Vermijd het ketenen van kritieke verzoeken: Het ketenen van kritieke verzoeken kan de paginalaadprestaties verminderen. Er zijn momenteel 39 ketens gevonden die moeten worden aangepakt.
- Minimaliseer het gebruik van externe partijen: Het gebruik van externe partijen kan de paginalaadprestaties verminderen. Het externe codeblok blokkeerde de hoofdthread gedurende 0 milliseconden.
