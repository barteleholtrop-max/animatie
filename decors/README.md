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
