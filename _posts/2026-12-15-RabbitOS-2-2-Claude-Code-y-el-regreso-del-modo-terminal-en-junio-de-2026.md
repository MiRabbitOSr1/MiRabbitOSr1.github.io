---
tags: ["Actualizaciones y Mejoras"]
---

Contenido elaborado con asistencia de IA (ChatGPT).

*Verificación documental: 15 de diciembre de 2026. MiRabbitOSr1 es una comunidad no oficial. Ejemplos ilustrativos, no pruebas físicas realizadas.*

*Acontecimiento histórico: 18–20 de junio de 2026.*

RabbitOS 2.2 marcó una ampliación del r1 como interfaz para herramientas de desarrollo. Las fuentes oficiales utilizan fechas distintas: el historial del fabricante indica 18 de junio, las notas generales sitúan el despliegue el 19 y el hilo específico muestra una publicación del 20. Conservamos las tres referencias sin atribuirles una causa no documentada.

## 🟠 Claude Code desde el r1

La actualización permitía iniciar o retomar sesiones de Claude Code ejecutadas en un ordenador que ya tenía esa herramienta instalada. Rabbit Agent conectaba el equipo al r1. La función no instalaba Claude Code ni ejecutaba su modelo dentro del dispositivo.

La instalación y las credenciales de Claude Code seguían siendo responsabilidad del usuario. En la actualidad, la asociación de equipos se administra desde OS3.

## 🟠 Regreso del terminal

El modo terminal había desaparecido durante el rediseño de rabbitOS 2. En esta versión volvió como otra forma de interactuar por texto, incluyendo las experiencias de agentes. Era una alternativa a la voz, no una garantía de acceso a cualquier shell del sistema.

Un ejemplo práctico sería consultar el estado de una sesión de programación y revisar un resultado mientras nos alejamos del ordenador. Para aceptar una modificación, conviene inspeccionar el diff y ejecutar las pruebas en el entorno de trabajo.

## 🟠 Otras mejoras de junio

- Actualización del modelo de generación de imágenes de Magic Camera a Image Gen 2.
- Tarjetas Creations agrupables y reordenables.
- Gestor de agentes y modo de pantalla encendida con alimentación.
- Señal de confirmación al refrescar la memoria.
- Correcciones de recuperación de recuerdos, interfaz, voz e integraciones musicales.

Las reparaciones de Spotify y Apple Music anunciadas entonces no confirman su disponibilidad actual. Spotify nativo fue retirado posteriormente.

## 🟠 Una incidencia documentada de instalación

En el hilo de lanzamiento, un usuario comunicó un bloqueo del instalador en macOS. Otro participante lo relacionó con el comportamiento de Bash 3.2 y propuso una corrección. Un miembro del equipo informó el 21 de junio de que el problema había sido solucionado.

Es un ejemplo de colaboración comunitaria, no una razón para parchear manualmente el instalador vigente. Consulta su versión oficial antes de aplicar instrucciones históricas.

## 🟠 Cómo valorar el cambio

La facilidad de acceder a sesiones remotas aumenta también la necesidad de confirmar qué ordenador, proyecto y permisos están activos. No utilices peticiones de voz ambiguas para ejecutar despliegues o cambios irreversibles.

La integración actual de terceros está documentada en una guía común para Claude Code, OpenClaw y Hermes. No hemos probado el firmware de junio ni ejecutado sesiones de Claude Code a través del r1.

## 🟠 Fuentes oficiales y referencias

- [Historial con fecha del 18](https://www.rabbit.tech/updates)
- [Notas del despliegue](https://forum.rabbitcommunity.tech/t/rabbitos-release-notes/40)
- [Hilo específico del 20](https://forum.rabbitcommunity.tech/t/rabbitos-2-2-is-here-with-full-claude-code-on-r1/15835)
- [Integración actual](https://dlam.rabbit.tech/support/article/agents-on-rabbit-r1)
- [Claude Code](https://code.claude.com/docs/)
