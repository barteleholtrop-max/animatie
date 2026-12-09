# Decors: de boerderij blijft dezelfde

**Hoofdregel: het decor verandert niet.** De boerderij is een vast "personage", net als Bart, Rianne en Eke 824.
Een vaste plek krijgt een **decorsheet**, een vaste naam en een vaste beschrijving. In elke shot op die plek doen we de decorsheet mee als referentie.

## Waarom verandert de boerderij?
Een AI-model heeft **geen geheugen**. Elke shot verzint het de achtergrond opnieuw uit de tekst, en "een schuur" kan op duizend manieren. De achtergrond krijgt in de prompt ook weinig aandacht, dus het model vult hem steeds een beetje anders in.
De oplossing: geef het model iets om op te **kijken** (een beeld) in plaats van iets om te **verzinnen** (alleen tekst).

## Decorsheet = 3 afbeeldingen (zelfde stijl, zelfde licht)
1. **Overzicht (wijd)**: de hele plek, recht van voren, ooghoogte. Dit is het hoofdbeeld.
2. **Andere hoek**: dezelfde plek, ± 45° gedraaid, zodat het model de diepte kent.
3. **Herkenningspunten dichtbij**: de 2–3 dingen die je altijd moet zien (bijv. de rode deur, de lampionnen, de bar).

Zonder personages en met neutraal daglicht. Licht en seizoen zet je per shot in de prompt.
Maak het in de klei-stijl van `02-stijlgids.md`. Gebruik eventueel een echte foto van de plek als begin.

## Zo houd je het decor vast (10 tips uit de Higgsfield-gids, voor ons vertaald)
| # | Tip | Wat wij doen |
|---|---|---|
| 1 | Specifieke prompt | Plak altijd de **vaste decortekst** van de kaart, letterlijk, in elke prompt |
| 2 | Goede referenties | Decorsheet: 3 scherpe beelden, verschillende hoeken |
| 3 | Anker in plaats van tekst | Decorsheet als **element** in Higgsfield (`@restaurant`, `@erf`, …). Bij elke shot meesturen |
| 4 | Geen wilde camera | Eén rustige beweging per shot (push-in, pan, statisch). Geen draai, geen orbit om het decor |
| 5 | Lens en licht vast | In Cinema Studio dezelfde licht-preset, lens en kleurpalet voor álle shots van een aflevering. Noteer ze in de aflevering |
| 6 | Locatiereferentie | Dezelfde decorsheet in elke shot van de reeks (de kern van deze map) |
| 7 | Begin- en eindhouding | Beweging beschrijven als begin- en eindpositie |
| 8 | Eén ding tegelijk veranderen | Tussen twee shots óf de hoek, óf de plek, óf het licht. Nooit alle drie |
| 9 | Korte clips, frames doorgeven | Shots van 3–5 sec. Laatste frame van shot 1 = eerste frame van shot 2 |
| 10 | Moeilijkste shot eerst | Test eerst de shot met de meeste personages en het meeste decor, in 480p |

## Overzicht
| Plek | Kaart | Status | Element |
|---|---|---|---|
| Restaurant (in de schuur) | [restaurant.md](restaurant.md) | Concept | _nog maken_ |
| Erf | [erf.md](erf.md) | Concept | _nog maken_ |
| Stal | _nog maken_ | | |
| Weide | _nog maken_ | | |
| Kippenhok | _nog maken_ | | |

Status: **Concept** → (decorsheet goedgekeurd door Bart en Rianne) → **Vastgezet**. Daarna alleen veranderen via `besluiten.md`.
Echte veranderingen op de boerderij (nieuwe schuur, ander hek) mogen wél: dan maken we een nieuwe versie van de decorsheet en schrijven we de datum erbij.

## 3D-maquette van de boerderij (Higgsfield 3D Jutsu)
De boerderij bouwen we als **vaste 3D-studio**: een simpele maquette met de echte maten en indeling. Omdat de vormen vastliggen, staan schuur, hek en bar in elke shot op dezelfde plek.

**Hoe het werkt**
1. Maquette bouwen in **3D Jutsu** (Blender in Higgsfield, in de browser). Bouwen, aanpassen en renderen kost **geen credits**.
2. **Vaste camera's** in de maquette, bijv. `CAM_erf_wijd`, `CAM_restaurant_tafel`, `CAM_restaurant_bar`. Elke vaste camera = een vaste shot die we steeds opnieuw kunnen gebruiken.
3. Render per camera = **indeling van het decor**. Daar maakt de AI een klei-beeld van (*generate angles*, kost credits). Dat beeld gaat in de decorsheet.
4. Video: het klei-beeld als **startbeeld** voor Seedance 2.5 (kost credits, eerst 480p).

**Grenzen**
- 3D Jutsu kan alleen eigen bouwsels (simpele vormen) en modellen uit de eigen catalogus gebruiken, **geen eigen 3D-scan** van de boerderij.
- Een echte 3D-scan (Polycam, Luma, KIRI) kan wél in **Blender Studio** (gehuurde computer, kost credits per seconde) of in **Blender op je eigen computer** (gratis).
- De maquette hoeft niet mooi te zijn: hij bepaalt alleen **waar alles staat**. De klei-look komt van de AI.

**Wat Bart en Rianne aanleveren per plek**
- Een plattegrond op papier (bovenaanzicht), met de maten in stappen of meters
- Een **rondloop-video** van 30–60 sec: langzaam lopen, telefoon recht, ooghoogte, daglicht. Claude haalt er losse beelden uit en bouwt daarmee de maquette (alleen de grote vormen; materialen en details laten we weg)
- Foto's vanaf 3–4 vaste punten (in de hoeken en in het midden), met daglicht
- De 3 herkenningspunten (zie de kaart)
