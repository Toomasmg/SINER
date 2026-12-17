<p align="right">
  <b>Español</b> · <a href="README.en.md">English</a>
</p>

<p align="center">
  <img src="docs/logo-animado.svg" width="360" alt="Siner">
</p>

<h3 align="center">Gestor de pólizas para productores de seguros.<br>Sin internet, con los datos en tu computadora.</h3>

<p align="center">
  <img src="https://img.shields.io/badge/versión-1.8.4-D8A93A?style=for-the-badge&labelColor=0d1117" alt="versión 1.8.4">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=for-the-badge&labelColor=0d1117" alt="Windows 10 y 11">
  <img src="https://img.shields.io/badge/Python-3-3776ab?style=for-the-badge&labelColor=0d1117" alt="Python 3">
  <img src="https://img.shields.io/badge/sin%20internet-funciona-3fb950?style=for-the-badge&labelColor=0d1117" alt="funciona sin internet">
  <img src="https://img.shields.io/badge/licencia-uso%20privado-8b949e?style=for-the-badge&labelColor=0d1117" alt="uso privado">
</p>

<p align="center">
  <a href="#en-30-segundos">⚡ Inicio rápido</a> ·
  <a href="#demo">🎬 Demo</a> ·
  <a href="#funciones">🧭 Funciones</a> ·
  <a href="#instalacion">📦 Instalación</a> ·
  <a href="#desarrollo">🛠️ Desarrollo</a> ·
  <a href="#datos">🔐 Datos</a> ·
  <a href="#contribuir">🤝 Contribuir</a>
</p>

Siner lleva el libro de pólizas de una productora de seguros: clientes, vencimientos, renovaciones, cobros y comisiones.
Todo queda en un archivo local `seguros.db`, así que funciona **sin internet**.

<a id="en-30-segundos"></a>

## ⚡ En 30 segundos

1. Descargá `Siner.exe` desde la [última versión publicada](https://github.com/Toomasmg/gestor-seguros/releases/latest).
2. Guardalo en una carpeta propia, por ejemplo `Documentos\Siner`. **Ahí se crea la base de datos `seguros.db`.**
3. Abrilo. Se abre en su propia ventana.

<a id="demo"></a>

## 🎬 Demo

![Siner en uso](docs/screenshots/demo-uso.gif)

*Datos ficticios: listado, vencimientos, WhatsApp en tanda, comisiones, pagos pendientes y ficha de una póliza.*

<a id="funciones"></a>

## 🧭 Funciones

| Qué querés hacer | Cómo lo resuelve Siner |
|---|---|
| **Buscar una póliza** | Por nombre, patente, N° de póliza, teléfono o marca. Carga manual o desde el PDF de la compañía. |
| **Ver qué vence** | Alerta 12 días antes del fin de vigencia, con calendario, filtros y un botón para elegir qué ver. |
| **Avisar a muchos clientes** | *WhatsApp en tanda* arma la lista y abre los chats de a uno, con el mensaje escrito. Vos revisás y enviás. |
| **Saber quién respondió** | *Seguimiento* marca cada cliente como sin avisar, avisado, respondió o no renueva, y calcula el porcentaje de renovación de los últimos 90 días. |
| **Controlar cobros y comisiones** | Cuánto ya cobraste, cuánto falta que paguen y el total si pagan todos, por mes y por compañía. Se exporta a Excel o PDF. |
| **Verificar la liquidación** | Compara el Excel que te manda la compañía con lo que calculó el programa. No modifica ningún dato. |
| **Cargar seguros que no son de auto** | Hogar, vida, comercio, accidentes personales u otros, con una descripción de lo asegurado. |

<a id="pantallas"></a>

### Pantallas

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/01-polizas.png" alt="Listado de pólizas"><br><sub><b>Pólizas.</b> Estado, vencimiento y datos de contacto de un vistazo.</sub></td>
    <td width="50%"><img src="docs/screenshots/02-vencimientos.png" alt="Vencimientos"><br><sub><b>Vencimientos.</b> Calendario y lista de lo que requiere atención.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/03-whatsapp-en-tanda.png" alt="WhatsApp en tanda"><br><sub><b>WhatsApp en tanda.</b> Elegís a quién escribir y el programa abre cada chat con el mensaje listo.</sub></td>
    <td><img src="docs/screenshots/04-comisiones.png" alt="Comisiones"><br><sub><b>Comisiones.</b> Lo cobrado, lo pendiente y el total por mes y por compañía.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/05-liquidacion-compania.png" alt="Liquidación de la compañía"><br><sub><b>Liquidación.</b> Compara el Excel de la compañía con lo calculado.</sub></td>
    <td><img src="docs/screenshots/06-ficha-de-poliza.png" alt="Ficha de una póliza"><br><sub><b>Ficha.</b> Datos del cliente, cobertura, cobro y seguimiento en un solo lugar.</sub></td>
  </tr>
  <tr>
    <td colspan="2"><img src="docs/screenshots/07-nueva-poliza-hogar.png" alt="Nueva póliza de hogar"><br><sub><b>Nueva póliza.</b> Si es de hogar, el formulario pide el bien asegurado en lugar de la patente.</sub></td>
  </tr>
</table>

<a id="instalacion"></a>

## 📦 Instalación

**Requisitos:** Windows 10 u 11 y Microsoft Edge o Google Chrome (Edge ya viene con Windows).

1. Descargá `Siner.exe` desde la [última versión publicada](https://github.com/Toomasmg/gestor-seguros/releases/latest).
2. Guardalo en una carpeta propia. Ahí se crea `seguros.db` la primera vez.
3. Abrilo. Se abre maximizado, en su propia ventana.

**Actualizaciones.** Cuando sale una versión nueva, el programa avisa y deja elegir entre **Actualizar ahora**, **Más tarde** o **A mano**. Antes de cada cambio de estructura guarda una copia de la base en la subcarpeta `Respaldos antes de actualizar`.

<a id="desarrollo"></a>

## 🛠️ Desarrollo

**Requisitos:** Windows, Python 3 (probado con 3.14) y Microsoft Edge o Chrome.

```powershell
git clone https://github.com/Toomasmg/gestor-seguros.git
cd gestor-seguros
pip install openpyxl pypdf reportlab
python gestor_seguros.py
```

El programa levanta el servidor local en `http://127.0.0.1:47931` (o el siguiente puerto libre) y abre la ventana.

<details>
<summary><b>Compilar el <code>.exe</code></b></summary>

```powershell
pip install pyinstaller
python -m PyInstaller --noconfirm --onefile --windowed --name Siner --icon web_icon.ico `
    --add-data "web;web" --exclude-module tkinter --exclude-module tkcalendar --exclude-module babel gestor_seguros.py
```

El resultado queda en `dist\Siner.exe`.

</details>

<details>
<summary><b>Publicar una versión</b></summary>

`tools\publicar.ps1` compila el `.exe`, calcula su SHA-256 y crea el *Release* en GitHub. Requiere la CLI `gh` autenticada y el repositorio limpio, con todo subido.

```powershell
# 1. Subir APP_VERSION en gestor_seguros.py (y agregar una migración si cambia la base)
# 2. Commit y push
powershell -ExecutionPolicy Bypass -File tools\publicar.ps1 -Version 1.8.4 -Notas "qué cambió"
```

El script sube `Siner.exe` y también una copia `GestorSeguros.exe`, porque las versiones anteriores buscan ese nombre para actualizarse.

</details>

<a id="variables"></a>

### ⚙️ Variables de entorno

| Variable | Obligatoria | Para qué |
|---|---|---|
| `SEGUROS_DB` | No | Ruta de una base alternativa, para pruebas con datos ficticios. Si no se define, se usa `seguros.db` junto al programa. |
| `LOCALAPPDATA` | No (la define Windows) | Carpeta del perfil del navegador (`GestorSeguros\perfil`) y del registro de eventos (`GestorSeguros\registro.log`). |

No hay claves ni secretos en el código, y no hacen falta para usarlo.

<details>
<summary><b>Estructura del proyecto</b></summary>

```
gestor_seguros.py          Backend: base SQLite, migraciones, servidor HTTP local, actualizaciones y ventana
web/
  index.html               Pantallas y diálogos
  app.js                   Lógica de la interfaz (JavaScript sin frameworks)
  app.css                  Estilos
  fonts/                   Tipografías (IBM Plex, Inter, Sora) con sus licencias OFL
tools/
  publicar.ps1             Compila y publica un Release
construir_semilla.py       Arma la base inicial a partir de la planilla histórica
web_icon.ico               Ícono del programa
docs/screenshots/          Capturas y GIF de este README (datos ficticios)
```

La base se versiona con `PRAGMA user_version`. Las migraciones están en la lista `MIGRACIONES` de `gestor_seguros.py`.

</details>

<a id="datos"></a>

## 🔐 Datos y privacidad

- Los datos de clientes **no se suben al repositorio**. `.gitignore` excluye `seed/`, `*.db`, planillas (`*.xlsx`, `*.xlsm`) y PDFs.
- Para probar, usá una base ficticia con `SEGUROS_DB`, nunca la real.
- `registro.log` anota eventos del programa (arranque, cierre, actualizaciones, errores). No guarda datos de clientes.

<a id="contribuir"></a>

## 🤝 Contribuir

1. Creá una rama desde `main`, por ejemplo `feature/nombre-del-cambio`.
2. Probá con una base ficticia (`SEGUROS_DB`) y revisá las pantallas a 1480 px y a 520 px de ancho.
3. Si cambia la estructura de la base, agregá una migración nueva a `MIGRACIONES`. No edites una existente.
4. Abrí un *pull request* a `main` con qué cambia y cómo se probó.

## 📄 Licencia

Sin licencia definida todavía. Uso privado.
