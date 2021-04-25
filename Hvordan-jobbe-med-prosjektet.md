# Hvordan jobbe med prosjektet

## Oppsett av prosjektet

1. *Klon* (last ned en kopi) repositoryet.
Dette gjør du ved å kjøre `git clone git@github.com:echo-webkom/echo-web-frontend` i terminalen.

2. Etter du har gjort dette, kan du navigere deg til prosjektmappen (om du fortsatt er i terminalen gjør du dette med `cd echo-web-frontend`). Deretter må du installere 'dependencies'. Dette er eksterne bibliotek og kode som prosjektet trenger for å kjøre. Vi bruker [**yarn**](https://yarnpkg.org) som vår 'package manager' (verktøy som holder styr på dependencies). Følg instruksene på deres sider for å installere **yarn**. Installer dependencies ved å kjøre `yarn` i samme mappe som prosjektet.

3. Deretter kan du kjøre `yarn dev` for starte en lokal server som viser nettsiden. Gå inn på https://localhost:3000 i en nettleser for å få opp nettsiden.


## Git og Github

### ALTTID HUSK Å 'PULL' FØR DU GJØR NOE

Ved å 'pulle' (hente ned) de nyeste endringene i repoet, forhindrer du at du jobber med gammel kode.
Gjør dette ved å kjøre `git pull` i terminalen.

Det kan også hende du trenger å innstallere dependencies på nytt dersom de har endret seg siden du sist
jobbet på koden.

Dette kan du fikse ved å kjøre `yarn`.

### Jeg skal jobbe på ny funksjonalitet/fikse en bug.

1. Finn ut om du er på standard-branchen (`develop`), ved å kjøre `git branch`. Dersom du ikke er det, kan du kjøre `git checkout develop`, for å komme deg dit.

2. Om du skal utvikle ny funksjonalitet, kaller du den nye branchen din for `feature/det-du-skal-utvikle`. Om du skal fikse en bug, kaller du den nye branchen din for `fix/bugen-du-skal-fikse`. For å lage og komme deg til en ny branch, kan du skrive `git checkout -b feature/ny-kul-funskjonalitet`.

Når du har gjort dette, kan du begynne å skrive kode!

### Jeg er ferdig med det jeg skal jobbe med, og vil lagre endringene mine.

Først må du 'committe' (lagre) endringene dine lokalt.

**NB**
Ikke commit direkte til `develop` eller `master` branchene!
Før du committer, sjekk hvilken branch du er på ved å kjøre `git branch`.
Er du på feil branch, kan du kjøre `git checkout navn-på-branch` for å komme deg til en annen branch.

1. Du kan si til Git hvilke filer du har lyst til å comitte, ved hjelp av `git add`. I de fleste tilfeller kan du kjøre kommandoen `git add .` Dette vil legge til alle filene som er endret i hele mappen i din neste commit. Om du har noen endrede filer du *ikke* vil legge til, kan du skrive f.eks `git add fil-jeg-vil-ha-med.ts viktig-fil.tsx` for å manuelt legge til alle filene du vil ha med i committen.

2. I Webkom anbefaler vi at du bruker [**gitmoji-cli**](https://github.com/carloscuesta/gitmoji-cli), for hvem liker ikke emojier! :100::rocket::chart_with_upwards_trend::heart_eyes: Med **gitjmoji-cli** installert, kjører du `gitmoji -c`, og følger instruksjonene på skjermen for å velge emoji og commit-tittel. Bruker du ikke **gitmoji-cli**(:angry:), kan du kjøre `git commit -m "Din commit-tittel her"`. Prøv å skriv en kort og konsis commit-tittel som oppsummerer hvilke endringer du har gjort! Dersom det er noe mer du vil ha med, skriv dette i commit-meldingen.

Etter du har committet, vil endringene du har gjort bli lagret lokalt på din maskin.
Det er anbefalt å committe hver gang du har gjort deg 'ferdig' med funksjonalitet eller bugfiksing.
Du kan lagre så mange commits du vil lokalt, men ofte vil man få de opp på GitHub.

### Jeg er fornøyd med mine commits, og vil få de opp på GitHub

1. Sjekk hvilken branch du er på ved å kjøre `git branch`. Si at vi f.eks. er på branchen `feature/new-bedpres-form`. Vi kan sjekke at våre nyeste commits er lagret ved å kjøre `git log`.

2. For å 'pushe' (laste opp) de nyeste commitsene vi har lokalt til GitHub, kan vi da kjøre `git push --set-upstream origin feature/new-bedreps-form`

Dersom du ikke får opp noen feilmeldinger, burde du nå kunne se den nye branchen din [her](https://github.com/echo-webkom/echo-web-backend/branches)! 