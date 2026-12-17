<p align="right">
  <a href="README.md">Español</a> · <b>English</b>
</p>

<p align="center">
  <img src="docs/logo-animado.svg" width="360" alt="Siner">
</p>

<h3 align="center">Policy manager for insurance brokers.<br>No internet needed, your data stays on your computer.</h3>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.8.4-D8A93A?style=for-the-badge&labelColor=0d1117" alt="version 1.8.4">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=for-the-badge&labelColor=0d1117" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/Python-3-3776ab?style=for-the-badge&labelColor=0d1117" alt="Python 3">
  <img src="https://img.shields.io/badge/offline-works-3fb950?style=for-the-badge&labelColor=0d1117" alt="works offline">
  <img src="https://img.shields.io/badge/license-private%20use-8b949e?style=for-the-badge&labelColor=0d1117" alt="private use">
</p>

<p align="center">
  <a href="#in-30-seconds">⚡ Quick start</a> ·
  <a href="#demo">🎬 Demo</a> ·
  <a href="#features">🧭 Features</a> ·
  <a href="#installation">📦 Installation</a> ·
  <a href="#development">🛠️ Development</a> ·
  <a href="#data">🔐 Data</a> ·
  <a href="#contributing">🤝 Contributing</a>
</p>

Siner keeps the policy book of an insurance broker: clients, expiries, renewals, payments and commissions.
Everything lives in a local `seguros.db` file, so it works **without internet**.

<a id="in-30-seconds"></a>

## ⚡ In 30 seconds

1. Download `Siner.exe` from the [latest release](https://github.com/Toomasmg/gestor-seguros/releases/latest).
2. Put it in its own folder, for example `Documents\Siner`. **The `seguros.db` database is created there.**
3. Open it. It runs in its own window.

<a id="demo"></a>

## 🎬 Demo

![Siner in use](docs/screenshots/demo-uso.gif)

*Fictional data: list, expiries, WhatsApp in batch, commissions, pending payments and a policy file.*

<a id="features"></a>

## 🧭 Features

| What you want to do | How Siner helps |
|---|---|
| **Find a policy** | By name, plate, policy number, phone or brand. Enter it by hand or from the insurer's PDF. |
| **See what expires** | Alerts 12 days before the end of coverage, with a calendar, filters and a choice of what to show. |
| **Message many clients** | *WhatsApp in batch* builds the list and opens each chat one by one, with the message ready. You review and send. |
| **Know who answered** | *Follow-up* marks each client as not contacted, contacted, replied or not renewing, and calculates the renewal rate for the last 90 days. |
| **Track payments and commissions** | What you already collected, what is still owed, and the total if everyone pays, by month and by insurer. Export to Excel or PDF. |
| **Check the settlement** | Compares the Excel file the insurer sends with what the program calculated. It never changes any data. |
| **Add non-auto policies** | Home, life, business, personal accident or other, with a description of what is insured. |

<a id="screens"></a>

### Screens

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/01-polizas.png" alt="Policy list"><br><sub><b>Policies.</b> Status, expiry and contact details at a glance.</sub></td>
    <td width="50%"><img src="docs/screenshots/02-vencimientos.png" alt="Expiries"><br><sub><b>Expiries.</b> Calendar and a list of what needs attention.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/03-whatsapp-en-tanda.png" alt="WhatsApp in batch"><br><sub><b>WhatsApp in batch.</b> You pick who to message and the program opens each chat with the message ready.</sub></td>
    <td><img src="docs/screenshots/04-comisiones.png" alt="Commissions"><br><sub><b>Commissions.</b> Collected, pending and total by month and by insurer.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/05-liquidacion-compania.png" alt="Insurer settlement"><br><sub><b>Settlement.</b> Compares the insurer's Excel file with what was calculated.</sub></td>
    <td><img src="docs/screenshots/06-ficha-de-poliza.png" alt="Policy file"><br><sub><b>Policy file.</b> Client details, coverage, payment and follow-up in one place.</sub></td>
  </tr>
  <tr>
    <td colspan="2"><img src="docs/screenshots/07-nueva-poliza-hogar.png" alt="New home policy"><br><sub><b>New policy.</b> For home insurance, the form asks for the insured property instead of the plate.</sub></td>
  </tr>
</table>

<a id="installation"></a>

## 📦 Installation

**Requirements:** Windows 10 or 11 and Microsoft Edge or Google Chrome (Edge comes with Windows).

1. Download `Siner.exe` from the [latest release](https://github.com/Toomasmg/gestor-seguros/releases/latest).
2. Put it in its own folder. `seguros.db` is created there the first time.
3. Open it. It opens maximized, in its own window.

**Updates.** When a new version comes out, the program tells you and lets you choose **Update now**, **Later** or **Manually**. Before each change to the database structure, it saves a copy of the database in the `Respaldos antes de actualizar` subfolder.

<a id="development"></a>

## 🛠️ Development

**Requirements:** Windows, Python 3 (tested with 3.14) and Microsoft Edge or Chrome.

```powershell
git clone https://github.com/Toomasmg/gestor-seguros.git
cd gestor-seguros
pip install openpyxl pypdf reportlab
python gestor_seguros.py
```

The program starts a local server at `http://127.0.0.1:47931` (or the next free port) and opens the window.

<details>
<summary><b>Build the <code>.exe</code></b></summary>

```powershell
pip install pyinstaller
python -m PyInstaller --noconfirm --onefile --windowed --name Siner --icon web_icon.ico `
    --add-data "web;web" --exclude-module tkinter --exclude-module tkcalendar --exclude-module babel gestor_seguros.py
```

The result is in `dist\Siner.exe`.

</details>

<details>
<summary><b>Publish a version</b></summary>

`tools\publicar.ps1` builds the `.exe`, computes its SHA-256 and creates the *Release* on GitHub. It needs the `gh` CLI signed in and a clean repository with everything pushed.

```powershell
# 1. Bump APP_VERSION in gestor_seguros.py (and add a migration if the database changes)
# 2. Commit and push
powershell -ExecutionPolicy Bypass -File tools\publicar.ps1 -Version 1.8.4 -Notas "what changed"
```

The script uploads `Siner.exe` and also a `GestorSeguros.exe` copy, because older versions look for that name when updating.

</details>

<a id="variables"></a>

### ⚙️ Environment variables

| Variable | Required | Purpose |
|---|---|---|
| `SEGUROS_DB` | No | Path to an alternative database, for tests with fictional data. If not set, `seguros.db` next to the program is used. |
| `LOCALAPPDATA` | No (set by Windows) | Folder for the browser profile (`GestorSeguros\perfil`) and the event log (`GestorSeguros\registro.log`). |

There are no keys or secrets in the code, and none are needed to use it.

<details>
<summary><b>Project structure</b></summary>

```
gestor_seguros.py          Backend: SQLite database, migrations, local HTTP server, updates and window
web/
  index.html               Screens and dialogs
  app.js                   Interface logic (vanilla JavaScript)
  app.css                  Styles
  fonts/                   Typefaces (IBM Plex, Inter, Sora) with their OFL licenses
tools/
  publicar.ps1             Builds and publishes a Release
construir_semilla.py       Builds the initial database from the historical spreadsheet
web_icon.ico               Program icon
docs/screenshots/          Screenshots and GIF for this README (fictional data)
```

The database is versioned with `PRAGMA user_version`. Migrations are in the `MIGRACIONES` list in `gestor_seguros.py`.

</details>

<a id="data"></a>

## 🔐 Data and privacy

- Client data is **not uploaded to the repository**. `.gitignore` excludes `seed/`, `*.db`, spreadsheets (`*.xlsx`, `*.xlsm`) and PDFs.
- For testing, use a fictional database with `SEGUROS_DB`, never the real one.
- `registro.log` records program events (start, close, updates, errors). It does not store client data.

<a id="contributing"></a>

## 🤝 Contributing

1. Create a branch from `main`, for example `feature/change-name`.
2. Test with a fictional database (`SEGUROS_DB`) and check the screens at 1480 px and 520 px wide.
3. If the database structure changes, add a new migration to `MIGRACIONES`. Do not edit an existing one.
4. Open a *pull request* to `main` explaining what changes and how it was tested.

## 📄 License

No license defined yet. Private use.
