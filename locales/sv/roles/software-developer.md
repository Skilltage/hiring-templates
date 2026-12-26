# Systemutvecklare: rekryteringsguide

Ett underlag med källor för mindre företag som ska anställa en utvecklare. Välj varianten som liknar er mest, stryk det ni inte behöver och skriv om resten med egna ord. Underlaget togs fram i december 2026.

## 1. Vilken variant behöver ni?

”Systemutvecklare” täcker minst fyra olika jobb. Bestäm vilket ni har innan ni skriver annonsen.

| Variant | Passar när | Kravet som avgör |
| --- | --- | --- |
| **Webbprodukt** | Ni säljer eller driver en app eller webbplats som era kunder använder | Har tagit en funktion från idé till skarp drift, och förbättrat den efteråt |
| **Affärssystem och integrationer** | Ni behöver få system för order, lager, ekonomi eller kunder att fungera ihop | Har kopplat ihop system och hanterat data som var fel eller saknades |
| **Inbyggda system och industri** | Mjukvaran körs i en maskin eller apparat | Har hittat fel på riktig hårdvara, inte bara på en skärm |
| **Data och AI** | Ni vill ha rapporter, prognoser eller AI-funktioner som folk handlar efter | Har hållit ett dataflöde eller en modell i gång i daglig användning |

Behöver ni två av dem, välj den som fyller större delen av det första året. Ett jobb som bara handlar om servrar, moln och drift är en femte sort och tas inte upp här.

## 2. Det här har förändrats

- **AI-verktyg är vardag nu, men ingen litar blint på dem.** I en undersökning från 2025 av Google, som säljer sådana verktyg, [använde 90 procent av nästan 5 000 mjukvaruspecialister AI i jobbet](https://blog.google/technology/developers/dora-report-2025/), och 30 procent litade lite eller inte alls på det.
- **Ingen kan lova hur mycket snabbare det gör folk.** Erfarna utvecklare var [19 procent långsammare med AI i ett försök från 2025](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/), men trodde att de var snabbare. I [tre försök på företag, varav ett på Microsoft](https://www.microsoft.com/en-us/research/publication/the-effects-of-generative-ai-on-high-skilled-work-evidence-from-three-field-experiments-with-software-developers/), blev utvecklarna klara med omkring 26 procent fler uppgifter, men också den siffran är osäker. [Nyare data](https://metr.org/blog/2026-02-24-uplift-update/) från gruppen bakom det första försöket pekar mot en vinst, men gruppen kallar själv beläggen svaga.
- **Arbetsgivare har börjat fråga efter det.** 49 av 147 danska platsannonser för utvecklare i oktober 2026 bad om att personen använder AI-verktyg i sitt eget arbete, och 22 av 147 nämnde att man ska kontrollera eller ansvara för kod som AI har skrivit. Ingen av annonserna för inbyggda system bad om AI-verktyg.
- **Behovet av utvecklare har inte försvunnit.** Bland tyska företag som använder AI inom it hade [85 procent inte tagit bort några it-jobb på grund av det](https://www.bitkom.org/Presse/Presseinformation/IT-Fachkraeftemangel-in-den-letzten-drei-Jahren-halbiert) i september 2026. Framöver räknar 32 procent av företagen med vissa neddragningar.
- **Den som tillverkar uppkopplade produkter har nya skyldigheter.** Sedan den 11 september 2026 måste tillverkare av produkter med digitala delar som säljs i EU [ge en första varning inom 24 timmar](https://digital-strategy.ec.europa.eu/en/policies/cra-reporting) när en sårbarhet utnyttjas eller en allvarlig incident inträffar.

**Vad det betyder för er:** omdöme är viktigare än att skriva kod snabbt. Leta efter någon som kan skilja bra kod från kod som bara ser bra ut, vem eller vad som än har skrivit den.

## 3. Krav

Utgå från de fyra gemensamma kraven och lägg till högst tre från er variant. Då blir det sju som mest.

**Alla varianter**

| Krav | Vikt | Titta efter |
| --- | --- | --- |
| Har byggt och förvaltat mjukvara som andra är beroende av | måste | Kan säga vilken produkt det var, vem som använde den och vad den egna delen var. Praktik eller ett öppet projekt räknas |
| Granskar kod kritiskt, även kod som AI har skrivit, och ansvarar för resultatet | måste | Kodgranskningar, tester eller fel som upptäcktes innan användarna gjorde det |
| Testar och driftsätter sitt eget arbete | meriterande | Automatiska tester, rutiner för driftsättning och vad personen gjorde när en version gick fel |
| Förklarar tekniska val för den som inte skriver kod | meriterande | Arbete med kunder, sälj eller drift; skriftliga förklaringar |

**Webbprodukt**

| Krav | Vikt | Titta efter |
| --- | --- | --- |
| Har tagit en funktion från idé till skarp drift, och förbättrat den efteråt | måste | Vad personen lärde sig av användarna, och vad som ändrades |
| Arbetar både med det användarna ser och med det som ligger bakom | meriterande | Projekt där gränssnitt, server och databas nämns |

**Affärssystem och integrationer**

| Krav | Vikt | Titta efter |
| --- | --- | --- |
| Har kopplat ihop system och hanterat data som var fel eller saknades | måste | Vilka system, vad som gick fel och hur det upptäcktes |
| Förstår en process i verksamheten, till exempel order, lager eller fakturering | meriterande | Beskriver processen, inte bara programmet |
| Har ändrat gammal kod utan att stoppa verksamheten | meriterande | Byte steg för steg, test vid sidan av den gamla versionen |

**Inbyggda system och industri**

| Krav | Vikt | Titta efter |
| --- | --- | --- |
| Skriver mjukvara för apparater med begränsat minne eller hårda tidskrav | måste | Vilken apparat, och vad mjukvaran styrde |
| Har hittat fel på riktig hårdvara | måste | Mätinstrument, testriggar, besök vid maskinen |
| Arbetar efter skriftliga krav på säkerhet | plus | Dokumentation, riskbedömning, uppdateringar av apparater i drift |

Det finns längre listor för robotik och inbyggda system i [Engineering screening](../../en/engineering-screening.md) (på engelska).

**Data och AI**

| Krav | Vikt | Titta efter |
| --- | --- | --- |
| Har hållit ett dataflöde eller en modell i gång i daglig användning | måste | Vem som var beroende av det, och vad som hände när data ändrades |
| Mäter om resultaten stämmer | måste | Testdata, jämförelser med kända svar, felfrekvens |
| Berättar för användarna vad resultaten inte kan användas till | meriterande | Rapporter eller överlämningar som säger var gränserna går |

### Det går att lära sig på jobbet

- **Just ert ramverk eller era verktyg.** Det belgiska mjukvaruföretaget Odoo anställer utvecklare [utan att be om kunskap om den egna tekniken](https://www.odoo.com/jobs/software-developer-1). 11 av 147 annonser säger rakt ut att namngivna verktyg går att lära sig eller inte behövs.
- **Er bransch.** Om den första uppgiften inte kräver branschkunskap kan personen lära sig den av era kunder.

### Tänk efter innan ni kräver

- **Ett visst antal år.** 72 av 147 annonser anger ett antal, och fyra är mittvärdet. När [104 yrkesutvecklare testades](https://web-backend.simula.no/sites/default/files/publications/files/jorgensenbergersenliestoeloct-2019.pdf) var antalet år bara ett blygsamt till måttligt tecken på skicklighet, och befattningsnivån ett svagt. En av fyra seniora utvecklare hamnade i den lägsta fjärdedelen.
- **Examen.** 46 av 147 annonser ber om formell utbildning. Är det viktigt för er, skriv ”eller motsvarande erfarenhet”.
- **Ett namngivet AI-verktyg.** Verktygen byts ut med några månaders mellanrum. Fråga i stället hur personen kontrollerar resultatet.

## 4. Så rekryterar andra

| Företag | Så gör de |
| --- | --- |
| **PostHog**, mjukvaruföretag på distans | En [betald dag med riktigt arbete](https://posthog.com/handbook/people/hiring-process/interview-stages). AI förväntas i uppgiften men är [inte tillåtet](https://posthog.com/handbook/people/hiring-process/engineering-hiring) i ett felsökningspass på 45 minuter. Bryr sig inte om antal år (läst i december 2026) |
| **Canva**, Australien, stort | [Räknar med att kandidaterna använder AI](https://www.canva.dev/blog/engineering/yes-you-can-use-ai-in-our-interviews/) i en kodintervju, och ger svårare och mindre tydliga problem (juni 2025) |
| **Rootly**, Nordamerika, litet | En hemuppgift där kandidaten lämnar in [både koden och sin konversation med AI:n](https://rootly.com/blog/re-thinking-candidates-take-homes-in-the-ai-era-transcripts-over-code) (2026) |
| **Monzo**, brittisk bank | Kandidaten [väljer mellan en liten hemuppgift och 45 till 60 minuters gemensam kodning](https://monzo.com/blog/demystifying-the-backend-engineering-interview-process) (läst i december 2026) |
| **Odoo**, Belgien, affärssystem | [Ett test, ett samtal, en intervju](https://www.odoo.com/jobs/software-developer-1), klart på 7 till 15 dagar (läst i december 2026) |
| **Deliveroo**, Storbritannien, till maskininlärning | En hemuppgift på tid där det ingår att [granska någon annans kod](https://careers.deliveroo.co.uk/interview-guide-for-machine-learning-engineer/) (mars 2026) |

**De är oense om AI.** Canonical i Storbritannien ber kandidaterna att [använda sina egna ord och ingen hjälp från nätet](https://canonical.com/careers/hiring-process). I en [undersökning av CoderPad](https://coderpad.io/survey-reports/coderpad-state-of-tech-hiring-2026/), som säljer intervjuverktyg, förbjuder 34 procent av företagen AI på intervjuer, och 46 procent tillåter det, de flesta med begränsningar.

**Det här kan ett litet företag ta efter:** ett samtal om arbete som personen har gjort, en kort uppgift som ligger nära ert eget arbete och besked inom några dagar. Bestäm vad som är tillåtet med AI och berätta det för alla kandidater i förväg. Släpper ni in AI i en del och håller det utanför en annan ser ni båda sidorna. Betala för allt som tar mer än ett par timmar.

## 5. Arbetssätt som spelar roll

Sett till många studier av akademikeryrken har [nyfikenhet och öppenhet för nya idéer ett blygsamt samband med hur man klarar jobbet, och ordning och pålitlighet ett svagare](https://www.gwern.net/doc/psychology/personality/conscientiousness/2021-wilmot.pdf). Inget av sambanden är starkt nog för att välja person efter, så hoppa över personlighetstestet och fråga om sådant som personen har gjort.

Annonserna lyfter mest fram samarbete (102 av 147) och nyfikenhet (74 av 147).

**Fråga:** ”Berätta om något som du var tvungen att lära dig snabbt till ett projekt. Hur visste du att du hade förstått det?” Lyssna efter hur personen kontrollerade sig själv, inte efter entusiasm.

## 6. Berätta det här om jobbet

Det som betyder mest för utvecklares trivsel är [att få förtroendet att styra sitt eget arbete, sedan lönen och sedan att lösa verkliga problem](https://survey.stackoverflow.co/2025/work) (undersökning av Stack Overflow, 2025). Berätta därför:

- **Löneintervall.** Bara 4 av 147 annonser angav någon lön. Gör ni det sticker ni ut.
- Vad personen får bestämma själv, och vem som prioriterar
- Vad de tre första månaderna ska användas till
- Hur koden ser ut: ny, gammal, testad eller inte
- Vilka verktyg ni använder, och era regler för AI
- Var arbetet görs. 53 av 147 annonser nämner arbete hemifrån.
- Vilka andra som skriver kod, eller att ingen gör det
- Om personen måste svara i telefon utanför arbetstid

**Regler att känna till i Sverige** (inte juridisk rådgivning)

- Lön: EU:s lönetransparensdirektiv skulle ha blivit svensk lag senast i juni 2026, men det är inte klart än (december 2026). [Regeringen sa i mars](https://regeringen.se/pressmeddelanden/2026/03/regeringen-vill-omforhandla-lonetransparensdirektivet/) att den tills vidare inte lägger fram något lagförslag. [Diskrimineringsombudsmannen, DO, beskriver vad som väntar](https://www.do.se/for-arbetsgivare-och-utbildningsanordnare/lonetransparens-och-jamstallda-loner/de-kommande-reglerna-om-lonetransparens-for-arbetsgivare): ni ska berätta ingångslönen eller ett löneintervall, och ni får inte fråga vad kandidaten tjänar i dag eller har tjänat tidigare. Det går bra att göra så redan nu.
- Diskriminering: [diskrimineringslagen](https://www.riksdagen.se/sv/dokument-och-lagar/dokument/svensk-forfattningssamling/diskrimineringslag-2008567_sfs-2008-567/) skyddar den som söker eller frågar efter ett jobb. Den har sju grunder: kön, könsöverskridande identitet eller uttryck, etnisk tillhörighet, religion eller annan trosuppfattning, funktionsnedsättning, sexuell läggning och ålder. Ni får inte heller [välja bort någon på grund av graviditet eller föräldraledighet](https://www.do.se/rattsfall-beslut-lagar-stodmaterial/fragor-och-svar-om-diskriminering/foraldraledighet/en-arbetssokande-berattar-att-hon-vantar-barn---maste-jag-anstalla-henne).
- Personuppgifter: fråga bara om det som behövs för jobbet. Uppgifter om till exempel hälsa, graviditet, religion och medlemskap i facket är känsliga, och [ni får normalt inte hantera dem i en rekrytering](https://www.imy.se/verksamhet/dataskydd/dataskydd-pa-olika-omraden/arbetsliv/rekryteringssystem-och-kompetensdatabaser/). Radera ansökningarna när de inte längre behövs, men ni får spara dem så länge den sökande kan vidta rättsliga åtgärder. Vill ni spara dem till en senare rekrytering måste kandidaten samtycka.
- Lätt att missa: den som inte fick jobbet, eller inte blev kallad till intervju, kan begära [skriftligt besked om vilken utbildning, yrkeserfarenhet och andra meriter](https://www.riksdagen.se/sv/dokument-och-lagar/dokument/svensk-forfattningssamling/diskrimineringslag-2008567_sfs-2008-567/) den hade som gick vidare eller fick jobbet (2 kap. 4 §).

## 7. Frågor

Ställ samma frågor till alla kandidater och skriv ner svaren innan ni jämför personerna.

**I ansökan**

1. *Beskriv en mjukvara som du har byggt och som andra använde. Vad var din del, och vad skulle du göra annorlunda i dag?*
   - Bra: berättar vilka användarna var, skiljer sitt eget arbete från gruppens och nämner något konkret som hen ångrar.
   - Svagt: räknar upp tekniker, säger ”vi” hela tiden och skulle inte ändra något.
2. *Vilken del av det här jobbet har du gjort förut, och vilken del skulle vara ny?*
   - Bra: ärlig om en lucka, och om hur den kan fyllas.
   - Svagt: har gjort allt.

**På intervjun**

3. *Här är en kort bit kod som ett AI-verktyg har skrivit. Vad skulle du kontrollera innan den tas i drift?* Förbered en sida kod med två verkliga fel, och ge alla lika lång tid.
   - Bra: frågar vad den är till för, hittar minst ett fel och säger hur den kan testas.
   - Svagt: har bara synpunkter på stilen, eller litar på koden för att den går att köra.
4. *Berätta om ett fel som nådde användarna. Hur hittade du orsaken?*
   - Bra: arbetar steg för steg, utesluter saker och förklarar vad som ändrades efteråt.
   - Svagt: skyller på andra, eller rättade felet utan att veta varför det uppstod.
5. *Välj frågan för er variant:*
   - Webbprodukt: *Vilken funktion tog du bort eller ändrade när du hade sett hur folk använde den?*
   - Affärssystem: *Två system visar olika lagersaldo för samma artikel. Vad gör du först?*
   - Inbyggda system: *Apparaten fungerar på ditt skrivbord men inte hos kunden. Hur börjar du?*
   - Data och AI: *En prognos har långsamt blivit sämre. Hur skulle du märka det, och vad skulle du kontrollera?*
   - Bra: ställer frågor först och nämner den enklaste kontrollen.
   - Svagt: går direkt på ett verktyg eller vill skriva om allt.
6. *Förklara något tekniskt från ditt senaste jobb som om jag var kund.*
   - Bra: börjar med vad det betyder för kunden.
   - Svagt: fler tekniska ord när ni ser frågande ut.
7. *När sa du nej till en önskan, eller föreslog något mindre?*
   - Bra: förstod behovet och erbjöd ett annat sätt.
   - Svagt: har aldrig gjort det, eller klagar bara på den som frågade.

## 8. Källor och hur säkra de är

**Underlag: starkt** för vad som har förändrats och för webbföretag. **Tunnare** för affärssystem och för data och AI, med ett namngivet företag var. Vi hittade inget företag som beskriver hur det rekryterar utvecklare till inbyggda system.

- **Tidpunkt:** underlaget togs fram i december 2026. Företagssidor utan datum lästes samma månad.
- **Platsannonser:** 147 annonser från 118 privata arbetsgivare på Jobnet, den danska arbetsförmedlingens jobbsajt, den 16 oktober 2026. En AI-modell läste varje annons och sorterade den efter skrivna regler. En andra, separat AI-läsning av ett urval från alla nio yrken gav samma svar ungefär 98 gånger av 100. Annonser från bemannings- och rekryteringsföretag och från offentliga arbetsgivare, studentjobb och dubbletter räknades inte med. Danmark är inte Sverige, så se siffrorna som en fingervisning och inte som en bild av er marknad. Annonser som bara ber någon bygga AI-funktioner räknas inte som att de ber personen använda AI.
- **Exemplen från företag** är vad företagen säger om sig själva. Inget av dem har visat att deras metod väljer ut personer som klarar sig bättre senare.
- **Studierna av AI och tempo** säger emot varandra, och ingen av de kontrollerade studierna omfattar verktygen som används i slutet av 2026.

Underlaget är ett stöd när människor gör bedömningen. Ett krav är inte rättvist, lagligt eller korrekt bara för att det står här.

[Alla rekryteringsguider](../README.md#role-kits)
