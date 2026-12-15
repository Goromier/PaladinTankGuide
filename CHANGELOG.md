# Paladin-Guide / Paladin Guide (früher Tank-Guide) – Changelog

## 1.1.0 (13.12.2026)
- **Neu: Paladin-Guide statt nur Tank-Guide.** Oben im Fenster wählst du Schutz, Heilig, Schockadin oder Vergelter.
  - Heilig 31/7/13, Schockadin 23/0/28, Vergelter 12/8/31 (Entfesselter Zorn) – je Talentbaum mit markierter Skillung, Rotation/Heilen, Cooldowns, Levelpfad, Werte-Prio, Buffs und Pre-Raid BiS mit Item-IDs.
  - Quellen: Wowhead, Method.gg, Timesaver.gg, Conquestcapped (Patch 1.60.1).
- `/tankguide heilig | schock | vergelter | schutz` öffnet den passenden Guide; die Auswahl wird gemerkt.
- Neuer Name in der AddOn-Liste: „Paladin-Guide“ (Ordner bleibt `TankGuide`, Einstellungen bleiben erhalten).

## 1.0.1 (13.12.2026)
- Läuft „Addon Schmiede: Paladin“, nutzt der Tank-Guide dessen Minimap-Knopf (Rechtsklick > Tank-Guide) und zeigt keinen eigenen mehr. Ohne das Kern-Addon bleibt alles wie bisher.

## 1.0.0 (13.12.2026)
Erste offizielle Version. Enthält alles aus 0.1.0 bis 0.2.4:
- 9 Tabs: Talente, Rotation 1 Ziel, AoE, Cooldowns, Levelpfad, Level-Tipps, Werte-Prio, Verzaubern & Buffs, Pre-Raid BiS (DE/EN).
- Talentbäume wie im Spiel (Heilig, Schutz, Vergeltung nebeneinander) mit markierter Skillung 0/35/16 und Tooltips.
- Levelpfad als Talentbaum mit deiner Stufe und Vorschau für Stufe 10–60.
- Pre-Raid BiS mit Symbolen, Werten, Fundorten und Haken für getragene Teile.
- Hintergrundbild, abschaltbar mit `/tankguide hintergrund`.
- Minimap-Knopf mit Logo: Linksklick öffnet/schließt den Guide, Rechtsklick öffnet den Levelpfad, ziehen verschiebt ihn am Minimap-Rand. `/tankguide minimap` blendet ihn aus und wieder ein.

## 0.2.4 (13.12.2026)
- **Hintergrundbild:** Paladine mit Flügeln im Rahmen als Fensterhintergrund (`Background.tga`, 1024 × 512). Hinter Tabs und Inhalt liegt eine abgedunkelte Fläche, damit der Text lesbar bleibt.
- Fenster im Bildformat 16:9 (960 × 540), die Talentbäume bekommen mehr Breite.
- `/tankguide hintergrund` schaltet das Bild aus und wieder an.

## 0.2.3 (13.12.2026)
- **Fix:** Der Talentbaum fehlte in WoW Forever, weil die Talent-Schnittstelle des Spiels nichts liefert. Die drei Bäume kommen jetzt aus eigenen Daten (neue Datei `TalentData.lua`, alle 51 Talente aus dem Wowhead-Talentrechner für Forever: Position, Symbol, Voraussetzungen, Beschreibung DE/EN) und werden immer angezeigt.
- Tooltip zeigt Name, Rang und Beschreibung des Talents plus Skillung und Stufe.
- Skillung korrigiert: „Gesegnetes Richturteil“ ist Sanctified Judgement, „Heiliger Richter“ ist Sacred Arbiter (beide mit Zauber-ID).
- Liefert das Spiel doch deine Punkte, färbt der Talente-Tab weiter grün, was schon verteilt ist. `/tankguide check` zeigt, ob das klappt.

## 0.2.2 (13.12.2026)
- **Talentbaum wie im Spiel:** Levelpfad und Talente zeigen jetzt alle drei Bäume (Heilig, Schutz, Vergeltung) nebeneinander, mit dem Hintergrundbild des Baums, Baum-Symbol und Punktzahl oben, Pfeilen zwischen abhängigen Talenten und der Punktzahl unten rechts am Symbol.
- Pfeile werden gold, wenn beide Talente schon (auf der gewählten Stufe) Punkte haben.
- Fenster breiter (820 × 600), damit die drei Bäume Platz haben.

## 0.2.1 (13.12.2026)
- **Levelpfad als Talentbaum:** derselbe Talentbaum wie im Talente-Tab, aber jedes Talent zeigt oben links, ab welcher Stufe es dran ist, und unten, wie viele Punkte es auf der gewählten Stufe hat (z. B. 3/5).
- Blau = jetzt dran, grün = fertig, gold = angefangen oder später. Der Baum springt automatisch zu Schutz oder Vergeltung, je nachdem, wo der nächste Punkt hingehört.
- Mit den Knöpfen << 5 · < 1 · 1 > · 5 >> kannst du jede Stufe von 10 bis 60 ansehen, „Meine Stufe“ springt zurück. Die Textliste des Levelpfads steht weiter darunter.

## 0.2.0 (12.12.2026)
- **Pre-Raid BiS neu:** jedes Teil mit Symbol, Name in Gegenstandsfarbe, allen Werten (direkt aus dem Spiel gelesen) und Fundort (Boss/Weltdrop, Quest, Händler, Ruf, Beruf). Maus auf das Symbol zeigt den vollen Tooltip, Umschalt-Klick verlinkt im Chat, Strg-Klick probiert an.
- Haken für getragene Teile jetzt per Gegenstands-ID: funktioniert in jeder Spielsprache.
- **Talente neu:** Talentbaum aus dem Spiel mit markierter Skillung 0/35/16 (Schutz, Vergeltung, Heilig umschaltbar). Grün = schon verteilt, gold = noch offen, grau = nicht in der Skillung. Maus auf ein Talent zeigt, was es kann, plus Stufe und Hinweis aus dem Guide.
- Darunter die ganze Skillung als Liste mit Symbolen (auch auf anderen Klassen sichtbar).
- `/tankguide check` prüft, ob alle 19 Talente der Skillung im Baum gefunden werden.
- Englische Namen korrigiert (Templar's Bulwark, Shieldsworn, Iron Creed, Sacred Duty, Deflection).
- Fenster etwas größer (700 × 540).

## 0.1.0 (11.12.2026)
- Erste Version: 9 Tabs, DE/EN, Levelpfad mit eigener Stufe, Pre-Raid BiS mit Haken.
