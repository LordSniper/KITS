# KITS - Die IT-Sicherheits-Lernplattform 🚀🛡️😺

Willkommen bei **KITS**! Diese Plattform wurde entwickelt, um Schülern spielerisch die Grundlagen der IT-Sicherheit und Netzwerktechnik näherzubringen.

---

## 📦 Installation & Erste Schritte

Um KITS zu installieren, verwende den grafischen Assistenten. Dieser kümmert sich um alle technischen Abhängigkeiten (wie Node.js) und konfiguriert das System für deinen Einsatzbereich.

### 🛠️ Vorbereitung
1. Lade den Projektordner herunter und entpacke ihn.
2. Klicke mit der **rechten Maustaste** auf die Datei **`Setup_KITS.bat`**.
3. Wähle **"Als Administrator ausführen"**.

---

## 🖥️ Installations-Modi (Die 3 Gruppen)

Wähle im Installations-Fenster den Modus, der zu deinem Szenario passt:

### 1. Einzelplatz (Standalone)
**Für wen?** Schüler, die zu Hause lernen, oder wenn kein Netzwerk vorhanden ist.
- **Was passiert?** Alles (Spiel & Datenbank) läuft auf einem einzigen Computer.
- **Starten**: Einfach Doppelklick auf `StartKITS.bat`.
- **Verbinden**: Gib im Browser (Chrome/Firefox/Edge)`localhost:5137` ein.

### 2. Server (Lehrer-PC)
**Für wen?** Den Computer vorne im Klassenraum oder einen zentralen Schulserver.
- **Was passiert?** Dieser PC speichert alle Fortschritte der Schüler. Er fungiert als "Zentrale".
- **Wichtig**: Notiere dir die IP-Adresse dieses PCs (wird oft im Setup angezeigt oder kann über WIN-Taste & "cmd" eingeben, dann `/ipconfig` eingeben, ermittelt werden).
- **Starten**: Doppelklick auf `StartKITS.bat`.
- **Verbinden**: Gib im Browser (Chrome/Firefox/Edge)`localhost:5137` ein.

### 3. Client (Schüler-PC)
**Für wen?** Die Laptops oder PCs der Schüler im Computerraum.
- **Was passiert?** Das Spiel läuft lokal, aber alle Daten werden zum Lehrer-PC (Server) geschickt.
- **Setup**: Der Assistent fragt dich nach der **IP-Adresse des Lehrer-Servers**. Gib diese dort ein.
- **Starten**: Doppelklick auf `StartKITS.bat`.
- **Verbinden**: Gib im Browser (Chrome/Firefox/Edge) die IP-Adresse des Lehrer-PCs ein.

---

## 👨‍🏫 Lehrer-Tools & Verwaltung

### Das System steuern
- **Starten**: Nutze immer die `StartKITS.bat`.
- **Beenden**: Nutze die `StopServer.bat`, um alle Hintergrundprozesse sauber zu schließen.

### Fehlerbehebung & Reset
Sollte die Datenbank fehlerhaft sein oder möchtest du mit einer neuen Klasse von vorne beginnen:
1. Starte KITS und gehe ins **Hilfe-Menü** (Fragezeichen-Icon).
2. Klicke auf den Reiter **"Lehrer"**.
3. Dort findest du ganz unten den Button **"Datenbank komplett zurücksetzen"**.
4. *Alternativ*: Nutze die Datei `ResetDatabase.bat` im Hauptordner.

---

## 🛠️ Technische Voraussetzungen
- **Betriebssystem**: Windows 10 oder 11
- **Software**: Node.js (wird vom Installer automatisch installiert, falls fehlend)
- **Netzwerk**: Für den Server/Client-Modus müssen die PCs im selben WLAN/Netzwerk sein.

Viel Spaß beim Lernen und Hacken! 🚀🔐🐾
