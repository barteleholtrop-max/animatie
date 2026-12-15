# Elementen-register (Higgsfield)

Dit is de lijst van alle Higgsfield **Elements** van de serie. Claude, ChatGPT en Bart gebruiken **alleen deze lijst** om te weten welk Element bij welk personage, decor of voorwerp hoort.

- **Waar staan ze?** In het Higgsfield-account van de boerderij, bibliotheek **My Elements**. Iedereen (en elke AI) die met dat account is gekoppeld, kan ze gebruiken.
- **Gebruiken in een prompt (via de Higgsfield-koppeling):** zet de ID tussen `<<<` en `>>>` in de prompt, bijvoorbeeld `<<<c156cdd7-9f52-...>>> walks into the shop`. Alleen `@naam` typen werkt via de koppeling **niet**. In de Higgsfield-website kies je het Element zelf en typ je `@naam`.
- **Werkt met (december 2026):** beeld: Nano Banana Pro, Nano Banana 2, GPT Image 2.6, Seedream 4.5/5.0 lite, Cinema Studio Image 2.5. Video: Seedance 2.0, Cinema Studio Video 2 en 3.0, Kling 3.0 (alleen met startbeeld).

## Namen (besluit 2026-12-15)
Elk Element krijgt een vaste naam, zodat je alles snel terugvindt door op het voorvoegsel of de naam te zoeken.

| Soort | Naam (handle) | Weergavenaam | Voorbeeld |
|---|---|---|---|
| Personage | `char_<naam>` | De naam zelf | `char_nico` / Nico, `char_eke-824` / Eke 824 |
| Decor (plek) | `loc_<plek>` | De plek zelf | `loc_winkel` / Winkel, `loc_restaurant` / Restaurant |
| Voorwerp | `prop_<voorwerp>` | Het voorwerp zelf | `prop_melktank` / Melktank |

- Alleen kleine letters, woorden met een streepje (`eke-824`), **geen** nummers als `-1` erachter.
- Eén naam per ding. Komt er echt een nieuwe versie (bijv. de winkel is verbouwd), dan blijft de naam gelijk en noteren we de nieuwe versie in de versietabel van de kaart.
- Elementen die nog niet zo heten (zie de lijsten hieronder) hernoemen we, maar pas na akkoord van Bart.

## Regels
1. **Eén Element per personage, decor of voorwerp**, met een naam volgens de tabel hierboven.
2. **Alleen goedgekeurde beelden** in een Element. Status in Higgsfield: *approved*.
3. **Wie een Element maakt, zet het hier meteen in de lijst**, met ID en datum. Bestaat er al een, dan maak je geen tweede.
4. Decor-Elements bevatten alleen de **3 stilstaande beelden** van de decorsheet. Motion-filmpjes bewaren we los (zie "Losse filmpjes").
5. Geen beeld-links of persoonlijke foto's in deze lijst: de repository is openbaar.

## Personages
| Element (naam) | Weergavenaam | ID | Kaart | Status |
|---|---|---|---|---|
| `char_bart` | Boer Bart | `c156cdd7-9f52-46bf-8ebd-4b905b97252f` | [boer-bart.md](personages/boer-bart.md) | Approved (was `char_bartele`) |
| `char_rianne` | Rianne | `9703f435-47c4-4a22-a387-f7ddcd656fdd` | [rianne.md](personages/rianne.md) | Approved (was `char_rianne-1`) |
| `char_theunis` | Theunis | `5aa2d86b-2c08-4fdd-81df-702e399b815b` | | **Dubbel, niet approved: wordt verwijderd** |
| `theunis` → `char_theunis` | Theunis | `1d8d205b-c576-4ec4-b893-692fe8677896` | [theunis.md](personages/theunis.md) | Approved. Krijgt de naam `char_theunis` zodra de dubbele weg is |
| `char_tjitte` | Tjitte | `f6974b61-124a-4b5d-864c-6871558f36c2` | | **Dubbel, niet approved: wordt verwijderd** |
| `tjitte` → `char_tjitte` | Tjitte | `f6c99f36-042f-493a-8146-cf1d228ce239` | _geen kaart_ | Approved, met beschrijving van de mimiek. Krijgt de naam `char_tjitte` zodra de dubbele weg is |
| `char_nico` | Nico | `6e35a036-b8cb-43c2-a085-de083dbedf86` | _geen kaart_ | Na te kijken |
| `char_lutzen` | Lutzen | `2d5ab915-6b54-46ef-a122-1d472abdd053` | _geen kaart_ | Approved (was `char_lutzen-1`) |
| `char_minne` | Minne | `eb6b2789-7b74-4cf1-ac27-25ad26b9f93e` | _geen kaart_ | Approved (was `minne`) |
| _nog maken_: `char_eke-824` | Eke 824 | | [eke-824.md](personages/eke-824.md) | **Ontbreekt** |

## Decors (plekken)
| Element (naam) | Weergavenaam | ID | Kaart | Status |
|---|---|---|---|---|
| `loc_boerderij-vooraanzicht` | boerderij vooraanzicht | `8877763a-a0a3-4745-96a7-d15cbb487695` | [erf.md](decors/erf.md)? | Na te kijken |
| `loc_boerderij-bovenaanzicht` | boerderij bovenaanzicht | `0f4b912e-5a2b-4289-9d25-8d8919e53916` | | Na te kijken |
| `loc_karakter-boerderij` | Karakter boerderij | `c72129bf-59b5-4b04-954f-0ac61215876f` | | Na te kijken |
| `loc_restaurant` | Restaurant | `b3794655-e273-4b09-a90d-9760d4ee91a6` | [restaurant.md](decors/restaurant.md) | Nog niet approved (was `loc_restaurant-vanuit-keuken`). Eén beeld; wordt aangevuld tot decorsheet |
| `loc_boerderij-binnen-keuken` | boerderij binnen keuken | `740b558b-b55c-4b17-ad85-c90c26248c37` | | Na te kijken |
| _nog maken_: `loc_winkel` | Winkel | | [winkel.md](decors/winkel.md) | **Volgende**: decorsheet uit `woonhuis.blend` + echte foto's |

## Voorwerpen en overig
| Element (naam) | Weergavenaam | ID | Status |
|---|---|---|---|
| `prop_start` | Start | `3aa87bb5-2061-4d94-8acc-4fc25a43dcdf` | Geen beeld, alleen een opgeslagen prompt (Eke bij de staldeur). Geen echt voorwerp: na te kijken of hij weg mag |

## Losse filmpjes (motion)
| Wat | Higgsfield-ID | Gemaakt van | Door | Datum |
|---|---|---|---|---|
| | | | | |

## Versies
| Datum | Wat | Door |
|---|---|---|
| 2026-12-15 | Register gemaakt uit de bestaande Elements in My Elements (ID's gecontroleerd in Higgsfield) | Claude |
| 2026-12-15 | Naamafspraak: `char_`, `loc_`, `prop_` | Bart |
| 2026-12-15 | Hernoemd in Higgsfield: `char_bart`, `char_rianne`, `char_lutzen`, `char_minne`, `loc_restaurant` | Claude, na akkoord Bart |
