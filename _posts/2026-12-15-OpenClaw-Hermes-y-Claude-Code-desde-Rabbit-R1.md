---
tags: ["Tecnología y Desarrollo"]
---

Contenido elaborado con asistencia de IA (ChatGPT).

*Verificación documental: 15 de diciembre de 2026. Ejemplos propuestos, no pruebas físicas realizadas. MiRabbitOSr1 es una comunidad no oficial.*

## 🟠 ¿Qué permite esta integración?

Rabbit R1 puede actuar como interfaz de voz de tres agentes externos: Claude Code CLI, Hermes Agent y OpenClaw. Los agentes se ejecutan en un ordenador que ya has preparado, no dentro del pequeño dispositivo. Esto es distinto de importar sus Skills a OS3: la integración directa permite operar sus sesiones desde las páginas correspondientes del r1.

## 🟠 Requisitos

- r1 vinculado a una cuenta OS3.
- Un ordenador Windows, macOS o Linux que controles.
- Al menos uno de los agentes instalado, configurado y probado localmente.
- Rabbit Agent registrado en ese mismo equipo.
- Credenciales y acceso al proveedor de modelos que requiera el agente elegido.

Rabbit no proporciona soporte para la instalación ni configuración de estos tres proyectos. Sigue la documentación de cada uno, sin instalar todos a la vez.

## 🟠 Preparar el entorno

1. Instala y configura el agente externo según su documentación.
2. Comprueba desde una terminal normal que inicia correctamente.
3. Prepara una carpeta de pruebas con datos ficticios. Limita la cuenta local y los permisos del agente.
4. En OS3 abre Settings → Rabbit agents y registra el ordenador, si aún no lo has hecho. Ejecuta el comando generado desde la terminal del sistema, no desde el propio agente externo.
5. Comprueba que el nodo está conectado.

Si la instalación de un agente ofrece modos de aprobación, conserva una configuración restrictiva. No habilites opciones que omitan confirmaciones simplemente para evitar diálogos.

## 🟠 Iniciar una sesión en r1

Desde la pantalla principal del r1, desliza hacia la izquierda hasta encontrar la página del agente instalado. Actualiza la lista de equipos con Click to refresh. Si hay varios, identifica el correcto antes de enviar peticiones.

Mantén pulsado PTT en la página del agente y formula una instrucción. El icono de cuaderno permite acceder a sesiones anteriores o abrir una nueva.

Ejemplo inicial:

> En mi carpeta de pruebas, lee README.md y explica su estructura. No modifiques archivos, no ejecutes instalaciones ni publiques nada.

Comprueba la salida en el ordenador y verifica que la petición se ha dirigido al agente correcto. Si el agente pide autorización, revisa lo que va a ejecutar.

## 🟠 Diferencias entre los tres agentes

| Agente | Uso orientativo |
|---|---|
| Claude Code CLI | Tareas de programación y repositorios desde terminal. |
| Hermes Agent | Asistencia agéntica general y herramientas configuradas por el usuario. |
| OpenClaw | Asistencia personal y automatización mediante sus propias integraciones. |

Las capacidades efectivas dependen de la versión, el modelo, las herramientas instaladas y las reglas locales. Una sesión de agente externo no es necesariamente una sesión de OS3; sus datos, permisos y costes tienen condiciones propias.

## 🟠 Desactivar sin desinstalar

En Settings → r1, desactiva Allow third-party agents on r1. Según Rabbit, el ajuste está inicialmente activado y, al apagarlo, se detienen las sesiones en curso iniciadas desde estas páginas y dejan de mostrarse los equipos. OS3 conserva su acceso a los nodos registrados. Por tanto, si quieres retirar completamente el acceso a un ordenador, debes desvincularlo también.

## 🟠 Diagnóstico y límites

Si no aparece un agente, verifica primero su funcionamiento local, después el nodo, la vinculación del r1 y el ajuste de terceros. Si un agente no responde, comprueba su configuración y credenciales directamente en el ordenador. Para corregir problemas de instalación, acude al proyecto correspondiente.

Esta integración no está destinada a ejecutar agentes sin supervisión en producción. No confíes en la voz como mecanismo único de autorización y evita exponer repositorios, claves o servicios de producción durante las pruebas.

## 🟠 Fuentes oficiales y documentación técnica

- [Rabbit: agentes externos en r1](https://dlam.rabbit.tech/support/article/agents-on-rabbit-r1)
- [Rabbit: configuración de nodos](https://www.rabbit.tech/support/article/rabbit-agent)
- [Claude Code](https://code.claude.com/docs/)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)
- [OpenClaw](https://docs.openclaw.ai/)
- [Rabbit: términos](https://www.rabbit.tech/terms-of-use)
