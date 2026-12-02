# Recomendaciones: aplicaciones de escritorio eficientes en recursos

> Instrucciones para Claude. Aplícalas **solo cuando sean pertinentes**: al diseñar, elegir
> tecnología, revisar código o arquitectura de aplicaciones de escritorio, apps con interfaz
> web embebida (Electron, CEF, Tauri, WebView2, Qt WebEngine, NW.js), launchers, agentes en
> segundo plano o herramientas que se queden residentes. No las menciones en tareas que no
> tengan relación (scripts, backend puro, análisis de datos, etc.).

## Principio rector

**Diseña como si tu app fuera una de muchas.** El usuario no ejecuta una sola aplicación:
tiene decenas. Que el hardware sea potente no justifica el consumo; el costo de cada app se
multiplica por todas las que conviven en la máquina y compite por la misma RAM, CPU, GPU,
disco y batería.

Referencia real (PC con 31 GB de RAM): 58 programas con motor Chromium, 44 copias propias del
motor (~27 GB en disco) y ~11 GB de RAM usados solo por ellos con varios launchers abiertos.
Muchas copias eran versiones de Chromium de hace años, sin parches de seguridad.

## Cómo aplicar estas recomendaciones

1. Si el usuario ya eligió una tecnología, **no la cuestiones por reputación**: aplica las
   buenas prácticas de esa tecnología (sección 4) y menciona alternativas solo si hay un
   motivo medible o el usuario lo pide.
2. Recomienda con datos: tamaño del instalador, RAM en reposo, CPU en reposo, número de
   procesos. Si no hay mediciones, propón cómo obtenerlas antes de concluir.
3. Expón el *trade-off* con honestidad (costo de desarrollo, habilidades del equipo,
   compatibilidad), no solo la opción "más eficiente".

## 1. Separar el servicio de fondo de la interfaz (máxima prioridad)

El mayor desperdicio viene de apps que quedan residentes en la bandeja con el motor web vivo.

- Lo que debe correr siempre (actualizaciones, notificaciones, sincronización)
  va en un **proceso nativo pequeño o un servicio de Windows** (Rust, Go, C#, C++),
  objetivo: **< 20 MB de RAM y ~0 % de CPU en reposo**.
- La interfaz web se lanza **bajo demanda** y se **cierra de verdad** al cerrar la ventana
  (no ocultarla). Comunicación entre ambos por IPC (named pipes, sockets locales, gRPC).
- El icono de bandeja debe pertenecer al proceso pequeño, no al proceso de la interfaz.
- Servicios: inicio **Manual** o **Automático (retrasado)** salvo necesidad real; nunca
  dejar servicios en ejecución que no hacen nada.
- No registrar la app para iniciar con Windows por defecto; si se hace, que sea opcional,
  visible y fácil de desactivar.

## 2. Elegir la tecnología de interfaz

| Situación | Recomendación |
|---|---|
| Interfaz sobre un servicio web | **PWA**: corre en el navegador del usuario y comparte sus procesos |
| App de escritorio con equipo web | **Tauri / Wails / Photino**: usan el webview del sistema (WebView2, WKWebView, WebKitGTK) |
| Requiere Node.js en el cliente o un Chromium exacto (DevTools, extensiones, APIs muy nuevas) | **Electron**, con la disciplina de la sección 4 |
| Uso continuo, rendimiento, batería, bajo consumo | **Nativo** (WinUI/.NET, SwiftUI) o multiplataforma sin navegador (**Flutter, Avalonia, Compose Multiplatform, Qt Widgets**) |
| Cualquier app con trabajo en segundo plano | Aplicar la sección 1, sea cual sea la tecnología |

Notas sobre el webview del sistema:

- Reduce el instalador de ~100 MB a pocos MB, comparte binarios entre apps y recibe
  parches de seguridad del sistema operativo.
- La RAM baja menos que el disco: cada app sigue teniendo sus propios procesos.
- Hay que probar contra varias versiones del motor, porque no controlas cuál tiene el usuario.
- Evitar **WebView2 "versión fija" (Fixed Version)** salvo necesidad: reintroduce la copia
  propia del motor y la responsabilidad de parchearla.

## 3. Presupuesto de recursos (definirlo desde el inicio)

Fijar objetivos explícitos y verificarlos en CI o en pruebas de release. Valores de
referencia, a ajustar por proyecto:

| Métrica | Objetivo orientativo |
|---|---|
| RAM en reposo (ventana abierta, sin actividad) | < 150–250 MB (web) / < 80 MB (nativo) |
| RAM del proceso residente de fondo | < 20 MB |
| CPU en reposo | ~0 % (sin timers ni *polling* innecesarios) |
| Procesos en reposo | Mínimos; justificar cada uno |
| Tamaño del instalador | Medir y vigilar la tendencia por release |
| Tiempo de arranque en frío | Medir y vigilar la tendencia por release |

Lo que no se mide, crece: añadir una prueba que falle si se supera el presupuesto.

## 4. Si se usa Electron, CEF o similar

- **Una sola ventana**; nada de ventanas ocultas precargadas. Trabajo de fondo en
  `utilityProcess`, Workers o en el proceso nativo de la sección 1, no en ventanas invisibles.
- **Liberar al minimizar o pasar a segundo plano**: descargar vistas pesadas, vaciar
  cachés, o destruir la ventana y recrearla al volver.
- Evitar *polling*, `setInterval` agresivos, animaciones continuas y vídeos en bucle en
  pantallas que no se ven; pausar al perder visibilidad (`visibilitychange`).
- **Carga diferida** (*lazy loading*, *code splitting*); vigilar el tamaño del bundle y las
  dependencias; no incluir `node_modules` de desarrollo en el paquete.
- Usar **V8 snapshots** y empaquetado (`asar`) para mejorar el arranque.
- Desactivar lo que no se usa (aceleración de GPU solo si aporta, características de
  Chromium innecesarias, procesos de *spellcheck*, etc.).
- Mantener el motor **actualizado**: una versión de Chromium antigua es un riesgo de
  seguridad, no solo de rendimiento.
- Un solo proceso de interfaz por app: aplicar *single-instance lock*.

## 5. Actualizaciones e instalación

- Al actualizar, **eliminar las versiones anteriores** tras confirmar que la nueva arranca
  (no acumular carpetas `app-x.y.z`); conservar como mucho una para rollback y borrarla en
  la siguiente actualización.
- No dejar copias de rollback indefinidamente ni descargar actualizaciones que no se aplican.
- El desinstalador debe eliminar servicios, tareas programadas, entradas de inicio y cachés.
- Instalar por usuario o por máquina de forma coherente; no duplicar la instalación en
  `Program Files` y en `AppData`.

## 6. Checklist de revisión

Usar en revisiones de diseño o de código cuando aplique:

- [ ] ¿Hay un proceso residente? ¿Es pequeño y nativo, separado de la interfaz?
- [ ] ¿Cerrar la ventana libera el motor web, o solo la oculta?
- [ ] ¿La app inicia con Windows? ¿Es opcional y desactivable?
- [ ] ¿Los servicios tienen el tipo de inicio mínimo necesario?
- [ ] ¿Se usa el webview del sistema o hay un motor propio? ¿Está justificado?
- [ ] ¿Existe un presupuesto de RAM/CPU y se mide en cada release?
- [ ] ¿Hay timers, *polling* o animaciones activos con la ventana oculta?
- [ ] ¿La versión del motor embebido está actualizada?
- [ ] ¿Las actualizaciones eliminan las versiones antiguas?
- [ ] ¿El desinstalador deja el sistema limpio?

## 7. Cómo medir (Windows)

- RAM y CPU por proceso: Administrador de tareas (columna "Memoria (conjunto de trabajo
  privado)") o `Get-Process | Sort-Object WorkingSet64 -Descending`.
- CPU acumulada: medir tras **horas de uso**, no recién encendido; los primeros minutos
  tras el arranque dan cifras engañosas.
- Árbol de procesos y memoria compartida vs privada: Process Explorer (Sysinternals).
- Arranque y consumo detallado: Windows Performance Recorder / Analyzer.
- En Electron/Chromium: `app.getAppMetrics()`, el administrador de tareas interno
  (Shift+Esc en Chromium) y los perfiles de memoria de DevTools.
