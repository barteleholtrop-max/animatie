# Een scène prompten, testen en verbeteren

Bron: cursus Academy, les 5 "Shot sizes & prompting", vertaald naar onze serie.
Dit is de werkwijze om **één scène** (met meerdere shots) in één keer te laten maken, bijvoorbeeld met Seedance 2.5.

## Begrippen
| Woord | Betekenis |
|---|---|
| **Shot** | Eén doorlopend beeld tussen twee knippen |
| **Take** | Eén gemaakte versie van een scène. Een take kan meerdere shots bevatten. Opnieuw maken = een nieuwe take |
| **Scène-context** | Korte samenvatting: wie is er, waar zijn ze, wat gebeurt er |
| **Element** | Een opgeslagen personage, voorwerp of plek, dat je aanroept met **@naam** |
| **Shotgrootte / hoek / beweging** | Drie **aparte** keuzes (zie `07-camera.md`) |
| **Continuïteit** | Personages, voorwerpen, posities en acties blijven gelijk door de hele scène |

## 1. Diepte: drie lagen
Geef elk beeld een **voorgrond, middengrond en achtergrond**, zodat de hoofdactie makkelijk te vinden is.
Bij ons: voorgrond = onscherp gras of stro, middengrond = het personage, achtergrond = schuur of wei met bokeh.
De regel van derden helpt bij het plaatsen, maar is een hulpmiddel en geen wet.

## 2. Referenties: elk een duidelijke taak
| Soort | Levert | In de prompt zeg jij |
|---|---|---|
| **Personage** (@eke_824, @bart, @rianne) | Uiterlijk en kleding | **Wie** welke actie doet: noem de naam vóór elke actie |
| **Voorwerp** (@emmer, @trekker) | Vorm, kleur, details | **Van wie** het is, waar het staat en hoe het ligt (rechtop, plat) |
| **Plek** (@erf, @stal, @wei) | Ruimte, licht, kleur | De **framing** apart (shotgrootte, hoek) |

- **Het beeld levert het uiterlijk, de prompt levert eigendom, positie en actie.** Een plaatje van een emmer zegt nog niet dat Bart hem draagt.
- Gebruik **steeds dezelfde @naam** in de hele prompt.
- **Alleen @naam typen koppelt nog geen referentie.** Het element moet echt geselecteerd of bijgevoegd zijn.

## 3. Shots en timing in vijf stappen
1. **Actie bepalen**: de beginsituatie, wat er zichtbaar verandert (op volgorde) en hoe het eindigt. Noem wie wat doet.
2. **Beeld kiezen**: per moment een shotgrootte en hoek. Bij een handeling handen en voorwerp in beeld houden; bij een reactie dichterbij.
3. **Knippen en bewegingen plannen**: elke knip krijgt een **nieuw shotnummer**. Binnen een shot: stilstaande camera, of een beweging met een eindpunt.
4. **Tijd toewijzen**: elk shot een begin- en eindtijd. Laat tijd voor actie, tekst en een korte stilte aan het eind. **De laatste eindtijd = de gekozen videolengte.**
5. **Tempo controleren**: bekijk de take op normale snelheid. Te gehaast? Maak de actie simpeler of geef meer tijd. Actie niet te zien? Pas het beeld van dat shot aan.

## 4. Scène-sjabloon (kopiëren en invullen)
De prompt is in het Engels; vul de [haakjes] in. Begin altijd met onze vaste stijlzin uit `02-stijlgids.md`.

```
[Vaste stijlzin uit 02-stijlgids.md]

SCENE CONTEXT
@eke_824 and @bart are in @erf. Starting state: [posities en situatie].
Action and ending: [wat er verandert, op volgorde, en de zichtbare uitkomst].

REFERENCES
@eke_824 and @bart: identity and appearance, keep exactly as in their character sheets.
@emmer: object appearance; carried by @bart.
@erf: space, light and colour.

SHOTS
Shot 1, 0–3s: [shotgrootte en hoek]. Camera: [static, of beweging met eindpunt]. @eke_824 [zichtbare actie].
Shot 2, 3–6s: [volgend beeld en camera]. @bart [actie of reactie]. @bart says: "[tekst]".
Shot 3, 6–8s: [close-up van de reactie]. Final hold.

CONTINUITY & SOUND
@emmer: [positie en hoe hij staat/ligt]. [Andere details die gelijk moeten blijven].
[Sfeergeluid, actiegeluiden, muziek, of: no generated voices].
```

Voor het genereren nakijken: **videolengte = laatste eindtijd**, de juiste elementen zijn echt bijgevoegd, en framing, geluid en **kosten** kloppen (eerst 480p).
Niet gebruikte referenties en kopjes weghalen. Scène-context en shots moeten hetzelfde verhaal vertellen.

## 5. Wat moet je verbeteren?
Kijk bij elke take naar drie dingen:
- **Actie**: deed het juiste personage de juiste actie?
- **Continuïteit**: zijn personages, voorwerp en plek herkenbaar gebleven?
- **Camera**: blijft de belangrijke actie in beeld?

Daarna de vraag: **komt dezelfde fout terug in meerdere takes?**

| Antwoord | Wat te doen |
|---|---|
| **Ja, en de fout zit al in de referentie** (bv. een vlek op Eke die niet hoort) | **Referentie verbeteren.** Pas het beeld aan voordat je het opnieuw gebruikt; extra woorden in de prompt wissen geen zichtbaar detail uit |
| **Ja, en het verkeerde personage doet iets, een voorwerp ligt verkeerd of camerazinnen spreken elkaar tegen** | **Prompt verbeteren.** Noem wie het doet, zet de volgorde vast en zorg dat alle regels hetzelfde zeggen |
| **Ja, en het decor verandert per shot** (schuur, hek of lampen anders) | **Decorsheet meegeven** (`decors/`) en de vaste decortekst letterlijk in de prompt. Zelfde licht-preset en lens in alle shots, één variabele tegelijk veranderen, laatste frame als startbeeld van de volgende shot |
| **Nee, het was een losse fout** (of je wilt een andere opstelling) | **Nieuwe take maken.** Bewaar de oude en vergelijk de hele nieuwe clip |

Controleer eerst de invoer voordat je credits uitgeeft aan een nieuwe poging.

## 6. Prompt laten repareren
Bewaar take 1 en de prompt. Schrijf op wat er gebeurde en wat je wilde. Geef dat aan Claude (of de AI Director), in gewone woorden mag ook:

```
Verbeter de geteste prompt hieronder.
Wat ging er mis: [beschrijf de fouten].
Wat ik wil: [beschrijf het gewenste resultaat].
Houd de delen die al werken. Pas elke regel aan die ermee te maken heeft, zodat alles klopt.
Geef de volledige nieuwe prompt, en daarna precies wat je hebt veranderd of toegevoegd en waarom.
Geteste prompt: [plak de oorspronkelijke prompt].
```

Lees daarna de nieuwe prompt en de lijst met wijzigingen. Kijk of de bedoeling behouden is en er geen ongewenste acties of camerabewegingen bij zijn gekomen. Maak take 2 en vergelijk beide takes **mét geluid**.

## Verder lezen (uit de les)
- Higgsfield op YouTube: "Build a Scene with Seedance 2.5" (vanaf 13:54: referenties, plekken, camera en spel)
- "Seedance 2.5: Camera & Scene Prompt Tests" (vanaf 00:52 camerabeweging, 14:54 filmische scènes)
- Seedance 2.5: Official Prompting Guide (ByteDance/BytePlus)
