[python]: #python
[html]: #html
[sass]: #sass
[språk]: #språk

Her er de grunnleggende stilreglene som gjelder for de forskjellige programmeringsspråkene vi bruker. Disse reglene har blitt satt slik at vi lett kan lese hverandres kode, og fokusere på hva den gjør istedenfor formateringen. Disse reglene er ikke perfekte, og du må gjerne komme med forslag til endringer. Det viktigste er at alle følger de reglene som blir bestemt.

En ting som er felles for alle språkene er innrykk, eller indentation på engelsk. Python har veldig klare regler på dette som må følges for at koden skal fungere. Siden vi må gjøre det sånn i ett språk gjør vi det også i de andre. Regelen er altså myke innrykk med 4 mellomrom. Endre innstillingene i tekstredigeringsprogrammet dit til å gi det når du trykker på TAB, så trenger du ikke å gå rundt og huske på det.

Regler for kommentarer er også de samme for alle språk. Koden du skriver bør være selvforklarende, så kommentarer skal ikke forklare hvordan noe blir gjort, men hva og hvorfor, med mindre det er selvsagt. Kommentarer skal alltid skrives som fulle setninger med stor forbokstav, med mindre det første ordet er et variabelnavn eller liknende, da skal det stå slik det pleier. Hvis det er en kort kommentar trengs ikke punktum.

## Innhold
* [Python][]
* [SASS][]
* [Språk][]

# Python
Vi følger [PEP8](https://www.python.org/dev/peps/pep-0008/), som er pythons egen stilguide. Du trenger ikke å lese hele, men gjør deg kjent med reglene for de elementene du bruker ofte, og sjekk den hvis du prøver deg på noe du ikke er kjent med.

# Sass
* Filnavn
    * Sass-filer som importeres direkte i HTML begynner med en bokstav, f.eks. `member-list.scss`. Filer som importeres av andre sass-filer skal begynne med understrek, f.eks. `_fonts.scss`
    * Filnavn skal bare bestå av små tegn. Hvis det trengs flere ord skal bindestrek brukes mellom ordene
* Innrykk
    * Myke innrykk med 4 mellomrom. Les toppen av siden
    * Hver blokk (mellom to klammeparenteser) skal være rykket inn ett nivå
* Variabler
    * Hvis en verdi brukes flere steder, og de henger sammen, skal den flyttes til en variabel
    * Variabelnavn skal bare bestå av små tegn, med bindestrek istedenfor mellomrom
    * Navnet på en variabel skal umiddelbart forklare hva den gjør
    * Hvis filen er lang (mer enn ca. 100 linjer) skal alle ikke-trivielle verdier flyttes til variabler
    * Hvis en variabel brukes av flere filer skal alle variabler flyttes til en egen fil `_variabler.scss` i samme mappe, og importeres tilbake
    * Variabeldeklarasjoner skal samles på begynnelsen av filen, og de skal grupperes etter hva de gjelder for
* Mixin og arv
    * Mixins skal defineres først i fila, etter importering av filer
    * Elementer som blir arvet skal defineres etter mixins. Siden disse ligner på css-klasser skal det kommenteres at de blir arvet
    * `@extend` kommer før `@include`, som kommer før attributtene
    * Arv skal bare brukes hvis elementene er relatert, f.eks. ved at de gjør en liknende oppgave
    * Mixins må brukes hvis det trengs argumenter
    * Hvis du er usikker, bruk mixin
* Annet
    * Det skal være ett mellomrom mellom selector og begynnende klammeparentes `{`
    * Avsluttende klammeparentes `}` skal være på en egen linje. Linjen etter skal være blank med mindre den inneholder en annen `}`
    * Det skal være ett mellomrom etter kolon
    * Attributter kommer først, uten blanke linjer mellom med mindre det hjelper leselighet
    * Det skal være en blank linje mellom attributter og nestede elementer


# Språk
Siden programmeringsspråkene vi bruker for å utvikle nettsida er basert på engelsk, mens innholdet på sida er på norsk er det et lite dilemma å finne ut hvor grensa går.

En mulighet er å bruke så mye norsk som mulig; altså å la alle variabler og kommentarer o.l. være på norsk. Denne metoden har den ulempen at man ofte programmerer noe som ikke har direkte med innholdet å gjøre, eller man følger en oppskrift på engelsk, og da er det lett at engelske variabelnavn sniker seg inn. Dette fører altså fort til en blanding av norske og engelske navn.

En annen mulighet er å skrive alt på engelsk, og bruke djangos oversettelsessystem for å gjøre det om til norsk. Dette er en bedre løsning, men den har fortsatt noen ulemper, hovedsaklig at det er tungvint å bruke oversettelsessystemet når man bare har ett visningsspråk.

Den løsningen vi har valgt er en hybrid: Alle variabler, kommentarer, commit-beskjeder og grennavn skal skrives på engelsk. Alt som blir vist på siden (Hovedsaklig tekststrenger i koden og tekstblokker i sidemalene) skrives på norsk. Denne metoden har også noen problemer, hovedsaklig at det til tider er vanskelig å finne gode variabelnavn på engelsk (for eksempel ble 'styreverv' oversatt til 'board position', noe som ikke virker så naturlig). Vi føler likevel at dette er et bra kompromiss. Det vil også være mulig å endre dette i fremtiden, selv om det kan bli ganske tungvint å gjøre.