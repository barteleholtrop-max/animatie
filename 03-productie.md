# Productie: hoe maken we een aflevering?

## Moet je kleipoppetjes kunnen maken?
**Nee.** Er zijn drie routes. We raden route C aan.

| Route | Hoe | Voor | Tegen |
|---|---|---|---|
| **A. Volledig AI** | Personages en scènes worden met AI gemaakt in klei-stijl | Snel, geen kleiwerk, 2×/week haalbaar | Personages kunnen per shot iets veranderen |
| **B. Echte stop-motion** | Echte poppetjes, foto voor foto | Echt ambacht, uniek | Heel veel werk: 1 minuut ≈ 1–2 weken. 2×/week niet haalbaar |
| **C. Hybride (aanbevolen)** | Eén keer per personage een simpel echt kleipoppetje (of een AI-ontwerp) maken. Daarvan foto's als vaste referentie. Daarna maakt de AI de scènes | De AI houdt zich aan echte referenties, dus consistenter. En de echte poppetjes kun je op de boerderij laten zien | Eenmalig wat knutselwerk |

Bij route C hoeft het poppetje niet mooi te zijn: de AI maakt het netjes, het gaat om vaste vormen en kleuren.
De echte poppetjes kunnen later een fotoplek of vitrine op de boerderij worden: de brug tussen klei en echt.

## Het grootste risico: consistentie
Over twee jaar moeten Bart, de koeien en de kippen er elke week hetzelfde uitzien. Daarvoor:
1. **Personagekaart** per figuur (zie `personages/`), met een vaste beschrijving en vaste referentiebeelden.
2. **Charactersheet**: per personage precies **3 afbeeldingen: voorkant, achterkant en een close-up van het gezicht, licht gedraaid**. Niet meer: meerdere gezichten of uitdrukkingen kunnen een conflict geven (één duidelijke identiteit). Altijd dit sheet meegeven aan de AI.
3. **Vaste stijl-prompt** (zie `02-stijlgids.md`).
4. **Stemmen vastleggen**: steeds dezelfde (eigen of AI-)stem per personage.
5. Liever **veel korte shots (3–5 sec)** dan lange shots: daarin verandert minder.
6. **Decorsheet per vaste plek** (zie `decors/`): 3 beelden van de plek, als element meegeven in elke shot op die plek, plus de vaste decortekst in de prompt. Zo blijft de boerderij dezelfde.
7. **Eén ding tegelijk veranderen tussen shots**: óf de hoek, óf de plek, óf het licht.
8. **Frames doorgeven**: het laatste frame van een shot is het eerste frame (startbeeld) van de volgende shot.

### Decor blijft niet hetzelfde
AI heeft geen geheugen: elke shot verzint de achtergrond opnieuw. Daarom: decorsheet als referentie, vaste decortekst letterlijk in elke prompt, dezelfde licht-preset, lens en kleurpalet in Cinema Studio voor alle shots, rustige camera (geen orbit of draai), en de moeilijkste shot eerst testen. Alles staat in `decors/README.md`.

### Gezicht in wijde shots en close-ups
Het gezicht kan veranderen tussen wijde shots en close-ups. In een **wijd shot** is het gezicht klein, dus de AI heeft weinig pixels en gaat zelf invullen. In een **close-up** moet hij veel detail verzinnen. Zo voorkom je dat:
- **Simpele klei-gezichten.** Hoe eenvoudiger het gezicht (ronde ogen, simpele neus, weinig details), hoe minder er kan veranderen. Dit is een groot voordeel van de klei-stijl.
- **Herkenning van ver.** Elk personage heeft kenmerken die je ook van ver ziet: silhouet, eigen kleur, petje of kleding, het gele oormerk "824" van Eke. In wijde shots herken je het personage daaraan, niet aan het gezicht.
- **Close-ups altijd met de gezichtsafbeelding (afbeelding 3) van het charactersheet.** Die geef je bij elk close-upshot extra mee als referentie.
- **Niet in één shot van wijd naar close inzoomen.** Tijdens zo'n zoom bedenkt de AI het gezicht onderweg opnieuw. Maak er liever twee shots van: een wijd shot en een **knip** naar de close-up.
- **Startbeelden eerst controleren.** Klopt het gezicht in het startbeeld van een close-up niet, verbeter dat beeld dan eerst (beeld bewerken). Pas daarna laat je het bewegen. Dat is goedkoper dan de video opnieuw maken.
- **Vergelijken.** Leg bij elke aflevering de close-ups naast de gezichtsafbeelding (afbeelding 3) van het charactersheet. Wijkt het af, dan keur je het af.

## Werkwijze per aflevering (± 3–5 uur)
1. **Idee kiezen** uit `afleveringen/ideeen.md`.
2. **Promptvragen** beantwoorden met `05-promptvragen.md` (voor wie, wat, waar, wanneer ...).
3. **Script** schrijven met het sjabloon `afleveringen/_sjabloon.md` (max. 60 sec, ± 100–130 woorden).
4. **Shotlijst**: 6–12 shots van 3–5 sec. Beantwoord per shot de shotvragen uit `05-promptvragen.md`.
5. **Beelden maken**: per shot eerst een stilstaand beeld (met referenties), pas daarna dat beeld laten bewegen (beeld-naar-video).
   **Proefversies altijd in 480p** (zie "Credits besparen" hieronder).
6. **Stem en geluid**: stemmen inspreken of stemkloon gebruiken (zie `06-stemmen.md`), plus geluiden van de echte boerderij. Echte koeiengeloei is een mooi detail.
7. **Monteren**: met ondertitels, vaste openings- en eindtune, en een eindkaart "Bezoek de boerderij".
8. **Controle** met de checklist hieronder, daarna inplannen.

## Gereedschap (voorstel, nog kiezen)
- **Beeld en video**: een AI-videotool die met referentiebeelden of vaste "personages" werkt (bv. Higgsfield, Runway, Kling, Veo).
- **Personages vastleggen in Higgsfield** (uitgezocht op 2026-12-08):
  - **Soul 2.0 met Soul ID**: je traint één persoon met 5–20 foto's (± 10 min). Het is gemaakt voor **realistische mensen**, alleen voor **stilstaande beelden**, en werkt alleen in Soul 2.0 / Soul Cinema. Er past **één personage per beeld** in, en het werkt niet voor dieren.
  - **Elements**: je slaat een personage op vanaf één referentiebeeld. Dit werkt ook voor **dieren** (Eke 824), met **meerdere personages in één shot**, en in de video-modellen (o.a. Kling 3.0, Seedance 2.0).
  - **Soul Cinema**: maakt **filmische, bioscoopachtige stilstaande beelden** (dramatisch licht, concept art), ook in 9:16 en 21:9. Kan met een Soul ID werken (één personage per beeld) en met één referentiebeeld.
    Mogelijk handig voor: **startbeelden** van sfeervolle shots, **thumbnails/omslagen**, **posters** per seizoen en beelden van de **echte boerderij**. Testen of de klei-look blijft; het model trekt naar realistisch.
  - **Voorstel**: Elements als hoofdroute voor alle personages. Soul ID eventueel testen voor de klei-Bart of de klei-Rianne (480p/goedkope test), om te zien of het de klei-look vasthoudt.
- **Cinema Studio 4.0 (Higgsfield), met "AI-director"** (uitgezocht op 2026-12-08):
  - De AI-director heet **Astra 6** (volgens de cursus; via de Higgsfield-koppeling zelf kon ik hem niet terugvinden). Hij maakt van een geschreven prompt een **lopende video**, zorgt voor een **logisch verloop** en **vult details aan**: camera, licht, tempo, genre.
  - Je kunt zelf kiezen: **camera, lens, diafragma** (hoe groot het diafragma, hoe meer blur en bokeh), **montagetempo, genre, tijdperk, lichtopstelling** en **kleurenpalet**.
  - Video's van 4–30 sec, staand 9:16, **480p**/720p/1080p. Een startbeeld en een eindbeeld, en tot 30 referentiebeelden (personages, plek, stijl).
  - **Kansen**: blur, bokeh en een wijds gevoel stel je met lens en diafragma in, in plaats van ze met woorden te vragen. En als we **elke aflevering dezelfde instellingen** gebruiken, ziet de serie er steeds hetzelfde uit.
  - **Risico's**: de AI-director herschrijft je prompt. Hij kan de personagebeschrijving veranderen of de klei-look "echter" maken. Controleer dus altijd of de personages nog kloppen met hun kaart. Zet ook het automatisch gegenereerde geluid uit als we eigen stemmen gebruiken.
- **Seedance 2.5** heeft een **conceptmodus**: eerst een 480p-concept, en dat concept kun je binnen 7 dagen **afmaken in een hogere resolutie**. Dan blijft de video gelijk aan wat je hebt goedgekeurd. Dat lost het probleem op dat een nieuwe versie in hoge resolutie er anders uitziet.
- **Stem**: eigen stem (het leukst en echtst), of een AI-stem met vaste instelling.
- **Montage**: CapCut of DaVinci Resolve.
- **Opslag**: één gedeelde map met per aflevering de beelden. Hier in GitHub alleen de afspraken, scripts en shotlijsten (geen grote videobestanden).

## Budget (berekend op 2026-12-08)
Kosten van één shot van 5 sec, staand, zonder gegenereerd geluid, met **Seedance 2.5** in Higgsfield:

| Resolutie | Credits per shot |
|---|---|
| 480p (proef) | 15 |
| 720p | 35 |
| 1080p | 80 |

Ter vergelijking, beelden: Soul 2.0 ± 0,12, GPT Image 2.6 met referentie 0,75, Seedream 5.5 ± 1,5 credit.

**Een reel van ± 50 sec = ± 10 shots:**
- Proeven: 10 shots × gemiddeld 2 pogingen × 15 = **± 300 credits**
- Definitief in 720p: 10 × 35 = **± 350** → totaal **± 650 credits per reel**
- Definitief in 1080p: 10 × 80 = **± 800** → totaal **± 1.100 credits per reel**

**Per maand (± 6 reels):** ± 3.900 credits in 720p, ± 6.600 in 1080p. Dat is meer dan het Plus-abonnement (1.200 credits per maand).

Manieren om het betaalbaar te houden:
- **720p als standaard.** Op een telefoon is het verschil met 1080p klein; eventueel achteraf opschalen.
- **Kortere reels** (30 sec = ± 6 shots) of minder shots per reel.
- **Niet elk shot als video**: een stilstaand klei-beeld met een kleine camerabeweging in de montage is bijna gratis.
- **Goedkopere modellen testen** (bv. Seedance 2.0 Mini) en het verschil in het leerlog zetten.
- **Eerst een ritme van 1 reel per week**, en pas opschalen als de werkwijze staat.

**Aanbiedingen gezien op 2026-12-08 (jaarbetaling, actieprijzen):**

| Abonnement | Prijs | Credits/maand | Dekt onze ± 3.900 credits? |
|---|---|---|---|
| Higgsfield Ultra 6K | € 80/mnd (was € 258), jaarlijks | 6.000 (± 400 Seedance-2.5-video's in 480p, of ± 170 shots in 720p) | Ja, met ruimte |
| Higgsfield Team | € 45 per persoon/mnd, min. 2 | 1.000 per persoon | Nee |
| OpenArt Plus / Pro | € 25 / € 41 per mnd, jaarlijks | 12.000 / 24.000 OpenArt-credits | Onbekend: eerst testen wat één shot kost |

Tip bij Higgsfield Ultra: de eerste **7 dagen** zijn beeldmodellen (Nano Banana Pro, Seedream 5.0 Pro, GPT Image 2.6) **onbeperkt**. Gebruik die week om alle charactersheets en decorbeelden te maken.

Prijzen veranderen vaak. Controleer ze per kwartaal en werk deze tabel bij.

## Storyboard: wel of niet?
Een storyboard is een reeks stilstaande beelden, één per shot, die laat zien hoe de video eruit gaat zien. Je maakt het vóórdat je dure video's laat maken.

Er zijn twee manieren:

| Manier | Hoe | Wanneer |
|---|---|---|
| **Met storyboard (startbeelden)** | Per shot eerst een stilstaand beeld maken en goedkeuren, daarna dat beeld laten bewegen | **Avontuur** en **Klei en echt**: meerdere shots, meerdere personages, strenge eisen aan hetzelfde uiterlijk |
| **Zonder storyboard** (zoals de UGC-skill uit de cursus) | Personage, plek en voorwerp als **aparte** referenties direct aan het videomodel geven. Niet eerst het personage in de plek "plakken" tot één startbeeld | **Bart vlogt**: één doorlopende "telefoonopname" waarin de beweging natuurlijk moet voelen |

Waarom we voor de gewone afleveringen wél een storyboard maken:
- Stilstaande beelden kosten veel minder credits dan video. Fouten vind je dus goedkoop.
- Je controleert per shot of het personage klopt met de kaart, **voordat** het gaat bewegen.
- Je ziet of de shots samen een verhaal vertellen.

Waarom de UGC-skill het afraadt: als je het personage eerst in een samengevoegd beeld zet, oogt het in de video soms "opgeplakt" en beweegt het stijver. Bij een vlog telt die natuurlijke beweging zwaarder.

Het storyboard mag ook heel simpel beginnen: een snelle schets of een paar steekwoorden per shot. De echte startbeelden maak je pas als het verhaal klopt.

## Credits besparen: eerst 480p, dan pas hoge kwaliteit
- **Alle proefvideo's maken we in 480p.** Dat kost veel minder credits, en het is genoeg om beweging, compositie en verhaal te beoordelen.
- Pas als een shot **goedgekeurd** is, maken we de definitieve versie in **1080p** (of 720p als 1080p te duur is of geen verschil maakt).
- **Let op:** een AI-video opnieuw maken in een hogere resolutie geeft vaak een net **iets andere** video, ook met dezelfde prompt en hetzelfde startbeeld. Daarom:
  - Noteer bij een goedgekeurd shot altijd het startbeeld, de prompt, het model en (als de tool die geeft) de *seed*.
  - Lijkt de nieuwe versie te veel af te wijken, dan kunnen we de goedgekeurde 480p-versie ook **opschalen** (upscale) naar 1080p.
- Stilstaande startbeelden zijn goedkoop: maak die gerust meteen in hoge kwaliteit, want ze bepalen hoe het shot eruitziet.

## GitHub en Higgsfield: Claude als brug
Er is geen directe koppeling tussen GitHub en Higgsfield. Wel kan Claude in één sessie bij **allebei**:
1. Claude leest uit GitHub de afspraken: stijlzin, personagekaarten, promptvragen, scène-sjabloon.
2. Claude maakt daarmee de prompts en zet ze klaar in Higgsfield (beelden, video, elementen).
3. Claude schrijft terug in GitHub wat er gebruikt is: prompt, model, instellingen, take-nummer en de **link of ID** van het resultaat.

Afspraken:
- **Credits**: Claude laat altijd eerst de kosten zien en wacht op een "ja" voordat er iets gemaakt wordt. Proefversies in 480p.
- **Bestanden**: beelden en video's blijven in Higgsfield (of de gedeelde map). In GitHub staan alleen de afspraken, prompts en links.
- **Elementen**: de ID van elk element komt op de personagekaart. Zo gebruikt iedereen altijd hetzelfde element.

## Werken met Astra 6 (AI-director)
Astra 6 vult aan wat je niet zegt. Dat is handig, maar bij ons mag hij **niets aan de personages en de stijl veranderen**. Daarom:
- **Wat vastligt, geven we altijd zelf mee**: de vaste stijlzin, de @elementen met hun charactersheets, en de vaste camera-instellingen. Astra 6 mag alleen invullen wat nog open is: verloop, kleine handelingen, timing.
- **Zeg ook wat er níet bij mag**, bijvoorbeeld: *no extra characters, no text on screen, keep the claymation look, do not change the characters' appearance.*
- **Lees de aangevulde prompt** als je die kunt zien. Staat er iets in dat niet klopt met een personagekaart, haal het weg.
- **Bewaar de aangevulde prompt** in de tabel "Takes" van de aflevering. Dat is de prompt die echt gebruikt is, en die heb je nodig om een goede take later terug te halen.
- **Per niveau**:
  - **Beginner**: korte prompt (antwoorden op de ⭐-vragen) + vaste stijlzin + elementen, en Astra 6 maakt er een scène van. Goed om te leren wat werkt.
  - **Gevorderd**: zelf het scène-sjabloon invullen (`08-scene-prompt.md`), met shots en tijden. Astra 6 vult alleen nog de kleine details aan. Zo heb je meer controle over continuïteit.

## Fouten oplossen
Zie `08-scene-prompt.md`: kijk naar actie, continuïteit en camera. Komt dezelfde fout steeds terug? Verbeter dan eerst de **referentie** of de **prompt**, en pas daarna maak je een nieuwe take.

## Leren en verbeteren
- Na elke video: evaluatie invullen in het afleveringsbestand en de les in `leerlog.md` zetten.
- Elke maand: leerlog doorlezen, vragenlijst en werkwijze aanpassen, en kijken of we een niveau omhoog kunnen (zie `05-promptvragen.md`).

## Checklist voor publicatie
- [ ] Zien alle personages eruit zoals op hun kaart?
- [ ] Is het gezicht in de close-ups gelijk aan het charactersheet, en zijn de personages in de wijde shots herkenbaar?
- [ ] Haak in de eerste 3 seconden?
- [ ] Eén duidelijke boodschap over de boerderij?
- [ ] Ondertitels kloppen?
- [ ] Eindkaart met bezoekinformatie?
- [ ] AI-label aangezet op het platform? (zie `04-publicatie.md`)

## Voorraad opbouwen
Begin pas met posten als er **minstens 6–8 afleveringen klaar** zijn. Dan kan een drukke week op de boerderij (oogst, kalveren) het schema niet breken.
