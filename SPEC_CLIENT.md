# Especificación del Cliente Android para meet-tools

**Versión del documento:** 1.0 (2026-11-20)
**Daemon de referencia:** meet-tools 1.3.1 (protocolo JSON v1.1, URI de emparejamiento v1.3)
**Consumidor previsto:** `cyberdeck` (app Android), primera fase de los clientes externos de [spec.md](spec.md).

Este documento describe lo que una app Android tiene que implementar para controlar una reunión
de Google Meet a través del daemon de meet-tools. Está escrito **contra el comportamiento real del
daemon** (`src/meet_tools/daemon.py`) y de la extensión (`extension/content.js`), no sólo contra
[spec.md](spec.md). Donde los dos difieren, manda el código y se indica en la sección
[Diferencias con spec.md](#11-diferencias-con-specmd-y-limitaciones-conocidas).

Las palabras **DEBE**, **NO DEBE**, **DEBERÍA** y **PUEDE** tienen el sentido de la RFC 2119.

---

## 1. Alcance

### 1.1. Qué hace el cliente

1. Encuentra el daemon en la red local (QR, mDNS o dirección escrita a mano).
2. Se empareja con el PIN y guarda el token de reconexión.
3. Muestra en tiempo real el estado de la reunión: micrófono, cámara, mano, participantes, sala de
   espera, rol de anfitrión y bloqueo.
4. Manda los comandos `TOGGLE_MIC`, `TOGGLE_CAM`, `TOGGLE_HAND`, `ADMIT_ALL`, `MUTE_ALL`,
   `LEAVE_CALL` y `GET_STATE`.
5. Muestra los rechazos (bloqueo por varias reuniones, sin reunión, sin permisos de anfitrión) y
   hace la devolución física que corresponda (vibración, sonido).
6. Se reconecta solo cuando la red se corta o la app vuelve del segundo plano.

### 1.2. Qué no hace

- No habla con la extensión ni con Google Meet directamente: todo pasa por el daemon.
- No elige entre varias reuniones abiertas: si hay más de una, el daemon bloquea el control y el
  cliente sólo lo informa.
- No administra el daemon (iniciarlo, cambiar el PIN). Eso queda en la CLI de la PC.

---

## 2. Arquitectura

```
┌──────────────────────────┐    WebSocket (ws://, sin TLS)     ┌──────────────┐   ws://127.0.0.1   ┌────────────────┐
│ App Android (este doc.)  │ ───────────────────────────────▶ │ Daemon       │ ─────────────────▶ │ Extensión en   │
│  - descubrimiento        │ ◀─────────────────────────────── │ meet-tools   │ ◀───────────────── │ meet.google.com│
│  - emparejamiento        │   JSON v1.1, LAN, puerto 8765    │ (PC docente) │                    │ (content script│
│  - estado y comandos     │                                  └──────────────┘                    └────────────────┘
└──────────────────────────┘
```

El daemon es el único punto de contacto. Atiende a la vez a la extensión (por loopback) y a los
clientes de la LAN, reenvía los comandos a la única pestaña con una reunión activa y retransmite su
estado a los clientes emparejados.

### 2.1. Stack recomendado

| Área | Recomendación | Motivo |
|---|---|---|
| Lenguaje y UI | Kotlin + Jetpack Compose | Lo que propone spec.md §6.3; UI reactiva al estado. |
| WebSocket | OkHttp 4.x (`WebSocket`) | Maduro, responde los ping del servidor solo, **no manda `Origin`**. |
| JSON | kotlinx.serialization con `ignoreUnknownKeys = true` | El daemon puede agregar campos. |
| Descubrimiento | `android.net.nsd.NsdManager` | mDNS nativo, sin dependencias. |
| QR | CameraX + ML Kit Barcode Scanning (o ZXing) | Leer el `bridge://pair?...`. |
| Persistencia | Jetpack DataStore | Último daemon y token. |
| Estado | `ViewModel` + `StateFlow` | Una sola fuente de verdad para la UI. |
| Conexión en segundo plano | Foreground service con notificación (opcional, ver §8.4) | Android corta los sockets de apps en segundo plano. |

`minSdk` sugerido: 26 (Android 8.0). Nada de este documento depende de una versión más nueva,
salvo los permisos de §9.2.

---

## 3. Requisitos del lado de la PC

El cliente DEBE explicar estos requisitos en su pantalla de ayuda o de error, porque son la causa
más común de «no conecta»:

1. **El daemon tiene que escuchar en la LAN.** Por defecto escucha sólo en `127.0.0.1`. Hay que
   iniciarlo con:
   ```bash
   meet-tools daemon -H 0.0.0.0
   ```
2. **El PIN cambia cada vez que se reinicia el daemon** (salvo que se fije con `--pin`). Reiniciar
   el daemon también invalida todos los tokens de reconexión.
3. **El firewall de la PC tiene que dejar pasar el puerto TCP 8765** (y UDP 5353 para mDNS).
4. **El teléfono y la PC tienen que estar en la misma red** y la red no puede aislar a los
   clientes entre sí («AP isolation», común en redes de invitados y de aulas).
5. Para que haya algo que controlar, la extensión tiene que estar instalada, habilitada y
   emparejada en el navegador, con una reunión abierta.

---

## 4. Descubrimiento del daemon

El cliente DEBE ofrecer las tres formas, en este orden de preferencia en la UI.

### 4.1. Código QR (preferida)

El daemon muestra un QR en la terminal (`meet-tools daemon` o `meet-tools qr`). Su contenido es
el URI de emparejamiento:

```
bridge://pair?v=1.3&host=<IP_LAN>&port=<PUERTO>&service=meet&pin=<PIN>&name=<NOMBRE_PC>
```

| Parámetro | Ejemplo | Uso en el cliente |
|---|---|---|
| `v` | `1.3` | Versión del formato del URI. El cliente DEBE aceptar `1.3` y DEBERÍA avisar (no fallar) ante otra versión. |
| `host` | `192.168.1.105` | IP del daemon en la LAN. |
| `port` | `8765` | Puerto TCP. |
| `service` | `meet` | El cliente DEBE rechazar el QR si no es `meet` (slide-tools usa el mismo esquema con `service=slides`). |
| `pin` | `482113` | PIN de emparejamiento (6 dígitos con el generador por defecto, pero `--pin` admite cualquier texto). |
| `name` | `aula-3` | Nombre de la PC, para mostrar. |

Reglas de lectura:

- Los valores NO vienen codificados con `%XX` (el daemon arma el URI concatenando texto). El
  cliente DEBERÍA decodificarlos igual por si en el futuro se codifican, y NO DEBE fallar con un
  `name` que tenga caracteres fuera de ASCII.
- El orden de los parámetros no está garantizado: el cliente DEBE leerlos por nombre.
- Si falta `host`, `port`, `service` o `pin`, el QR es inválido.

### 4.2. mDNS / DNS-SD

El daemon publica (salvo con `--no-mdns`):

| Campo | Valor |
|---|---|
| Tipo de servicio | `_meet-bridge._tcp.` (en `NsdManager`, sin `.local.`) |
| Nombre de instancia | `MeetBridge-<nombre de la PC>` (hasta 1.3.1 era `MeetBridge-<PIN>`, ver §11) |
| Puerto | el del daemon (8765 por defecto) |
| TXT `service` | `meet` |
| TXT `version` | versión del daemon, p. ej. `1.3.1` |
| TXT `requires_pin` | `1` o `0` |

- El cliente DEBE buscar por el **tipo plano** `_meet-bridge._tcp.`. La forma con subtipo
  `_meet-bridge._sub._bridge-remote._tcp.local.` que menciona la spec de cyberdeck **no está
  implementada**.
- El cliente DEBE filtrar por TXT `service=meet`.
- El cliente NO DEBE sacar el PIN del nombre de la instancia: el PIN lo escribe la persona o
  viene en el QR. Los daemons hasta la 1.3.1 todavía ponen el PIN en el nombre; no hay que
  depender de eso.
- En Android, `NsdManager.discoverServices` + `resolveService` (o `registerServiceInfoCallback` en
  API 34+). Mostrar la lista con el nombre de la PC; si el daemon se anuncia con la IP de la LAN,
  esa es la que se usa para conectar.
- El daemon no publica `name` en el TXT: para mostrar algo legible, usar lo que sigue a
  `MeetBridge-` en el nombre de la instancia, o la IP.

### 4.3. Manual

Campos: IP o nombre de host, puerto (por defecto `8765`) y PIN. Validar que el puerto esté entre
1 y 65535.

---

## 5. Transporte

- URL: `ws://<host>:<port>/` — WebSocket **sin TLS**. El daemon no ofrece `wss://`.
- **Android bloquea el tráfico sin cifrar desde la API 28.** El cliente DEBE declarar un
  `network_security_config` que lo permita. Como la IP del daemon no se conoce de antemano, la
  forma práctica es habilitarlo en general y documentar por qué:
  ```xml
  <!-- res/xml/network_security_config.xml -->
  <network-security-config>
      <!-- El daemon de meet-tools sólo habla ws:// en la red local. -->
      <base-config cleartextTrafficPermitted="true" />
  </network-security-config>
  ```
- **El cliente NO DEBE mandar la cabecera `Origin`.** El daemon responde `403 Forbidden` en el
  handshake a cualquier `Origin` que no sea de una extensión o `https://meet.google.com`. OkHttp
  no la manda por defecto; si se usa otra biblioteca (o un WebView), verificarlo.
- Un mensaje por trama de texto, en UTF-8, con un objeto JSON. Nunca tramas binarias.
- El servidor (biblioteca `websockets` de Python) manda ping cada 20 s y cierra si no recibe pong
  en 20 s. OkHttp responde los ping solo. El cliente PUEDE además configurar
  `pingInterval(15, SECONDS)` para detectar antes una red caída.
- Conviene un timeout de conexión de 5 s: en una LAN, más que eso significa que no hay nadie.

---

## 6. Protocolo (JSON v1.1)

### 6.1. Sobre

Todos los mensajes, en ambos sentidos:

```json
{
  "version": "1.1",
  "source": "client",
  "type": "command",
  "action": "TOGGLE_MIC",
  "payload": {}
}
```

| Campo | Valores |
|---|---|
| `version` | `"1.1"`. El cliente DEBE mandarlo; al recibir, DEBERÍA tolerar otra versión. |
| `source` | El cliente DEBE mandar siempre `"client"`. Recibe `"daemon"`. |
| `type` | `command`, `state_update`, `event`, `ack`, `error` |
| `action` | Ver tablas siguientes. |
| `payload` | Objeto; puede venir vacío. |

> **Importante:** el cliente NO DEBE mandar `"source": "extension"`. El daemon trata como pestaña
> del navegador a cualquier socket que mande eso y lo sacaría de la lista de clientes.

El cliente DEBE ignorar los campos y las acciones que no conoce, sin cerrar la conexión.

### 6.2. Mensajes del cliente al daemon

| `type` | `action` | `payload` | Requiere emparejamiento | Respuesta |
|---|---|---|---|---|
| `event` | `PAIR_REQUEST` | `{"pin": "482113"}` o `{"token": "…"}` | No | `PAIRING_SUCCESS` + `STATE_SYNC`, o `error` |
| `command` | `GET_STATE` | `{}` | No | `STATE_SYNC` |
| `command` | `TOGGLE_MIC` | `{}` | Sí | ver §6.5 |
| `command` | `TOGGLE_CAM` | `{}` | Sí | ver §6.5 |
| `command` | `TOGGLE_HAND` | `{}` | Sí | ver §6.5 |
| `command` | `ADMIT_ALL` | `{}` | Sí | ver §6.5 |
| `command` | `MUTE_ALL` | `{}` | Sí | ver §6.5 |
| `command` | `LEAVE_CALL` | `{"endForAll": false}` | Sí | ver §6.5 |

Notas:

- El `type` de `PAIR_REQUEST` no lo mira el daemon; se recomienda `event`.
- `GET_STATE` devuelve el **último estado conocido por el daemon**; no le pregunta a la pestaña.
  Sirve para resincronizar la UI, no para forzar una lectura fresca de Meet.
- `endForAll: true` termina la reunión para todos (sólo con rol de anfitrión). La UI DEBE pedir
  confirmación para `LEAVE_CALL`, y una confirmación más explícita para `endForAll`.

### 6.3. Mensajes del daemon al cliente

| `type` | `action` | `payload` | Cuándo |
|---|---|---|---|
| `state_update` | `STATE_SYNC` | estado (§6.4) | Al conectar, después de emparejar, en cada cambio de la pestaña activa, al terminar un bloqueo y en respuesta a `GET_STATE`. |
| `event` | `PAIRING_SUCCESS` | `{"status": "ok", "token": "…", "expiresIn": 28800}` | Emparejamiento aceptado. |
| `event` | `LOCKED_STATE` | `{"locked": true, "reason": "…"}` | Se abrió una segunda reunión. |
| `event` | `PERMISSION_DENIED` | `{"action": "MUTE_ALL", "detail": "…"}` | La extensión no encontró el botón de moderación (no es anfitrión). |
| `event` | `ADMISSION_REQUESTED` | `{"count": 3}` | Definido en el protocolo, pero **la extensión actual nunca lo emite** (§11). |
| `ack` | `<acción enviada>` | depende (§6.5) | El comando se ejecutó. |
| `error` | `COMMAND_REJECTED` u otra | `{"reason": "…", "code": "…"}` | Rechazo o fallo (§6.6). |

Los mensajes difundidos (`STATE_SYNC` por cambios, `LOCKED_STATE`, `PERMISSION_DENIED`) **sólo
llegan a sockets emparejados**. Un cliente sin emparejar recibe únicamente el `STATE_SYNC` inicial
y las respuestas a lo que pida.

### 6.4. Estado (`STATE_SYNC`)

```json
{
  "inCall": true,
  "micMuted": false,
  "cameraOff": true,
  "handRaised": false,
  "participantCount": 18,
  "waitingRoomCount": 3,
  "isHost": true,
  "locked": false,
  "tabId": "a1b2c3",
  "pin": "482113",
  "pairingUri": "bridge://pair?v=1.3&host=…",
  "qrSvg": "<?xml version='1.0' …</svg>"
}
```

| Campo | Tipo | Significado y uso en la UI |
|---|---|---|
| `inCall` | bool | Hay una reunión activa. Si es `false`, deshabilitar todos los comandos. |
| `micMuted` | bool | Micrófono silenciado. |
| `cameraOff` | bool | Cámara apagada. |
| `handRaised` | bool | Mano levantada. |
| `participantCount` | int | Participantes en la reunión. |
| `waitingRoomCount` | int | Personas esperando en la sala de espera. **Es la única fuente para avisar de pedidos de admisión** (§7.4). |
| `isHost` | bool | Rol de anfitrión. Si es `false`, mostrar `ADMIT_ALL` y `MUTE_ALL` deshabilitados o con un aviso. |
| `locked` | bool | Bloqueo por varias reuniones. Si es `true`, deshabilitar todos los comandos y mostrar el motivo. |
| `tabId` | string \| null | Identificador de la pestaña activa. Sirve para detectar que cambió de pestaña. |
| `pin`, `pairingUri`, `qrSvg` | string \| null | Llegan con valor sólo a sockets emparejados; `null` al resto. El cliente NO los necesita. PUEDE usar `qrSvg` para mostrar el QR y emparejar un segundo teléfono desde el primero. |

Reglas:

- Cada `STATE_SYNC` trae el **estado completo**: el cliente DEBE reemplazar su estado, no
  combinarlo campo por campo.
- Todos los campos tienen valor por defecto (`false`, `0`, `null`). El cliente DEBE tolerar que
  falten.
- Durante un bloqueo el daemon **no retransmite** los cambios de las pestañas: el último estado
  mostrado puede estar desactualizado hasta que el bloqueo termine.

### 6.5. Respuesta a un comando

El daemon le asigna al comando un `requestId` propio, lo manda a la pestaña activa y espera hasta
**2,5 s** (configurable en la PC con `--timeout`). Hay tres resultados posibles:

**a) La extensión lo ejecutó** → `ack` con el nombre de la acción:

```json
{"version":"1.1","source":"daemon","type":"ack","action":"TOGGLE_MIC",
 "payload":{"requestId":"cmd_7","status":"ok","micMuted":true}}
```

| Acción | Campos extra en `payload` |
|---|---|
| `TOGGLE_MIC` | `micMuted` |
| `TOGGLE_CAM` | `cameraOff` |
| `TOGGLE_HAND` | `handRaised` |
| `ADMIT_ALL`, `MUTE_ALL` | — |
| `LEAVE_CALL` | `left: true` |

Después del `ack` llega además un `STATE_SYNC` con el estado nuevo. El cliente DEBERÍA actualizar
la UI con el `STATE_SYNC` y usar el `ack` sólo para cerrar el «cargando».

**b) La extensión falló** → `error` (ver §6.6), p. ej. `ERR_PERMISSION_DENIED` o
`ERR_EXECUTION_FAILED`.

**c) La extensión no contestó a tiempo** → `ack` igual, pero con:

```json
{"type":"ack","action":"TOGGLE_MIC","payload":{"status":"dispatched","note":"timeout_waiting_extension_ack"}}
```

Esto **no** significa que funcionó: el comando se mandó y no se sabe qué pasó. El cliente DEBE
mostrarlo como «sin confirmación» y esperar el próximo `STATE_SYNC`.

**Correlación.** El `requestId` lo inventa el daemon y el cliente no lo conoce de antemano; si el
cliente manda uno propio, el daemon lo pisa. El daemon procesa los mensajes de cada conexión de a
uno y contesta en orden, pero entre medio pueden llegar `STATE_SYNC` y eventos difundidos. Por eso:

- El cliente DEBE tener **un solo comando en vuelo** a la vez por conexión. Los botones quedan
  deshabilitados (o el comando se encola) hasta recibir la respuesta.
- La respuesta al comando en vuelo es el primer mensaje con `type` `ack` o `error` que llegue
  después de mandarlo. Los mensajes difundidos nunca usan esos tipos (son `state_update` o
  `event`), así que no se confunden.
- Si en **4 s** no llegó nada (2,5 s del daemon más margen de red), el cliente DEBE dar el comando
  por perdido, liberar la UI y pedir `GET_STATE`.

### 6.6. Códigos de error

| `code` | Lo genera | Significado | Qué hace el cliente |
|---|---|---|---|
| `ERR_INVALID_PIN` | daemon | PIN o token incorrecto, o **demasiados intentos** (5 fallos en 60 s por IP; `reason` lo dice). | Pedir el PIN otra vez. Si `reason` menciona intentos, esperar 60 s antes de reintentar. |
| `ERR_PAIRING_REQUIRED` | daemon | Comando sin emparejar. | Volver al flujo de emparejamiento. |
| `ERR_MULTIPLE_CALLS_ACTIVE` | daemon | Hay más de una reunión abierta. | Mostrar el bloqueo (§7.3). |
| `ERR_NO_ACTIVE_CALL` | daemon | No hay ninguna pestaña en una reunión. | «No hay una reunión activa en la PC». |
| `ERR_EXTENSION_DISCONNECTED` | daemon | La pestaña se cerró mientras se mandaba el comando. | Mensaje y `GET_STATE`. |
| `ERR_MALFORMED_MESSAGE` | daemon | El JSON no se pudo leer. Es un error del cliente. | Registrar en el log; no mostrar a la persona. |
| `ERR_PERMISSION_DENIED` | extensión | No es anfitrión (`MUTE_ALL`, `ADMIT_ALL`). Llega junto con el evento `PERMISSION_DENIED`. | Snackbar: «Necesitás ser anfitrión para esto». Mostrar uno solo aunque lleguen los dos mensajes. |
| `ERR_EXECUTION_FAILED` | extensión | No encontró el botón en Meet (cambió la interfaz, la reunión no está lista). `reason` trae el detalle. | Snackbar con un texto genérico; `reason` al log. |
| `ERR_TIMEOUT`, `ERR_INVALID_COMMAND` | — | Definidos en el protocolo pero hoy no se emiten. | Tratarlos como error genérico. |

El cliente DEBE tratar cualquier `code` desconocido como error genérico.

---

## 7. Flujos

### 7.1. Conexión y emparejamiento

```
Cliente                                   Daemon
  │── WebSocket open (sin Origin) ───────────▶│
  │◀──────────── STATE_SYNC (pin/qr = null) ──│   siempre, apenas conecta
  │                                           │
  │── PAIR_REQUEST {"token": T} ─────────────▶│   si hay token guardado y vigente
  │      o {"pin": P}                         │
  │                                           │
  │◀── PAIRING_SUCCESS {token, expiresIn} ────│   éxito
  │◀── STATE_SYNC (completo) ─────────────────│
  │        — o —                              │
  │◀── error ERR_INVALID_PIN ─────────────────│   fallo (el daemon espera 1 s antes de contestar)
```

1. Abrir el WebSocket. Ignorar el `STATE_SYNC` inicial para la UI de control (todavía no está
   emparejado), pero PUEDE usarse para confirmar que el daemon responde.
2. Si hay un token guardado para ese `host:port` y no venció según `expiresIn`, mandar
   `PAIR_REQUEST {"token": …}`. Si no, `PAIR_REQUEST {"pin": …}`.
3. En `PAIRING_SUCCESS`: guardar `token` y la hora de vencimiento (`ahora + expiresIn`) y pasar a
   la pantalla de control.
4. En `ERR_INVALID_PIN` usando token: **borrar el token** y pedir el PIN. No reintentar con el
   mismo token: cada fallo cuenta para el límite de 5 por minuto.
5. En `ERR_INVALID_PIN` usando PIN: mostrar «PIN incorrecto» y dejar reintentar.

Si el daemon corre con `--no-pin`, cualquier `PAIR_REQUEST` se acepta. El cliente PUEDE saberlo
de antemano por el TXT `requires_pin=0` y emparejar sin pedir PIN.

### 7.2. Control

- Al presionar un botón: deshabilitarlo, mandar el comando y esperar la respuesta (§6.5).
- La UI muestra siempre lo que dice el **último `STATE_SYNC`**, no lo que el cliente supone que
  pasó. Esto evita desincronizarse si alguien toca Meet directamente en la PC.
- Los botones conmutables (micrófono, cámara, mano) DEBEN mostrar el estado actual, no la acción:
  «Micrófono: silenciado», no «Silenciar».

### 7.3. Bloqueo por varias reuniones

- Empieza con el evento `LOCKED_STATE {"locked": true}` o con un `error`
  `ERR_MULTIPLE_CALLS_ACTIVE`.
- **Termina con un `STATE_SYNC` que trae `locked: false`.** No hay un `LOCKED_STATE` con
  `locked: false`.
- Mientras dura: deshabilitar todos los comandos y mostrar «Control suspendido: hay varias
  reuniones abiertas en la PC. Cerrá las que sobran.» El navegador muestra al mismo tiempo un
  banner en cada pestaña de Meet.

### 7.4. Sala de espera

Como la extensión no emite `ADMISSION_REQUESTED`, el cliente DEBE detectar los pedidos de
admisión comparando `waitingRoomCount` entre dos `STATE_SYNC` seguidos:

- Si sube de 0 a más de 0 (o aumenta), avisar con vibración y una notificación: «3 personas
  esperan para entrar», con una acción «Admitir a todos» si `isHost`.
- Si llega `ADMISSION_REQUESTED` (versiones futuras de la extensión), tratarlo igual, sin avisar
  dos veces por el mismo aumento.

### 7.5. Reconexión

- Cuando el socket se cierra o falla, reintentar con espera exponencial: 1 s, 2 s, 4 s… hasta
  30 s, con un azar de ±50 %. Es la misma política que usa la extensión.
- Al reconectar, volver a emparejar con el token (§7.1). Las conexiones no guardan el
  emparejamiento: **cada socket nuevo tiene que mandar `PAIR_REQUEST`**.
- Reiniciar la espera a 1 s cuando la conexión se abre bien, y también cuando cambia la red
  (`ConnectivityManager.NetworkCallback`).
- Si fallan 3 reconexiones seguidas con mDNS habilitado, volver a buscar el servicio: la PC pudo
  cambiar de IP.
- Mientras reconecta, la UI muestra el último estado atenuado y los comandos deshabilitados.

---

## 8. Interfaz

### 8.1. Pantallas

1. **Conectar:** lista de daemons encontrados por mDNS, botón «Escanear QR» y opción «Ingresar a
   mano». Muestra el último daemon usado arriba.
2. **PIN:** campo numérico (pero que acepte texto, por `--pin`) y el nombre de la PC.
3. **Control:**
   - Cabecera: nombre de la PC, indicador de conexión, participantes.
   - Tres botones grandes conmutables: micrófono, cámara, mano.
   - Moderación (sólo si `isHost`): «Admitir a todos (N)» con `waitingRoomCount`, y «Silenciar a
     todos».
   - «Salir de la reunión», separado del resto y con confirmación.
   - Estados vacíos: sin reunión (`inCall: false`), bloqueado (`locked: true`), reconectando.
4. **Ayuda:** los requisitos de la §3 y el estado de la última conexión (para diagnosticar).

### 8.2. Accesibilidad y uso en clase

- Botones de al menos 72 dp: el teléfono se usa mirando la pantalla de la PC, no la del teléfono.
- El estado no puede depender sólo del color (micrófono silenciado = ícono tachado + texto).
- `contentDescription` en todos los botones, con el estado: «Micrófono silenciado. Tocá para
  activarlo».
- Pantalla siempre encendida mientras se está en la pantalla de control (`FLAG_KEEP_SCREEN_ON`),
  configurable.

### 8.3. Devolución física

Delegada al cliente (spec.md §5.5). Sugerencia:

| Situación | Vibración |
|---|---|
| Comando confirmado | Pulso corto (30 ms) |
| Rechazo o error | Dos pulsos |
| Pedido de admisión | Patrón largo |
| Bloqueo | Tres pulsos |

### 8.4. Segundo plano (opcional)

Para recibir avisos de sala de espera con la pantalla apagada hace falta un foreground service
(`foregroundServiceType="connectedDevice"`) con una notificación permanente que muestre el estado y
tenga acciones rápidas (micrófono, mano). Si no se implementa, el cliente DEBE cerrar el socket en
`onStop` y reconectar en `onStart`.

---

## 9. Seguridad y privacidad

### 9.1. Credenciales

- El **PIN NO DEBE guardarse**: sólo se usa para emparejar y se descarta.
- El **token** se guarda asociado a `host:port`, con su vencimiento. Vence a las 8 h y lo invalida
  cualquier reinicio del daemon. Guardarlo en DataStore cifrado (o EncryptedSharedPreferences) y
  excluirlo del backup (`android:dataExtractionRules`).
- No escribir PIN ni token en el log.
- El tráfico va sin cifrar por la LAN: cualquiera en la misma red puede leerlo. Es una limitación
  conocida del daemon; el cliente no puede resolverla y no DEBE prometer otra cosa.

### 9.2. Permisos de Android

| Permiso | Para qué |
|---|---|
| `INTERNET` | WebSocket. |
| `ACCESS_NETWORK_STATE` | Detectar cambios de red para reconectar. |
| `CHANGE_WIFI_MULTICAST_STATE` | mDNS en algunos equipos (`WifiManager.MulticastLock`). |
| `NEARBY_WIFI_DEVICES` (API 33+, `neverForLocation`) | Descubrimiento en la red local en versiones nuevas. |
| `CAMERA` | Escanear el QR. Pedirlo sólo al tocar «Escanear». |
| `VIBRATE` | Devolución física. |
| `POST_NOTIFICATIONS` (API 33+) | Avisos de sala de espera. |
| `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_CONNECTED_DEVICE` | Sólo si se implementa §8.4. |

---

## 10. Pruebas

### 10.1. Sin navegador

El repositorio permite probar el cliente completo sin Google Meet:

```bash
# En la PC
uv run meet-tools daemon -H 0.0.0.0                 # anota el PIN
uv run meet-tools mock-tab -t tab1 --in-call --host # simula una pestaña con reunión
uv run meet-tools monitor                           # ver el tráfico
```

- Bloqueo: abrir un segundo `mock-tab -t tab2 --in-call` y cerrarlo.
- Sin permisos: `mock-tab --guest` y mandar `MUTE_ALL` (devuelve `ERR_PERMISSION_DENIED`).
- Sin reunión: no abrir ningún `mock-tab` (devuelve `ERR_NO_ACTIVE_CALL`).
- Limitación conocida del simulador: no cambia `handRaised` con `TOGGLE_HAND` (contesta `ack`
  sin el campo).

### 10.2. Casos que el cliente DEBE pasar

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Escanear un QR con `service=slides` | Rechazado con mensaje claro. |
| 2 | PIN incorrecto | «PIN incorrecto»; tras 5 en un minuto, aviso de espera. |
| 3 | Token vencido o daemon reiniciado | Pide el PIN otra vez, sin reintentar el token. |
| 4 | `TOGGLE_MIC` con una pestaña | `ack` + `STATE_SYNC`; la UI cambia. |
| 5 | Dos pestañas en reunión | Controles bloqueados; vuelven solos al cerrar una. |
| 6 | Daemon detenido con la app abierta | Reconexión con espera creciente; reconecta sola al volver. |
| 7 | La PC cambia de IP | Redescubre por mDNS. |
| 8 | Respuesta por timeout (`status: dispatched`) | Se muestra como «sin confirmación». |
| 9 | Mensaje con `action` desconocida | Ignorado, sin cerrar la conexión. |
| 10 | `waitingRoomCount` pasa de 0 a 2 | Un solo aviso. |
| 11 | Cleartext en Android 9+ | Conecta (verifica el `network_security_config`). |

Las pruebas unitarias del cliente DEBERÍAN usar un servidor WebSocket falso (p. ej.
`okhttp3.mockwebserver`) con las tramas literales de este documento.

### 10.3. Contrato del lado del daemon

`tests/test_contrato_cyberdeck.py` fija el puerto, el tipo mDNS y el formato del URI. Si el
cliente pasa a depender de algo más (por ejemplo, del formato de `PAIRING_SUCCESS`), conviene
agregarlo a ese archivo para que un cambio en el daemon no lo rompa en silencio.

---

## 11. Diferencias con spec.md y limitaciones conocidas

Estado al 2026-11-20, daemon 1.3.1. Son cosas del daemon y la extensión que el cliente tiene que
saber; las marcadas con ⚠ conviene corregirlas en el daemon.

1. **Hasta la 1.3.1, el nombre mDNS incluía el PIN** (`MeetBridge-<PIN>`), y cualquiera en la
   red podía leerlo y emparejarse. Corregido después de la 1.3.1: ahora es
   `MeetBridge-<nombre de la PC>`. El cliente no usa el nombre para el PIN (§4.2).
2. **`ADMISSION_REQUESTED` no se emite.** Está en el protocolo y el daemon lo reenviaría, pero la
   extensión no lo manda. Se usa `waitingRoomCount` (§7.4).
3. **El fin del bloqueo no tiene evento propio:** llega como `STATE_SYNC` con `locked: false`
   (§7.3).
4. **Sin correlación de comandos para el cliente:** el daemon pisa el `requestId`. De ahí la regla
   de un comando en vuelo (§6.5). Una mejora compatible sería que el daemon devuelva el
   `requestId` que mandó el cliente, si lo mandó.
5. **`ERR_EXECUTION_FAILED` no está en el `ErrorCode` del protocolo** pero la extensión lo usa.
6. **El timeout del daemon responde `ack`**, no `error` (§6.5 c).
7. **Sin TLS** (§5, §9.1).
8. **El daemon escucha en `127.0.0.1` por defecto;** para la LAN hace falta `-H 0.0.0.0` (§3).
9. La forma mDNS con subtipo de la spec de cyberdeck no existe (§4.2).
10. El `STATE_SYNC` inicial a un cliente sin emparejar trae el estado de la reunión (micrófono,
    participantes, etc.) aunque no tenga `pin` ni QR. El cliente no debe asumir que esos datos
    son privados.
