---
tags: ["Tecnología y Desarrollo"]
---

Contenido elaborado con asistencia de IA (ChatGPT).

*Verificación documental: 15 de diciembre de 2026. MiRabbitOSr1 es una comunidad no oficial. Ejemplos ilustrativos, no pruebas físicas realizadas.*

*Acontecimiento histórico: 20 de marzo de 2025.*

El r1 es un dispositivo basado en AOSP. En marzo de 2025 Rabbit dio un paso importante hacia la experimentación con su hardware: anunció una vía oficial para desbloquear el cargador de arranque y restaurar el sistema original.

## 🟠 Qué cambió aquel día

Hasta entonces, modificar un r1 exigía recurrir a procedimientos comunitarios. Con Developer Mode, el fabricante documentó la autorización de desbloqueo, la posibilidad de instalar imágenes alternativas y la recuperación del firmware original. También abrió espacios específicos de modding en sus canales comunitarios.

El anuncio no convirtió todos los componentes de rabbitOS en software libre. AOSP, el código del kernel publicado, el firmware distribuido y los servicios propietarios son elementos distintos, con licencias y requisitos diferentes.

## 🟠 Tres operaciones que no deben confundirse

| Operación | Finalidad |
|---|---|
| Activar Developer Mode | Autorizar la modificación desde la cuenta. |
| Desbloquear el bootloader | Permitir modificaciones del software de arranque. |
| Flashear una imagen | Escribir una imagen de sistema compatible. |

Ninguna de estas operaciones es necesaria para utilizar normalmente el r1, crear aplicaciones web con Creations o conectar un ordenador a OS3.

## 🟠 La contrapartida

Rabbit advirtió desde el lanzamiento que modificar el firmware afecta permanentemente a su garantía comercial. La restauración del sistema original no restablece esa cobertura según sus condiciones. Ello no determina por sí solo los derechos legales irrenunciables de un consumidor en España.

Un dispositivo desbloqueado puede perder datos, dejar de arrancar o presentar problemas de integridad. Una imagen que funciona en un teléfono Android no tiene por qué funcionar en el r1.

## 🟠 Otras novedades de marzo

Las notas de aquella OTA documentan también una opción para acotar la región de interés de una página en Playground y la posibilidad de aplazar posteriores actualizaciones. Son mejoras independientes de Developer Mode: no requieren desbloquear el hardware.

## 🟠 Contexto actual

En diciembre de 2026 la gestión de Developer Mode se encuentra en Settings → r1 dentro de OS3. Las herramientas de recuperación oficiales y los repositorios del fabricante permiten estudiar el procedimiento antes de actuar.

Para desarrollar sobre el dispositivo, empieza por identificar el requisito real. Si basta una Creation, no modifiques el firmware. Si necesitas acceso de bajo nivel, utiliza un equipo propio de pruebas, conserva una exportación de los datos y comprueba la recuperación oficial de antemano.

Este artículo documenta el anuncio histórico; no hemos realizado un desbloqueo ni un flasheo.

## 🟠 Fuentes oficiales y referencias

- [Anuncio de apertura a desarrolladores](https://hole.rabbit.tech/blog/making-r1-more-accessible-to-the-developer-community)
- [Notas de marzo](https://forum.rabbitcommunity.tech/t/r1-rabbitos-release-notes-2025-archive/15645)
- [Developer Mode actual](https://dlam.rabbit.tech/support/article/unlock-bootloader-rabbit-r1)
- [Herramienta de restauración](https://rabbit-hmi-oss.github.io/flashing/)
- [Repositorios oficiales](https://github.com/rabbit-hmi-oss/)
