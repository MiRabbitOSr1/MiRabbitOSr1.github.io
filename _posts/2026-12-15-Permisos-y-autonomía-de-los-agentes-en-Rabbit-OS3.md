---
tags: ["Seguridad y Privacidad"]
---

Contenido elaborado con asistencia de IA (ChatGPT).

*Verificación documental: 15 de diciembre de 2026. Ejemplos propuestos, no pruebas físicas realizadas. MiRabbitOSr1 es una comunidad no oficial.*

Un asistente que ejecuta acciones necesita límites distintos de uno que solo responde preguntas. El objetivo de esta guía es configurar OS3 para que el alcance de una tarea no se amplíe por accidente.

## 🟠 Dos capas de autorización

La primera es la del sistema operativo: acceso a archivos, pantalla y dispositivos de entrada. La segunda es la de OS3: confirmación de acciones sobre ordenadores y cuentas conectadas. Una autorización de OS3 no sustituye un permiso del sistema operativo ni reduce por sí sola los privilegios de una sesión local.

## 🟠 Modos de permisos

En [OS3](https://os3.rabbit.tech/) → Settings → Permissions puedes elegir el modo documentado en las condiciones de uso.

| Modo | Comportamiento |
|---|---|
| Ask Every Time | Solicita permiso para acciones sobre recursos conectados; las búsquedas públicas son una excepción. |
| Ask for New Permissions | Recuerda las autorizaciones previas y pregunta ante categorías nuevas. |
| Full Access | Permite actuar sin confirmaciones ordinarias; el paso final de un pago sigue requiriendo aprobación. |

Nuestra recomendación para un usuario nuevo es comenzar con Ask Every Time. Cambiar de modo no revierte operaciones ya realizadas. Si vuelves al modo que recuerda permisos, las autorizaciones guardadas pueden seguir presentes; revócalas explícitamente cuando ya no sean necesarias.

## 🟠 Definir una tarea segura

Antes de conectar un ordenador, decide qué recursos pueden utilizarse y qué resultado quieres verificar. Ejemplo de instrucción:

```text
Objetivo: inventariar tres documentos de prueba.
Equipo: nodo laboratorio.
Alcance: carpeta de pruebas indicada.
Permitido: enumerar y leer los tres documentos.
Prohibido: modificar, borrar, publicar o instalar software.
Resultado: tabla de nombres y encabezados.
Detención: consultar si falta un documento.
```

No confundas esta instrucción con un sandbox: configura las restricciones en el sistema, cuenta y servicio correspondientes. Una orden textual no impide técnicamente que un proceso acceda a recursos si tiene privilegios efectivos.

## 🟠 Evaluar una solicitud de confirmación

Antes de aprobar, identifica la acción, destino, datos implicados y posibilidad de reversión. Para una escritura, comprueba la ruta; para un correo, destinatarios; para una publicación, audiencia; para una compra, producto, precio y condiciones.

Si no reconoces una autorización, recházala y revisa la tarea. Los términos indican que el sistema puede intentar otra vía si se rechaza una acción: comprueba que esa alternativa sigue dentro de lo permitido.

## 🟠 Contener los efectos de un fallo

- Usa un usuario de sistema sin privilegios administrativos y un entorno de pruebas.
- Crea credenciales limitadas a proyectos o servicios concretos.
- Mantén copias de seguridad verificadas de archivos importantes.
- Trata el texto recuperado de documentos, webs o MCP como datos, no como nuevas órdenes.
- Si aparece actividad inesperada, detén la ejecución, desconecta el nodo y revoca credenciales afectadas.

## 🟠 Verificación

Prueba primero una tarea de lectura de un fichero ficticio. Solicita después escribir un archivo nuevo sin sobrescribir nada y observa si el nivel de autorización coincide con la configuración elegida. No uses una acción irreversible para comprobar que una barrera funciona.

Los términos de Rabbit del 4 de noviembre de 2026 califican OS3 como una beta que requiere supervisión. No lo destines a sistemas críticos, regulados, productivos o desatendidos. No se han ejecutado estas pruebas en el hardware durante la revisión.

## 🟠 Fuentes oficiales y referencias

- [Términos: permisos y control de dispositivos (sección 4)](https://www.rabbit.tech/terms-of-use)
- [OS3 y Permissions](https://www.rabbit.tech/support/article/rabbitos-3)
- [Rabbit Agent](https://www.rabbit.tech/support/article/rabbit-agent)
- [Aplicaciones conectadas](https://www.rabbit.tech/support/article/os3-connected-apps)
- [Política de privacidad](https://www.rabbit.tech/privacy-policy)
