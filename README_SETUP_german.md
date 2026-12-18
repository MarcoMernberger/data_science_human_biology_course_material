# Data Science in Human Biology - Python-Kurs zur Datenanalyse

Willkommen im Python-Kurs **Data Science in Human Biology**.

In diesem Kurs verwenden wir Python, um biologische Daten zu analysieren, zu visualisieren und wissenschaftlich zu bewerten.

Wir arbeiten mit:

- **Python** – Programmiersprache für die Datenanalyse
- **Visual Studio Code (VS Code)** – Entwicklungsumgebung
- **Jupyter Notebooks** – interaktive Umgebung für die Datenanalyse
- **Git** – zum Herunterladen und Aktualisieren der Kursmaterialien
- **uv** – Verwaltung der Python-Umgebung und der benötigten Pakete

Die Installation muss nur **einmal vor Beginn des Praktikums** durchgeführt werden. Plane dafür etwa eine Stunde ein.

Bitte befolge alle Schritte in der angegebenen Reihenfolge. Du brauchst keine Vorkenntnisse: Jeder Befehl ist angegeben, und bei jedem Schritt steht, was du sehen solltest.

---

# Überblick

Nach erfolgreicher Installation sieht dein Arbeitsablauf so aus:

```
GitHub Repository
        |
        ↓
Visual Studio Code
        |
        ↓
Python-Umgebung (`.venv`)
        |
        ↓
+----------------+
|                |
VS Code      JupyterLab
|                |
+----------------+
        |
        ↓
Datenanalyse
```

---


# Voraussetzungen

Du benötigst:

☑ Einen Computer mit Windows, macOS oder Linux  
☑ Internetverbindung (für die Installation; die Kursnotebooks selbst funktionieren offline)  
☑ Etwa 2 GB freien Speicherplatz

Folgende Software wird installiert:

☑ Visual Studio Code  
☑ Git  
☑ uv  
☑ Benötigte VS-Code-Erweiterungen  

Die Python-Version und alle Python-Pakete werden automatisch von `uv` verwaltet.

---

# Bevor du anfängst: Arbeiten mit dem Terminal

Einige Schritte verwenden das **Terminal**: ein Fenster, in das du Befehle eintippst, statt zu klicken. Wenn du es noch nie benutzt hast, lies zuerst diesen Abschnitt. Das dauert fünf Minuten.

## Ein Terminal öffnen

### Windows

Klicke auf den Start-Button, tippe `PowerShell` und drücke Enter.

### macOS

Drücke `Cmd + Leertaste`, tippe `Terminal` und drücke Enter.
(Oder: Finder → Programme → Dienstprogramme → Terminal.)

### Linux

Drücke `Strg + Alt + T` oder öffne "Terminal" im Anwendungsmenü.

## Einen Befehl ausführen

1. Kopiere den Befehl aus einem grauen Kasten dieser Anleitung (nur den Befehl, sonst nichts).
2. Füge ihn in das Terminal ein:
   - Windows: `Strg + V` oder Rechtsklick
   - macOS: `Cmd + V`
   - Linux: `Strg + Umschalt + V`
3. Drücke **Enter**.
4. Warte, bis der Befehl fertig ist. Das erkennst du daran, dass die Zeile mit dem blinkenden Cursor wieder erscheint (zum Beispiel `PS C:\Users\anna>` unter Windows oder `anna@MacBook ~ %` unter macOS).

Graue Kästen, vor denen "Du solltest ... sehen" steht, zeigen die erwartete **Ausgabe**. Tippe sie nicht ein.

## Wo bin ich? Der Benutzerordner

Ein Terminal arbeitet immer in einem Ordner, dem **aktuellen Ordner**. Ein neues Terminal startet immer in deinem **Benutzerordner** (Home-Ordner):

| System | Benutzerordner (Beispiel für den Benutzernamen `anna`) |
|---|---|
| Windows | `C:\Users\anna` |
| macOS | `/Users/anna` |
| Linux | `/home/anna` |

Dieser Befehl zeigt den aktuellen Ordner an (er funktioniert auf allen drei Systemen):

```bash
pwd
```

Drei weitere Befehle sind alles, was du brauchst:

| Befehl | Was er tut |
|---|---|
| `cd data_science_human_biology_course_material` | in den Ordner mit diesem Namen wechseln |
| `cd ..` | einen Ordner nach oben wechseln |
| `cd ~` | zurück in deinen Benutzerordner, egal wo du gerade bist |

**Tipp:** Tippe die ersten Buchstaben eines Ordnernamens und drücke die `Tab`-Taste. Das Terminal ergänzt den Namen und vermeidet Tippfehler.

## Wo der Kursordner liegen wird

In dieser Anleitung wird der Kursordner **direkt in deinem Benutzerordner** angelegt. So musst du nirgendwohin navigieren und vermeidest zwei häufige Probleme:

- **Leerzeichen und Sonderzeichen** in Ordnernamen (zum Beispiel `Meine Dokumente` oder `Übungen`) lassen Befehle scheitern, wenn der Name nicht in Anführungszeichen steht. Der Kursordner hat keine Leerzeichen.
- **Synchronisierte Ordner** (OneDrive, iCloud Drive, Dropbox) können die Installation blockieren oder stark verlangsamen. Auf vielen Computern werden die Ordner `Dokumente` und `Schreibtisch` synchronisiert. Dein Benutzerordner selbst nicht.

Falls du trotzdem einen anderen Ort wählst, setze den Ordnernamen in Anführungszeichen, wenn er ein Leerzeichen enthält, zum Beispiel `cd "Meine Kurse"`.

---

# Schritt 1 - Visual Studio Code installieren

Lade Visual Studio Code herunter:

[Visual Studio Code](https://code.visualstudio.com/)

Installiere VS Code mit den Standardeinstellungen.

- **Windows:** Lass die Option "Add to PATH" (Zu PATH hinzufügen) eingeschaltet (sie ist standardmäßig an).
- **macOS:** Ziehe "Visual Studio Code" nach dem Download in den Ordner "Programme". Starte es nicht aus dem Ordner "Downloads".

Öffne VS Code nach der Installation einmal, um sicherzustellen, dass es korrekt funktioniert.

---

# Schritt 2 - Git installieren

Git wird benötigt, um die Kursmaterialien herunterzuladen und später zu aktualisieren.

### Windows

Lade Git herunter:

[Git](https://git-scm.com/downloads)

Starte das Installationsprogramm und klicke auf jeder Seite auf "Next", ohne etwas zu ändern, und am Ende auf "Install".

### macOS

Öffne ein Terminal und gib ein:

```bash
git --version
```

Wenn Git noch nicht installiert ist, öffnet macOS ein Fenster und bietet an, die "Befehlszeilenentwickler-Tools" (command line developer tools) zu installieren. Klicke auf **Installieren**, akzeptiere die Lizenz und warte, bis die Installation fertig ist (das kann 10 Minuten oder länger dauern). Gib dann erneut `git --version` ein.

### Linux

Installiere Git mit deinem Paketmanager, zum Beispiel unter Ubuntu oder Debian:

```bash
sudo apt install git -y
```

(Das Terminal fragt nach deinem Passwort. Während du es tippst, erscheint nichts auf dem Bildschirm. Das ist normal; tippe es ein und drücke Enter.)

---

## Git-Installation testen

Schließe alle Terminals und öffne ein **neues** Terminal (siehe "Ein Terminal öffnen" oben). Ein Terminal kennt nur Programme, die installiert wurden, bevor es geöffnet wurde.

Gib ein:

```bash
git --version
```

Du solltest eine Ausgabe ähnlich wie diese sehen:

```
git version 2.x.x
```

Wenn eine Versionsnummer erscheint, wurde Git erfolgreich installiert.

---

# Schritt 3 - uv installieren

uv verwaltet die komplette Python-Umgebung für diesen Kurs.

uv:

* installiert die passende Python-Version
* erstellt eine isolierte Umgebung
* installiert alle benötigten Pakete
* stellt sicher, dass alle Teilnehmenden dieselbe Umgebung verwenden

Du musst Python **nicht** selbst installieren.

---

## Windows

Öffne PowerShell und führe aus:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Falls das nicht funktioniert, kannst du stattdessen `winget` versuchen:

```powershell
winget install --id=astral-sh.uv -e
```

---

## macOS und Linux

Öffne ein Terminal und führe aus:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Falls `curl` unter Linux (Ubuntu oder Debian) fehlt:

```bash
sudo apt install curl -y
```

---

Schließe das Terminal vollständig und öffne ein neues Terminal.

Teste die Installation:

```bash
uv --version
```

Du solltest eine Ausgabe ähnlich wie diese sehen:

```
uv 0.x.x
```

Wenn stattdessen "command not found" (macOS, Linux) oder "wird nicht erkannt" bzw. "is not recognized" (Windows) erscheint, schließe **alle** Terminals und öffne ein neues. Wenn es dann immer noch nicht funktioniert, starte den Computer neu und versuche es noch einmal.

---

# Schritt 4 - VS-Code-Erweiterungen installieren

Öffne VS Code.

Klicke links auf das Symbol "Erweiterungen" (Extensions):

![Extensions](assets/extensions.svg)

Tippe die Erweiterungs-ID oben in das Suchfeld, klicke auf die Erweiterung mit dem richtigen Herausgeber und klicke auf "Installieren" (Install). Installiere die folgenden Erweiterungen:


| Erweiterung | Herausgeber | Erweiterungs-ID (danach suchen) | Zweck |
|---|---|---|---|
| Python | Microsoft | `ms-python.python` | Python-Unterstützung, Interpreter auswählen, Ausführen von Python-Code |
| Jupyter | Microsoft | `ms-toolsai.jupyter` | Öffnen und Ausführen von Jupyter Notebooks (`.ipynb`) |
| Data Wrangler | Microsoft | `ms-toolsai.datawrangler` | Interaktive Untersuchung und Aufbereitung von Datensätzen |
| Ruff | Astral Software | `charliermarsh.ruff` | Automatische Code-Analyse und Formatierung |

---


# Schritt 5 - Kursmaterialien herunterladen

Öffne ein **neues** Terminal. Es startet in deinem Benutzerordner (siehe "Wo bin ich? Der Benutzerordner" oben). Du kannst das prüfen mit:

```bash
pwd
```

Du solltest deinen Benutzerordner sehen, zum Beispiel `C:\Users\anna`, `/Users/anna` oder `/home/anna`.

Lade das Repository herunter:

```bash
git clone https://github.com/MarcoMernberger/data_science_human_biology_course_material.git
```

Dadurch entsteht in deinem Benutzerordner der Kursordner `data_science_human_biology_course_material`.

Wechsle in das Kursverzeichnis:

```bash
cd data_science_human_biology_course_material
```

Überprüfe den Inhalt:

Linux oder macOS:

```bash
ls
```

Windows:

```powershell
dir
```

Du solltest unter anderem folgende Dateien und Ordner sehen:

```
README.md
pyproject.toml
uv.lock
notebooks
data
assets
outputs
```

**Wo ist der Kursordner auf meinem Computer?** In deinem Benutzerordner:

- **Windows:** Klicke im Datei-Explorer in die Adresszeile, tippe `%USERPROFILE%` und drücke Enter.
- **macOS:** Drücke im Finder `Cmd + Umschalt + H`.
- **Linux:** Öffne den Dateimanager; er startet in deinem Benutzerordner.

---


# Schritt 6 - Python-Umgebung erstellen

Bleib im selben Terminal. Du musst dich **im Kursverzeichnis** befinden (der letzte Teil der Zeile mit dem Cursor ist `data_science_human_biology_course_material`). Falls du inzwischen ein neues Terminal geöffnet hast, führe zuerst aus:

```bash
cd ~
cd data_science_human_biology_course_material
```

Führe dann aus:

```bash
uv sync
```

Dieser Befehl:

- lädt die passende Python-Version herunter
- erstellt eine eigene Python-Umgebung
- installiert alle benötigten Python-Pakete
- installiert genau die Versionen, die im Kurs verwendet werden

Die erste Installation kann einige Minuten dauern. Sie ist fertig, wenn die Zeile mit dem Cursor wieder erscheint. Die letzten Zeilen sehen ähnlich aus wie:

```
Installed 127 packages in 25s
```

(Die Anzahl der Pakete und die Zeit können abweichen.)

Wenn die Warnung "Failed to hardlink files; falling back to full copy" erscheint, kannst du sie ignorieren. Die Installation hat trotzdem funktioniert.

Nach erfolgreicher Installation gibt es einen neuen Ordner:

```
.venv
```

Dieser Ordner enthält deine Kursumgebung. Bitte lösche oder verändere diesen Ordner nicht.

**Eventuell siehst du `.venv` in deinem Dateimanager nicht**, weil Ordner, deren Name mit einem Punkt beginnt, versteckt sind:

- **macOS Finder:** Drücke `Cmd + Umschalt + .` (Befehlstaste, Umschalttaste und Punkt), um versteckte Ordner anzuzeigen. Erneutes Drücken blendet sie wieder aus.
- **Linux-Dateimanager:** Drücke `Strg + H`.
- **Windows Datei-Explorer:** `.venv` ist normalerweise sichtbar. Falls nicht: Ansicht → Einblenden → Ausgeblendete Elemente.

Du kannst es auch im Terminal prüfen:

Linux oder macOS:

```bash
ls -a
```

Windows:

```powershell
dir -Force
```

Die Liste muss `.venv` enthalten. Du musst diesen Ordner nicht öffnen; VS Code findet ihn selbst.

---

# Schritt 7 - Den Kurs in VS Code öffnen

Öffne den **Kursordner** in VS Code (nicht eine einzelne Datei und nicht deinen Benutzerordner):

1. Öffne VS Code.
2. Wähle:

```
Datei → Ordner öffnen...
```

(englisch: `File → Open Folder...`; macOS: `Datei → Ordner öffnen...` oder `Datei → Öffnen...`)

3. Gehe im Fenster, das sich öffnet, zu deinem Benutzerordner:
   - **Windows:** Klicke oben in die Adresszeile, tippe `%USERPROFILE%` und drücke Enter.
   - **macOS:** Drücke `Cmd + Umschalt + H`.
   - **Linux:** Klicke links auf "Persönlicher Ordner" (Home).
4. Klicke **einmal** auf den Ordner

```
data_science_human_biology_course_material
```

und dann auf "Ordner auswählen" (Windows) bzw. "Öffnen" (macOS, Linux).

5. VS Code fragt: "Vertrauen Sie den Autoren der Dateien in diesem Ordner?" (Do you trust the authors ...). Klicke auf **"Ja, ich vertraue den Autoren"** (Yes, I trust the authors). Sonst öffnet VS Code den Ordner im "Eingeschränkten Modus" (Restricted Mode), und Notebooks können nicht ausgeführt werden.

6. Wenn VS Code eine Meldung zeigt wie "We noticed a new environment has been created. Do you want to select it for the workspace folder?", klicke auf **Yes** (Ja).

**Kontrolle:** Der Explorer links in VS Code zeigt oben den Namen des Kursordners und direkt darunter die Ordner `assets`, `data`, `notebooks` und `outputs`. Wenn du nur eine einzelne Datei oder einen anderen Ordner siehst, wiederhole diesen Schritt.

### Alternative: VS Code aus dem Terminal öffnen

Im Terminal, im Kursverzeichnis:

```bash
code .
```

(`code`, ein Leerzeichen und ein Punkt.)

Wenn "command not found" erscheint (macOS):

1. Öffne VS Code.
2. Drücke `Cmd + Umschalt + P`.
3. Tippe `shell command` und wähle **"Shell Command: Install 'code' command in PATH"** (deutsch: "Shellbefehl: Befehl "code" in PATH installieren").
4. Schließe das Terminal, öffne ein neues, wechsle wieder in das Kursverzeichnis (`cd data_science_human_biology_course_material`) und führe erneut `code .` aus.

Unter Windows und Linux funktioniert `code .` nach der Installation von VS Code. Falls nicht, schließe alle Terminals und öffne ein neues, oder verwende einfach `Datei → Ordner öffnen...` wie oben beschrieben.

---

# Schritt 8 - Python-Umgebung in VS Code auswählen

VS Code muss wissen, welche Python-Umgebung verwendet werden soll: die im Ordner `.venv` des Kurses.

Drücke:

## Windows/Linux

```
Strg + Umschalt + P
```

## macOS

```
Cmd + Umschalt + P
```

Oben im Fenster erscheint ein Suchfeld (die **Befehlspalette**). Tippe:

```
Python: Select Interpreter
```

und wähle diesen Befehl aus. Falls dein VS Code auf Deutsch eingestellt ist, heißt der Befehl `Python: Interpreter auswählen`.

Es erscheint eine Liste von Python-Umgebungen. Wähle den Eintrag, dessen **Pfad `.venv` enthält**. Er ist oft als "Recommended" (Empfohlen) markiert und sieht ähnlich aus wie:

macOS oder Linux:

```
data-science-human-biology (3.13.x)   ./.venv/bin/python
```

Windows:

```
data-science-human-biology (3.13.x)   .\.venv\Scripts\python.exe
```

Name, Versionsnummer und Darstellung können sich je nach Computer und VS-Code-Version unterscheiden (zum Beispiel `Python 3.13.x ('.venv': venv)`). Entscheidend ist **`.venv`** im Eintrag. Wähle **keine** Einträge ohne `.venv`, zum Beispiel `/usr/bin/python3` oder ein Python aus dem Microsoft Store.

Das Bild unten zeigt ein Beispiel; deine Liste kann anders aussehen.

![Select Python Interpreter](assets/select_interpreter.svg)

**Wenn kein Eintrag mit `.venv` erscheint:**

1. Prüfe, ob VS Code den Kursordner zeigt (siehe die Kontrolle am Ende von Schritt 7).
2. Prüfe, ob Schritt 6 erfolgreich war (`.venv` existiert).
3. Schließe VS Code vollständig und öffne es erneut. Wiederhole dann diesen Schritt.

---

# Schritt 9 - JupyterLab testen

Je nach Anzahl der installierten Erweiterungen und den verfügbaren Ressourcen kann VS Code viele Systemressourcen verbrauchen.

Falls VS Code auf deinem Computer langsam läuft, kannst du den Kurs auch direkt mit JupyterLab absolvieren.

JupyterLab läuft in deinem Webbrowser und benötigt weniger Ressourcen als eine vollständige Entwicklungsumgebung.


## JupyterLab starten

Du brauchst ein Terminal **im Kursverzeichnis**. Am einfachsten ist das in VS Code eingebaute Terminal: Wähle im VS-Code-Menü `Terminal → Neues Terminal` (englisch: `Terminal → New Terminal`). Es öffnet sich unten im Fenster und startet automatisch im Kursordner.

(Alternativ: Öffne ein neues Terminal und führe zuerst `cd data_science_human_biology_course_material` aus.)

Führe aus:

```bash
uv run jupyter lab
```

Es öffnet sich automatisch ein Browserfenster mit JupyterLab.

Falls sich kein Browser automatisch öffnet, kopiere die angezeigte URL in deinen Browser.

Beispiel:

[http://localhost:8888/lab](http://localhost:8888/lab)

**Lass das Terminal geöffnet, solange du in JupyterLab arbeitest.** Wenn du das Terminal schließt, wird JupyterLab beendet.

In JupyterLab ist der Kernel `Python 3 (ipykernel)` der richtige, weil JupyterLab mit `uv run` gestartet wurde.

## JupyterLab beenden

Speichere deine Notebooks. Drücke dann im Terminal (auch unter macOS mit `Strg`/`Ctrl`, nicht `Cmd`):

`Strg + C`

Wenn das Terminal fragt "Shutdown this Jupyter server (y/[n])?", tippe `y` und drücke Enter.

---


# Schritt 10 - Installation testen

Öffne in VS Code links den Explorer und doppelklicke auf:

```
notebooks/00_setup_test.ipynb
```

Klicke oben rechts im Notebook auf "Select Kernel" (Kernel auswählen), dann auf:

```
Python Environments...
```

(deutsch: "Python-Umgebungen...") und wähle denselben Eintrag wie in Schritt 8, den mit **`.venv`**, zum Beispiel:

```
data-science-human-biology (3.13.x)   .venv
```

![Select Kernel](assets/select_kernel.svg)

Wenn VS Code anbietet, `ipykernel` oder andere Pakete zu installieren, hast du die falsche Umgebung ausgewählt. Klicke auf "Abbrechen" (Cancel) und wähle den Eintrag mit `.venv`.

Klicke dann auf:

```
Run All
```

(deutsch: "Alle ausführen")

Das Notebook sollte ohne Fehler durchlaufen.

Am Ende sollte eine Erfolgsmeldung erscheinen und die Testgrafik sichtbar sein.

Wenn du die Grafik siehst:

🎉 Deine Python-Umgebung wurde erfolgreich eingerichtet.

---


# Arbeiten während des Kurses

## Notebooks öffnen

Die Kursnotebooks werden als Dateien mit der Endung

```
.ipynb
```

bereitgestellt.

Diese Dateien kannst du direkt in VS Code oder in JupyterLab öffnen.

Code kannst du mit der ▶-Schaltfläche ausführen.

## Ein Terminal im Kursordner öffnen

Für alle Befehle während des Kurses (Ordner kopieren, `git pull`, `uv run jupyter lab`) verwendest du am besten das in VS Code eingebaute Terminal: `Terminal → Neues Terminal`. Es startet automatisch im Kursordner.

## In einer eigenen Kopie arbeiten

Bitte arbeite **nicht** direkt im Ordner `notebooks`. Sonst können deine Änderungen mit Aktualisierungen der Kursmaterialien kollidieren (siehe "Kursmaterialien aktualisieren" weiter unten).

Kopiere stattdessen den Ordner des jeweiligen Tages in den Ordner `my_work` und arbeite dort. Zum Beispiel für Tag 1:

Linux oder macOS:

```bash
mkdir -p my_work
cp -r notebooks/day01 my_work/
```

Windows (PowerShell):

```powershell
New-Item -ItemType Directory -Force my_work
Copy-Item -Recurse notebooks\day01 my_work\
```

Du kannst den Ordner auch im VS-Code-Explorer kopieren und einfügen.

Wichtig:

- Behalte die Ordnerstruktur bei: `my_work/day01`, nicht direkt `my_work`. Die Notebooks laden ihre Daten über relative Pfade (`../../data/...`), die nur in dieser Ordnertiefe funktionieren.
- Der Ordner `my_work` wird von Git ignoriert. Deine eigene Arbeit wird durch Updates nie verändert oder gelöscht.
- Mache dasselbe mit dem Ordner `notebooks/practice`, wenn du die Übungsaufgaben bearbeiten möchtest.

---

# Kursmaterialien aktualisieren

Wenn neue oder aktualisierte Materialien bereitgestellt werden:

Öffne ein Terminal im Kursverzeichnis (in VS Code: `Terminal → Neues Terminal`) und führe aus:

```bash
git pull
```

---

# Python-Pakete aktualisieren

Die Kursumgebung wird zentral über `pyproject.toml` und `uv.lock` verwaltet.

Wenn dem Kurs neue Python-Pakete hinzugefügt werden, werden sie über das Kurs-Repository bereitgestellt.

Nach dem Aktualisieren der Kursmaterialien:

```bash
git pull
uv sync
```

# Eigene Python-Pakete hinzufügen

Bitte füge während des Kurses keine Pakete selbst hinzu. Alle Teilnehmenden müssen genau dieselbe Umgebung haben.

Wenn du später für eigene Projekte zusätzliche Pakete verwenden möchtest, lege einen separaten Projektordner außerhalb des Kursordners an und nutze dort `uv`:

```bash
uv init my_project
cd my_project
uv add <paket>
```

`uv add` aktualisiert automatisch `pyproject.toml` und `uv.lock` dieses Projekts.

Wenn du dein eigenes Projekt mit anderen teilst, müssen beide Dateien enthalten sein:

```
pyproject.toml
uv.lock
```

---

# Wichtige Regeln

## Installiere keine Pakete auf anderem Weg

Bitte verwende nicht:

```bash
pip install <paket>
```

Die Kursumgebung wird automatisch verwaltet über:

```
pyproject.toml
```

und

```
uv.lock
```

Manuelle Installationen können Kompatibilitätsprobleme verursachen.

---

## Lösche den Ordner .venv nicht

Der Ordner:

```
.venv
```

enthält deine persönliche Python-Umgebung für diesen Kurs.

---

# Fehlerbehebung

## Problem: "command not found" oder "wird nicht erkannt"

Das Terminal kennt das Programm (`git`, `uv` oder `code`) nicht.

1. Schließe **alle** Terminals und öffne ein neues. Ein Terminal kennt nur Programme, die installiert wurden, bevor es geöffnet wurde.
2. Wenn das nicht hilft, starte den Computer neu.
3. Für `code` unter macOS: siehe "Alternative: VS Code aus dem Terminal öffnen" in Schritt 7.

---

## Problem: "No such file or directory" oder "Der Pfad ... kann nicht gefunden werden"

Du bist im falschen Ordner. Prüfe den aktuellen Ordner mit:

```bash
pwd
```

Gehe zurück in deinen Benutzerordner und in den Kursordner:

```bash
cd ~
cd data_science_human_biology_course_material
```

Wenn ein Ordnername Leerzeichen enthält, setze ihn in Anführungszeichen, zum Beispiel `cd "Meine Kurse"`.

---

## Problem: `git clone` meldet "destination path ... already exists"

Der Kursordner wurde bereits heruntergeladen. Lade ihn nicht erneut herunter; mache mit `cd data_science_human_biology_course_material` weiter.

---

## Problem: VS Code findet Python nicht

Öffne die Befehlspalette:

Windows/Linux:

```
Strg + Umschalt + P
```

macOS:

```
Cmd + Umschalt + P
```

Wähle:

```
Python: Select Interpreter
```

(deutsch: `Python: Interpreter auswählen`)

und wähle den Eintrag, der Folgendes enthält:

```
.venv
```

Wenn es keinen solchen Eintrag gibt, siehe "Wenn kein Eintrag mit `.venv` erscheint" in Schritt 8.

---

## Problem: Ein Notebook findet eine Datendatei nicht (`FileNotFoundError`)

Die Notebooks laden ihre Daten über relative Pfade. Prüfe, ob sich deine Kopie in der richtigen Ordnertiefe befindet, zum Beispiel `my_work/day01/` und nicht direkt in `my_work/`.

---

## Problem: `git pull` meldet "Your local changes would be overwritten"

Du hast eine Datei im Ordner `notebooks` verändert. Kopiere dein verändertes Notebook zuerst in deinen Ordner `my_work` (siehe "In einer eigenen Kopie arbeiten"). Führe dann aus:

```bash
git restore notebooks
git pull
```

---

## Problem: Etwas funktioniert nicht

Versuche zuerst:

```bash
uv sync
```

und starte VS Code neu.

Wenn das Problem weiterhin besteht, notiere:

1. Betriebssystem:
   - Windows
   - macOS
   - Linux

2. Den Befehl, den du ausgeführt hast

3. Die vollständige Fehlermeldung (ein Screenshot genügt)

---

# Checkliste vor Beginn des Praktikums

Vor Kursbeginn sollte Folgendes erledigt sein:

☑ VS Code installiert

☑ Git installiert

☑ uv installiert

☑ Python-Erweiterung für VS Code installiert

☑ Jupyter-Erweiterung für VS Code installiert

☑ Kurs-Repository heruntergeladen

☑ uv sync erfolgreich abgeschlossen

☑ VS Code und JupyterLab einmal gestartet

☑ Testnotebook erfolgreich ausgeführt

Du bist jetzt bereit für den Kurs!
