# Changelog

Todos los cambios notables de este proyecto se documentan en este archivo.
Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/);
versiones según [SemVer](https://semver.org/lang/es/).

## [2027-A.0] - 2026-12-02

### Agregado

- **cli**: atajos de teclado globales, bandeja y registro rotativo (Ola 24) (`a6b1537`)
- **conexion**: reconexión con espera exponencial en la extensión y en el cliente (QoL #608) (`d64df89`)

### Cambiado

- **cli**: tomar el contrato de línea de comandos y los textos en español de yutani (N-ECO-14) (`cc39b16`)

### Corregido

- **daemon**: no publicar el PIN en el nombre mDNS (`2f2b6bd`)
- **mensajes**: unificar términos con el apunte en los textos docentes (Ola 43) (`4109308`)
- **extension**: CSP explícito sin upgrade-insecure-requests, como slide-tools (1.3.1) (`7c9de43`)
- **seguridad**: aceptar el origen de meet.google.com, desde donde conecta la extensión (`8bdf6bb`)
- **seguridad**: el PIN no se entrega sin emparejar, nada de páginas web y CLI local sin PIN (N-MEET-03…06) (`32e4105`)

### Documentación

- **changelog**: nombre mDNS sin PIN y SPEC_CLIENT.md (`988d27e`)
- especificación del cliente Android (SPEC_CLIENT.md) (`18d3631`)
- **readme**: actualizar información de contacto (`42f0c8d`)
- seguridad del emparejamiento, atajos, bandeja y registro (Ola 24) (`89db9d6`)
- **readme**: limitaciones, códigos de salida y salida JSON (N-ECO-09) (`02d8237`)
- **manual**: instalar desde git y no desde la ruta local del docente (N-ECO-21) (`26a8890`)
- **readme**: referencia generada de requisitos por sistema y comandos (N-ECO-09) (`b5763f5`)

### Mantenimiento

- **workflows**: actualizar actions a versiones con Node.js 24 (`b3fca46`)
- **deps**: actualizar pin de yutani a 6e42d7ab (`802a6d0`)
- instalar cast-tools-common desde INGCOM-UNRN (`c431cd9`)
- apuntar las URLs del proyecto a INGCOM-UNRN/meet-tools (`6fccd8f`)
- **deps**: tomar cast-tools-common y yutani del organismo INGCOM-UNRN (`560091c`)
- **deps**: subir cast-tools-common a ae23dd3 (seguridad, atajos, bandeja y registro de la Ola 24) (`338209a`)
- **cli**: quitar el import de logging que quedó sin uso (`951cf55`)
- **mypy**: tipos del paquete sin errores y exigidos en el CI (`a9c638d`)
- **ruff**: reglas B (bugbear, sin B008) corregidas y exigidas en el CI (`ab797ad`)
- **deps**: sube yutani a cf49348 (problemas de YAML en español) y alinea fijaciones (`f601a19`)
- **deps**: subir yutani a 31f79c9 (taxonomía común de hallazgos) (`ba4075e`)
- **pyproject**: apuntar las URLs al repositorio real (N-ECO-11) (`16c84ec`)
- **deps**: subir yutani a 4b99a42 (N-ECO-14) (`47c83a4`)

## [Sin publicar]

### Seguridad

- El daemon se anunciaba por mDNS como `MeetBridge-<PIN>`: cualquiera en la red podía leer el PIN con un explorador de mDNS y emparejarse. Ahora se anuncia como `MeetBridge-<nombre de la PC>`.

### Agregado

- `SPEC_CLIENT.md`: especificación del cliente Android, escrita contra el comportamiento real del daemon 1.3.1.

## [1.3.1] - 2026-10-28

### Corregido

- El manifest declara su `content_security_policy` sin `upgrade-insecure-requests`. Sin él, Firefox aplica a las extensiones Manifest V3 un CSP por omisión que convierte `ws://127.0.0.1` en `wss://` en las páginas de la extensión (pasaba en slide-tools, verificado con Firefox 158). La conexión de meet-tools sale del content script en meet.google.com y no se pudo probar sin una cuenta de Google.

## [1.3.0] - 2026-10-28

### Seguridad

- El daemon mandaba el PIN en el primer mensaje a cualquiera que se conectara, que con eso podía emparejarse: ahora el PIN y el QR sólo van a conexiones emparejadas o locales.
- Cualquier página web abierta en el navegador podía conectarse al daemon en 127.0.0.1: ahora responde 403 a los WebSocket con `Origin` de una página.
- La extensión podía probar PIN sin límite: comparte el límite de cinco intentos por minuto.
- PIN comparado en tiempo constante.

### Agregado

- Token de reconexión en `PAIRING_SUCCESS` (8 h, en memoria) que reemplaza al PIN en `PAIR_REQUEST`.
- `meet-tools atajos`: atajos de teclado globales (GNOME) para micrófono, cámara, mano, admitir y silenciar a todos; `--notificar` en esos comandos avisa los errores con una notificación.
- `meet-tools bandeja`: indicador de estado en la bandeja del sistema o notificaciones.
- Registro rotativo en `~/.local/state/p1/cast.log`.
- `MeetClient(pin=…)` y la variable `MEET_TOOLS_PIN` para un daemon de otro equipo.

### Corregido

- `meet-tools mic` (y los demás comandos) salían con `ERR_PAIRING_REQUIRED` con la configuración por omisión: el cliente nunca se emparejaba. Una conexión local ya no necesita PIN.
- `MeetClient.send_command` tomaba como respuesta el primer mensaje que llegara (podía ser un `STATE_SYNC`); ahora espera el ACK o el error.

## [1.2.0] - 2026-09-28

Primera versión con registro de cambios; lo anterior está en el historial de git.

### Agregado

- **cli**: cumplir el contrato de línea de comandos de LINEAMIENTOS §3.2 (N-ECO-04) (`81d7e5d`)

### Cambiado

- **daemon**: quitar el import de random, que quedó sin uso (N-MEET-02) (`42919fd`)

### Corregido

- **seguridad**: PIN de emparejamiento de 6 dígitos con secrets (N-MEET-02) (`0606c8f`)

### Documentación

- agregar el texto de la licencia GPL-3.0-or-later que declara pyproject (N-ECO-06) (`059cd94`)
- incorporar manual de uso integral y referencia tecnica (meet-tools) (`c646f2a`)

### Mantenimiento

- **calidad**: verificar errores de Python y dependencias vulnerables (N-ECO-08, N-ECO-13) (`69f8b1b`)
- **deps**: declarar cast-tools-common como dependencia en lugar de cargarla por sys.path (N-MEET-01) (`64b25ff`)
