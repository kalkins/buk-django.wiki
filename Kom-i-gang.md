[installasjon]: #installasjon
[windows]: #windows
[postgresql]: #postgresql
[sette opp ssh]: #sette-opp-ssh
[hva er ssh?]: #hva-er-ssh
[oppsett]: #oppsett
[hente koden]: #hente-koden
[sette opp python]: #sette-opp-python
[sette opp ruby]: #sette-opp-ruby
[sette opp databasen]: #sette-opp-databasen
[sette opp django]: #sette-opp-django
[starte serveren]: #starte-serveren

* [Installasjon][]
    * [Windows][]
        * [PostgreSQL][]
* [Sette opp SSH][]
    * [Hva er SSH?][]
* [Oppsett][]
    * [Hente koden][]
    * [Sette opp Python][]
    * [Sette opp Ruby][]
    * [Sette opp databasen][]
    * [Sette opp Django][]
* [Starte serveren][]

# Installasjon
## Windows
Her er lenker til all nødvendig programvare. De programmene som trenger ekstra instruksjoner er listet under.

* [Python](https://www.python.org/downloads/)
* [Git](https://git-scm.com/downloads)
* [Postgresql](https://www.bigsql.org/postgresql/installers.jsp)
* [Ruby](http://rubyinstaller.org/) (hvis du skal jobbe med css/sass)

### PostgreSQL
Under installasjonen vil du bli bedt om å lage et passord. Hvis du bare skal bruke databasen til utvikling har ikke passordet så mye å si, bare du husker det.

# Sette opp SSH
Ved å sette opp en SSH-nøkkel slipper du å logge i terminalen når du skal laste opp/ned fra Github. Merk at dette må gjøres på hver maskin du skal bruke til utvikling.

Først, logg på Github eller opprett en konto hvis du ikke har en, og gå til [ssh innstillinger](https://github.com/settings/keys). Trykk på `New SSH key`. Gi den en tittel som identifiserer PCen din. Nå må du åpne bash og kjør `ssh-keygen` og trykk enter. Kjør `cat ~/.ssh/id_rsa.pub` og kopier teksten som kommer opp. Gå tilbake til nettleseren og lim inn innholdet i det store boksen der det står `Key`. Trykk `Add SSH key`. Nå kan du koble opp mot Github gjennom SSH, slik at du slipper å logge inn.

Selv om du nå har satt opp en SSH-nøkkel må du fortsatt fortelle git at du vil bruke den. Det gjør du ved å bruke Github-adresser på formen `git@github.com:<bruker>/<repo>.git` istedenfor `https://github.com/<user>/<repo>.git`. Hvis du allerede har brukt en http-adresse til å klone repoet kan du endre den til SSH ved å kjøre `git remote set-url origin git@github.com:<bruker>/<repo>.git`. Merk at <bruker> og <repo> skal erstattes med henholdsvis navnet på brukeren som eier repoet, og navnet på repoet. For eksempel er lenken til dette repoet `git@github.com:kalkins/buk-django.git`. Hvis du vil se om du bruker SSH eller HTTP, eller hva navnet på brukeren og repoet er, kjør `git remote show origin`. Fetch/Push URL er adressen som blir brukt.

Første gang du bruker SSH-nøkkelen til å koble til Github vil du få en advarsel om du kobler til en ny tjener for første gang. Bare skriv `yes` og trykk enter.

## Hva er SSH?
SSH står for Secure Shell, og tillater sikker tilkobling fra terminal ved å bruke public-key kryptografi. Enkelt oppsummert fungerer dette ved at du oppretter en offentlig og en privat nøkkel som er slik at det du krypterer med den private nøkkelen bare kan dekrypteres ved å bruke den offentlige nøkkelen, og motsatt. Ved å gi din private nøkkel til f.eks. Github lar du dem dekryptere meldingene dine. I tillegg får du Github sin offentlige nøkkel. Altså, når du skal sende en melding til Github krypterer du den først med både din private og Github sin offentlige nøkkel. Når Github får meldingen bruker de sin private og din offentlige nøkkel for å dekryptere meldingen. I tillegg kan Github være sikker på at det faktisk er deg som har sendt meldingen, siden den er kryptert med din private nøkkel. Når Github skal sende meldinger til deg gjør de det motsatte. På denne måten kan ingen som snapper opp kommunikasjonen se innholdet, og Github vet at det er du som sender meldinger, så du trenger ikke å logge inn.

# Oppsett
### Hente koden
Åpne filutforskeren og gå til der du vil laste ned koden. Ikke opprett en mappe for den, det blir gjort automatisk. høyreklikk i filvinduet og velg `git bash` for å åpne bash. kjør kommandoen `git clone git@github.com:kalkins/buk-django.git` (eller `git clone https://github.com/kalkins/buk-django.git` hvis du ikke har [satt opp SSH][sette opp ssh]). Når den er ferdig nedlastet kan du kjøre `cd buk-django` for å gå inn i mappen.

### Sette opp Python
Kjør `pip install -r requirements.txt` for å installere de nødvendige python-plugins.

### Sette opp Ruby
Kjør `gem install bundle` for å laste ned et program som håndterer ruby-plugins, og `bundle install` for å installere dem.

### Sette opp databasen
Kjør `psql -U postgres` for å gå inn i database og `CREATE DATABASE buk;` for å opprette databasen (bokstavene kan være store eller små. Husk semikolonet). Kjør `\q` for å gå ut av databasen.

### Sette opp Django
Kopier filen `buk/local_settings_example.py` til `buk/local_settings.py`. I bash kan dette gjøres ved å bruke kommandoen `cp buk/local_settings_example.py buk/local_settings.py`. Gå inn i den nye filen og endre

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': os.path.join(BASE_DIR, 'db.sqlite3'),
    }
}
```
til
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'buk',
        'USER': 'postgres',
    }
}
```

Kjør `python manage.py migrate` for å opprette tabellene i databasen. Hvis du har fått en kopi av databasen i en fil (for django kalles dette en fixture) kan du laste den inn ved å kjøre `python manage.py loaddata <filnavn>`

# Starte serveren
Åpne bash og kjør kommandoen `python manage.py runserver` for å starte webserveren. 

Hvis du skal jobbe med sass må du åpne et nytt terminalvindu og kjøre `compass watch` for å automatisk kompilere sass til css.