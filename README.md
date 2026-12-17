# Siner · Gestor de Seguros

Programa de escritorio para Windows que lleva el libro de pólizas de una productora de seguros: clientes, vencimientos,
renovaciones, cobros y comisiones. Funciona **sin internet** y todos los datos quedan en un archivo local.

![Siner en uso: listado, vencimientos, WhatsApp en tanda, comisiones y ficha, con datos ficticios](docs/screenshots/demo-uso.gif)

*Demo con datos ficticios: listado, vencimientos, WhatsApp en tanda, comisiones, pagos pendientes y ficha de una póliza.*

![Listado de pólizas](docs/screenshots/01-polizas.png)

## Funciones

| | |
|---|---|
| **Pólizas** | Búsqueda por nombre, patente, N° de póliza, teléfono o marca. Carga manual o desde el PDF de la compañía. Automotor, hogar, vida, comercio y otros. |
| **Vencimientos** | Alerta 12 días antes del fin de vigencia. Calendario, filtros y un botón para elegir qué ver. |
| **WhatsApp en tanda** | Arma la lista de clientes a avisar y abre los chats de a uno, con el mensaje ya escrito. Vos revisás y enviás. |
| **Seguimiento** | Cada cliente queda como *sin avisar*, *avisado*, *respondió* o *no renueva*, con el porcentaje de renovación de los últimos 90 días. |
| **Comisiones** | Cuánto ya cobraste, cuánto falta que paguen y el total si pagan todos, por mes y por compañía. Exporta a Excel o PDF. |
| **Liquidación** | Compara el Excel que te manda la compañía con lo que calculó el programa. No modifica ningún dato. |

![Vencimientos](docs/screenshots/02-vencimientos.png)

![WhatsApp en tanda](docs/screenshots/03-whatsapp-en-tanda.png)

![Comisiones](docs/screenshots/04-comisiones.png)

![Liquidación de la compañía](docs/screenshots/05-liquidacion-compania.png)

![Ficha de una póliza](docs/screenshots/06-ficha-de-poliza.png)

![Nueva póliza de hogar](docs/screenshots/07-nueva-poliza-hogar.png)

## Instalación (uso diario)

Requisitos: Windows 10 u 11 y Microsoft Edge o Google Chrome (Edge ya viene con Windows).

1. Descargá `Siner.exe` desde la [última versión publicada](https://github.com/Toomasmg/gestor-seguros/releases/latest).
2. Guardalo en una carpeta propia (por ejemplo `Documentos\Siner`). **Ahí se crea la base de datos `seguros.db`.**
3. Abrilo. Se abre en su propia ventana, maximizada.

Cuando hay una versión nueva, el programa avisa y deja elegir **Actualizar ahora**, **Más tarde** o **A mano**.
Los datos no se tocan: antes de cada cambio de estructura se guarda una copia en la subcarpeta `Respaldos antes de actualizar`.

## Desarrollo

Requisitos: Windows, Python 3 (probado con 3.14) y Microsoft Edge o Chrome.

```powershell
git clone https://github.com/Toomasmg/gestor-seguros.git
cd gestor-seguros
pip install openpyxl pypdf reportlab
python gestor_seguros.py
```

El programa levanta el servidor local en `http://127.0.0.1:47931` (o el siguiente puerto libre) y abre la ventana.

### Compilar el `.exe`

```powershell
pip install pyinstaller
python -m PyInstaller --noconfirm --onefile --windowed --name Siner --icon web_icon.ico `
    --add-data "web;web" --exclude-module tkinter --exclude-module tkcalendar --exclude-module babel gestor_seguros.py
```

El resultado queda en `dist\Siner.exe`.

### Publicar una versión

`tools\publicar.ps1` compila el `.exe`, calcula su SHA-256 y crea el *Release* en GitHub. Requiere la CLI `gh` autenticada
y el repositorio limpio, con todo subido.

```powershell
# 1. Subir APP_VERSION en gestor_seguros.py (y agregar una migración si cambia la base)
# 2. Commit y push
powershell -ExecutionPolicy Bypass -File tools\publicar.ps1 -Version 1.8.4 -Notas "qué cambió"
```

El script sube `Siner.exe` y también una copia `GestorSeguros.exe`, porque las versiones anteriores buscan ese nombre para actualizarse.

## Variables de entorno

| Variable | Obligatoria | Para qué |
|---|---|---|
| `SEGUROS_DB` | No | Ruta de una base alternativa. Sirve para pruebas con datos ficticios. Si no se define, se usa `seguros.db` junto al programa. |
| `LOCALAPPDATA` | No (la define Windows) | Carpeta donde se guardan el perfil del navegador (`GestorSeguros\perfil`) y el registro de eventos (`GestorSeguros\registro.log`). |

No hay claves ni secretos en el código, y no hacen falta para usarlo.

## Estructura del proyecto

```
gestor_seguros.py          Backend: base SQLite, migraciones, servidor HTTP local, actualizaciones y ventana
web/
  index.html               Estructura de las pantallas y diálogos
  app.js                   Lógica de la interfaz (JavaScript sin frameworks)
  app.css                  Estilos
  fonts/                   Tipografías (IBM Plex, Inter, Sora) con sus licencias OFL
tools/
  publicar.ps1             Compila y publica un Release
construir_semilla.py       Arma la base inicial a partir de la planilla histórica
web_icon.ico               Ícono del programa
docs/screenshots/          Capturas de este README (con datos ficticios)
```

La base se versiona con `PRAGMA user_version`. Las migraciones están en la lista `MIGRACIONES` de `gestor_seguros.py`.

## Datos y privacidad

- Los datos de clientes **no se suben al repositorio**. `.gitignore` excluye `seed/`, `*.db`, planillas (`*.xlsx`, `*.xlsm`) y PDFs.
- Para probar, usá una base con datos ficticios con `SEGUROS_DB`, nunca la real.
- `registro.log` anota eventos del programa (arranque, cierre, actualizaciones, errores). No guarda datos de clientes.

## Contribuir

1. Creá una rama desde `main` (por ejemplo `feature/nombre-del-cambio`).
2. Probá con una base ficticia (`SEGUROS_DB`) y revisá las pantallas a 1480 px y a 520 px de ancho.
3. Si cambia la estructura de la base, agregá una migración nueva a `MIGRACIONES`. No edites una existente.
4. Abrí un *pull request* a `main` con qué cambia y cómo se probó.

## Licencia

Sin licencia definida todavía. Uso privado.
