Sass er stilspråket som vi bruker til å designe utseende til nettsiden. Du bør ha grunnleggende kjennskap til CSS fra før. [Her](https://developer.mozilla.org/en-US/docs/Learn/CSS/Introduction_to_CSS) er en guide til CSS, og [her](https://www.codecademy.com/learn/web) er en interaktiv guide til både HTML og CSS.

For å bruke Sass må du installere ruby ([lenke for Windows](http://rubyinstaller.org/)) og [sette det opp](https://github.com/kalkins/buk-django/wiki/Kom-i-gang#sette-opp-ruby). Så må du kjøre kommandoen `compass watch` i bash, så blir Sass-filer automatisk kompilert når du gjør endringer på dem.

[hva er sass?]: #hva-er-sass
[spesielle funksjoner]: #spesielle-funksjoner
[variabler]: #variabler
[regler for variabler]: #regler-for-variabler

* [Hva er Sass?][]
* [Spesielle funksjoner][]
    * [Variabler][]
        * [Regler for variabler][]

# Hva er Sass?
[Sass](http://sass-lang.com/) er en utvidelse av CSS. Når du har skrevet koden din i Sass blir den kompilert til vanlig CSS. Sass kan altså ikke gjøre noe du ikke kan gjøre i ren CSS, men den gjør ting mye enklere med blant annet støtte for nesting og variabler. Sass er også fullt kompatibel med CSS, så du kan skrive ren CSS i Sass filene hvis du heller vil det.


# Spesielle funksjoner
Dette er noen av de viktigste funksjonene du får i Sass, som du ikke har i CSS.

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