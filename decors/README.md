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
| Restaurant (Gastenverblijf, 156 m²) | [restaurant.md](restaurant.md) | Concept | _nog maken_ |
| Erf | [erf.md](erf.md) | Concept | _nog maken_ |
| Melkveestal (660 m²) | [melkveestal.md](melkveestal.md) | Concept | _nog maken_ |
| Speelschuur (120 m²) | [speelschuur.md](speelschuur.md) | Concept | _nog maken_ |
| Winkel (84 m²) | [winkel.md](winkel.md) | Concept | _nog maken_ |
| Weide | _nog maken_ | | |
| Kippenhok | _nog maken_ | | |

### Plattegrond van de gebouwen
Bron: de situatieschets van de gebouwen (schaal 1:120, met maatlijn). Het bestand zelf staat **niet** in GitHub. Let op: de noordpijl op de tekening wijst naar beneden.

| Ruimte | Oppervlak | Decorkaart |
|---|---|---|
| Melkveestal (overdekt) | 660 m² | [melkveestal.md](melkveestal.md) |
| Gastenverblijf | 156 m² | [restaurant.md](restaurant.md) (= het restaurant uit de serie) |
| Speelschuur (30 gasten) | 120 m² | [speelschuur.md](speelschuur.md) |
| Privé (woonhuis) | 88 m² | _geen decor_ |
| Winkel | 84 m² | [winkel.md](winkel.md) |
| Verwerking | 44 m² + 30 m² (Verwerking 2, aan de stal) | _misschien later_ |
| WC | 25 m² | _geen decor_ |
| Opslag | _klein_ | _geen decor_ |

Status: **Concept** → (decorsheet goedgekeurd door Bart en Rianne) → **Vastgezet**. Daarna alleen veranderen via `besluiten.md`.
Echte veranderingen op de boerderij (nieuwe schuur, ander hek) mogen wél: dan maken we een nieuwe versie van de decorsheet en schrijven we de datum erbij.

## 3D-maquette van de boerderij (Blender op de Chromebook)
De boerderij bouwen we als **vaste 3D-studio**: een simpele maquette met de echte maten en indeling. Omdat de vormen vastliggen, staan schuur, hek en bar in elke shot op dezelfde plek.
Besloten op 2026-12-09 (zie `besluiten.md`): we bouwen in **Blender op de Chromebook**, niet meer in Higgsfield 3D Jutsu.

**Waarom Blender op de Chromebook**
- Gratis: bouwen, aanpassen en renderen kost geen credits en geen huur.
- Een echte 3D-scan van de boerderij (Polycam, Luma, KIRI) kan erin. In 3D Jutsu kan dat niet.
- **Claude Code** bedient Blender rechtstreeks: je beschrijft wat je wilt en Claude bouwt het.
- Het bestand staat bij ons zelf en blijft altijd hetzelfde.

**Opstelling** (alle stappen en de scripts staan in [blender-opstelling.md](blender-opstelling.md))
- **Starten:** klik op het icoon **Boerderij-studio** op de plank van de Chromebook. Blender opent met `boerderij-studio.blend`, de MCP-koppeling verbindt vanzelf en na ± 8 seconden opent Claude Code in de studiomap.
- Blender 5.3.1 in Linux op de Chromebook (`~/blender-5.3.1-linux-x64/blender`).
- Add-on **MCP for Blender** (paneel `N` → tabblad *MCP for Blender*). Verbindt automatisch; anders zelf op *Connect* klikken. Gegevens delen staat **uit**.
- Claude Code in de studiomap `~/boerderij-studio`, ingelogd met het Claude Pro-abonnement. De koppeling heet `blender` (`/mcp` moet een groen vinkje geven).
- Add-on **Blosm** met een eigen Google-sleutel (project *Boerderij in 3d* in Google Cloud, alleen *Map Tiles API*). Hiermee staat de luchtfoto van het echte erf als **onderlegger** in Blender (collectie `Google_onderlegger`, niet selecteerbaar, uit voor renders). Alleen om op na te bouwen: niet in de video's gebruiken.
- **Basisversie (besluit 2026-12-15): `woonhuis.blend`** op Google Drive (map *Boerderij-model back-up 2026-12-14*). Daarin staan woonhuis, restaurant, winkel en keuken met 25 vaste camera's. Het erf en de luchtfoto staan nog in `boerderij-studio.blend`.
- **Renderen in de cloud**: Claude opent de basisversie en rendert met Blender 5.3.1 (Cycles, CPU). De Chromebook hoeft daarvoor niet aan. Voor staande reels richt Claude de camera's in een **kopie** opnieuw op 9:16; de basisversie zelf blijft ongewijzigd.
- Oud vast bestand op de Chromebook: `~/boerderij-studio/boerderij-studio.blend`. Testrenders in `~/boerderij-studio/renders/`.
- Voor elke nieuwe film: open de studio en sla hem meteen op onder een nieuwe naam (bijv. `film-01.blend`). De studio zelf verandert alleen via `besluiten.md`.

**Vaste afspraken in de maquette**
- Echte schaal, in meters. Eenvoudige blokvormen: de maquette bepaalt alleen **waar alles staat**. De klei-look komt van de AI.
- Elke plek in een eigen collectie (`Restaurant`, `Erf`, `Stal`, …).
- Render staand **1080 × 1920 (9:16)**, lens **± 26 mm**, camera laag (± 1 m, ooghoogte van de dieren), neutraal daglicht, geen personages.
- Vaste camera's met vaste namen: `CAM_<plek>_<shot>`, bijv. `CAM_restaurant_wijd`, `CAM_restaurant_tafel`, `CAM_restaurant_bar`, `CAM_erf_wijd`. Elke vaste camera = een vaste shot die we steeds opnieuw gebruiken.

**Hoe het werkt**
1. Maquette bouwen in Blender (via Claude Code).
2. Render per vaste camera = **indeling van het decor**.
3. Daar maakt Higgsfield een klei-beeld van (kost credits). Dat beeld gaat in de decorsheet.
4. Video: het klei-beeld als **startbeeld** voor Seedance 2.5 (kost credits, eerst 480p).

**Wat Bart en Rianne aanleveren per plek**
- Een plattegrond op papier (bovenaanzicht), met de maten in stappen of meters
- Een **rondloop-video** van 30–60 sec: langzaam lopen, telefoon recht, ooghoogte, daglicht. Claude haalt er losse beelden uit en bouwt daarmee de maquette (alleen de grote vormen; materialen en details laten we weg)
- Foto's vanaf 3–4 vaste punten (in de hoeken en in het midden), met daglicht
- De 3 herkenningspunten (zie de kaart)
