# Paladin Guide (Paladin-Guide) – Alle Paladin-Guides im Spiel für WoW: Forever

[![Discord](https://img.shields.io/badge/Discord-Forever--Addons-5865F2?logo=discord&logoColor=white)](https://discord.gg/uEaAeNwx8R)

> 💬 **Hilfe, Bugs & Ideen:** Komm auf unseren Discord-Server **[Forever-Addons](https://discord.gg/uEaAeNwx8R)**.

Vier komplette Paladin-Guides als Fenster im Spiel: **Schutz (Tank), Heilig, Schockadin und Vergelter**. Oben im Fenster wählst du die Spielweise, darunter findest du Talente, Rotation, Cooldowns, Levelpfad, Werte und Pre-Raid-BiS. Im Spiel heißt das Addon **Paladin-Guide** (englischer Client: *Paladin Guide*). Früher hieß es *Tank-Guide* – Ordner, Befehle und Einstellungen sind gleich geblieben.

---

## Funktionen

- **Vier Spielweisen:** Schutz 0/35/16, Heilig 31/7/13, Schockadin 23/0/28, Vergelter 12/8/31 – Auswahl oben im Fenster, sie wird gemerkt
- **Je Guide eigene Tabs:** Talente, Rotation bzw. Heilen, Cooldowns, Levelpfad, Tipps, Werte-Prio, Verzaubern & Buffs, Pre-Raid BiS
- **Talentbäume wie im Spiel:** Heilig, Schutz und Vergeltung nebeneinander, Skillung markiert, Tooltips zeigen, was jedes Talent kann
- **Levelpfad als Talentbaum:** zeigt, ab welcher Stufe welches Talent dran ist, mit deiner aktuellen Stufe und Vorschau für Stufe 10–60
- **Pre-Raid BiS:** Symbol, Werte und Fundort je Gegenstand, grüner Haken für Teile, die du schon trägst
- **Minimap-Knopf:** Linksklick öffnet den Guide, Rechtsklick den Levelpfad, ziehen verschiebt ihn
- **Hintergrundbild**, abschaltbar
- **Deutsch und Englisch**

Quellen: Wowhead, Method.gg, Timesaver.gg, Conquestcapped (Patch 1.60.1).

## Installation

1. Den Ordner **`TankGuide`** aus diesem Repository (oder aus der Zip-Datei unter *Releases*) nach
   `World of Warcraft\_forever_\Interface\AddOns\` kopieren.
   Wichtig: Der Ordner muss genau `TankGuide` heißen – also nicht den ganzen Repository-Ordner kopieren.
2. In der Charakterauswahl unter **AddOns** „Paladin-Guide“ aktivieren.
3. Im Spiel `/tankguide` eingeben oder auf den Minimap-Knopf klicken.

## Befehle

| Befehl | Wirkung |
|---|---|
| `/tankguide` | Guide öffnen/schließen (kurz `/tguide`) |
| `/tankguide schutz` | Schutz-Guide öffnen – auch `heilig`, `schock`, `vergelter` |
| `/tankguide rotation` | Direkt zu einem Kapitel – auch `talente`, `aoe`, `cooldowns`, `level`, `tipps`, `werte`, `verzaubern`, `bis` |
| `/tankguide minimap` | Minimap-Knopf aus- und einblenden |
| `/tankguide hintergrund` | Hintergrundbild aus- und einschalten |
| `/tankguide check` | Zeigt, ob das Spiel deine Talentpunkte verrät |
| `/tankguide reset` | Fenster zurück in die Mitte |
| `/tankguide hilfe` | Alle Befehle im Chat (`help`) |

Eine Taste zum Öffnen lässt sich unter Esc → Tastaturbelegung → Paladin-Guide belegen.

**Passt gut dazu:** [Paladin Tank](https://github.com/Goromier/PaladinTank) (Schutz), [Paladin Healer](https://github.com/Goromier/PaladinHealer) (Heilig) und [Paladin Seals](https://github.com/Goromier/PaladinSeals). Alles zusammen gibt es in **[Paladin Forge](https://github.com/Goromier/PaladinForge)**.

---

## English

**Paladin Guide** (formerly *Paladin Tank Guide*) puts four complete Paladin guides into one window in game for WoW: Forever: **Protection (tank), Holy, Shockadin and Retribution**. Pick the spec at the top; each guide has talents as a talent tree with the build marked, rotation or healing, cooldowns, leveling path with your level highlighted, tips, stat priority, enchants & buffs and pre-raid BiS with item icons, stats, sources and check marks. Type `/tankguide` in game (`/tankguide holy`, `shock`, `ret`, `prot` – German words work too) or click the minimap button. Copy the **`TankGuide`** folder into `Interface\AddOns` – folder name, commands and settings stay the same as before. Help, bugs & ideas: **[Discord](https://discord.gg/uEaAeNwx8R)**.

## Projekt

| Datei | Inhalt |
|---|---|
| `TankGuide/TankGuide.toc` | Addon-Beschreibung für WoW |
| `TankGuide/TankGuide.lua` | Fenster, Spielweisen-Auswahl, Minimap-Knopf, Befehle |
| `TankGuide/Views.lua` | Tabs, Talentbäume, BiS-Liste |
| `TankGuide/GuideData.lua` | Schutz-Guide: Texte, Gegenstände (DE/EN) |
| `TankGuide/Specs.lua` | Heilig-, Schockadin- und Vergelter-Guide (DE/EN) |
| `TankGuide/TalentData.lua` | Alle 51 Paladin-Talente mit Symbol, Position und Beschreibung |
| `TankGuide/Logo.tga`, `Background.tga` | Logo und Hintergrundbild |
| `CHANGELOG.md` | Änderungen je Version |

Autor: Goromier · Lizenz: MIT (siehe `LICENSE`)

Weitere Addons von uns: [Paladin Forge](https://github.com/Goromier/PaladinForge) · [Paladin Tank](https://github.com/Goromier/PaladinTank) · [Paladin Healer](https://github.com/Goromier/PaladinHealer) · [Paladin Seals](https://github.com/Goromier/PaladinSeals) · [Paladin Debuffer](https://github.com/Goromier/PaladinDebuffer) · [BeuteBuch](https://github.com/Goromier/BeuteBuch)
