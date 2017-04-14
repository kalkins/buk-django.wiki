Sass er stilspråket som vi bruker til å designe utseende til nettsiden. Du bør ha grunnleggende kjennskap til CSS fra før. [Her](https://developer.mozilla.org/en-US/docs/Learn/CSS/Introduction_to_CSS) er en guide til CSS, og [her](https://www.codecademy.com/learn/web) er en interaktiv guide til både HTML og CSS.

For å bruke Sass må du installere ruby ([lenke for Windows](http://rubyinstaller.org/)) og [sette det opp](https://github.com/kalkins/buk-django/wiki/Kom-i-gang#sette-opp-ruby). Så må du kjøre kommandoen `compass watch` i bash, så blir Sass-filer automatisk kompilert når du gjør endringer på dem.

Et sammendrag av reglene for koding i Sass finnes [her](https://github.com/kalkins/buk-django/wiki/Kodestil#sass).

[hva er sass?]: #hva-er-sass
[spesielle funksjoner]: #spesielle-funksjoner
[importering]: #importering
[regler for importering]: #regler-for-importering
[variabler]: #variabler
[regler for variabler]: #regler-for-variabler
[nesting]: #nesting
[regler for nesting]: #regler-for-nesting
[mixin]: #mixin
[arv]: #arv

* [Hva er Sass?][]
* [Spesielle funksjoner][]
    * [Importering][]
        * [Regler for importering][]
    * [Variabler][]
        * [Regler for variabler][]
    * [Nesting][]
        * [Regler for nesting][]
    * [Mixin][]
    * [Arv][]

# Hva er Sass?
[Sass](http://sass-lang.com/) er en utvidelse av CSS. Når du har skrevet koden din i Sass blir den kompilert til vanlig CSS. Sass kan altså ikke gjøre noe du ikke kan gjøre i ren CSS, men den gjør ting mye enklere med blant annet støtte for nesting og variabler. Sass er også fullt kompatibel med CSS, så du kan skrive ren CSS i Sass filene hvis du heller vil det.


# Bruk av enheter
For at designet av nettsiden skal være konsistent på tvers av enheter skal alltid relative enheter brukes. Unntaket er bredden på kanter, der `px` er akseptabelt, og `0`, som er enhetsløst.

Hovedsaklig er det `rem` som skal brukes, siden det er konsistent over hele siden, men `em` er nok likevel mer brukt, mest av gammel vane. Problemet med `em` er at det er relativt til skriftstørrelsen der den brukes, så `1em` kan være forskjellig i `body` i `div.header`. `rem` er derimot relativt til skriftstørrelsen ved `html` elementet, og er derfor det samme overalt på siden.

I enkelte situasjoner vil andre relative enheter som `vh` og `vw`. Se [her](https://developer.mozilla.org/en-US/docs/Web/CSS/length) for detaljer om enhetene i CSS.


# Spesielle funksjoner
## Importering
Sass utvider CSS sin importering av filer ved at den setter filene sammen når de kompileres istedenfor å hente alle filene hver gang en bruker går inn på nettsiden. Vi bruker oppdeling og importering av Sass-filer til å holde hver fil kort og oversiktelig, og for å organisere dem i mapper etter hvilket element de påvirker. Dette gjør det mye lettere å finne koden som påvirker et bestemt element i steden for å grave gjennom en stor fil.

```sass
// header/_variables.scss

$header-font-color: #646;
```

```sass
// header/_header.scss

@import 'variables'

.header {
    color: $header-font-color;
}
```

```sass
// base.scss

@import 'header/header';

body {
    font: Helvetica;
}
```

Legg merke til at du ikke trenger å skrive hele filnavnet når du importerer en fil. Når disse filene blir kompilert vil `@import 'base/header` erstattet med innholdet i filen.

### Regler for importering
Filer som importeres av andre Sass-filer skal begynne med understrek, f.eks. `_header.scss`, mens filer som importeres i HTML ikke har det.

Alle importeringer skal komme på begynnelsen av filen. Rekkefølgen skal være fra mest grunnleggende, som alt som påvirker `body`, til mest høyliggende.

Alle filene i `base/static/base/css/` skal være delt opp så mye som mulig. Andre filer trenger ikke å deles opp, med mindre deler av koden skal brukes av flere filer.

Alle mindre filer som tar for seg en spesiell del av siden skal plasseres i en mappe med et navn som viser hvilken del av siden filene påvirker. Filene skal igjen deles i underkategorier, men trenger ikke å plasseres i undermapper. Hvis denne mappen inneholder flere filer skal det opprettes nye filer som importerer de filene som er nødvendig for forskjellige situasjoner. Det er disse filene som skal importeres av hovedfila. Dette gjør for å unngå alt for mange importeringer i hovedfila.

For et eksempel på hvordan dette kan gjøres, se `base/static/base/css/header/`.

## Variabler
Det er ofte man bruker samme verdi på forskjellige steder i et stilark, for eksempel med farger, tekst og størrelser på elementer. I vanlig CSS er det problematisk å endre disse verdiene fordi du må endre dem på hvert enkelt sted de har blitt brukt. I Sass har vi heldigvis variabler som lar oss lagre disse verdiene på ett sted, og så bruke variabelen der vi trenger den. Variabler opprettes slik:

```sass
$text-color: #358;
$font-stack: Helvetica, sans-serif;

body {
    font: $font-stack;
    color: $text-color;
}
```

Legg merke til at `$text-stack` inneholder flere verdier. En variabel kan inneholde alt som kan være på høyresiden av et utrykk. Se for eksempel hvordan man kan definere bredden på kanter:

```sass
$even-border: 4px;
$uneven-border: 2px 4px;
$crazy-border: 1px 20px 4px 0;

.box1 {
    border: $even-border; // This gets a 4px wide border all the way around
}

.box2 {
    border: $uneven-border; // This gets a 2px wide border at the top and bottom, and 4px left and right
}

.box3 {
    border: $crazy-border; // 1px on the top, 20px right, 4px down and no border at the left
}
```

Du kan også bruke matte når du definerer og bruker variabler. Hvis du adderer eller subtraherer må det gjøres med et tall med samme enhet, eller uten enhet. Hvis du ganger kan du bare ha enhet på ett av tallene, siden `4px * 2px = 8px*px`, som ikke er en gyldig enhet.

```sass
$base-value: 4px;
$double: $base-value * 2; // Equals 4px
$pluss-one: $base-value + 1; // Equals 5px
$alt-pluss-one: $base-value + 1px; // Equals 5px
$px-and-em: $base-value + 4em; // INVALID. You cannot use px and em in the same expression

body {
    width: $double - 3;
}
```

Hvis du deler må du også passe på enheter, men du må også passe på hvordan du bruker det. Deletegnet `/` betyr nemlig noe annet i CSS. Du kan altså ha verdien `4px/2px` som IKKE er lik `2px`, men er noe helt annet. Sass løser dette ved at den ser på `/` som deletegn bare hvis det utføres en Sass-operasjon i uttrykket. Se eksempler under.

```sass
$var: 4px;
$division1: 4px / 2px; // This is not seen as a division
$division2: $var / 2px; // Since we use a variable, it's seen as a devision
$division3: 4 + 4px / 2px; // Here we have a mathematical operation, so it's seen as a division
$division4: (4px/2px); // Uses parentheses, so it's a division
```

### Regler for variabler
Når samme verdi brukes flere steder, og det henger sammen, skal det brukes en variabel. For eksempel, hvis en boks skal holde nøyaktig 3 linjer med tekst lager du en variabel for teksthøyden og sier at boksen skal ha en høyde på tre ganger teksthøyden. Hvis en annen boks tilfeldigvis skal være like høy, men av en annen grunn, skal ikke denne basere seg på variabelen som bestemmer teksthøyden.

Alle variabler skal plasseres på toppen av dokumentet, etter importeringer. Hvis variablene kan eller skal brukes i flere filer skal de flyttes til en file `_variabler.scss` i den øverste mappen som har en fil som variabelen skal brukes i. Hvis en variabel brukes av flere apper, men ikke hører til spesielt i én app skal den ligge i base, og helst i en undermappe. Hvis det er en variabelfil i en mappe skal alle variabler i andre filer i mappen flyttes til denne filen. Variablene skal da grupperes etter bruksområde, og en kommentar skal beskrive hva hver gruppe gjør.

Variabler skal ha utvetydige navn som beskriver hva de gjør og hvor de brukes, f.eks. `$header-text-color` istedenfor `$text-color`. Alle variabler vil være tilgjengelige i alle filer, så det er viktig med unike navn. Alle navn skal inneholde bare små bokstaver, men bindestrek istedenfor mellomrom. Variabelnavn skal være på engelsk. Hvis det er et norsk ord som ikke kan oversettes skal hele navnet være på norsk, ikke bare ordet.

## Nesting
Sass tillater nesting for å unngå gjenntagelse av regler.

```sass
.header {
    font: Helvetica;

    .nav {
        color: #546;
    }
}
```

Ved kompilering blir dette omgjort til følgende CSS:

```css
.header {
    font: Helvetica;
}

.header .nav {
    color: #546;
}
```

Nesting gjør altså at vi kan skrive kortere og enklere kode, og det er lett å forstå hva som skjer når du ser koden.

Du kan også bruke nesting med mer avanserte regler:

```sass
.header > div {
    font: Helvetica;

    &:hover {
        font-style: italic;

        a {
            color: #259;
        }
    }

    > a {
        color: #641;

        ~ div {
            display: inline-block;
        }
    }
}
```

Som blir kompilert til:

```css
.header > div {
    font: Helvetica;
}

.header > div:hover {
    font-style: italic;
}

.header > div:hover a {
    color: #259;
}

.header > div > a {
    color: #641;
}

.header > div > a ~ div {
    display: inline-block;
}
```

Merk at for å bruke f.eks. `:hover`, `:checked` eller `::after` med nesting må det plasseres en `&` foran.

Dette er ikke et eksempel på god kode, men den viser hvordan nesting kan brukes.

### Regler for nesting
Nesting skal brukes for å forenkle css-regler, og det skal brukes overalt der det kan. Hvis du ser at du skriver den samme regelen flere ganger med bare små endringer kan det sannsynligvis nestes. Men selv om nesting er bra skal det ikke gjøres for mye. F.eks. hvis du har en klasse `.header` som bare brukes på ett sted, eller der stedet den brukes ikke påvirker utseende, skal denne ikke plasseres inni en annen blokk. Hvis du har mer enn 5 nivåer med nesting bør du tenke ut en annen måte å gjøre det på.

Nesting skal komme etter attributter, og de skal sorteres etter slik at regler som påvirker dette elementet, som `&:hover`, kommer først, så søsken, så barn osv.

## Mixin
En mixin lar deg bruke den samme koden i flere forskjellige elementer.

```sass
@mixin simple-border {
    border: 1px solid black;
}

@mixin border-radius($radius) {
    -webkit-border-radius: $radius;
    -moz-border-radius: $radius;
    -ms-border-radius: $radius;
    border-radius: $radius;
}

.box {
    @include simple-border;
    @include border-radius(10px);
}
```

Dette kompileres til:

```css
.box {
    border: 1px solid black;
    -webkit-border-radius: 10px;
    -moz-border-radius: 10px;
    -ms-border-radius: 10px;
    border-radius: 10px;
}
```

En mixin ligner altså på en funksjon i et programmeringsspråk, og den kan ta ingen, én, eller flere argumenter. En mixin kan være så avansert som du vil, og kan inneholde blant annet nesting.

Mixins skal brukes når de samme linjene med kode brukes flere steder, og disse linjene henger sammen. Inkluderinger av mixins skal skje før attributtene defineres.

## Arv
Arv ligner på mixins, men det er noen viktige forskjeller. La oss ta et eksempel:

```sass
.message {
    border: 1px solid #ccc;
    padding: 10px;
    color: #333;
}

.success {
    @extend .message;
    border-color: green;
}

.error {
    @extend .message;
    border-color: red;
}

.warning {
    @extend .message;
    border-color: yellow;
}
```

Som kompileres til:

```css
.message, .success, .error, .warning {
    border: 1px solid #cccccc;
    padding: 10px;
    color: #333;
}

.success {
    border-color: green;
}

.error {
    border-color: red;
}

.warning {
    border-color: yellow;
}
```

Arv oppfører seg altså som en css-klasse, men du trenger ikke å gi klassen `.message` til et HTML-element for at den skal virke.

Hovedforskjellene på mixin og arv er at mixin kan ta argumenter, mens arv tar mindre plass. Regelen er at arv bare skal brukes hvis elementene er relaterte til hverandre, altså at de er søsken som arver egenskaper fra en felles opprinnelse. Mixins skal brukes hvis det trengs argumenter, eller hvis elementene ikke er relaterte.