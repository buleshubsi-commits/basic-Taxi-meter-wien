# 🚖 Taxi Master Pro (Wien Edition)

Taxi Master Pro ist eine intuitive Python-Anwendung mit grafischer Benutzeroberfläche (GUI), die ein reales Taxameter simuliert. 
Sie ermöglicht es Taxifahrern oder Hobby-Entwicklern, Fahrten zu berechnen, Gebühren zu verwalten und digitale Quittungen in Echtzeit zu erstellen.

## ✨ Features

- **Echtzeit-Simulation:** Das Taxameter animiert den Preis während der Fahrt basierend auf der Distanz.
- **Zusatz-Infos:** Neues Feld für individuelle Informationen (z. B. Fahrtziel, Kundenname oder Rechnungsnummer), die direkt auf der Quittung erscheinen.
- **Flexible Konfiguration:** Über ein Admin-Menü (⚙️) können Stadt, Fahrername, Währung, MwSt-Satz und Tarife (Grundpreis, KM-Preis, Funkgebühr) angepasst werden.
- **Zuschläge:** Unterstützung für Funk-Bestellungen und Großraum-Wagen.
- **Automatische Quittung:** Generiert nach Abschluss der Fahrt eine detaillierte Zusammenfassung inklusive Netto-Betrag und MwSt-Ausweis.
- **Dark Mode Design:** Moderne, dunkle Benutzeroberfläche mit kontrastreichen Anzeigen.

## 🚀 Installation

1. **Voraussetzungen:**
   Stelle sicher, dass du Python 3.x installiert hast. Das Modul `tkinter` ist normalerweise standardmäßig in Python enthalten.

2. **Skript starten:**
   Speichere den Code in einer Datei namens `taxi_master.py` und führe sie aus:
   ```bash
   python taxi_master.py