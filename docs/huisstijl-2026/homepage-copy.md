
# Homepage-copy (dec 2026)

> **De tekst voor de nieuwe homepage, sectie voor sectie, in de volgorde van het ontwerp.** Overgenomen uit de vault (`~/Developer/Second Brain/04 Projecten/_concepten/CONCEPT — Website-copy (okt 2026).md`) op 15 okt 2026, opgesteld samen met Christian. Tekst en volgorde herzien op 23 dec 2026, in opdracht van Christian.
>
> - Teksten na **Kop**, **Tekst**, **Knop** enzovoort gaan letterlijk de site op.
> - Blokken met *Was:*, *Gewijzigd:* of ⚠️ zijn uitleg voor de bouwer. Die gaan niet de site op.
> - Stem en grenzen: `docs/BRAND.md` §8. Bij twijfel: korter, concreter, en niets beloven wat niet in de voorwaarden staat.

## ⚠️ Eerst checken

- [x] **Ranking:** #1 organisch op de kernzoekterm, bevestigd op 15 okt 2026.
- [x] **Werksessie:** meestal een uur, liefst met degene die het werk nu doet. Verwerkt in "Hoe het werkt" en de FAQ.

---

## 0. Title en meta

**Title-tag:** Liebenberg AI | Software waarmee je meer opdrachten binnenhaalt en aankunt *(ook de standaard in `BrandLayout.astro`)*

**Meta-description (ook de standaard in `BrandLayout.astro`):**
Ik bouw software voor ondernemers die willen groeien, maar nog veel met de hand doen. Eerst een werkende demo op je eigen proces, met een vaste prijs vooraf.

## 1. Hero

**H1:** Ik bouw software waarmee je meer opdrachten binnenhaalt en aankunt.

**Tekst:**
Voor ondernemers die willen groeien, maar nog veel met de hand doen. Denk aan klanten zoeken, aanvragen verwerken, plannen of factureren. Ik bouw een systeem dat past bij hoe jij werkt, met AI waar dat helpt.

**Knoppen:** Plan een kennismaking · Bekijk mijn werk (naar `#werk`)

> *Gewijzigd (23 dec):* de regel "Live: Meldpunt Aziatische Hoornaar" boven de kop vervalt.

> Indeling: op brede schermen (vanaf 1200 px) staat de kop links, met tekst en knoppen rechts. Daaronder staat alles onder elkaar.

### Voorbeeld in de hero (`AanvraagLoop.astro`)

**Balk:** Aanvragen · Voorbeeld · verhuurbedrijf

| Aanvraag | Wat | Via | Status |
|---|---|---|---|
| #1048 | Tent, 80 personen | WhatsApp | Naar jou |
| #1047 | Podium, 6 × 4 meter | Mail | Ingepland |
| #1046 | 120 stoelen en 15 tafels | Website | Offerte klaar |
| #1045 | Tent, 40 personen | Telefoon | Ingepland |
| #1044 | Geluidsset | Mail | Gefactureerd |

**Detailpaneel, titel:** Aanvraag #1048 · WhatsApp

**Bericht:** "Hoi, wij zoeken voor zaterdag 12 juni een tent voor ongeveer 80 personen in Hoorn. Kan dat?"

**Gegevens:** Datum: za 12 juni · Plaats: Hoorn · Voorraad: tent is vrij · Offerte: concept klaar

**Regel eronder:** Het systeem maakt het concept. Jij beslist.

**Knoppen (alleen beeld):** Bekijk offerte · Stel een vraag

> Verloop, 10 seconden: Nieuw → Leest (datum, plaats, voorraad na elkaar) → concept klaar, Naar jou → regel en knoppen → opnieuw. Onder het beeld staat een pauzeknop ("Pauzeer voorbeeld" / "Speel voorbeeld af"). Geen bedragen. Op smalle schermen (tot 640 px, en van 901 tot 1100 px) valt de kolom Via weg, zodat de status in beeld blijft. Tot 640 px toont het voorbeeld alleen de eerste drie rijen en geen knoppen, zodat het op één telefoonscherm past.

### Bewijsstrook

| Cijfer | Label | Klein eronder |
|---|---|---|
| 4.000+ | Accounts op software van Liebenberg AI | |
| EU | Europees gehost | GDPR/AVG compliant |
| MSc | Econometrie | |

Geen voetnoot. Cijfers staan er meteen, zonder optellende animatie.

> *Gewijzigd (15 okt):* de cijfers gaan over Liebenberg AI, niet specifiek over Hoornaar. Weg: "35.000+ verwerkte meldingen", "#1 organisch" en de voetnoot "Op het Hoornaar-platform, stand oktober 2026". De Hoornaar-cijfers staan bij de uitgelichte case (§3).

## 2. Herken je dit?

**Kop:** Herken je dit?

Drie blokken naast elkaar, op mobiel onder elkaar.

**Er komt meer binnen dan je aankunt.**
Aanvragen komen via mail, WhatsApp en telefoon. Iemand typt ze over, en dat kost steeds meer tijd.
Link: Zo ging het bij NatuurlijkRob → `/case-study/meldpunt-aziatische-hoornaar/`

**Je kunt meer opdrachten aan, maar zoekt klanten met de hand.**
Je weet wie je zoekt. Het vinden en opvolgen doe je zelf, naast je gewone werk.
Link: Zo werkt het bij een verhuurbedrijf → `/case-study/ai-sales-evenementenbranche/`

**Je bedrijf past in geen enkel pakket.**
Dus houd je alles bij in Excel en losse programma's.
Link: Zo werkt het bij Eye Motion Lab → `/case-study/imotion-lab-erp/`

**Losse regel eronder, groter gezet:**
Staat jouw situatie er niet bij? Vertel me waar het vastloopt, dan kijk ik of ik kan helpen.

**Link:** Vertel het me (naar `#contact`)

> *Gewijzigd (23 dec):* vervangt "Voor wie dit is." en "De stap waar altijd iemand bij moest nadenken." De kern van dat laatste blok staat nu bij Wat ik bouw (§5).

## 3. Uitgelichte case: Hoornaar

**Label:** Platform · Bestrijding · Live

**Kop:** Het platform waar zijn bedrijf op draait. *(ongewijzigd)*

**Tekst:**
Rob Voesten bestrijdt de geelpoothoornaar voor gemeenten. Zijn werk liep via Word, Excel en losse mailtjes. Nu loopt alles door één platform, van melding tot uitvoerder tot factuur. Zonder dat platform zou hij de vraag niet aankunnen.

**Cijfers:** 4.000+ accounts · 40.000+ meldingen · #1 organisch · aangeraden in Google's AI Overview

**Citaat (ongewijzigd):**
"Hele fijne samenwerking. Er wordt goed geluisterd, verzoeken worden snel opgepakt en het platform groeit met ons mee." Rob Voesten, oprichter NatuurlijkRob

**Knoppen:** Lees de case study · Bekijk het platform live

## 4. Meer cases

**Kop:** Meer cases.

**Platform · Evenementenverhuur · Live**
*Het systeem waarmee een verhuurbedrijf zijn klanten vindt.*
Vindt evenementen en hun organisatoren, volgt ze op en helpt van aanvraag tot factuur.

**Platform · Oogzorg · Live**
*Het ERP waar een oogzorgbedrijf op draait.*
Bestellingen, dossiers, bezorging en facturatie in één systeem, omdat geen pakket paste.

> Een case-regel is één zin; het verhaal staat op de case-pagina.

## 5. Wat ik bouw

**Kop:** Ik automatiseer het werk dat tot vandaag alleen een mens kon doen.

**Tekst:**
Een aanvraag via WhatsApp met drie foto's. Een offerte die per klant anders is. Gewone software liep daar vast, want er moest iemand lezen en beslissen. Mijn software neemt dat werk over. Je ziet wat het systeem zelf besliste en wat het aan jou laat.

**Nieuwe klanten vinden**
Het systeem zoekt op het web en in openbare bronnen wie bij je past. Jij bepaalt je ideale klantprofiel.

**Aanvragen die alle kanten op binnenkomen**
Mail, WhatsApp, foto's, een voicememo. Het systeem leest ze en zet alles klaar in één scherm.

**Offertes en planningen die per klant anders zijn**
Het systeem maakt het concept op basis van jouw prijzen. Jij kijkt het na.

**Controles die nu iemand een dag kosten**
Het systeem doet de eerste ronde. Jij ziet alleen de twijfelgevallen.

> *Gewijzigd (23 dec):* "Systemen die niet met elkaar praten" vervalt; de strook hieronder vertelt dat al. Iconen: lezen, melding, maken, controle.

### Strook onder de vier items: werkt met wat je al gebruikt

**Kop (klein, h3):** Werkt met wat je al gebruikt.

**Tekst:**
Je mail, agenda, boekhouding, facturatie en CRM. Heeft een pakket een koppeling, dan sluit ik daarop aan. Heeft het die niet, dan is er meestal toch een weg, via een export, een gedeelde map of de mailbox. Je hoeft niet over op een ander systeem.

**Logo's, één rij, met het label "Werkt met":** Gmail · Outlook · Google Agenda · WhatsApp · Excel · Exact Online · Moneybird · e-Boekhouden · Mollie · HubSpot

> In één kleur (`--fg-2`, gedimd, vol bij hover), geen links. Bestanden en bronnen: `src/assets/huisstijl/koppelingen/`. Outlook, Excel en Mollie staan als naam in mono, omdat er geen nette eenkleurige SVG is.

## 6. Hoe het werkt

**Kop:** Hoe het werkt.

**Intro:** Je ziet iets werkends op je eigen proces, met een vaste prijs erbij, voordat je iets betaalt.

**1. Werksessie**
In een uur tekenen we uit hoe het werk nu loopt. Liefst met degene die het nu doet.

**2. Demo en voorstel**
Daarna een werkende demo op jouw proces, met een vaste prijs en planning. Tot hier kost het niets.

**3. Bouwen in fases**
Eén proces of een heel platform, in fases met een vaste prijs. Geen uurtje-factuurtje.

**4. Daarna**
Ik houd het draaiend en bouw door. Het draait op jouw naam, dus verder met een ander kan altijd.

**Knop:** Plan een kennismaking

> *Ingekort (15 okt):* stappen van 32-38 naar 15-19 woorden. Het blok "Je zit niet aan mij vast" vervalt; de kern staat nu in stap 4.

## 7. Over Christian

**Kop:** Ik bouw het, en ik blijf erbij.

**Tekst:**
Ik ben Christian. Ik bouw maatwerksoftware voor bedrijven waarvan het werk niet in een standaardpakket past. Soms zit daar AI in, vaak is het gewoon goede software.

Ik heb econometrie gestudeerd en toetste daarna risicomodellen voor banken. Daar leerde ik niets aan te nemen voordat het is nagerekend.

Je hebt één vast aanspreekpunt. Als er iets is, bel of app je gewoon.

**Feitjes naast het portret:** Opleiding: MSc Econometrie · Eerder: Zanders (ING, bunq) · Kantoor: Amsterdam

**Link:** Connect op LinkedIn

> *Ingekort (15 okt):* Zanders/ING/bunq stond twee keer; "de software draait op jouw naam" staat nu bij Hoe het werkt, stap 4.

## 8. Vragen

Acht vragen, elk antwoord één of twee zinnen. Schema (`faqItems`) en sectie gelijk houden.

**Wat kost het om AI-software of een AI-tool te laten bouwen?**
Dat hangt af van wat er nodig is. Na de werksessie en de demo krijg je een vaste prijs per fase, voordat we beginnen.

**Vervangt dit mijn mensen?**
Nee. Het systeem doet het werk dat regels volgt; je mensen houden het oordeel. Zo neem je met dezelfde mensen meer opdrachten aan.

**Er bestaat toch al software voor mijn branche?**
Vaak wel, en past het, gebruik het dan. Ik kom pas in beeld als je Excel ernaast laat lopen of dingen overtypt.

**Werkt dit met de software die ik nu al gebruik?**
Ja. Ik koppel het aan de systemen waar je al in werkt, zoals je mail, planning, boekhouding of CRM. Heeft een pakket geen koppeling, dan zoek ik een andere weg, bijvoorbeeld via een export.

**Wat gebeurt er met mijn software als jij er straks mee zou stoppen?**
Dan draait alles door. Het staat op jouw naam en een andere ontwikkelaar kan het overnemen.

**Is mijn data veilig als ik AI gebruik?**
Ja. Europese hosting, een verwerkersovereenkomst, en je data wordt nooit gebruikt om modellen te trainen.

**Kan AI dit al betrouwbaar, of is het nog speelgoed?**
Voor werk dat regels volgt wel. Ik meet hoe vaak het systeem goed zit en stuur alles waar het twijfelt naar een mens.

**Hoe lang duurt het voordat ik iets werkends heb?**
De demo zie je binnen ongeveer een week na de werksessie. Daarna levert elke fase iets bruikbaars op.

> *Ingekort (15 okt):* van 10 vragen en ± 520 woorden naar 8 vragen en ± 180. Weg: "Hoe ziet de eerste stap eruit?" (staat bij Hoe het werkt) en "Heb ik een eigen IT-afdeling nodig?" (staat bij Over).

## 9. Contact

**Kop:** Waar loopt het bij jou vast?

**Tekst:** Plan een kennismaking van een half uur. Past het, dan volgt een werksessie.

**Knop (op het zeegezicht):** Plan een kennismaking

**Daaronder, klein:** Nog aan het aftasten? Laat één regel achter, of stuur een appje. info@liebenberg.ai · +31 6 37220535

> De bronvermelding van het schilderij ("Achtergrond: Willem Roelofs, Zeegezicht bij Heijst, Rijksmuseum") verhuist naar de footer.

## 10. Footer

**Regel:** Gebouwd in Amsterdam.

> *Was:* "Maatwerk software, gedreven door AI. Wiskundig onderbouwd en klaar voor productie." Die zin kan op elke AI-site staan.

---

**Bronvermelding (klein, mono):** Schilderijen: Rijksmuseum (publiek domein).

## Grens met de voorwaarden *(intern, niet voor op de site)*

De copy noemt geen voorwaarden, maar mag ze ook niet tegenspreken. Bron: Algemene voorwaarden — Bonsai, NLdigital en mijn eigen set (okt 2026) §4-5.

| Mag | Mag niet |
|---|---|
| Je data blijft van jou, altijd te exporteren | "Het is van jou" zonder uitleg, "je wordt eigenaar", "de IP is van jou" |
| De software draait op jouw naam (hosting, database, domein) | Beloftes over broncode of gebruiksrecht bij producten of abonnementen, zoals de signaalfeed |
| Een ander mag het overnemen of onderhouden | Iets wat de huidige voorwaarden niet dekken, zolang de NLdigital-set met de continuïteitsalinea nog niet is ingevoerd |
| Vaste prijs per fase, vooraf bekend | Bedragen, "vanaf"-prijzen of bandbreedtes op de site |

## Controle na het doorvoeren

Deze woorden mogen nergens meer op de homepage staan (zoeken in de repo): `onze`, `buzzwords`, `overspoeld`, `gedreven door AI`, `Wiskundig onderbouwd`, `end-to-end`, `2.090`, `2.225`, `2.500`, `20.895`, `25.000`, `traditionele software`.

En geen van deze patronen: "niet X, maar Y", rijtjes van drie als stijlmiddel, gedachtestreepjes, "naadloos", "ontzorgen", "slim", "next level".
