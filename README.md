# Práctica 2 – Plataforma de monitorización y gestión de incidencias con n8n

Despliegue y Automatización · UCJC · 4º Ingeniería Informática

## 1. Descripción general
Plataforma de operaciones con 5 workflows de n8n: vigila 6 servicios cada 5 minutos, avisa solo cuando cambia su estado, recibe incidencias por una API protegida, genera un informe diario y captura los errores de todos los workflows.

### Arquitectura
```
 01-monitor-salud ──(siempre)──────────► 02-notificador ──► correo SMTP
      │                                      ▲
      │ escribe                              │ (solo incidencias críticas)
      ▼                                      │
  [Sheets: checks]                 03-api-incidencias ──► [Sheets: incidencias]
      │                                                         │
      └───────────────► 04-informe-diario ◄────────────────────┘
                              │ envía HTML + CSV por correo
 01, 02, 03, 04 ──(si fallan)──► 05-manejador-errores ──► correo SMTP
```
Los datos compartidos viven en el libro de Google Sheets `n8n_practica2` (hojas `checks` e `incidencias`).

## 2. Arranque
```bash
docker compose up -d   # n8n en http://localhost:5678
```
Importar los JSON de `workflows/` y reasignar las credenciales (SMTP, Google Sheets, Header Auth). Hay que rellenar el destinatario de los correos (y un remitente que acepte el SMTP), el ID del libro de Sheets, elegir el workflow `02-notificador` en el nodo que lo llama y, en los Settings de 01–04, el **Error workflow** `05-manejador-errores`. Los IDs internos de los JSON son los de nuestra instancia y hay que reasignarlos al importar. Importar en este orden: 05, 02, 01, 03, 04. n8n no deja enlazar un Error Workflow ni un sub-workflow que no esté publicado, así que hay que publicar 05 y 02 antes de enlazarlos en 01, 03 y 04.

**API Key de la API (03).** La clave no está en ningún JSON. Se crea una credencial *Header Auth* con **Name** `X-API-Key` (el nombre de la cabecera, no el de la credencial) y como **Value** una clave generada, por ejemplo con `openssl rand -hex 16`. Se asigna al nodo Webhook del 03. Prueba rápida:
```bash
curl -i -X POST http://localhost:5678/webhook/incidencias \
  -H "Content-Type: application/json" -H "X-API-Key: TU_CLAVE" \
  -d '{"servicio":"api-posts","severidad":"critica","descripcion":"Responde con errores 500 desde las 08:00","reportado_por":3}'
```

## 3. Workflows

### 01-monitor-salud
| Nodo | Función |
|---|---|
| Cada 5 minutos / Ejecución manual | Disparadores hacia el mismo nodo Config. |
| Config | Único sitio con los 6 servicios, `umbral_ms = 1500` y `timeout_ms = 5000`. |
| Recorrer servicios | Loop Over Items, lote de 1 servicio. |
| Guardar t0 | Guarda `t0 = $now.toMillis()` antes de la petición. |
| Comprobar servicio HTTP | Timeout de `timeout_ms`, 3 intentos con 1000 ms, Never Error, respuesta completa y salida de error. |
| Normalizar respuesta / Normalizar error de red | Dejan `servicio`, `url`, `http_status`, `latencia_ms` y `error` con el mismo formato. |
| Unir resultados | Merge (Append) de las dos salidas. |
| Clasificar estado | Switch: CAÍDO (error de red o HTTP ≥ 400), DEGRADADO (200–399 y latencia > umbral), OK (fallback). |
| Marcar CAÍDO / DEGRADADO / OK | Set que añade `estado` conservando el resto de campos. |
| Guardar check en Sheets | Append Row en la hoja `checks`. |
| Preparar avisos | Al acabar el bucle, convierte los 6 resultados al contrato del notificador. |
| Llamar al notificador | Execute Workflow hacia 02. |
| Contar avisos enviados | Cuenta los avisos y los anota en el log de la ejecución. |

### 02-notificador
| Nodo | Función |
|---|---|
| Recibir avisos | Execute Workflow Trigger con `tipo`, `clave`, `estado` y `detalle`. |
| Detectar cambio de estado | Code con Static Data (`$getWorkflowStaticData('global')`): incidencia siempre notifica; si cambia el estado notifica y actualiza; la primera vez solo notifica si no es OK. |
| ¿Hay que notificar? | IF que separa los casos con y sin aviso. |
| Tipo de aviso | Switch: CRÍTICO, AVISO y RECUPERADO. |
| Prefijo crítico / aviso / recuperado | Set que fija el prefijo del asunto. |
| Construir mensaje HTML | Genera asunto y cuerpo con tabla (elemento, estado anterior y nuevo, detalle y fecha). |
| Enviar correo de aviso | Email Send con la credencial SMTP. |
| Respuesta al llamador | Devuelve `{ notificado, motivo }` por cada item recibido. |

### 03-api-incidencias
| Nodo | Función |
|---|---|
| Recibir incidencia (POST) | Webhook `POST /incidencias` con Header Auth (`X-API-Key`) y respuesta mediante Respond to Webhook. Si falta la clave o es incorrecta, el propio nodo responde 403 sin entrar en el flujo. |
| Validar incidencia | Code que revisa las cuatro reglas del contrato y devuelve todos los errores a la vez. |
| ¿Datos válidos? | IF sobre `valido`: si es falso va a la respuesta 400. |
| Responder 400 (datos inválidos) | Respond to Webhook, código 400 con `{ ok: false, errores: [...] }`. |
| Consultar usuario en JSONPlaceholder | HTTP Request `GET /users/{reportado_por}` con timeout de 10 s y *Continue (using error output)*. |
| Responder 422 o 502 (fallo del usuario) | Sale por la rama de error: 422 si el usuario no existe (404) y 502 si JSONPlaceholder falla por otra causa. |
| Unir incidencia y responsable | Set que junta los cuatro campos del contrato con `responsable` (nombre) y `email` del usuario. |
| Asignar SLA por severidad | Switch con una salida por severidad: crítica, alta, media y baja. |
| SLA crítica: 4 h / alta: 8 h / media: 24 h / baja: 72 h | Cuatro Set que añaden `sla_horas`. |
| Reunir ramas de SLA | Merge (Append) de cuatro entradas. |
| Construir incidencia | Code que crea `id` (`INC-yyyyMMdd-HHmmss-NNN`), `creada` y `vence` en ISO 8601 y `estado = ABIERTA`. |
| Guardar incidencia en Sheets | Append Row en la hoja `incidencias` con las 11 columnas mapeadas a mano. |
| ¿Severidad crítica? | IF que decide si hay que avisar. |
| Avisar al notificador (sin esperar) | Execute Workflow hacia 02 con `tipo = incidencia` y *Wait for Sub-Workflow Completion* desactivado. |
| Responder 201 (incidencia creada) | Respond to Webhook, código 201 con `ok`, `id`, `vence` y `responsable`. |

### 04-informe-diario
| Nodo | Función |
|---|---|
| Programación diaria 08:00 / Ejecución manual (pruebas) | Los dos disparadores alimentan las dos lecturas. |
| Leer hoja checks / Leer hoja incidencias | Google Sheets > Get Row(s), una por hoja, con *Always Output Data* para que el flujo no se detenga si una hoja está vacía. |
| Unir checks e incidencias | Merge (Append) de las dos lecturas. |
| Filtrar últimas 24 h | Code que conserva solo las filas de las últimas 24 h comparando instantes (`timestamp` o `creada`), y descarta las filas vacías. Si no queda ninguna, pasa un item `vacio`. |
| Calcular métricas | Code (Run Once for All Items): un item por servicio (`checks`, `caidas`, `disponibilidad_pct`, `latencia_media_ms`, `latencia_p95_ms`, `estado_actual`) y un último item con el resumen de incidencias y el `estado_global`. |
| Solo filas de servicio | Filter que deja fuera el item de resumen para que no aparezca en el CSV. |
| Generar CSV | Convert to File (CSV) llamado `informe_AAAA-MM-DD.csv`, con una fila por servicio. |
| Construir informe HTML | Code que genera el asunto y el cuerpo HTML (tabla con colores y bloque de incidencias) y conserva el CSV como adjunto. |
| Enviar informe por correo | Email Send con asunto `Informe de operaciones – AAAA-MM-DD – <estado global>` y el CSV adjunto. |

### 05-manejador-errores
| Nodo | Función |
|---|---|
| Error Trigger | Se dispara cuando falla otro workflow. |
| Extraer contexto del error | Saca el workflow, el nodo que falló, el mensaje, la hora y el enlace a la ejecución. |
| Enviar correo de error | Email Send con asunto `[ERROR n8n] <workflow> – <nodo>`. |

No usa el notificador ni Google Sheets, para que un fallo del propio manejador no provoque errores en cadena.

## 4. Decisiones de diseño
- **Configuración en un solo nodo (01).** Los servicios, el umbral y el timeout viven en el nodo Config y el resto de nodos los leen de ahí. Alternativa descartada: variables de entorno, porque obligan a reiniciar n8n al cambiarlas.
- **Switch para clasificar y tres Set para marcar el estado.** El Switch separa los casos y el Set final los unifica antes de escribir en Sheets, sin duplicar la lógica de la fila.
- **Un solo notificador reutilizable (02).** Lo llaman el monitor y la API. La lógica de «avisar solo si cambia» está en un único sitio.
- **Estado en Static Data y no en Sheets.** Es más sencillo y no añade una hoja ni llamadas externas. La limitación es que solo persiste en ejecuciones no manuales.
- **Respuesta del 02 construida desde el nodo de detección.** El nodo final recompone la lista con el resultado de cada item, de modo que el llamador recibe siempre una respuesta por servicio, haya habido aviso o no.
- **Manejador de errores sin dependencias (05).** Solo envía correo.
- **403 lo responde el Webhook (03).** Con Header Auth el propio nodo rechaza las peticiones sin clave o con clave mala, así que no hay nodos de comprobación ni rama propia para ese caso.
- **`reportado_por`: formato en el Code, existencia en JSONPlaceholder (03).** El Code solo comprueba que sea un entero; que el usuario exista lo decide la llamada HTTP. Alternativa descartada: validar el rango 1-10 en el Code, porque entonces el 99 daría 400 y no el 422 que pide T7.
- **Switch con cuatro Set y Merge para el SLA (03).** Se podría resolver con un único Set y un mapa de horas, pero Switch + Merge, como pide el enunciado, deja las horas visibles en el canvas y cada severidad en su propia rama.
- **El aviso crítico no espera al 02 (03).** La incidencia ya está guardada cuando se avisa, así que la API responde 201 aunque el aviso falle: el nodo está configurado para continuar por su salida normal si da error.
- **Filtro de 24 h en un Code y no en un Filter (04).** Las fechas son ISO 8601 con desfase (los checks antiguos llevan `-05:00`), y el Code las compara como instantes en vez de como texto. Además puede devolver un item `vacio` para que el informe se envíe también sin datos, cosa que un Filter no hace (con 0 items la cadena se detiene).
- **Convert to File en lugar de Spreadsheet File (04).** El nodo *Spreadsheet File* ya no existe en n8n 2.x; Convert to File (CSV) hace lo mismo.
- **El HTML se construye después del CSV (04).** Así el Code lee los datos de *Calcular métricas* y reutiliza el CSV como binario adjunto, sin necesitar un Merge para juntar el HTML con el fichero.
- **Percentil 95 con aritmética entera (04).** El rango más cercano es `ceil(95 · n / 100)`; con enteros se evita el error de coma flotante de `0.95 · n`.

## 5. Respuestas a las preguntas del enunciado

### Parte 1: reintentos con Never Error
Con *Never Error* activado, una respuesta HTTP 503 se considera una respuesta válida del servidor, no un fallo del nodo, así que no hay nada que reintentar y se hace 1 solo intento. El dominio roto no llega a recibir respuesta HTTP: es un error de red (DNS) y el nodo lo trata como fallo, por lo que *Retry On Fail* lo reintenta 3 veces con 1000 ms de espera antes de sacarlo por la salida de error. Comprobado en Executions: `dominio-roto` tardó 2054 ms y salió por la rama de error (3 intentos con 2 esperas de 1000 ms), mientras que `api-503` salió por la rama de éxito con `statusCode: 503` en 482 ms, un único intento (`evidencias/T2-*.png`).

### Parte 2: ejecución manual y Static Data
Según n8n, Static Data solo se guarda en ejecuciones no manuales (las que lanza un trigger con el workflow activo). Al probar un workflow a mano con *Execute workflow*, el estado anterior de cada clave no se conserva entre pruebas, así que cada ejecución es «la primera vez» y parece que notifica todo lo que no está OK. Para probar el anti-spam de verdad hay que activar el 01 y dejar que el Schedule se dispare varias veces.
Observación en nuestra instancia: al ejecutar el 01 a mano, el 02 se llama como sub-workflow y sí llegó a guardar el estado entre ejecuciones (la segunda ejecución manual no envió correos, y al cambiar el umbral se enviaron `[RECUPERADO]` y `[AVISO]` con el estado anterior correcto).

### Parte 3: 422 frente a 400
El 400 es para una petición mal formada o que incumple el contrato (faltan campos, un tipo o un formato es incorrecto), mientras que un `reportado_por` inexistente cumple el contrato (es un entero) y el servidor lo entiende, pero no puede procesarlo porque referencia un usuario que no existe, y eso es justo lo que significa 422 (*Unprocessable Entity*).

### Parte 5: salida de error frente a Error Workflow
La salida de error de un nodo gestiona un fallo previsto en un punto concreto: el flujo sigue ejecutándose y se decide qué hacer con ese caso (en el monitor, anotar que un servicio está CAÍDO). El Error Workflow es una red de seguridad global para fallos inesperados: el workflow que falla se detiene y se avisa a una persona con el contexto. La salida de error conviene cuando el error forma parte del negocio y el flujo debe continuar; el Error Workflow, cuando el fallo no estaba previsto y hay que enterarse.

## 6. Problemas encontrados y solución
- **Correos con `undefined`.** Los nodos Set descartaban los demás campos del item. Se activó *Include Other Input Fields* en los Set de prefijo (02) y de estado (01).
- **El workflow llamado no se encontraba («Workflow does not exist»).** El nodo Execute Workflow mostraba el nombre pero no tenía el ID real; había que elegir el 02 en el desplegable.
- **Columna `umbral_ms` en `checks`.** El nodo de Sheets escribía todos los campos. Se pasó a mapear las 7 columnas manualmente.
- **Credencial de Google Sheets desconectada.** Hubo que volver a autorizar la cuenta de Google desde la credencial.
- **Rebote de correo a `example.com`.** El destinatario conservaba el marcador de posición del JSON; se sustituyó por el correo real.
- **El Error Workflow no se disparaba al probar.** Con *Execute step* o *Execute workflow* (ejecución manual) no se activa. Hay que publicar el workflow de prueba y dejar que lo lance el Schedule.
- **No se veía el estado anterior en el primer ciclo del anti-spam.** El 02 conservaba el estado de pruebas previas; se vació `staticData.estados` una vez antes de activar el 01.
- **Zona horaria.** El n8n de pruebas usaba America/New_York por defecto, y los timestamps salían con horas de diferencia. Hay que fijar `GENERIC_TIMEZONE=Europe/Madrid` y la zona en los Settings de cada workflow. Las filas antiguas de `checks` conservan el desfase `-05:00`, por eso el 04 compara instantes y no texto.
- **El enunciado se contradice con T7.** Pide `reportado_por` entre 1 y 10 en la validación y, a la vez, que el 99 dé 422. Se resolvió validando solo el formato en el Code y dejando la existencia a JSONPlaceholder.
- **T7 devolvía 502 en vez de 422.** La rama de error del HTTP Request trae el código en `error.status` (y en `details.httpCode`), no en `error.httpCode`, que no existe. Con el campo correcto, el 404 da 422 y cualquier otro fallo da 502.
- **403 con la clave bien puesta.** En la credencial Header Auth el campo **Name** es el nombre de la cabecera (`X-API-Key`). Se había escrito ahí el nombre de la credencial, y con eso cualquier petición real habría dado 403.
- **No se podía publicar el 03 ni enlazar el Error Workflow.** n8n exige que el sub-workflow llamado (02) y el Error Workflow (05) estén publicados. Se publicaron antes.
- **Credencial de Google Sheets desconectada otra vez.** n8n pedía reconectarla al leer la hoja. Se solucionó con *Disconnect* y *Sign in with Google* usando la cuenta con la que se comparte el libro, y se comprobó listando las hojas desde n8n.
- **Probar el informe sin datos sin borrar la hoja.** Se añadió un filtro temporal que no coincide con nada en las dos lecturas (la hoja devuelve 0 filas, como una hoja con solo cabecera), se ejecutó y se quitó.
- **Mailtrap gratis solo guarda los últimos 10 correos.** Hay que hacer las capturas justo después de cada prueba.

## 7. Reparto de trabajo
- **Fernando (FerMelero):** entorno, 05-manejador-errores, 02-notificador y 01-monitor-salud.
- **Giordano (Giordano-jpg):** 03-api-incidencias, 04-informe-diario, enlace del Error Workflow, pruebas T5–T11 y cierre de la documentación.

## 8. Plan de pruebas
Tabla completa (también está en `pruebas.md`). Cada caso lleva captura o salida real en `evidencias/`; en las peticiones `curl` de T5 a T9 la API Key real está sustituida por `TU_CLAVE`.

| Nº | Caso | Cómo se prueba | Resultado esperado | Resultado obtenido | Evidencia |
|---|---|---|---|---|---|
| T1 | Monitor, ciclo completo | Ejecutar 01 manualmente | 6 filas en checks: 2 OK, 1 DEGRADADO, 3 CAÍDO | OK: 6 filas (api-posts y api-chuck OK, api-lenta DEGRADADO con 2514 ms, api-503, api-404 y dominio-roto CAÍDO) | `evidencias/T1-hoja-checks.png` |
| T2 | Reintentos | Revisar Executions de dominio-roto | 3 intentos; el 503 no se reintenta | dominio-roto sale por la rama de error tras 2054 ms (3 intentos con 2 esperas de 1000 ms). api-503 sale por la rama de éxito con statusCode 503 en 482 ms (un solo intento). | `evidencias/T2-dominio-roto-reintentos.png`, `evidencias/T2-api-503-sin-reintento.png` |
| T3 | Anti-spam | Activar 01 y esperar 3 ciclos | 4 avisos en el primero, 0 en el segundo y el tercero | Con el 01 activo se ejecutó el Schedule a las 14:00, 14:05, 14:10 y 14:15 (todas correctas). Solo el primer ciclo envió correos: 3 `[CRÍTICO]` y 1 `[AVISO]`; los tres ciclos siguientes no enviaron ninguno (4 correos en total en la bandeja). | `evidencias/T3-ciclo1-correos.png`, `evidencias/T3-executions-4-ciclos.png` |
| T4 | Recuperación | Cambiar la URL de api-503 por una válida | 1 aviso [RECUPERADO] | Probado de forma equivalente subiendo `umbral_ms` a 5000: api-lenta pasa de DEGRADADO a OK y llega `[RECUPERADO] api-lenta – OK` (estado anterior DEGRADADO). Al restaurar 1500 llega `[AVISO] api-lenta – DEGRADADO`. | `evidencias/T4-correos-recuperado-y-aviso.png` |
| T5 | API sin clave | curl sin cabecera X-API-Key | 403 | OK: 403 Forbidden tanto sin cabecera como con una clave incorrecta; lo responde el propio Webhook (Header Auth) sin entrar en el flujo. | `evidencias/T5-T7-terminal.png`, `evidencias/T5-T9-curl.txt` |
| T6 | API con datos inválidos | severidad "urgente" y descripcion "corta" | 400 con 2 errores | OK: 400 con los dos errores a la vez (`severidad` y `descripcion`). Un `reportado_por` que no es entero también da 400. | `evidencias/T5-T7-terminal.png`, `evidencias/T5-T9-curl.txt` |
| T7 | API con usuario inexistente | reportado_por: 99 | 422 | OK: 422 `el usuario 99 no existe`. Con JSONPlaceholder caído se devuelve 502, no 422. | `evidencias/T5-T7-terminal.png`, `evidencias/T5-T9-curl.txt` |
| T8 | API válida, severidad media | Petición correcta | 201, vence a 24 h, fila nueva, sin correo | OK: 201 con id `INC-20261204-184705-197`, `vence` 24 h después de `creada`, fila nueva en `incidencias` con estado ABIERTA y sin correo (en Mailtrap no hay ningún correo de esa incidencia). La hoja conserva además las dos filas de una primera ejecución, la del `.txt`. | `evidencias/T8-T9-terminal.png`, `evidencias/T8-T9-hoja-incidencias.png`, `evidencias/T5-T9-curl.txt` |
| T9 | API válida, severidad crítica | Petición correcta | 201, vence a 4 h, fila nueva y correo | OK: 201 con id `INC-20261204-184715-802`, `vence` 4 h después de `creada`, fila nueva y un único correo `[CRÍTICO] INC-20261204-184715-802 – ABIERTA` enviado por el 02. | `evidencias/T8-T9-terminal.png`, `evidencias/T8-T9-hoja-incidencias.png`, `evidencias/T9-correo-critico.png`, `evidencias/T5-T9-curl.txt` |
| T10 | Informe con datos | Ejecutar 04 tras varios ciclos | Correo con 6 filas y CSV adjunto | OK: correo `Informe de operaciones – 2026-12-04 – CAÍDO` con una fila por servicio: api-posts (12 checks), api-chuck y api-lenta al 100 % (api-lenta con 2500 ms de media y estado actual DEGRADADO), y api-503, api-404 y dominio-roto al 0 %. Bloque de incidencias con 2 en total, 1 crítica y 1 media, 2 abiertas y 0 vencidas. CSV adjunto `informe_2026-12-04.csv` con las mismas 6 filas. | `evidencias/T10-informe-correo.png`, `evidencias/informe_2026-12-04.csv` |
| T11 | Informe sin datos | Ejecutar 04 con hojas vacías | Correo con «Sin datos», sin error | OK: con las dos lecturas sin filas (filtro temporal que no coincide con nada, quitado después) la ejecución termina sin error y llega `Informe de operaciones – 2026-12-04 – SIN DATOS` con el texto «Sin datos en las últimas 24 h» y un CSV adjunto de una sola fila marcadora. | `evidencias/T11-informe-sin-datos.png` |
| T12 | Error global | Nodo Code con throw new Error | Correo [ERROR n8n] con workflow y nodo | Un workflow `test-error` publicado (Schedule cada minuto + Code con `throw new Error('fallo de prueba')`) y con Error Workflow = 05 provoca el correo con workflow `test-error`, nodo `Provocar fallo de prueba`, mensaje `fallo de prueba [line 1]` y enlace a la ejecución real. El workflow de prueba se eliminó después. | `evidencias/T12-correo-error.png` |

### Prueba obligatoria del Error Workflow (T12)
Correo recibido al provocar el fallo con un nodo Code que lanza `throw new Error('fallo de prueba')` en un workflow activo con el Error Workflow apuntando al 05 (el workflow de prueba se eliminó después):

![Correo de error de la prueba T12](evidencias/T12-correo-error.png)
