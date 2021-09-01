## Hvordan fungerer egentlig nettsiden vår????

For en som er ny til webutvikling, kan det være mye å sette seg inn i!

Her skal vi prøve å forklare litt hvilke teknologier og verktøy vi bruker for å få nettsiden opp å kjøre.


## Teknologier

### React

Dette er et JavaScript-bibliotek som er de facto bransjestandard for frontend-webutvikling.
Vi bruker det til å lage *komponenter* (components), som er byggestenene til nettsiden.
Alt av innhold du ser på nettsiden er komponenter; navigasjonsmenyen, området for visning av innlegg, området for visning av bedpreser, osv...

Alle disse komponentene kan ha egen *logikk*, altså at de kan få input og tilpasse seg deretter.
Muligheten til å gjøre alt dette får vi av **React**.

### TypeScript

**TypeScript** er et utvidelse av vanlig JavaScript, og gir oss muligheten til å bruke *typer*.
Dette er programmeringsspråket all koden vår er skrevet i, mens f.eks. **React** er bare et bibliotek med ekstra funksjonalitet.

Tvungen bruk av typer gjør at koden vår er *typesikker* (at alle typer er den typen de skal være), som gjør det mye lettere
å finne bugs i koden.
**TypeScript** kan virke litt streng og kjip i blant, men det er for våres eget beste!

Du kan lese mer om **TypeScript** på deres [hjemmeside](https://www.typescriptlang.org).

### Contentful

Dette er hvor vi lagrer all informasjon om f.eks. innlegg, arrangementer, medlemmer av undergrupper, osv...

**Contentful** er det som kalles en *CMS* (content management system), altså en måte å administrere innhold på nettsiden.

**Contentful** gir oss en fin og veldig brukervennlig [nettside](https://app.contentful.com) der man kan lett kan publisere f.eks. nye innlegg på nettsiden uten å måtte kunne noe JavaScript, React eller kunne programmere i det hele tatt.


### Next.js

Har du lagt merket til hvor *rask* nettsiden vår er?
Dette er fordi vi bruker (enda) et JavaScript-bibliotek som heter **Next.js**.

**Next.js** gir oss muligheten til noe som kalles *static rendering* og *server side rendering*.
Kort oppsumert betyr dette at serveren vår gjør mye av arbeidet med å kjøre all JavaScript-koden vår på forhånd,
slik at når brukeren går inn på nettsiden er alt innholdet allerede hentet fram og optimalisert av **Next.js**.

Hver gang det blir gjort endringer i **Contentful**, vil **Next.js**-serveren vår hente ut et visst antall av de siste innleggene, arrangementene osv..., og lage en *statisk* (uten React-logikk) versjon av disse sidene.

Dermed vil veldig lite JavaScript-kode kjøre i brukeren sin nettleser, og sidene vil lastes inn lynraskt.

**Next.js** gir oss også muligheten til å *ikke* bruke denne funksjonaliteten, som er viktig dersom vi vil at en side skal være *dynamisk* (ha React-logikk).

Du kan lese mer på **Next.js** sin [hjemmeside](https://nextjs.org).


### Chakra UI

**Chakra UI** er et *komponent*-bibliotek for **React**. Dette er akkurat det det høres ut som; **Chakra UI** gir oss masse ferdige komponenter, og enkle måter å *style* (få de til å se bra ut) disse på.

**Chakra UI** gir oss også gode verktøy for å gjøre nettsiden vår *responsiv* (få den til å se bra ut på alle enheter; PC, iPad, mobil, osv...).

Du kan lese mer på **Chakra UI** sin [hjemmeside](https://chakra-ui.com).

### Vercel

**Vercel** er hvor vi *hoster* nettsiden vår. **Vercel** er en serverløsning laget hovedsaklig for **Next.js**, og kjører **Next.js**-serveren vår.

**Vercel** *deployer* (publiserer) også automatisk kode fra GitHub opp til egne nettsider.
Alt i `master`-branchen blir deployet til [echo.uib.no](https://echo.uib.no), mens alle andre branches blir deployet [her](https://github.com/echo-webkom/echo-web-frontend/deployments).

Dette betyr at hver gang du pusher kode til en branch på GitHub, eller merger en branch inn i en annen via GitHub, kan du med en gang se hvordan resultatet ser ut!