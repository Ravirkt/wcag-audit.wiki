# Website
De website die ik gekozen heb is [ptboxing.nl](https://www.ptboxing.nl/).

starten van lighthouse test: ![Screenshot 2024-10-15 at 16 14 45](https://github.com/user-attachments/assets/936866d7-be13-4459-aa6c-7af5bc198d27)

Score: ![Screenshot 2024-10-15 at 16 16 11](https://github.com/user-attachments/assets/29d7aa81-7bb2-43da-8f18-1902a4ab0f54)

---------------------------------------------------------------------

# Testrapport

**probleem 1: ** <br>
ARIA (Elements with role="dialog" or role="alertdialog" do not have accessible names)

Deze melding betekent dat de dialog of alertdialog geen toegankelijke naam hebben. Dit probleem kan ervoor zorgen dat screenreaders het element niet goed kunnen identificeren of beschrijven aan gebruikers die een visuele beperking hebben.

**Oplossing:**
Een aantal scenario's kunnen dit probleem veroorzaken. het kunnen de volgende punten zijn:


// een lege id<br>
`<div role="dialog" id="empty"></div>`

// aria-label is niet ingevuld<br>
`<div role="alertdialog" id="alempty" aria-label=""></div>`

// De ingevulde waarde bij aria-labelledby bestaat niet<br>
`<div role="dialog" id="albmissing" aria-labelledby="nonexistent"></div>`


**Probleem 2:**<br>
Links do not have a discernible name

Deze melding betekent dat er href links zijn die geen goed beschrijvende naam hebben. Dit zorgt ervoor dat mensen met een screenreader niet zullen begrijpen waar de link naartoe lijdt of begrijpen waarom je wordt doorverwezen.

**Oplossing:**<br>
Om dit probleem te voorkomen is het belangrijk dat de href linken een duidelijke naam hebben die duidelijk maakt waarnaar je wordt toe geleid.


bijvoorbeeld: <pre><code>`<a href="Linkedin" aria-label="Ga naar het linkedin profiel van jane doe.">Link</a>`</pre></code>

De naam van de href kun je doorgeven in het attribuut "aria-label".

**Probleem 3:**<br> 
Heading elements are not in a sequentially-descending order

Meer uitleg:
[Deque University - Heading Order](https://dequeuniversity.com/rules/axe/4.8/heading-order)

Dit betekent dat de headings die zijn gebruikt niet in de hiërarchische volgorde is gebruikt. Dit kan bij gebruikers die screen readers gebruiken onduidelijkheid veroorzaken op de hiërarchie.

`<h1>heading1</h1>`<br>
`<h3>heading3</h3>`
`<h2>heading2</h2>`

**Oplossing:**<br>
De headings moeten in chronologische volgorde structuur aanbrengen op de pagina. Dit doe je door `<h1>` tot `<h6>` tags van elementen in een aflopende volgorde. moet staan.

`<h1>heading1</h1>`<br>
`<h2>heading3</h2>`
`<h3>heading2</h3>`

**Probleem 4:**<br>
<video> elements contain a <track> element with [kind="captions"]

Meer uitleg:<br>
[Deque University - Video Caption](https://dequeuniversity.com/rules/axe/4.1/video-caption)

Dit betekend dat de video-elementen een track-element heeft voor captions. Hiermee kun je voor gebruikers met gehoorproblemen visueel duidelijk maken wat er gezegd worden en wat voor geluiden er gemaakt worden, zoals: achtergrondgeluiden, muziek en wat de mensen zeggen.

Als je captions wilt toevoegen aan je video moet je de `<track>` element gebruiken met de volgende attributen;

Kind: geeft het soort output aan;
src: geeft de bron van het bestand met de caption aan;
srclang: geeft de taal aan van de captions;
label: een naam of beschrijving van deze optie;


**Oplossing:**<br>
In dit geval denk ik dat er veel oorzaken kunnen zijn voor dit probleem, waaronder:
- De src file van de captions zijn niet goed;
- De srclang is niet ingevuld of verkeerd ingevuld.
- De video heeft geen `<track>` tag.
- De kind is verkeerd of niet ingevuld.

de bovenstaande punten zouden moeten worden gecontroleerd.

# Geslaagde tests
Dit is een overzicht van alle geslaagde tests.

1. [aria-*] attributes match their roles
Dit geeft aan dat de aria-attributen die je hebt gebruikt op een element correct overeenkomen met de rol die je aan dat element hebt toegekend. Dit maakt het duidelijk voor screenreaders.

2. [aria-hidden="true"] is not present on the document <body>
Dit betekend dat [aria-hidden="true"] niet is gebruikt in de body. Dit is goed omdat het anders toegankelijkheid van bijvoorbeeld screenreaders zou kunnen beperken.

3. [role]s have all required [aria-*] attributes
Dit betekend dat alle elemente met een role attribuut ook een aria attribuut hebben die juist is ingesteld.

4. [aria-*] attributes have valid values
Dit geeft aan dat alle aria attributen juist ingesteld zijn.

5. [aria-*] attributes are valid and not misspelled
Dit betekend dat alle aria attributen juist zijn ingesteld en juist zijn geschreven.

6. Buttons have an accessible name
Alle knoppen hebben een duidelijk beschrijvende naam.

7. Image elements have [alt] attributes
Dit betekend dat alle images de alt attribuut hebben. Als de image op een of andere manier niet weergegeven kan worden. zal de beschrijving in de alt attribuut zichtbaar worden. Dit wordt ook gebruikt voor screenreaders.

8. [user-scalable="no"] is not used in the <meta name="viewport"> element and the [maximum-scale] attribute is not less than 5.

Dit betekend dat [user-scalable="no"] niet is gebruikt. Dit zorgt ervoor dat de gebruiker kan in en uitzoomen. Dus heel handig voor mensen met een visuele beperking. [maximum-scale] is not less than 5 betel

9. button, link, and menuitem elements have accessible names
Dit betekend dat de namen van de buttons, links en menu items goed zijn benaamd, waardoor de toegankelijkheid voor externe hulpbronnen, bijvoorbeeld een screenreader.

10. ARIA attributes are used as specified for the element's role
Dit betekend dat de aria atributten overeenkomen met de rol van de elementen.

11. [aria-hidden="true"] elements do not contain focusable descendents
Dit geeft aan dat [aria-hidden="true"] niet is gebruikt op elementen waarop je focus kan zetten bijvoorbeeld buttons en href linken. Dit maakt mogelijk dat bijvoorbeeld screenreaders toegelijk zijn voor deze elementen.

12. Background and foreground colors have a sufficient contrast ratio
Dit betekend dat de kleuren contrast van de background en elemente een duidelijke contrast hebben. Dit is toegankelijk voor gebruikers met een visuelle beperking.

13. Document has a <title> element
Dit betekend dat de pagina's een titel hebben. Zo kunnen bijvoorbeeld zoekmachines de pagina beter vinden. Ook voor gebruikers met een screenreaders kunnen weten op welke pagina ze zich bevinden.

14. <frame> or <iframe> elements have a title
Dit betekend dat de iframe elementen een titel hebben. Dit maakt voor gebruikers met een screenreader duidelijk wat het element is.

15. <html> element has a [lang] attribute
Dit geeft aan dat de html pagina een lang attribuut heeft. Dit geeft de taal op de pagina weer. Dit is ook weer goed voor screenreaders.

16. <html> element has a valid value for its [lang] attribute
Dit betekend dat de taal die gebruikt is in de lang attribuut overeenkomt met de taal op de pagina en de benamingen etc.. van bijvoorbeeld namen.

17. Form elements have associated labels
Dit betekend dat de invulvelden de juiste labels hebben voor elk invulveld. Dit zorgt ervoor dat screenreaders weten welke label hoort bij elke invulveld. Zo weet de gebruiker welke waarde er ingevuld moet worden in het veld.

18. Links are distinguishable without relying on color.
Dit betekend dat linkjes te onderscheiden zijn van bijvoorbeeld tekst. Niet alleen door kleur maar kan bijvoorbeeld ook visueel door hover effecten of onderstrepen.

19. Lists contain only <li> elements and script supporting elements (<script> and <template>).
Dit betekend dat een list alleen li bevat en geen andere elemente. Het mag wel script elementen hebben.

20. List items (<li>) are contained within <ul>, <ol> or <menu> parent elements
Dit betekend dat list item nested zitten in een ul, ol of menu.

21. No element has a [tabindex] value greater than 0
Dit betekend dat de je elementen kunt selecteren met de tab-toets. De waarde nul in geval betekend dat selecteren met tab gaat via boven naar beneden.

22. Touch targets have sufficient size and spacing.
Dit betekend dat interactieve elementen groot genoeg zijn voor bijvoorbeeld touchscreen devices. Dat je er gemakkelijk op kunt drukken met je vinger.

23. Image elements do not have [alt] attributes that are redundant text.
Dit betekend dat de beschrijving in de alt redundant is. Het geen herhaalde tekst maar is uniek aan de afbeelding.


# Handmatige tests


