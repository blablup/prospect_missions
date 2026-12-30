# Prospect Missions Tweak

Macht die generischen **"Bezug aus lokalen Regionen"**-Missionen
(`GM_Find_Resources`) in X4: Foundations 9.x wieder spielbar.

## Problem

Die Mission verlangt eine Ressource mit z.B. ★★★★. Man findet gute Fundorte —
die Mission meldet aber weiterhin *"nicht genügend Ressourcen"*.

Ursache: Die Mission verlangt genau den **Bestwert des ganzen Sektors**. Hat das
beste Feld 4 Sterne, zählt eine Sonde mit 3 Sternen nicht. Außerdem wertet das
Spiel nur **neu gestartete** Sonden, nicht bereits platzierte.

## Was der Mod tut

- **Nachsicht** im Erfolgsvergleich: Eine Sonde darf **einen Stern** unter der
  geforderten Bewertung liegen (einstellbar, 0 bis 2). Das Spiel kennt nur ganze
  Sterne (`libraries/regionyields.xml`: 3, 6, 9, 12, 15 Punkte).
- **Bereits platzierte** spielereigene Ressourcensonden im Zielsektor werden
  ebenfalls geprüft (alle 30 s, einstellbar von 10 bis 300 s, abschaltbar).
- Auf Wunsch zählen platzierte Sonden **nur im Suchgebiet** der Karte.
- Wirkt auch auf **bereits laufende** Missionen.
- Gilt für alle Missionen, die dieselbe Vanilla-Bibliothek (`RML_Find_Resources`)
  nutzen, also auch für die Ressourcensuche in den Bergbau- und Hilfsmissionen
  (`GMC_Supervised_Mining`, `GMC_Assisted_Task`).

## Konfiguration

Mit installiertem [`sn_mod_support_apis`](https://steamcommunity.com/sharedfiles/filedetails/?id=2042901274)
(Simple Menu API) erscheint unter **Einstellungen → Erweiterungen →
Prospect Missions**:

- *Nachsicht in Sternen* (0 = streng/Vanilla, 1 = Default, 2 = sehr leicht)
- *Bereits platzierte Sonden mitzählen* (an/aus, Default an)
- *Nur im Suchgebiet* (an/aus, Default aus)
- *Platzierte Sonden prüfen alle* (10 bis 300 s, Default 30 s)
- *Debug-Log* (an/aus, Default aus)

Ohne SMAPI laufen die Defaults (ein Stern, vorhandene Sonden an,
ganzer Sektor, Debug-Log aus).

## Save-Sicherheit

`save="false"` — der Mod ist jederzeit entfernbar, der Spielstand lädt dann mit
Vanilla-Verhalten weiter. Es werden nur Spiel-Scripts per `<diff>` gepatcht.

## Technik

Siehe [`docs/plans/2026-06-23-prospect-missions-design.md`](docs/plans/2026-06-23-prospect-missions-design.md).
