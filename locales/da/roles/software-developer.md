# Softwareudvikler: rekrutteringsguide

Denne guide er til jer, der driver en mindre virksomhed og skal ansætte en softwareudvikler. Vælg den variant, der ligner jeres behov, slet det, I ikke kan bruge, og skriv resten om med jeres egne ord. Kilderne er læst i december 2026.

## 1. Hvem har I brug for?

"Softwareudvikler" dækker over mindst fire forskellige job. Find ud af, hvilket et I har, før I skriver opslaget.

| Variant | Passer, når | Det afgørende krav |
| --- | --- | --- |
| **Web og app** | I sælger eller driver en app eller et website, som jeres kunder bruger | Har ført en funktion fra idé til drift og forbedret den bagefter |
| **Forretningssystemer** | Systemer til ordrer, lager, økonomi eller kunder skal spille sammen | Har koblet systemer sammen og håndteret forkerte eller manglende data |
| **Embedded og industri** | Softwaren kører i en maskine eller et apparat | Har fundet fejl på rigtig hardware, ikke kun på en skærm |
| **Data og AI** | I vil have rapporter, prognoser eller AI-funktioner, som nogen handler ud fra | Har holdt et dataflow eller en model kørende i daglig brug |

Har I brug for to af dem, så vælg den, der kommer til at fylde mest det første år. Et job, der kun handler om servere, cloud og drift, er en femte slags og er ikke med her.

## 2. Det er nyt

- **AI-værktøjer er blevet hverdag, men folk stoler ikke blindt på dem.** I en undersøgelse fra 2025 af Google, som selv sælger den slags værktøjer, [brugte 90 % af næsten 5.000 softwarefolk AI på arbejdet](https://blog.google/technology/developers/dora-report-2025/), og 30 % havde kun lidt eller slet ingen tillid til det.
- **Ingen kan love jer, hvor meget hurtigere det gør folk.** Erfarne udviklere var [19 % langsommere med AI i et forsøg fra 2025](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/), selv om de troede, de var hurtigere. I [forsøg i tre virksomheder, heriblandt Microsoft](https://www.microsoft.com/en-us/research/publication/the-effects-of-generative-ai-on-high-skilled-work-evidence-from-three-field-experiments-with-software-developers/), løste udviklerne ca. 26 % flere opgaver, men det tal er også usikkert. Forskerne bag det første forsøg har [nyere data](https://metr.org/blog/2026-02-24-uplift-update/), der peger på en gevinst, men de kalder selv belægget svagt.
- **Arbejdsgiverne er begyndt at bede om det.** I oktober 2026 bad 49 af 147 danske jobopslag om, at udvikleren bruger AI-værktøjer i sit eget arbejde, og 22 af 147 nævnte, at man skal kontrollere eller stå inde for kode skrevet af AI. Ingen af opslagene til embedded-job bad om AI-værktøjer.
- **Behovet for udviklere er ikke forsvundet.** Blandt tyske virksomheder, der bruger AI i it, [havde 85 % ikke nedlagt it-job af den grund](https://www.bitkom.org/Presse/Presseinformation/IT-Fachkraeftemangel-in-den-letzten-drei-Jahren-halbiert) i september 2026. Fremover regner 32 % af virksomhederne med visse nedskæringer.
- **Producenter af apparater har fået nye pligter.** Siden 11. september 2026 skal producenter af produkter med digitale dele, der sælges i EU, [sende en første advarsel inden for 24 timer](https://digital-strategy.ec.europa.eu/en/policies/cra-reporting), når en sårbarhed bliver udnyttet, eller der sker en alvorlig hændelse.

**Det betyder for jer:** Dømmekraft er vigtigere end fart ved tastaturet. Led efter en, der kan kende forskel på god kode og kode, der bare ser god ud, uanset hvem eller hvad der har skrevet den.

## 3. Krav

Brug de fire fælles krav, og læg højst tre til fra jeres variant. Så har I højst syv.

**Alle varianter**

| Krav | Prioritet | Kig efter |
| --- | --- | --- |
| Har bygget og passet software, som andre er afhængige af | ufravigeligt | Nævner produktet, hvem der brugte det, og sin egen del. Praktik eller et open source-projekt tæller med |
| Tjekker kode kritisk, også kode skrevet af AI, og står inde for resultatet | ufravigeligt | Gennemgang af andres kode, tests eller fejl, som blev fanget, før brugerne mødte dem |
| Tester og udgiver selv sit arbejde | ønsket | Automatiske tests, faste rutiner for udgivelser, og hvad der skete, da en udgivelse gik galt |
| Forklarer tekniske valg til folk, der ikke selv koder | ønsket | Samarbejde med kunder, salg eller drift; skriftlige forklaringer |

**Web og app**

| Krav | Prioritet | Kig efter |
| --- | --- | --- |
| Har ført en funktion fra idé til drift og forbedret den bagefter | ufravigeligt | Hvad kandidaten lærte af brugerne og lavede om |
| Arbejder både med det, brugerne ser, og det, der ligger bag | ønsket | Projekter, der nævner både brugerflade, server og database |

**Forretningssystemer**

| Krav | Prioritet | Kig efter |
| --- | --- | --- |
| Har koblet systemer sammen og håndteret forkerte eller manglende data | ufravigeligt | Hvilke systemer, hvad der gik galt, og hvordan det blev opdaget |
| Forstår en arbejdsgang som ordrer, lager eller fakturering | ønsket | Beskriver arbejdsgangen og ikke kun programmet |
| Har ændret gammel kode, uden at forretningen gik i stå | ønsket | Udskiftning trin for trin, test ved siden af den gamle version |

**Embedded og industri**

| Krav | Prioritet | Kig efter |
| --- | --- | --- |
| Skriver software til enheder med lidt hukommelse eller stramme tidskrav | ufravigeligt | En konkret enhed, og hvad softwaren styrede |
| Har fundet fejl på rigtig hardware | ufravigeligt | Måleinstrumenter, testopstillinger, besøg ved maskinen |
| Arbejder efter skriftlige krav til personsikkerhed eller it-sikkerhed | en fordel | Dokumentation, risikovurdering, opdatering af enheder i brug |

Der er længere lister til robotter og embedded i [Engineering screening](../../en/engineering-screening.md) (på engelsk).

**Data og AI**

| Krav | Prioritet | Kig efter |
| --- | --- | --- |
| Har holdt et dataflow eller en model kørende i daglig brug | ufravigeligt | Hvem der var afhængig af det, og hvad der skete, da data ændrede sig |
| Måler, om resultaterne er rigtige | ufravigeligt | Testdata, sammenligning med kendte svar, fejlprocenter |
| Fortæller brugerne, hvad resultaterne ikke kan bruges til | ønsket | Rapporter eller overleveringer, der nævner begrænsninger |

### Kan læres på jobbet

- **Lige netop jeres framework eller værktøjer.** Den belgiske softwarevirksomhed Odoo ansætter udviklere [uden at bede om kendskab til sin egen teknologi](https://www.odoo.com/jobs/software-developer-1). 11 af 147 opslag siger direkte, at bestemte værktøjer kan læres eller ikke er nødvendige.
- **Jeres branche.** Medmindre den første opgave kræver det, kan en ny udvikler lære den af jeres kunder.

### Tænk jer om, før I kræver

- **Et bestemt antal års erfaring.** 72 af 147 opslag nævner et antal, og det midterste er fire år. Da [104 professionelle udviklere blev testet](https://web-backend.simula.no/sites/default/files/publications/files/jorgensenbergersenliestoeloct-2019.pdf), var antallet af år kun et beskedent til moderat tegn på dygtighed, og jobniveauet et svagt. Hver fjerde senior landede i den laveste fjerdedel.
- **En uddannelse.** 46 af 147 opslag beder om en formel uddannelse. Betyder den noget for jer, så skriv "eller tilsvarende erfaring".
- **Et bestemt AI-værktøj.** Værktøjerne skifter med få måneders mellemrum. Spørg i stedet, hvordan kandidaten tjekker resultatet.

## 4. Sådan gør andre

| Virksomhed | Det gør de |
| --- | --- |
| **PostHog**, softwarevirksomhed med fjernarbejde | En [betalt dag med rigtigt arbejde](https://posthog.com/handbook/people/hiring-process/interview-stages). AI er en forventet del af opgaven, men [ikke tilladt](https://posthog.com/handbook/people/hiring-process/engineering-hiring) i en fejlfindingsøvelse på 45 minutter. Ser bort fra antal års erfaring (læst december 2026) |
| **Canva**, Australien, stor | [Forventer, at kandidaterne bruger AI](https://www.canva.dev/blog/engineering/yes-you-can-use-ai-in-our-interviews/) i en af kodesamtalerne, og stiller sværere og mindre klare opgaver (juni 2025) |
| **Rootly**, Nordamerika, lille | En hjemmeopgave, hvor kandidaterne afleverer [både koden og deres samtale med AI'en](https://rootly.com/blog/re-thinking-candidates-take-homes-in-the-ai-era-transcripts-over-code) (2026) |
| **Monzo**, britisk bank | Kandidaterne [vælger mellem en lille hjemmeopgave og 45 til 60 minutter, hvor man koder sammen](https://monzo.com/blog/demystifying-the-backend-engineering-interview-process) (læst december 2026) |
| **Odoo**, Belgien, forretningssystemer | [Én test, ét opkald, én samtale](https://www.odoo.com/jobs/software-developer-1), klaret på 7 til 15 dage (læst december 2026) |
| **Deliveroo**, Storbritannien, til machine learning | En hjemmeopgave på tid, hvor man også skal [gennemgå en andens kode](https://careers.deliveroo.co.uk/interview-guide-for-machine-learning-engineer/) (marts 2026) |

**De er uenige om AI.** Canonical i Storbritannien beder kandidaterne om at [bruge deres egne ord og ikke søge hjælp på nettet](https://canonical.com/careers/hiring-process). I en [undersøgelse fra CoderPad](https://coderpad.io/survey-reports/coderpad-state-of-tech-hiring-2026/), som sælger værktøjer til jobsamtaler, forbyder 34 % af virksomhederne AI til samtalen, og 46 % tillader det, de fleste med begrænsninger.

**Det kan en mindre virksomhed bruge:** én samtale om noget, kandidaten har lavet, én kort opgave tæt på jeres eget arbejde og et svar inden for få dage. Beslut, hvad der er tilladt med AI, og sig det til alle kandidater på forhånd. Tillader I AI i den ene del og ikke i den anden, får I begge sider at se. Betal for alt, der tager mere end et par timer.

## 5. Arbejdsstil, der betyder noget

Mange studier af vidensjob viser, at [nysgerrighed og åbenhed over for nye idéer har en beskeden sammenhæng med, hvor godt folk klarer jobbet, mens orden og pålidelighed har en svagere](https://www.gwern.net/doc/psychology/personality/conscientiousness/2021-wilmot.pdf). Ingen af delene er stærk nok til at vælge et menneske ud fra. Drop derfor personlighedstesten, og spørg til noget, kandidaten har gjort.

Opslagene lægger mest vægt på samarbejde (102 af 147) og nysgerrighed (74 af 147).

**Spørg:** "Fortæl om noget, du måtte lære hurtigt til et projekt. Hvordan vidste du, at du havde forstået det?" Lyt efter, hvordan kandidaten tjekkede sig selv, ikke efter begejstring.

## 6. Det bør kandidaterne vide om jobbet

Det, der gør udviklere mest tilfredse med jobbet, er [at blive betroet at styre deres eget arbejde, derefter løn og derefter at løse rigtige problemer](https://survey.stackoverflow.co/2025/work) (undersøgelse fra Stack Overflow, 2025). Fortæl dem:

- **Løninterval.** Kun 4 af 147 opslag nævnte løn. Gør I det, skiller I jer ud.
- Hvad de selv bestemmer, og hvem der prioriterer opgaverne
- Hvad de første tre måneder skal bruges til
- Kodens tilstand: ny, gammel, testet eller ej
- Hvilke værktøjer I bruger, og hvilke regler I har for AI
- Hvor de skal arbejde. 53 af 147 opslag nævner hjemmearbejde.
- Hvem der ellers skriver kode, eller at ingen gør det
- Om de skal tage telefonen uden for arbejdstiden

**Regler, I skal kende** (ikke juridisk rådgivning)

- **Løn:** Regeringen har fremsat et [lovforslag om løngennemsigtighed](https://www.retsinformation.dk/eli/ft/202612L00068). Det vil give ansøgere ret til at få oplyst startlønnen eller et løninterval, fx i opslaget eller før samtalen, og forbyde jer at spørge, hvad de tjener eller har tjent. Loven skal efter planen gælde fra 1. marts 2027, men var ikke vedtaget 24. december 2026.
- **Helbred:** I må kun [spørge om sygdom](https://www.retsinformation.dk/eli/lta/1996/286), hvis den har væsentlig betydning for, om personen kan klare netop det arbejde. I skal sige, hvilke sygdomme eller symptomer I tænker på.
- **Forskelsbehandling:** I må ikke [vælge folk fra på grund af](https://www.retsinformation.dk/eli/lta/2024/399) fx alder, handicap, religion, politisk holdning, seksuel orientering eller etnisk oprindelse. Køn og graviditet er [beskyttet på samme måde](https://www.retsinformation.dk/eli/lta/2024/942). Mange overser, at I normalt heller ikke må bede om alderen, når folk søger. Fjern derfor feltet med fødselsdato.
- **Persondata:** [Slet ansøgninger](https://www.datatilsynet.dk/Media/0/8/Vejledning%20om%20databeskyttelse%20i%20forbindelse%20med%20ans%C3%A6ttelsesforhold.pdf), når I ikke længere har brug for dem. Vil I gemme en ansøgning til en senere stilling, skal ansøgeren sige ja og vide, hvor længe I gemmer den.

## 7. Spørgsmål

Stil alle kandidater de samme spørgsmål, og skriv svarene ned, før I sammenligner dem.

**I ansøgningen**

1. *Beskriv et stykke software, du har bygget, og som andre har brugt. Hvad var din del, og hvad ville du gøre anderledes i dag?*
   - Godt svar: nævner brugerne, skiller sit eget arbejde fra teamets og fortryder noget konkret.
   - Svagt svar: remser teknologier op, siger "vi" hele vejen igennem og ville ikke ændre noget.
2. *Hvilken del af jobbet har du prøvet før, og hvilken del ville være ny?*
   - Godt svar: siger ærligt, hvor der er et hul, og hvordan det kan lukkes.
   - Svagt svar: har prøvet det hele.

**Til samtalen**

3. *Her er et kort stykke kode skrevet af et AI-værktøj. Hvad ville du tjekke, før det går i drift?* Forbered en side kode med to rigtige fejl, og giv alle lige lang tid.
   - Godt svar: spørger, hvad koden skal bruges til, finder mindst én fejl og siger, hvordan den kan testes.
   - Svagt svar: taler kun om stil eller stoler på koden, fordi den kører.
4. *Fortæl om en fejl, der nåede ud til brugerne. Hvordan fandt du årsagen?*
   - Godt svar: går frem trin for trin, udelukker ting og fortæller, hvad der blev lavet om bagefter.
   - Svagt svar: giver andre skylden eller rettede fejlen uden at vide hvorfor.
5. *Vælg spørgsmålet til jeres variant:*
   - Web og app: *Hvilken funktion har du fjernet eller ændret, efter at du så, hvordan folk brugte den?*
   - Forretningssystemer: *To systemer viser forskellige lagertal for den samme vare. Hvad gør du først?*
   - Embedded: *Enheden virker på dit bord, men svigter hos kunden. Hvordan begynder du?*
   - Data og AI: *En prognose er langsomt blevet dårligere. Hvordan ville du opdage det, og hvad ville du tjekke?*
   - Godt svar: stiller spørgsmål først og nævner det enkleste tjek.
   - Svagt svar: springer direkte til et værktøj eller vil skrive det hele om.
6. *Forklar noget teknisk fra dit seneste job, som om jeg var kunde.*
   - Godt svar: begynder med, hvad det betyder for kunden.
   - Svagt svar: bruger endnu flere fagord, når I ser forvirrede ud.
7. *Hvornår har du sagt nej til et ønske eller foreslået noget mindre?*
   - Godt svar: havde forstået behovet og fandt en anden vej.
   - Svagt svar: har aldrig gjort det eller brokker sig bare over den, der spurgte.

## 8. Kilder, og hvor sikre de er

**Stærkt belæg** for det, der er nyt, og for webvirksomheder. **Tyndere** for forretningssystemer og for data og AI, hvor vi har én navngiven virksomhed til hver. Vi fandt ingen virksomhed, der beskriver, hvordan den ansætter embedded-udviklere.

- **Læst:** december 2026. Virksomheders sider uden dato er læst i samme måned.
- **Jobopslag:** 147 opslag fra 118 private arbejdsgivere på Jobnet den 16. oktober 2026. En AI-model læste hvert opslag og sorterede det efter skrevne regler. En anden, selvstændig AI-læsning af en stikprøve fra alle ni job gav samme svar omkring 98 gange ud af 100. Opslag fra bureauer og offentlige arbejdsgivere, studiejob og gentagelser er ikke med. Jobnet har forholdsvis få kontor- og salgsjob i private virksomheder, så brug tallene som et fingerpeg og ikke som et billede af hele markedet. Opslag, der kun handler om at bygge AI-funktioner, er ikke talt med blandt dem, der beder om at bruge AI.
- **Eksemplerne fra virksomheder** er det, virksomhederne selv fortæller. Ingen af dem har vist, at deres metode finder folk, der klarer sig bedre senere.
- **Studierne af AI og fart** er uenige, og ingen af de kontrollerede forsøg dækker de værktøjer, der bruges i slutningen af 2026.

Guiderne er en hjælp, når mennesker vurderer ansøgere. Et krav er ikke rimeligt, lovligt eller rigtigt, bare fordi det står her.

[Alle rekrutteringsguider](../README.md#role-kits)
