# Blender-studio op de Chromebook: opstelling en opstarten

Zo staat de 3D-maquette van de boerderij ingericht (besluit van 2026-12-09, zie `besluiten.md`).
Alles draait in **Linux op de Chromebook** (gebruiker `boerbart`).

## Dagelijks opstarten
1. Klik op het icoon **Boerderij-studio** op de plank.
2. Blender opent met `~/boerderij-studio/boerderij-studio.blend`. Na een paar seconden verbindt de MCP-koppeling vanzelf.
3. Na ± 8 seconden opent het venster **Claude – Boerderij-studio** met Claude Code.
4. Controle: in Blender toets **N** → tabblad *MCP for Blender* moet **Connected on localhost:9876** zeggen. Zo niet: klik op *Connect*.

**Tips**
- Werk in de weergave **Solid** met **Color: Texture** (pijltje naast de vier bolletjes rechtsboven). *Material Preview* is te zwaar voor de Chromebook.
- Raak Blender niet aan terwijl Claude bouwt. Sla regelmatig op (**Ctrl + S**) en wacht tot onderin *Saved* staat.
- Sluit het Terminal-venster van Blender niet: dan gaat Blender ook dicht.

## Voorkeuren in Blender (één keer instellen)
Via **Edit → Preferences**, daarna **☰ → Save Preferences**.

| Tabblad | Instelling | Waarom |
|---|---|---|
| Input | **Emulate 3 Button Mouse** aan | Draaien met **Alt** + slepen op het touchpad |
| Input | **Emulate Numpad** aan | Cijfertoetsen als numpad: **1** voor, **3** zij, **7** boven, **0** camera. Let op: in Edit Mode kies je punten/randen/vlakken dan met de drie icoontjes linksboven |
| Navigation | **Orbit Around Selection** aan | Draaien om het aangeklikte blok, niet om een punt ver weg |
| Navigation | **Zoom to Mouse Position** aan | Inzoomen waar de muis staat |
| Viewport | **Viewport Anti-Aliasing** op *2 Samples* of *No Anti-Aliasing* | Sneller op de Chromebook |
| Viewport | Textures → **Limit Size** op *2048* | Luchtfoto en scans lichter |
| System | **Allow Online Access** aan | Nodig voor Blosm |

## Rondkijken en aanpassen
| Wat | Hoe |
|---|---|
| Alleen één blok zien | Blok aanklikken → **View → Local View → Toggle Local View** (nog een keer = terug) |
| Weer in beeld | **View → Frame Selected** (of **Frame All**) |
| Over het erf lopen | **Shift + `** (Walk Navigation): **W A S D**, **E/Q** omhoog/omlaag, **Tab** zwaartekracht, klik = stoppen |
| Camera op dit standpunt | **Ctrl + Alt + 0** |
| Blok verplaatsen / draaien / schalen | **G** / **R** / **S** (eventueel met **X**, **Y** of **Z**) |
| Precieze maten | **N** → Item → Dimensions |
| Vorm aanpassen | **Tab** (Edit Mode) → punten, randen of vlakken kiezen → **G** verplaatsen, **E** uittrekken, **Ctrl + R** extra lijn |
| Terug | **Ctrl + Z**. Tussendoor opslaan: **Ctrl + S** |

## Wat er geïnstalleerd is
| Onderdeel | Waar | Opmerking |
|---|---|---|
| Linux-ontwikkelomgeving | ChromeOS-instellingen → Over ChromeOS → Ontwikkelaars | Bij foutmelding `NEED_UPDATE`: eerst ChromeOS bijwerken en herstarten |
| Blender 5.3.1 | `~/blender-5.3.1-linux-x64/` | Uitgepakt van blender.org (Linux x64) |
| Claude Code | `~/.local/bin/claude` | Ingelogd met het Claude Pro-abonnement (niet het API-tegoed in de Claude Console) |
| uv | `~/.local/bin/uv` | Nodig voor de koppeling `uvx blender-mcp` |
| Koppeling Claude ↔ Blender | `claude mcp add --scope user blender -- uvx blender-mcp` | Werkt in elke map |
| Add-on MCP for Blender | Blender → Preferences → Add-ons | `addon.py` van github.com/ahujasid/blender-mcp. Gegevens delen: **No** |
| Add-on Blosm | Blender → Preferences → Add-ons | Gratis versie. Downloadmap `~/boerderij-studio/blosm/`. *Allow Online Access* staat aan (Preferences → System) |
| Google-sleutel voor Blosm | Google Cloud, project *Boerderij in 3d* | Alleen *Map Tiles API*. Budgetwaarschuwing op € 5. Sleutel nooit in een chat of schermafbeelding |
| gnome-terminal + lettertypen | via `apt` | Voor het Claude-venster vanaf het icoon |

## De onderlegger van het echte erf (Google 3D Tiles)
- Ingeladen met Blosm: *3D Tiles*, bron **Google**, detailniveau *buildings* (of *buildings with details*, maar dat is zwaar). Kader alleen om het erf (± 100 × 160 m).
- Google heeft op onze plek geen echte 3D-opnames: het is een luchtfoto op het hoogteprofiel. Goed voor **plek en maat**, niet voor hoogtes.
- Collectie `Google_onderlegger`: niet selecteerbaar en uit voor renders. **Niet in de video's gebruiken** (beelden van Google).
- Daarop bouwt Claude de gebouwen als eenvoudige blokken in de collectie `Erf` (nu `Gebouw_01` t/m `Gebouw_06`, bomen en de haag). Namen en echte hoogtes nog invullen.

## Het icoon Boerderij-studio opnieuw maken
Nodig als Linux opnieuw is geïnstalleerd. Plak de blokken één voor één in de Terminal.

```bash
sudo apt install -y gnome-terminal fonts-noto-core fonts-dejavu
```

```bash
mkdir -p ~/.local/bin && cat > ~/.local/bin/mcp-autoconnect.py <<'EOS'
import bpy

def verbind():
    try:
        bpy.ops.blendermcp.start_server()
        print("MCP-koppeling gestart")
    except Exception as fout:
        print("MCP automatisch verbinden lukte niet, klik zelf op Connect:", fout)
    return None

bpy.app.timers.register(verbind, first_interval=3)
EOS
```

```bash
cat > ~/.local/bin/boerderij-studio <<'EOS'
#!/bin/bash
BLENDER="$HOME/blender-5.3.1-linux-x64/blender"
BESTAND="$HOME/boerderij-studio/boerderij-studio.blend"
if [ -f "$BESTAND" ]; then
  "$BLENDER" "$BESTAND" --python "$HOME/.local/bin/mcp-autoconnect.py" &
else
  "$BLENDER" --python "$HOME/.local/bin/mcp-autoconnect.py" &
fi
sleep 8
gnome-terminal --title="Claude – Boerderij-studio" --working-directory="$HOME/boerderij-studio" -- bash -c "$HOME/.local/bin/claude; exec bash"
EOS
chmod +x ~/.local/bin/boerderij-studio
```

```bash
cat > ~/.local/share/applications/boerderij-studio.desktop <<EOS
[Desktop Entry]
Name=Boerderij-studio
Comment=Blender en Claude Code samen starten
Exec=$HOME/.local/bin/boerderij-studio
Icon=$HOME/blender-5.3.1-linux-x64/blender.svg
Terminal=false
Type=Application
Categories=Graphics;
EOS
```

Daarna in de launcher zoeken op **Boerderij-studio** → rechtermuisknop → **Vastzetten**.

## Als er iets misgaat
| Probleem | Oplossing |
|---|---|
| Plakken in de Terminal geeft `^[[200~` | Eén keer typen: `echo "set enable-bracketed-paste off" >> ~/.inputrc`, Terminal opnieuw openen. Plakken met **Ctrl + Shift + V** |
| Preferences-venster opent niet | Zoek het met **Alt + Tab**, of zet een vlak in Blender (editortype linksboven) op *Preferences* |
| Blender loopt vast | In een Terminal `pkill -f blender`. Daarna **File → Recover → Auto Save…** (autosaves staan in `/tmp`, direct kopiëren naar `~/boerderij-studio/`) |
| Bestand opent en loopt weer vast | **File → Open…** → tandwieltje → vinkje **Load UI** uit |
| Claude ziet Blender niet | In Blender op *Connect* klikken, in Claude `/mcp` controleren |
| Blosm: *Online access is disabled* | Preferences → System → **Allow Online Access** aan |
