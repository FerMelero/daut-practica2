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
Importar los JSON de `workflows/` y reasignar las credenciales (SMTP, Google Sheets, Header Auth). Hay que rellenar el destinatario de los correos (y un remitente que acepte el SMTP), el ID del libro de Sheets, elegir el workflow `02-notificador` en el nodo que lo llama y, en los Settings de 01–04, el **Error workflow** `05-manejador-errores`. Los IDs internos de los JSON son los de nuestra instancia y hay que reasignarlos al importar. Importar en este orden: 05, 02, 01.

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
_Pendiente (Giordano)._

### 04-informe-diario
_Pendiente (Giordano)._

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

## 5. Respuestas a las preguntas del enunciado

### Parte 1: reintentos con Never Error
Con *Never Error* activado, una respuesta HTTP 503 se considera una respuesta válida del servidor, no un fallo del nodo, así que no hay nada que reintentar y se hace 1 solo intento. El dominio roto no llega a recibir respuesta HTTP: es un error de red (DNS) y el nodo lo trata como fallo, por lo que *Retry On Fail* lo reintenta 3 veces con 1000 ms de espera antes de sacarlo por la salida de error. Comprobado en Executions: `dominio-roto` tardó 2054 ms y salió por la rama de error (3 intentos con 2 esperas de 1000 ms), mientras que `api-503` salió por la rama de éxito con `statusCode: 503` en 482 ms, un único intento (`evidencias/T2-*.png`).

### Parte 2: ejecución manual y Static Data
Según n8n, Static Data solo se guarda en ejecuciones no manuales (las que lanza un trigger con el workflow activo). Al probar un workflow a mano con *Execute workflow*, el estado anterior de cada clave no se conserva entre pruebas, así que cada ejecución es «la primera vez» y parece que notifica todo lo que no está OK. Para probar el anti-spam de verdad hay que activar el 01 y dejar que el Schedule se dispare varias veces.
Observación en nuestra instancia: al ejecutar el 01 a mano, el 02 se llama como sub-workflow y sí llegó a guardar el estado entre ejecuciones (la segunda ejecución manual no envió correos, y al cambiar el umbral se enviaron `[RECUPERADO]` y `[AVISO]` con el estado anterior correcto).

### Parte 3: 422 frente a 400
_Pendiente (Giordano)._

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
- **Zona horaria.** El n8n de pruebas usaba America/New_York por defecto, y los timestamps salían con horas de diferencia. Hay que fijar `GENERIC_TIMEZONE=Europe/Madrid` y la zona en los Settings de cada workflow.

## 7. Reparto de trabajo
- **Fernando (FerMelero):** entorno, 05-manejador-errores, 02-notificador y 01-monitor-salud.
- **Giordano (Giordano-jpg):** 03-api-incidencias, 04-informe-diario, enlace del Error Workflow, pruebas T5–T11 y cierre de la documentación.
