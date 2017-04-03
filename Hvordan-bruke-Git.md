Dette er en grunnleggende introduksjon til Git og Github, og skal inkludere alt du trenger til dette prosjektet.

Hvis du kan Git fra før bør du likevel lese [Hente siste versjon fra Github][] og [Laste opp til Github][] for
å se den spesielle fremgangsmåten for dette prosjektet.

<!-- Definer alle lenker til overskrifter her -->
[hva er git og github]: #hva-er-git-og-github
[hente siste versjon fra github]: #hente-siste-versjon-fra-github
[laste opp til github]: #laste-opp-til-github

* [Hva er Git og Github][]
* [Hente siste versjon fra Github][]
* [Laste opp til Github][]

## Hva er Git og Github
Git er et mye brukt versjonskontrollsystem, som vil si at du lagrer prosjektet i mange versjoner, istedenfor bare den nyeste. Dette gjør at man når som helst kan gå tilbake til, eller sammenlikne med, en tidligere versjon av koden.

Git baserer seg på grener (branch), som gjør at man kan jobbe med forskjellige ting sammtidig. Man kan altså
jobbe med en funksjon i en gren mens man fikser en feil i en annen, uten at endringene i den ene påvirker den andre.
Når begge grenene er ferdige kan de slås sammen.

Github er en nettside der man laster opp Git repositories (prosjekter, ofte forkortet til repos), og deler dem med andre.

## Commit
Når du gjør en commit lagrer du endringene du har gjort til repoet. Hver commit viser da til et trinn i utviklingen av programmet. En commit skal helst være så liten som mulig, men hver commit skal kunne fungere hvis man går tilbake til den senere.

For eksempel; si at du har lagt til en ny knapp. Da kan du lage én commit for implementering av selve knappen, og en annen for utseende, eller du kan ha en med både implementasjon og utseende. Du kan derimot ikke ha en commit der du legger til selve knappen hvis den ikke gjør noe enda. Da må du vente til du har fått den til å virke. Du kan heller ikke ha en commit der du legger til knappen og samtidig fikser en feil i en annen del av koden. Dette skal heller gjøres i to commits. Grunnen til dette er at det blir lettere for andre å se hva du har gjort, og det vil være lettere å finne feil i koden senere.

## Hente siste versjon fra Github
Før du kan hente siste versjon av koden må du lagre lokale endringer. Kjør `git status` for å se ulagrede endringer. Hvis du ikke er klar til å lagre disse endringene i en commit kan du kjøre `git stash` for å lagre dem midlertidig.

Nå som endringene er lagret kan du bytte til grenen du vil oppdatere ved å kjøre f.eks. `git co dev` for å bytte til dev-grenen.

Kjør nå `git pull` for å hente de siste endringene. Nå må du sjekke om det er noen oppdateringer av databasen eller python/ruby pakker. Kjør disse kommandoene i konsollen:

```sh
pip install -r requirements.txt
python manage.py migrate
bundle install
```

Til slutt, bytt til grenen du jobber med og kjør f.eks. `git rebase dev` for å hente oppdateringene til den aktive grenen. Hvis du kjørte `git stash` i stad kan du nå kjøre `git stash apply` for å hente frem de ulagrede endringene igjen.


## Laste opp til Github
Vi bruker hovedsaklig [Github Flow](https://help.github.com/articles/github-flow/), som er beskrevet her, for å dele endringer. Andre metoder, som forking, fungerer også så lenge de bruker pull requests, siden vi vil helst at alle som jobber med repoet har mulighet til å se over endringene før de blir lagt til.

Når du har gjort ferdig noe i en egen gren laster du opp den grenen til Github ved å kjøre `git push -u origin <branch>`, der du erstatter <branch> med navnet på grenen. Du kan finne navnet ved å kjøre `git branch` og se hvilken som er markert.

Nå som koden er lastet opp til Github må du opprette en pull request for å be om å legge til koden i hovedgrenen. Gå til Github-siden til repoet (trykk på `Code` i menylinjen over) og trykk på `New pull request`. Velg 'base' til å være den grenen du vil laste opp til (vanligvis `dev`), og 'compare' til den nye grenen du lastet opp. Lag en tittel og en beskrivelse av hva du har gjort, og trykk på `Create pull request`. Nå vil de andre i teamet kunne se gjennom og diskutere endringene dine.

Når koden din har blitt godkjent vil den bli lagt til i hovedgrenen, og den nye grenen du lastet opp vil bli slettet. Hvis du ikke skal gjøre noe mer i den grenen kan du kjøre `git branch -d <branch>` for å slette den lokalt. Bytt til grenen koden din ble slått sammen med (sannsynligvis `dev`) og kjør `git pull` for å oppdatere den lokale koden. Hvis du skal fortsette å jobbe i den samme grenen som du nettopp lastet opp så vil du kanskje oppdatere den til siste versjon. Se [Hente siste versjon fra Github] for detaljer.
