# TRADE Robotic – Marketplace für Cowork

Enthält das Plugin "trade-robotic-marketing" (virtuelle Marketing-Abteilung).

## 1. Auf GitHub veröffentlichen (öffentliches Repo erforderlich)
```bash
cd trade-robotic-marketplace
git init
git add .
git commit -m "TRADE Robotic Marketing-Plugin"
git branch -M main
git remote add origin https://github.com/<DEIN-GITHUB-NAME>/trade-robotic-marketplace.git
git push -u origin main
```
Repo-Sichtbarkeit muss **public** sein (Cowork synchronisiert Personal-Marketplaces nur aus
öffentlichen Repos).

## 2. In Cowork hinzufügen
1. Cowork → links "Anpassen" / "Customize".
2. Bereich "Persönliche Plugins" → auf "+" klicken → "Marketplace hinzufügen".
3. Repo im Format  <DEIN-GITHUB-NAME>/trade-robotic-marketplace  eingeben → bestätigen/synchronisieren.
4. Im Plugin-Katalog "trade-robotic-marketing" auswählen → installieren → aktivieren.

## 3. Test
Neue Aufgabe: "Nutze den cmo-orchestrator: Plane eine kleine Kampagne zu Thema X ..."

## Struktur
```
.claude-plugin/marketplace.json          <- Marketplace-Manifest
plugins/trade-robotic-marketing/
  .claude-plugin/plugin.json             <- Plugin-Manifest
  agents/   (11 Sub-Agents)
  skills/   (5 Skill-Gerüste)
```
