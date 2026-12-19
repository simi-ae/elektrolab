# ElektroLab V1

React/Vite-Prototyp einer mobilen Lernplattform für Elektroberufe.

## Lokal starten
Node.js installieren (empfohlen: aktuelle LTS-Version).
```bash
npm install
npm run dev
```

## Auf Netlify veröffentlichen
1. Dateien aus dem ZIP in ein neues GitHub-Repository hochladen (Inhalt des Ordners, nicht ZIP selbst).
2. In Netlify **Add new project → Import an existing project** wählen.
3. GitHub-Repository auswählen.
4. Build: `npm run build`; Publish directory: `dist` (auch in netlify.toml hinterlegt).
5. Deploy starten.

## Funktionsumfang
- Responsive Navigation und Grundlagen-Lernbereich
- Interaktiver Schaltungseditor: Bauteile hinzufügen, verschieben (per Pfeiltasten), verbinden (Anschluss antippen), Werte bearbeiten
- Einfache DC-Reihenschaltungen mit genau einer Quelle, optionalem Schalter und Widerständen berechnen
- Anzeige von Gesamtstrom, Gesamtwiderstand und Spannungsabfällen
- Speichern im lokalen Browser, Zurücksetzen, Beispieldaten laden

## Grenzen
Kein allgemeiner SPICE-Simulator; Parallel- und Brückenschaltungen werden noch nicht berechnet. Kein echtes Multimeter, keine AC-Simulation, kein Login. Daten bleiben nur auf dem verwendeten Gerät/Browser.
