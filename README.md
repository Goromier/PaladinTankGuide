# Paladin Tank Guide (Tank-Guide) – Der Schutz-Paladin-Guide im Spiel für WoW: Forever

[![Discord](https://img.shields.io/badge/Discord-Forever--Addons-5865F2?logo=discord&logoColor=white)](https://discord.gg/uEaAeNwx8R)

> 💬 **Hilfe, Bugs & Ideen:** Komm auf unseren Discord-Server **[Forever-Addons](https://discord.gg/uEaAeNwx8R)**.

Der komplette Schutz-Paladin-Tankguide als Fenster im Spiel: Talente, Rotation, Cooldowns, Levelpfad, Werte und Pre-Raid-BiS. Im Spiel heißt das Addon **Tank-Guide** (englischer Client: *Paladin Tank Guide*).

---

## Funktionen

- **9 Tabs:** Talente, Rotation 1 Ziel, AoE, Cooldowns, Levelpfad, Level-Tipps, Werte-Prio, Verzaubern & Buffs, Pre-Raid BiS
- **Talentbäume wie im Spiel:** Heilig, Schutz und Vergeltung nebeneinander, Skillung 0/35/16 markiert, Tooltips zeigen, was jedes Talent kann
- **Levelpfad als Talentbaum:** zeigt, ab welcher Stufe welches Talent dran ist, mit deiner aktuellen Stufe und Vorschau für Stufe 10–60
- **Pre-Raid BiS:** Symbol, Werte und Fundort je Gegenstand, grüner Haken für Teile, die du schon trägst
- **Minimap-Knopf:** Linksklick öffnet den Guide, Rechtsklick den Levelpfad, ziehen verschiebt ihn
- **Hintergrundbild**, abschaltbar
- **Deutsch und Englisch**

## Installation

1. Den Ordner **`TankGuide`** aus diesem Repository (oder aus der Zip-Datei unter *Releases*) nach
   `World of Warcraft\_forever_\Interface\AddOns\` kopieren.
   Wichtig: Der Ordner muss genau `TankGuide` heißen – also nicht den ganzen Repository-Ordner kopieren.
2. In der Charakterauswahl unter **AddOns** „Tank-Guide“ aktivieren.
3. Im Spiel `/tankguide` eingeben oder auf den Minimap-Knopf klicken.

## Befehle

| Befehl | Wirkung |
|---|---|
| `/tankguide` | Guide öffnen/schließen (kurz `/tguide`) |
| `/tankguide rotation` | Direkt zu einem Kapitel – auch `talente`, `aoe`, `cooldowns`, `level`, `tipps`, `werte`, `verzaubern`, `bis` |
| `/tankguide minimap` | Minimap-Knopf aus- und einblenden |
| `/tankguide hintergrund` | Hintergrundbild aus- und einschalten |
| `/tankguide check` | Zeigt, ob das Spiel deine Talentpunkte verrät |
| `/tankguide reset` | Fenster zurück in die Mitte |
| `/tankguide hilfe` | Alle Befehle im Chat (`help`) |

Eine Taste zum Öffnen lässt sich unter Esc → Tastaturbelegung → Tank-Guide belegen.

**Passt gut dazu:** [Paladin Tank](https://github.com/Goromier/PaladinTank) – die Rotationshilfe für den Kampf.

---

## English

Protection Paladin tank guide in game for WoW: Forever: talents, single target and AoE rotation, cooldowns, leveling path as a talent tree with your level highlighted, tips, stat priority, enchants and pre-raid BiS with item icons, stats, sources and check marks. Type `/tankguide` in game or click the minimap button. Copy the **`TankGuide`** folder into `Interface\AddOns`. Help, bugs & ideas: **[Discord](https://discord.gg/uEaAeNwx8R)**.

## Projekt

| Datei | Inhalt |
|---|---|
| `TankGuide/TankGuide.toc` | Addon-Beschreibung für WoW |
| `TankGuide/TankGuide.lua` | Fenster, Minimap-Knopf, Befehle |
| `TankGuide/Views.lua` | Tabs, Talentbäume, BiS-Liste |
| `TankGuide/GuideData.lua` | Guide-Texte, Gegenstände (DE/EN) |
| `TankGuide/TalentData.lua` | Alle 51 Paladin-Talente mit Symbol, Position und Beschreibung |
| `TankGuide/Logo.tga`, `Background.tga` | Logo und Hintergrundbild |
| `CHANGELOG.md` | Änderungen je Version |

Autor: Goromier · Lizenz: MIT (siehe `LICENSE`)

Weitere Addons von uns: [Paladin Tank](https://github.com/Goromier/PaladinTank) · [Paladin Healer](https://github.com/Goromier/PaladinHealer) · [Paladin Seals](https://github.com/Goromier/PaladinSeals) · [Paladin Debuffer](https://github.com/Goromier/PaladinDebuffer) · [BeuteBuch](https://github.com/Goromier/BeuteBuch)
