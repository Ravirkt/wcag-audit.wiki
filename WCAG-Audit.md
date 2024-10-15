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


**Probleem 2:** 
Links do not have a discernible name

Deze melding betekent dat er href links zijn die geen goed beschrijvende naam hebben. Dit zorgt ervoor dat mensen met een screenreader niet zullen begrijpen waar de link naartoe lijdt of begrijpen waarom je wordt doorverwezen.

**Oplossing:**
Om dit probleem te voorkomen is het belangrijk dat de href linken een duidelijke naam hebben die duidelijk maakt waarnaar je wordt toe geleid.


bijvoorbeeld: <pre><code>`<a href="Linkedin" aria-label="Ga naar het linkedin profiel van jane doe.">Link</a>`</pre></code>

De naam van de href kun je doorgeven in het attribuut "aria-label".

**Probleem 3:** 
Heading elements are not in a sequentially-descending order

Meer uitleg:
[Deque University - Heading Order](https://dequeuniversity.com/rules/axe/4.8/heading-order)

Dit betekent dat de headings die zijn gebruikt niet in de hiërarchische volgorde is gebruikt. Dit kan bij gebruikers die screen readers gebruiken onduidelijkheid veroorzaken op de hiërarchie.

`<h1>heading1</h1>`
`<h3>heading3</h3>`
`<h2>heading2</h2>`

**Oplossing:**
De headings moeten in chronologische volgorde structuur aanbrengen op de pagina. Dit doe je door `<h1>` tot `<h6>` tags van elementen in een aflopende volgorde. moet staan.

`<h1>heading1</h1>
<h2>heading3</h2>
<h3>heading2</h3>`



 













