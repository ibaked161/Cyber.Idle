# Cyber.Idle

**CYBER-BLADE IDLE: NEO-SHIBUYA** – ein Cyberpunk-Idle-Action-Spiel für den Browser im Hochformat (9:16), gebaut für das Handy.

## Spielen

`index.html` im Browser öffnen – keine Installation, keine Abhängigkeiten.
Über GitHub Pages (Settings → Pages → Branch `main`) läuft das Spiel direkt im Browser.

## Features

- Endlose Cyberpunk-Welt aus nahtlosen Bodenkacheln mit Follow-Kamera, Auto-Battle und Tap-to-Move
- 6 Skills (Plasma, Overdrive, Laser, Dash, Shield, EMP), optional automatisch
- Wellen mit Boss-Welle, Stages und Kapitel
- Held mit HP und Regeneration, Gegner greifen an
- 21 Schwert-Skins von Common bis Mythic (u. a. Plasma Katana, Omega Blade, Cyber-Blade MK-IV)
- Credit-Upgrades (ATK, CRIT, ASPD, HP/REGEN) und Core-Upgrades (Blade-Tuning, Kampfdrohne)
- Rüstungen (Neo-Samurai, Toxic Ronin) mit Seltenheit und HP-Bonus, per Armor-Capsule und Merge aufwertbar
- Gacha-Summon x10, Auto-Merge, Shop
- Daily Missions mit Reset um Mitternacht
- Offline-Belohnung (bis zu 8 Stunden)
- Spielstand wird lokal im Browser gespeichert

## Sprites

Eigene Grafiken werden oben im Skript im Objekt `SPRITES` eingetragen.
Held (Schlag-Animation ohne Waffe, 6 Frames), normale Gegner (Lauf-Animation, 4 Frames), Bodenkachel und Drohne sind bereits eingebettet; die Grafiken liegen in `sprites/`.

### Eigene Waffen-Skins

Der Held hat keine Waffe im Sprite – die Waffe wird pro Frame in die Hand gezeichnet (`HERO_SHEET.hands`).
Neue Waffen kommen in `WEAPON_SKINS`. Mit `img: loadSprite("sprites/meine_waffe.png")` wird ein Bild genutzt:
Klinge waagerecht, Spitze nach rechts, transparenter Hintergrund. `gripX` = Griffposition, `length` = Länge im Spiel.

### Eigene Rüstungen

Eine Rüstung ist ein komplettes Helden-Sprite-Sheet mit denselben 6 Posen (leere Hände, schwarzer Hintergrund).
Aufbereitet wird es in `ARMOR_SHEET_URI` eingetragen und in `ARMORS` hinzugefügt. Originale liegen in `sprites/armors/`.
