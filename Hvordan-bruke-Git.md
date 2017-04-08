Dette er en grunnleggende introduksjon til Git og Github, og skal inkludere alt du trenger til dette prosjektet.

Hvis du kan Git fra før bør du likevel lese om [Commit-beskjeder][], [Hente siste versjon fra Github][] og [Laste opp til Github][] for
å se den spesielle fremgangsmåten for dette prosjektet.

# Innhold

<!-- Definer alle lenker til overskrifter her -->
[hva er git og github]: #hva-er-git-og-github
[commit]: #commit
[hvordan utføre en commit]: #hvordan-utføre-en-commit
[commit-beskjeder]: #commit-beskjeder
[branching]: #branching
[stash]: #stash
[hvordan opprette en ny gren]: #hvordan-opprette-en-ny-gren
[hente siste versjon fra github]: #hente-siste-versjon-fra-github
[laste opp til github]: #laste-opp-til-github

* [Hva er Git og Github][]
* [Commit][]
    * [Hvordan utføre en commit][]
    * [Commit-beskjeder][]
* [Branching][]
    * [Hvordan opprette en ny gren][]
* [Stash][]
* [Hente siste versjon fra Github][]
* [Laste opp til Github][]


# Hva er Git og Github
Git er et mye brukt versjonskontrollsystem, som vil si at du lagrer prosjektet i mange versjoner, istedenfor bare den nyeste. Dette gjør at man når som helst kan gå tilbake til, eller sammenlikne med, en tidligere versjon av koden.

Git baserer seg på grener (branch), som gjør at man kan jobbe med forskjellige ting sammtidig. Man kan altså
jobbe med en funksjon i en gren mens man fikser en feil i en annen, uten at endringene i den ene påvirker den andre.
Når begge grenene er ferdige kan de slås sammen.

Github er en nettside der man laster opp Git repositories (prosjekter, ofte forkortet til repos), og deler dem med andre.


# Commit
Når du gjør en commit lagrer du endringene du har gjort til repoet. Hver commit viser da til et trinn i utviklingen av programmet. En commit skal helst være så liten som mulig, men hver commit skal kunne fungere hvis man går tilbake til den senere.

For eksempel; si at du har lagt til en ny knapp. Da kan du lage én commit for implementering av selve knappen, og en annen for utseende, eller du kan ha en med både implementasjon og utseende. Du kan derimot ikke ha en commit der du legger til selve knappen hvis den ikke gjør noe enda. Da må du vente til du har fått den til å virke. Du kan heller ikke ha en commit der du legger til knappen og samtidig fikser en feil i en annen del av koden. Dette skal heller gjøres i to commits. Grunnen til dette er at det blir lettere for andre å se hva du har gjort, og det vil være lettere å finne feil i koden senere.

### Hvordan utføre en commit
> Hvis en kommando inneholder et ord inni < og >, f.eks. `git add <fil>` så skal alt fra < til > erstattes med
> noe annet, i dette tilfellet et filnavn. Et praktisk eksempel på bruk av denne kommandoen er `git add buk/urls.py`

Etter at du har gjort endringene dine, kjør kommandoen `git status` for å dobbelsjekke hvilke filer som har blitt endret. Kjør `git add <fil>` for hver av filene, og erstatt <fil> med filveien. Nå kan du kjøre `git status` igjen for å sjekke at de riktige filene har blitt lagt til. Når du er ferdig kjører du `git commit -m "<commit beskjed>"`.

### Commit-beskjeder
En commit-beskjed ('commit message' på engelsk) er en beskrivelse av hva commiten gjør. Alle commit-beskjeder skal skrives på engelsk, se [Kodestil/Språk](https://github.com/kalkins/buk-django/wiki/Kodestil#spr%C3%A5k) for begrunnelse.

En commit-beskjed skal følge [disse](https://chris.beams.io/posts/git-commit/) reglene. Kort sagt skal commit beskjeden kunne fullføre setningen `If applied, this commit will ...`. Commit-beskjeder skal også ha stor forbokstav, men ikke punktum, og være på under 50 tegn. Beskjeden skal heller ikke si hvordan noe ble gjort (det kan kommentarer i koden gjøre), men hva som ble gjort, og om nødvendig hvorfor det ble gjort. Her er eksempler på noen commit-beskjeder:

```
Fix a bug that let people login without a password
Add a like-button to forum posts
Change password requirements
```

Hvis du ikke får med alt du vil si i commit-beskjeden kan du legge til en hoveddel. Kjør `git commit` for å åpne et tekstredigeringsprogram (vim er standard). Her skriver du en oppsummerende commit-beskjed på første linje, som følger reglene over. La neste linje være blank, og under der kan du skrive hoveddelen din. Denne kan du skrive som du vil, men hold deg under 72 tegn i bredden.


# Branching
Ofte vil man jobbe med noe, men likevel ha mulighet til å gå tilbake og jobbe med noe annet før det er ferdig. Et vanlig eksempel er at man holder på å lage ny funksjonalitet som tar lang tid, og så plutselig må fikse en bug med en gang. Løsningen på dette er branching, der man oppretter en gren (branch) for hver ting man jobber med, og så slår den sammen med hovedgrenen når man er ferdig. Man kan når som helst bytte mellom grener, og endringer i én gren påvirker ikke de andre.

Her bruker vi [denne](http://nvie.com/posts/a-successful-git-branching-model/) branching-modellen. Vi har altså en master-gren som representerer koden som kjører på serveren, og en dev-gren der vi legger til ny funksjonalitet. Når funksjonaliteten er klar slås dev inn i master, og koden lastes opp til serveren. Vi bruker også midlertidige grener for hver ny funksjon eller feilretting.

Når du oppretter en ny gren blir den en fortsettelse av grenen du laget den fra. Vanligvis lages nye funksjonsgrener fra dev, men av og til er det best å lage en ny gren fra en annen funksjonsgren, hvis du vil utvide funksjonaliteten før den er klar til å slås sammen med dev.

Når du er ferdig med den nye funksjonaliteten skal den lastes opp til Github. [Se her for detaljer][laste opp til github].

### Hvordan opprette en ny gren
Først, kjør `git branch` for å sjekke at du er i riktig gren. Hvis ikke, kjør `git checkout <gren>`. Hvis du bare vil opprette en ny gren uten å bytte til den, kjør `git branch <ny gren navn>`. Hvis du vil opprette den og bytte til den med en gang, kjør `git checkout -b <ny gren navn>`.

Navnet på grenen skal tydelig forklare formålet med grenen. Prøv å bruke under 4 ord, bruk bindestrek istedenfor punktum, og bruk bare små bokstaver.


# Stash
Noen ganger vil man midlertidig reversere endringer, men likevel ha muligheten til å få dem tilbake senere. For eksempel, si at du holder på å jobbe med en ny funksjon, men så må du brytte gren og jobbe en med bugfix. For at du kan bytte gren kan det ikke være noen ulagrede endringer, men den nye funksjonen virker ikke ennå, så du kan ikke lage en commit. Løsningen er en stash.

En stash lagrer alle endringer og reverserer dem. Altså vil filene gå tilbake til slik de var ved siste commit. For å lage en stash kjører du kommandoen `git stash`. For å få tilbake endringene fra den siste stashen kjører du `git stash apply`. Hvis du ikke skal bruke stashen igjen kan du bruke `git stash pop` for å hente endringene, og så slette stashen.

For å se alle stasher, kjør `git stash list`. Bruk `git stash show` for å se detaljer om den siste commiten, og `git stash show -p` for å se en diff.

Stasher referes til som `stash@{0]` (avhengig av operativsystem må du kanskje bruke `stash@\{0\}`), der tallet viser hvilken stash det er. Dette 'navnet' finnes i listen du får fra `git stash list`, og kan brukes med de andre kommandoene for å få en spesiell stash istedenfor den nyeste. F.eks.: `git stash pop stash@{3}` `git stash show stash@{1}`. `stash@{0}` er den nyeste stashen, så `git stash apply stash@{0}` er det samme som `git stash apply`.

Merk at en stash er uavhengig av grenen du er på, altså kan du ta en stash fra en gren og anvende den på en annen. Det er likevel lurt å være forsiktig med hvor du anvender den, slik at du unngår en merge conflict.


# Hente siste versjon fra Github
Før du kan hente siste versjon av koden må du lagre lokale endringer. Kjør `git status` for å se ulagrede endringer. Hvis du ikke er klar til å lagre disse endringene i en commit kan du kjøre `git stash` for å lagre dem midlertidig.

Nå som endringene er lagret kan du bytte til grenen du vil oppdatere ved å kjøre f.eks. `git co dev` for å bytte til dev-grenen.

Kjør nå `git pull` for å hente de siste endringene. Nå må du sjekke om det er noen oppdateringer av databasen eller python/ruby pakker. Kjør disse kommandoene i konsollen:

```sh
pip install -r requirements.txt
python manage.py migrate
bundle install
```

Til slutt, bytt til grenen du jobber med og kjør f.eks. `git rebase dev` for å hente oppdateringene til den aktive grenen. Hvis du kjørte `git stash` i stad kan du nå kjøre `git stash apply` for å hente frem de ulagrede endringene igjen.


# Laste opp til Github
Vi bruker hovedsaklig [Github Flow](https://help.github.com/articles/github-flow/), som er beskrevet her, for å dele endringer. Andre metoder, som forking, fungerer også så lenge de bruker pull requests, siden vi vil helst at alle som jobber med repoet har mulighet til å se over endringene før de blir lagt til.

Når du har gjort ferdig noe i en egen gren laster du opp den grenen til Github ved å kjøre `git push -u origin <branch>`, der du erstatter <branch> med navnet på grenen. Du kan finne navnet ved å kjøre `git branch` og se hvilken som er markert.

Nå som koden er lastet opp til Github må du opprette en pull request for å be om å legge til koden i hovedgrenen. Gå til Github-siden til repoet (trykk på `Code` i menylinjen over) og trykk på `New pull request`. Velg 'base' til å være den grenen du vil laste opp til (vanligvis `dev`), og 'compare' til den nye grenen du lastet opp. Lag en tittel og en beskrivelse av hva du har gjort, og trykk på `Create pull request`. Legg til en annen i teamet som reviewer, så vil han/hun se gjennom og diskutere endringene dine. Hvis du blir fortalt at du må gjøre endringer gjør du disse i den samme grenen du jobbet med før. Det er altså viktig at du ikke bruker den grenen til noe annet før pull requesten er godkjent. Når du er ferdig lager du en commit og kjører `git push`, så vil pull requesten oppdatere seg automatisk.

Når koden din har blitt godkjent vil den bli lagt til i hovedgrenen, og den nye grenen du lastet opp vil bli slettet. Hvis du ikke skal gjøre noe mer i den grenen kan du kjøre `git branch -d <branch>` for å slette den lokalt. Bytt til grenen koden din ble slått sammen med (sannsynligvis `dev`) og kjør `git pull` for å oppdatere den lokale koden. Hvis du skal fortsette å jobbe i den samme grenen som du nettopp lastet opp så vil du kanskje oppdatere den til siste versjon. Se [Hente siste versjon fra Github] for detaljer.
