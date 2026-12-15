---
tags: ["Aplicaciones y Usos"]
---

Contenido elaborado con asistencia de IA (ChatGPT).

*Verificación documental: 15 de diciembre de 2026. Ejemplos propuestos, no pruebas físicas realizadas. MiRabbitOSr1 es una comunidad no oficial.*

No todas las funciones que parecen proactivas son agentes autónomos. Rabbit presentó en julio de 2026 un saludo contextual del r1 y, posteriormente, amplió la ejecución de tareas en segundo plano de OS3.

## 🟠 Proactive Rabbit: contexto histórico

La versión 2.3 introdujo un briefing breve que se solicitaba tocando tres veces el conejo de inicio. Priorizaba información útil del Journal, recordatorios y grabaciones ya procesadas; podía ofrecer una frase más ligera cuando no encontraba novedades.

El tutorial del equipo de julio indicaba que un recordatorio próximo era una buena forma de aportar contexto, y que el gesto funcionaba también sin red con una respuesta textual más limitada.

Ese procedimiento pertenece a la generación 2.3. La documentación general de OS3 consultada no confirma que todas sus reglas de selección y gestos sigan disponibles en diciembre. Si quieres probarlo, comprueba primero si el gesto continúa funcionando en tu versión. No restaures firmware antiguo para recuperarlo.

## 🟠 Background workers en OS3

Una tarea larga ya solicitada puede continuar aunque cierres la pestaña del navegador. La actualización de octubre añadió mejoras al seguimiento del trabajo y a la entrega de resultados dentro de las conversaciones.

Para revisar las ejecuciones, accede a [OS3](https://os3.rabbit.tech/) y consulta Settings → Activity. Si una tarea utiliza un ordenador propio, este debe seguir encendido, conectado y disponible. Cerrar el navegador no equivale a detener el agente.

## 🟠 Ejemplo reproducible

Prepara tres documentos de texto ficticios en un nodo de pruebas y solicita:

> Lee los tres archivos de esta carpeta y prepara un índice de sus encabezados. No cambies archivos ni utilices otros servicios. Avísame cuando hayas terminado.

Comprueba la aparición de la actividad. Si quieres probar la continuidad, cierra únicamente la pestaña y vuelve a entrar sin desconectar el nodo. Verifica el resultado comparándolo con los documentos. Si no puedes supervisar la ejecución, cancélala.

## 🟠 Diferencias importantes

| Función | Qué esperar |
|---|---|
| Proactive Rabbit (2.3) | Briefing solicitado mediante gesto. |
| Background worker | Continuación de una tarea iniciada por ti. |
| Alarma o recordatorio | Aviso según su configuración. |
| Automatización autónoma | Requiere mecanismos, permisos y supervisión específicos; no se demuestra con las funciones anteriores. |

La actualización del 10 de octubre eliminó la necesidad de crear trabajadores para ciertas peticiones sencillas de canales como r1 o Telegram. Por ello, no esperes un worker visible para cada consulta.

## 🟠 Privacidad y control

El briefing histórico podía verbalizar información privada. Evita activarlo en lugares públicos si contiene notas o grabaciones sensibles. En OS3 revisa las autorizaciones y detén una tarea cuando se aparte del objetivo.

Rabbit define OS3 y Rabbit Agent como software experimental no destinado a operaciones desatendidas o críticas. La ejecución que persiste al cerrar una pestaña no cambia esa limitación ni demuestra que exista un planificador fiable de tareas periódicas.

No hemos realizado una prueba física del gesto tras la migración a OS3.

## 🟠 Fuentes oficiales y referencias

- [Notas de rabbitOS 2.3](https://forum.rabbitcommunity.tech/t/rabbitos-release-notes/40)
- [Guía histórica de Proactive Rabbit](https://forum.rabbitcommunity.tech/t/proactive-rabbit-a-quick-how-to-guide/15852)
- [Actualización del 10 de octubre](https://forum.rabbitcommunity.tech/t/os3-just-levelled-up/15955)
- [Actualización del 21 de octubre](https://forum.rabbitcommunity.tech/t/os3-update-21st-october-introducing-fun-mode/15958)
- [Soporte OS3](https://www.rabbit.tech/support/article/rabbitos-3)
- [Condiciones de uso](https://www.rabbit.tech/terms-of-use)
