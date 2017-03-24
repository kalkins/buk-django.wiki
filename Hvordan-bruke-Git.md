[hente siste versjon fra github]: #hente-siste-versjon-fra-Github
[laste opp til github]: #laste-opp-til-Github

* [Hente siste versjon fra Github][]
* [Laste opp til Github][]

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
