# Drone: van vlucht naar 3D-decor

Met de drone maken we een kaart en een 3D-scan van het erf en de gebouwen.
Die gebruiken we voor de Blender-maquette (maten en plekken) en als referentie voor de decors.

**Privé:** dronefoto's bevatten GPS-gegevens en laten de ligging van de boerderij zien.
Foto's, kaarten, 3D-scans, coördinaten en plaatsnamen gaan **niet** in deze (openbare) repository.
Bewaar ze op de Google Drive (map *Bouwtekening woning*). Hier staat alleen de werkwijze.

## De programma's

| Stap | Programma | Wat het doet |
|---|---|---|
| 1. Vlucht plannen | Vluchtplanner in de browser *(naam nog invullen)* | Tekent een raster boven het terrein, controleert weer, luchtruim en obstakels en maakt een missiebestand voor de DJI-drone |
| 2. Vliegen | DJI-app met waypoints | Vliegt de route automatisch en maakt op elk punt een foto |
| 3. Verwerken | **WebODM Lightning** (cloud2.webodm.net) | Maakt van de foto's een kaart (orthofoto), een hoogtemodel en een 3D-model |
| 4. Gebruiken | Blender / Claude | Orthofoto en 3D-model leggen we onder de maquette; maten en plekken worden daaruit overgenomen |

## 1. Vlucht plannen
- Teken het gebied iets ruimer dan het erf.
- Huidige plan: **2 vluchten in één ZIP** (.kmz voor DJI), 254 waypoints, **150 ft (± 46 m) boven het opstijgpunt**,
  camera recht naar beneden (-90°), stilstaan bij elke foto, snelheid ± 6,7 mph (± 3 m/s).
- Doe eerst de **demo-vlucht** (alleen simulatie) en de checklist *Before you fly*.
- Controleer **Airspace** (mag hier gevlogen worden?) en **Obstacles & terrain** (bomen, silo's, leidingen).
- Download het missiebestand (**Download mission file**: .kmz, DJI) en zet het in de DJI-app.

**Tip voor 3D van de gebouwen:** met de camera alleen recht naar beneden zie je vooral de daken.
Vlieg voor mooie gevels nog een extra vlucht met de camera **schuin (± -45°)**, bijvoorbeeld een rondje om de gebouwen.

## 2. Vliegen
- Licht: bewolkt of hoge zon geeft de minste harde schaduwen. Weinig wind.
- Vlieg de twee vluchten na elkaar; de foto's van beide vluchten gaan samen in één project.

## 3. Verwerken in WebODM Lightning
- Project: **Scan van omgeving** → *Select Images and GCP* → alle foto's van beide vluchten.
- Eisen van WebODM: minimaal 5 foto's (16-32 is gebruikelijk), **overlap 65 % of meer (liefst 70-72 %)**, voor goed 3D **83 %**.
  Een GCP-bestand (vaste meetpunten) is niet nodig, maar maakt de kaart nauwkeuriger.
- **Let op:** het account heeft geen opslag. Een nieuwe taak wordt na **3 dagen automatisch verwijderd**.
  Download de uitkomsten dus meteen als de verwerking klaar is.

### Wat downloaden
| Bestand | Waarvoor |
|---|---|
| Orthophoto (GeoTIFF) | Bovenaanzicht op schaal: verhardingen, hagen, bomen, silo's precies intekenen |
| Surface model / DSM (GeoTIFF) | Hoogtes van daken, bomen en hagen |
| Terrain model / DTM (GeoTIFF) | Maaiveld (hoogte van de grond) |
| Textured model (OBJ of GLB) | 3D-scan van de gebouwen: referentie voor decors en gevels |
| Point cloud (LAZ) | Alleen als we later extra precies willen meten |

Zet de downloads in de privé Drive-map en meld het aan Claude. De orthofoto vervangt dan de
schattingen die nu uit losse dronefoto's zijn afgelezen (in het model gemarkeerd als VOORLOPIG).

## Back-up van het model
De volledige Blender-maquette (scripts, model, bronmateriaal) staat als back-up op de Drive,
map *Bouwtekening woning → Boerderij-model back-up 2026-12-14*, met een LEESMIJ om alles opnieuw te bouwen.
