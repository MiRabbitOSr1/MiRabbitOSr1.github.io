---
tags: ["Tecnología y Desarrollo"]
---

Contenido elaborado con asistencia de IA (ChatGPT).

*Verificación documental: 15 de diciembre de 2026. Ejemplos propuestos, no pruebas físicas realizadas. MiRabbitOSr1 es una comunidad no oficial.*

En marzo de 2025 Rabbit abrió una vía oficial para modificar el firmware del r1. Este artículo documenta cómo preparar ese procedimiento y cómo identificar el camino de vuelta al sistema original.

## 🟠 Advertencia antes de continuar

Rabbit afirma que habilitar Developer Mode invalida permanentemente su garantía comercial. Restaurar el firmware original no recupera esa garantía. Esta afirmación describe las condiciones del fabricante, sin prejuzgar los derechos legales irrenunciables que correspondan a consumidores en España.

Modificar particiones puede causar pérdida de datos o dejar el dispositivo sin arrancar. Rabbit no presta asistencia técnica para desbloquear o flashear el r1, ni recomienda ROMs de terceros. No lo hagas si necesitas que el dispositivo continúe siendo fiable para uso diario.

## 🟠 Preparación

- Exporta los datos de tu cuenta y guarda lo que necesites del dispositivo.
- Anota la versión de firmware y confirma que el r1 te pertenece y está vinculado.
- Prepara un ordenador compatible, un cable USB de datos fiable y una batería suficientemente cargada.
- Lee la documentación de recuperación y descarga el firmware oficial antes de modificar el equipo.

No publiques IMEI, tokens, números de serie ni imágenes que los muestren. No se garantiza que una exportación de cuenta permita recuperar el contenido de todas las particiones.

## 🟠 Solicitar Developer Mode

1. Inicia sesión en [OS3](https://os3.rabbit.tech/) → Settings → r1.
2. Busca Enable developer mode; el apartado solo aparece con un dispositivo vinculado.
3. Lee las condiciones y escribe exactamente el reconocimiento de garantía que indica la interfaz.
4. Introduce el IMEI que muestra el apartado de información del r1.
5. Confirma la activación únicamente si aceptas sus consecuencias.

Habilitar la opción de desarrollador, autorizar el desbloqueo y modificar el firmware son operaciones distintas.

## 🟠 Autorizar el desbloqueo

Enciende el r1 y conéctalo a Internet. En la sección de modificación del dispositivo de OS3 selecciona Unlock. La herramienta oficial permite pasar posteriormente a Fastboot.

Para el paso concreto de desbloqueo del bootloader, consulta la documentación correspondiente a tu firmware y herramienta. No ejecutes comandos genéricos de otros teléfonos ni asumas que una orden de Fastboot es compatible con todas las revisiones del r1. Si no puedes identificar un procedimiento de desbloqueo adecuado, no continúes.

## 🟠 Volver a rabbitOS con Rabbit R1 Flash Tool

La página oficial conserva algunas referencias históricas a Rabbithole. La autorización se gestiona ahora desde OS3.

1. Abre [Rabbit R1 Flash Tool](https://rabbit-hmi-oss.github.io/flashing/) y comprueba sus requisitos de acceso al dispositivo USB. En Windows, instala el controlador MediaTek indicado por el proyecto.
2. Descarga un ZIP de firmware oficial desde [Releases](https://github.com/rabbit-hmi-oss/firmware/releases) y extráelo. Verifica la versión y los requisitos de esa publicación.
3. Apaga el r1 y desconecta el USB. Selecciona Enter Fastboot Mode en la herramienta y conecta el aparato.
4. Cuando aparezca el selector USB, elige el dispositivo Preloader correspondiente al r1 en el breve intervalo disponible.
5. Comprueba que la pantalla muestra Fastboot. Selecciona el dispositivo desde Select Device in Fastboot.
6. Elige Flash Stock ROM y señala la carpeta extraída. No desconectes el cable ni interrumpas el ordenador durante la escritura.

Si el selector no aparece, comprueba controlador, cable y compatibilidad del navegador antes de repetir. No selecciones un dispositivo distinto ni borres particiones por ensayo y error.

## 🟠 Verificación posterior

Comprueba que el r1 arranca, que reconoce pantalla, controles y conectividad, y que puedes activar o vincular el dispositivo. Consulta la versión instalada y el estado del bootloader; no presupongas que flashear la ROM lo vuelve a bloquear. No intentes bloquearlo manualmente si no tienes un procedimiento documentado para la imagen instalada.

El repositorio de firmware y el código del kernel publicado son recursos diferentes; no equivalen a que todo rabbitOS sea software libre.

## 🟠 Alcance de esta guía

No hemos desbloqueado ni flasheado un r1 durante esta revisión. La secuencia de restauración procede de la herramienta oficial; los pasos concretos para ROMs alternativas quedan fuera del alcance. Si el dispositivo no entra en Fastboot, utiliza el foro de desarrollo y modding antes de improvisar.

## 🟠 Fuentes oficiales y referencias

- [Developer Mode](https://dlam.rabbit.tech/support/article/unlock-bootloader-rabbit-r1)
- [Anuncio para desarrolladores](https://www.rabbit.tech/blog/making-r1-more-accessible-to-the-developer-community)
- [Flash Tool](https://rabbit-hmi-oss.github.io/flashing/)
- [Firmware oficial](https://github.com/rabbit-hmi-oss/firmware/releases)
- [Repositorios del fabricante](https://github.com/rabbit-hmi-oss/)
- [Foro comunitario](https://forum.rabbitcommunity.tech/)
