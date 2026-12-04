# Plan de pruebas

| Nº | Caso | Cómo se prueba | Resultado esperado | Resultado obtenido | Evidencia |
|---|---|---|---|---|---|
| T1 | Monitor, ciclo completo | Ejecutar 01 manualmente | 6 filas en checks: 2 OK, 1 DEGRADADO, 3 CAÍDO | OK: 6 filas (api-posts y api-chuck OK, api-lenta DEGRADADO con 2514 ms, api-503, api-404 y dominio-roto CAÍDO) | `evidencias/T1-hoja-checks.png` |
| T2 | Reintentos | Revisar Executions de dominio-roto | 3 intentos; el 503 no se reintenta | dominio-roto sale por la rama de error tras 2054 ms (3 intentos con 2 esperas de 1000 ms). api-503 sale por la rama de éxito con statusCode 503 en 482 ms (un solo intento). | `evidencias/T2-dominio-roto-reintentos.png`, `evidencias/T2-api-503-sin-reintento.png` |
| T3 | Anti-spam | Activar 01 y esperar 3 ciclos | 4 avisos en el primero, 0 en el segundo y el tercero | Con el 01 activo se ejecutó el Schedule a las 14:00, 14:05, 14:10 y 14:15 (todas correctas). Solo el primer ciclo envió correos: 3 `[CRÍTICO]` y 1 `[AVISO]`; los tres ciclos siguientes no enviaron ninguno (4 correos en total en la bandeja). | `evidencias/T3-ciclo1-correos.png`, `evidencias/T3-executions-4-ciclos.png` |
| T4 | Recuperación | Cambiar la URL de api-503 por una válida | 1 aviso [RECUPERADO] | Probado de forma equivalente subiendo `umbral_ms` a 5000: api-lenta pasa de DEGRADADO a OK y llega `[RECUPERADO] api-lenta – OK` (estado anterior DEGRADADO). Al restaurar 1500 llega `[AVISO] api-lenta – DEGRADADO`. | `evidencias/T4-correos-recuperado-y-aviso.png` |
| T5 | API sin clave | curl sin cabecera X-API-Key | 403 | | |
| T6 | API con datos inválidos | severidad "urgente" y descripcion "corta" | 400 con 2 errores | | |
| T7 | API con usuario inexistente | reportado_por: 99 | 422 | | |
| T8 | API válida, severidad media | Petición correcta | 201, vence a 24 h, fila nueva, sin correo | | |
| T9 | API válida, severidad crítica | Petición correcta | 201, vence a 4 h, fila nueva y correo | | |
| T10 | Informe con datos | Ejecutar 04 tras varios ciclos | Correo con 6 filas y CSV adjunto | | |
| T11 | Informe sin datos | Ejecutar 04 con hojas vacías | Correo con «Sin datos», sin error | | |
| T12 | Error global | Nodo Code con throw new Error | Correo [ERROR n8n] con workflow y nodo | Un workflow `test-error` publicado (Schedule cada minuto + Code con `throw new Error('fallo de prueba')`) y con Error Workflow = 05 provoca el correo con workflow `test-error`, nodo `Provocar fallo de prueba`, mensaje `fallo de prueba [line 1]` y enlace a la ejecución real. El workflow de prueba se eliminó después. | `evidencias/T12-correo-error.png` |
