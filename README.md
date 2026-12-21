<p align="center">
  <img src="assets/banner.svg" alt="Vespertilio" width="100%">
</p>

# Vespertilio

Panel compacto y siempre visible para llamadas de Discord. Muestra quién está en el canal de voz, quién entra y sale, quién habla, y una vista rápida de la cámara propia, sin tener que cambiar de ventana.

---

## Índice

1. [Estado actual](#estado-actual)
2. [Stack actual](#stack-actual)
3. [Arquitectura](#arquitectura)
4. [Cómo trabajamos](#cómo-trabajamos)
5. [Hoja de ruta detallada](#hoja-de-ruta-detallada)
6. [Alternativas evaluadas](#alternativas-evaluadas)
7. [Requisitos y configuración](#requisitos-y-configuración)
8. [Compilar y ejecutar](#compilar-y-ejecutar)
9. [Estructura](#estructura)
10. [Riesgos conocidos](#riesgos-conocidos)

---

## Estado actual

**Fase 6 de 6: ventana flotante.** 🚧 Todas las fases tienen código; de la 3 a la 6 falta probarlas en uso real.

| Hecho | Pendiente |
|---|---|
| Proyecto WPF sobre .NET 10 | Prueba de las fases 3 a 6 en uso real |
| Cliente del named pipe `discord-ipc-0..9` con framing | |
| `RpcClient`: handshake, READY, comandos con nonce, eventos, ping y pong | |
| Flujo OAuth con token cifrado con DPAPI | Atajos configurables (hoy son fijos) |
| Panel de voz: canal, participantes, quién habla, mute y deaf, tiempo conectado | Reconexión automática si Discord se cierra |
| Icono de bandeja y arranque oculto con `--tray` (adelanto de la fase 6) | Icono propio (hoy usa el genérico de Windows) |
| Registro de entradas, salidas y cambios de canal con hora; sonido y aviso en bandeja opcionales | |
| Vista previa de la cámara propia, compartida con Discord | Elegir cámara si hay varias (hoy usa la primera) |
| Opacidad, click-through y atajos globales `Ctrl+Alt+V` / `Ctrl+Alt+H` | |

---

## Stack actual

| Capa | Tecnología | Por qué |
|---|---|---|
| Lenguaje | **C# 12** (`Nullable` y `ImplicitUsings` activos) | Tipado fuerte, async nativo, acceso directo a Win32. |
| Runtime | **.NET 10** (`net10.0-windows`, LTS hasta nov. 2028) | Soporte largo y `System.IO.Pipes` incluido. |
| UI | **WPF** (XAML) | Ventanas `Topmost`, transparencia y estilos de ventana Win32 sin pelear con el framework. |
| Conexión a Discord | **RPC local por IPC** (named pipes) | Es la única vía que da el estado de voz *del propio usuario* (quién habla, mute, deaf) sin meter un bot en el servidor. |
| Serialización | `System.Text.Json` | Incluido en el runtime, sin dependencias. |
| Dependencias NuGet | **Ninguna** | Se añadirán solo cuando una fase lo pida (ver abajo). |

Dependencias previstas por fase:

| Fase | Paquete / API | Uso |
|---|---|---|
| 2 | `ProtectedData` (incluido en el framework de escritorio) | Guardar el token con DPAPI. |
| 2 | `HttpClient` (incluido) | Canje del código OAuth en `https://discord.com/api/oauth2/token`. |
| 3 | Ninguna | Se usa una base propia de `INotifyPropertyChanged` (`State/Observable.cs`); `CommunityToolkit.Mvvm` queda como opción si crece. |
| 5 | `Windows.Media.Capture` (WinRT, ya activo) | Cámara. El TFM es `net10.0-windows10.0.19041.0` (Windows 10 2004 o superior). |
| 6 | P/Invoke a `user32.dll` (`LibraryImport`, ya activo) | `RegisterHotKey`, opacidad con `WS_EX_LAYERED` y click-through con `WS_EX_TRANSPARENT` + `WS_EX_NOACTIVATE`. Requiere `AllowUnsafeBlocks`. |
| 6 | Windows Forms (`NotifyIcon`, ya activo) | Icono de bandeja. Sus `using` globales están quitados para no chocar con WPF. |

---

## Arquitectura

```
┌───────────────────────── Vespertilio (WPF) ─────────────────────────┐
│                                                                      │
│  Views (XAML)  ◄──binding──  ViewModels  ◄──eventos──  VoiceState    │
│                                                          ▲           │
│                                                          │           │
│                         RpcClient (comandos, SUBSCRIBE, nonce)       │
│                                                          ▲           │
│                         DiscordIpc (pipe + framing)  ◄───┘           │
└──────────────────────────────────┬───────────────────────────────────┘
                                   │ \\.\pipe\discord-ipc-N
                         Cliente de escritorio de Discord
```

Capas, de abajo arriba:

1. **`Rpc/DiscordIpc`** (hecho): bytes por el pipe. No sabe nada de comandos.
2. **`Rpc/RpcClient`** (hecho): handshake, envía comandos con `nonce`, empareja respuestas, expone eventos (`VOICE_STATE_CREATE`, `SPEAKING_START`, ...).
3. **`Auth/`** (hecho): flujo AUTHORIZE → canje de token → AUTHENTICATE, y almacenamiento con DPAPI.
4. **`State/VoiceState` + `VoiceTracker`** (hecho): modelo del canal actual y sus usuarios; única fuente de verdad.
5. **`Views/`** (fases 3–6): solo presentan `VoiceState` (por ahora el binding va directo a `VoiceState`, sin ViewModel aparte); nunca hablan con el pipe.

Regla: cada capa depende solo de la de abajo. La UI no toca `DiscordIpc` directamente (la ventana actual lo hace solo porque es la prueba de la fase 1).

---

## Cómo trabajamos

- **Por fases.** Cada fase de la hoja de ruta es una unidad entregable que compila y se puede probar a mano. No se empieza la siguiente hasta cerrar la actual.
- **Una rama por fase** (cuando se inicialice git): `fase/2-auth`, `fase/3-voz`, ... con merge a `main` al cerrar. `main` siempre compila.
- **Commits pequeños** en español, en imperativo: `Añade handshake RPC`, `Corrige reconexión del pipe`.
- **Secretos fuera del repo.** Client ID y Secret van en `appsettings.local.json` (ya está en `.gitignore`). El token de usuario nunca se escribe en texto plano.
- **Definición de "hecho" por fase:** compila sin warnings, se probó contra Discord real, el README refleja el estado.
- **Sin dependencias gratuitas:** cada paquete NuGet nuevo se justifica en la tabla del stack.

---

## Hoja de ruta detallada

| # | Fase | Entregable | Criterio de cierre |
|---|---|---|---|
| 1 | Base + IPC | `DiscordIpc` y ventana de prueba | ✅ Conecta al pipe con Discord abierto. |
| 2 | Autenticación | `RpcClient`, flujo OAuth, token en DPAPI | ✅ Segunda ejecución autentica sin pedir permiso. |
| 3 | Estado de voz | Lista de usuarios, quién habla, mute/deaf, tiempo conectado | 🚧 Al entrar a un canal se ve la lista y los indicadores en vivo. |
| 4 | Entradas y salidas | Registro con hora y aviso opcional (sonido o toast) | 🚧 Cada join/leave queda en el registro. |
| 5 | Cámara | Vista previa de la webcam propia | 🚧 Se ve la cámara en el panel sin bloquear la UI. |
| 6 | Ventana flotante | Siempre encima, bandeja, opacidad, click-through, hotkey global | 🚧 La hotkey alterna click-through y la ventana no roba foco. |

---

## Alternativas evaluadas

### Framework de UI

| Opción | A favor | En contra | Veredicto |
|---|---|---|---|
| **WPF** (actual) | Maduro, `Topmost`/transparencia triviales, cero dependencias | Solo Windows, look antiguo sin estilos propios | ✅ Se queda: el producto es solo Windows. |
| WinUI 3 | Look moderno (Mica, Fluent) | Transparencia y click-through más difíciles, empaquetado más pesado | Posible si se quiere un aspecto más nativo de Win11. |
| Avalonia | Multiplataforma, XAML parecido | El IPC de Discord cambia en macOS/Linux (sockets Unix), más trabajo | Solo si algún día se quiere multiplataforma. |
| Tauri / Electron | UI web, fácil de estilar | Runtime pesado (Electron), cámara y Win32 vía puentes | No compensa para un panel pequeño. |

### Acceso a Discord

| Opción | A favor | En contra | Veredicto |
|---|---|---|---|
| **RPC local por IPC** (actual) | Ve el estado de voz del propio usuario, incluido quién habla | RPC de voz limitado al dueño y testers de la app; API poco documentada y en beta desde hace años | ✅ Única opción que cumple "quién habla" sin bot. |
| Bot por Gateway | API estable y documentada (`VOICE_STATE_UPDATE`) | Hay que invitar el bot a cada servidor; no recibe "quién habla" sin unirse a la llamada | Plan B si el RPC deja de funcionar, perdiendo el indicador de voz. |
| Discord Social SDK / Game SDK | SDK oficial | Game SDK está obsoleto; el Social SDK está pensado para juegos y no expone llamadas ajenas | Descartado. |
| Leer la UI o la memoria de Discord | Sin permisos de API | Frágil y contra los términos de servicio | Descartado. |

### Cámara

| Opción | A favor | En contra |
|---|---|---|
| **`Windows.Media.Capture`** (prevista) | API oficial de Windows, sin dependencias | Requiere TFM con versión de Windows 10. |
| OpenCvSharp | Simple de usar, permite procesar frames | Binario nativo grande (~50 MB). |
| DirectShow (AForge, etc.) | Funciona en sistemas viejos | Librerías abandonadas. |

### Almacenamiento del token

| Opción | A favor | En contra |
|---|---|---|
| **DPAPI** (prevista) | Cifrado ligado al usuario de Windows, una línea de código | El archivo cifrado vive en disco (`%AppData%`). |
| Windows Credential Manager | Integrado y visible para el usuario | Requiere P/Invoke o paquete extra. |

---

## Requisitos y configuración

- Windows 10 (versión 2004 o superior) u 11.
- Para la cámara: *Configuración → Privacidad y seguridad → Cámara → Permitir que las aplicaciones de escritorio accedan a la cámara* activado.
- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0).
- Cliente de escritorio de Discord abierto (no el navegador).
- Una aplicación en el [Discord Developer Portal](https://discord.com/developers/applications):
  1. Crear la aplicación y copiar **Client ID** y **Client Secret**.
  2. En *OAuth2 → Redirects* añadir `http://localhost`.
  3. Si otra persona va a usarla, agregarla como **tester** de la app: el RPC de voz solo funciona para el dueño y los testers.

Crear `src/Vespertilio/appsettings.local.json` (no se sube al repo). Al compilar se copia junto al `.exe`; sin él la app arranca pero muestra `Falta appsettings.local.json`:

```json
{
  "Discord": {
    "ClientId": "TU_CLIENT_ID",
    "ClientSecret": "TU_CLIENT_SECRET"
  }
}
```

---

## Compilar y ejecutar

```
cd src/Vespertilio
dotnet run
```

Para arrancar directamente en la bandeja, sin mostrar la ventana:

```
dotnet run -- --tray
```

Cerrar la ventana la oculta en la bandeja; doble clic en el icono la muestra y el menú del icono tiene **Salir**.

Con Discord abierto:

1. La primera vez, Discord muestra un diálogo pidiendo permiso. Al aceptarlo, la ventana muestra `Autenticado como <tu nombre>` y los scopes concedidos.
2. Las siguientes veces autentica sin preguntar, usando el token guardado o renovándolo.
3. Para forzar de nuevo el permiso, borra `%AppData%\Vespertilio\token.bin`.
4. Al entrar a un canal de voz aparece el panel: nombre del canal y tiempo conectado arriba, y cada participante con su avatar (anillo verde al hablar), etiquetas `MUTE` y `DEAF`, y cuánto lleva en el canal. Al cambiar de canal o salir, el panel se actualiza solo.
5. Debajo de la lista, **Registro** muestra quién entra y sale (punto verde o rojo) y tus cambios de canal, con la hora. Al entrar o salir alguien suena un tono corto, y si la ventana está oculta llega una notificación de Windows. Ambas cosas se activan o desactivan desde el menú del icono de bandeja y se recuerdan entre sesiones.
6. **Mostrar mi cámara** (menú de la bandeja, apagado por defecto) muestra tu webcam espejada arriba de la lista. Se abre en modo compartido, así que Discord puede seguir usándola en una videollamada. Mientras está activa, la luz de la webcam queda encendida.
7. **Ventana flotante:**

   | Acción | Cómo |
   |---|---|
   | Mostrar u ocultar | `Ctrl+Alt+H`, doble clic en el icono o menú de la bandeja |
   | Click-through (los clics atraviesan la ventana y no roba el foco) | `Ctrl+Alt+V` o menú de la bandeja; abajo aparece la etiqueta `CLICK-THROUGH` |
   | Opacidad (100 % a 40 %) | Menú de la bandeja → **Opacidad**; se recuerda entre sesiones |

   El click-through no se guarda: al reiniciar la app la ventana vuelve a ser clicable. Si otra aplicación ya usa uno de los atajos, llega una notificación avisándolo.

---

## Estructura

```
src/Vespertilio/
  Vespertilio.csproj    proyecto WPF, .NET 10
  App.xaml(.cs)         arranque de la aplicación
  MainWindow.xaml(.cs)  ventana de prueba (conecta y autentica)
  Rpc/DiscordIpc.cs     cliente del named pipe de Discord
  Rpc/RpcClient.cs      handshake, comandos con nonce y eventos
  Auth/DiscordAuth.cs   flujo OAuth y AUTHENTICATE
  Auth/TokenStore.cs    token cifrado con DPAPI
  Config/AppConfig.cs   lectura de appsettings.local.json
  State/VoiceState.cs   canal actual y participantes (fuente de verdad de la UI)
  State/VoiceUser.cs    un participante: nombre, avatar, habla, mute, deaf
  State/VoiceTracker.cs eventos RPC → VoiceState; cambia suscripciones al moverse de canal
  State/Observable.cs   base de INotifyPropertyChanged
  State/JoinLog.cs      registro de entradas, salidas y cambios de canal (últimos 100)
  Config/UserSettings.cs preferencias en %AppData%\Vespertilio\settings.json
  Interop/TrayIcon.cs   icono de bandeja, menú de opciones y notificaciones
  Interop/Chime.cs      sonidos de entrada y salida generados en memoria
  Interop/CameraPreview.cs vista previa de la webcam (Windows.Media.Capture)
  Interop/WindowStyles.cs opacidad y click-through (estilos Win32)
  Interop/GlobalHotkeys.cs atajos globales (RegisterHotKey)
assets/banner.svg       banner del README
```

Si la ventana crece, la siguiente carpeta sería `Views/` para separar controles del `MainWindow`.

---

## Riesgos conocidos

- **RPC de voz restringido:** Discord puede cambiar o cerrar el scope `rpc.voice.read` sin aviso. El plan B es el bot por Gateway (sin indicador de quién habla).
- **Varias instancias de Discord** (Stable, PTB, Canary) usan pipes distintos; hoy se toma el primero que responda.
- **Tiempo de los demás aproximado:** Discord no informa desde cuándo está cada uno en el canal; para quienes ya estaban al entrar se cuenta desde tu llegada.
- **Cámara compartida:** en modo compartido no se puede elegir resolución; se usa la que tenga la cámara en ese momento. Algunas cámaras viejas no admiten modo compartido y la vista previa fallará si Discord ya la está usando.
- **Sin reconexión:** si Discord se cierra, la app lo detecta y lo muestra, pero no vuelve a conectarse sola.
- **Client Secret en el cliente:** el canje OAuth se hace desde la app, así que el secret viaja con ella. Sirve para uso personal; para distribuirla a otros haría falta un pequeño backend que haga el canje.
