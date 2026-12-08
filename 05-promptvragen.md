# Vragenlijst voor een goede prompt

Een AI-video wordt pas goed als de prompt precies zegt wat je wilt. Beantwoord daarom **voor elke video** eerst deze vragen.
Daarna zet je de antwoorden met de formule onderaan om in een prompt.

Tip: je kunt deze vragen ook aan Claude laten stellen. Zeg dan: "Stel me de promptvragen voor een nieuwe video."

## Deze lijst groeit mee
We beginnen als beginners. Daarom zijn er drie niveaus. Je beantwoordt de vragen van jouw niveau en alles daaronder.

| Niveau | Wanneer | Wat erbij komt |
|---|---|---|
| **Beginner** (nu) | Eerste weken | Alleen de vragen met ⭐ hieronder. Simpel houden, leren wat werkt. De AI-director (Astra 6) vult het verloop aan |
| **Gevorderd** | Na ± 1 maand / 8 video's | Alle vragen van deel 1 en 2: camera, beweging, geluid, wat niet mag. Zelf het scène-sjabloon met shots en tijden invullen |
| **Expert** | Na ± 3 maanden | Zelf aan te vullen op basis van `leerlog.md` (bv. lenzen, kleurgradatie, ritme, vervolgshots) |

**Huidig niveau: Beginner** (sinds 2026-12-08)

Na elke video vullen we de evaluatie in (zie `afleveringen/_sjabloon.md`) en de lessen gaan naar [`leerlog.md`](leerlog.md).
**Eén keer per maand** bekijken we het leerlog en passen we deze vragenlijst aan: vragen toevoegen, schrappen of verbeteren, en eventueel een niveau omhoog.
Elke wijziging noteren we onderaan in de "Versiegeschiedenis".

## Deel 1: de hele video (één keer per aflevering)

| Vraag | Voorbeeld |
|---|---|
| ⭐ **Voor wie** is deze video? | Gezinnen met kinderen; mensen uit de buurt |
| ⭐ **Waarom**: wat moet de kijker na afloop weten of voelen? | "Een Jersey-koe geeft romige melk"; glimlachen |
| ⭐ **Wat** gebeurt er in één zin? | Eke 824 wil als eerste naar buiten in de lente |
| ⭐ **Wie** spelen er mee? | Eke 824, Boer Bart |
| ⭐ **Waar** speelt het? | Stal, daarna de weide |
| ⭐ **Wanneer**: seizoen, moment van de dag, weer? | Lente, vroege ochtend, dauw en zon |
| **Welk gevoel** of welke toon? | Vrolijk en spannend, grappig einde |
| **Hoe lang** en voor welk platform? | 45 sec, 9:16, alle platforms |
| ⭐ **Hoe eindigt** het? | Eke rent de wei in + "Kom het echt bekijken" |

## Deel 2: elk shot (3–5 seconden)

| Vraag | Voorbeeld |
|---|---|
| ⭐ **Wie** is in beeld? (naam van de personagekaart) | Eke 824 |
| ⭐ **Wat doet** die precies? (één handeling) | Duwt met haar neus de staldeur open |
| ⭐ **Welke emotie** heeft het gezicht? | Nieuwsgierig, ogen wijd open |
| **Waar** staat ze, en wat zie je op de achtergrond? | In de deuropening, wei met zon op de achtergrond |
| **Wanneer**: licht en weer? | Vroege ochtend, zacht goudkleurig licht |
| ⭐ **Camera**: welke shotgrootte en welke hoek? (zie `07-camera.md`) | Close-up, ooghoogte van de koe |
| ⭐ **Bokeh**: welke lichtjes glinsteren onscherp in de achtergrond? | Dauw in de zon, lampjes in de stal |
| ⭐ **Compositie**: op welke derdelijn staat het personage, en welke kant op kijkt het? (zie `02-stijlgids.md`) | Linkerlijn, kijkt naar rechts de wei in |
| ⭐ **Onscherpe voorgrond**: wat staat er onscherp vooraan, en aan welke kant? | Grashalmen links onderin |
| **Camerabeweging**? Richting, tempo, wat blijft stil, en hoe ziet het eindbeeld eruit? (zie `07-camera.md`) | Langzaam naar achteren (dolly out), eindigt wijd met de wei |
| **Geluid** in dit shot? | Krakende deur, vogels |
| **Wat mag NIET** gebeuren? | Geen extra koeien, geen tekst in beeld |

## Formule: van antwoorden naar prompt

> **[vaste stijl-prompt]** + **[vaste personagebeschrijving van de kaart]** + **[handeling]** + **[emotie]** + **[plek en achtergrond]** + **[licht, weer, seizoen]** + **[camera en beweging]**

Voorbeeld (Engels, zo begrijpt de AI het meestal het best):

> Stop-motion claymation, handmade plasticine figures with visible fingerprints, miniature farm set with felt grass and wooden barn, soft warm golden-hour lighting, cinematic wide-angle feel, shallow depth of field with a soft out-of-focus foreground element and creamy bokeh in the blurred background, vertical 9:16. Eke 824, a small Jersey cow made of plasticine: [vaste beschrijving van de kaart]. She pushes the barn door open with her nose, curious with wide eyes. Rule of thirds: Eke placed on the left third line, eyes on the upper third line, open space to the right. Blurred felt grass blades in the out-of-focus foreground on frame right. Behind her a sunny green meadow, soft and blurred, with morning dew sparkling as round bokeh. Early spring morning. Close-up at cow eye level, slow dolly out.

## Vaste regels
- **Eén handeling per shot.** Twee dingen tegelijk gaat vaak mis.
- Personagebeschrijving **altijd letterlijk kopiëren** van de kaart. Niet zelf anders opschrijven (karakters veranderen niet!).
- Altijd ook het **charactersheet** van de personages meegeven. Bij een close-up de gezichtsafbeelding (afbeelding 3) extra benadrukken.
- Van wijd naar close-up? Twee shots met een knip, niet inzoomen.
- Eerst testen in **480p**, pas na goedkeuring in 720/1080p.
- Werkt een prompt goed? Bewaar hem in het afleveringsbestand, met het model en de seed.

## Versiegeschiedenis
| Datum | Versie | Wat veranderd |
|---|---|---|
| 2026-12-08 | 1.0 | Eerste vragenlijst, niveau Beginner |
| 2026-12-08 | 1.1 | Shotvraag "onscherpe voorgrond" toegevoegd |
| 2026-12-08 | 1.2 | Shotvraag "bokeh" toegevoegd; stijl-prompt: wijds, cinematisch gevoel |
| 2026-12-08 | 1.3 | Cameravragen verwijzen naar de spiekbrief `07-camera.md` |
| 2026-12-08 | 1.4 | Shotvraag "compositie" (regel van derden) toegevoegd |
