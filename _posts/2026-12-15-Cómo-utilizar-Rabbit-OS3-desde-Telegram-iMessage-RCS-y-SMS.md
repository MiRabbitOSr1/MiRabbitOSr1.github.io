---
tags: ["Guías y Tutoriales"]
---

Contenido elaborado con asistencia de IA (ChatGPT).

*Verificación documental: 15 de diciembre de 2026. Ejemplos propuestos, no pruebas físicas realizadas. MiRabbitOSr1 es una comunidad no oficial.*

OS3 ofrece canales de mensajería para acceder a la cuenta sin abrir el portal de trabajo. Son vías de acceso al mismo asistente, no cuatro cuentas independientes.

## 🟠 Requisitos

Necesitas una cuenta OS3 configurada y un teléfono con el servicio de mensajería que quieras usar. No es imprescindible poseer un r1. El coste del modelo elegido sigue aplicándose a las tareas solicitadas mediante estos canales.

## 🟠 Telegram

1. Abre [OS3](https://os3.rabbit.tech/) → Settings → Channels → Telegram.
2. Sigue las instrucciones de vinculación de la interfaz. Si solicita un bot propio, utiliza el bot oficial de Telegram [BotFather](https://t.me/BotFather) para crearlo y obtener su token.
3. Introduce el token exclusivamente en el campo de vinculación de OS3.
4. Abre el chat privado del bot y completa la verificación de cuenta que muestre OS3.
5. Envía una consulta inocua, por ejemplo, «Resume en una frase qué es OS3».

No compartas el token en conversaciones, grupos o capturas de pantalla. Evita añadir el bot a grupos y no lo utilices como asistente público de terceros. La documentación oficial confirma el emparejamiento, aunque los detalles del asistente de configuración pueden variar.

## 🟠 iMessage, RCS y SMS

En Settings → Channels busca Messages o Phone Messages. El anuncio de lanzamiento documentaba un emparejamiento mediante QR y verificación del número: sigue los pasos que aparezcan en la interfaz vigente y realiza una prueba desde tu aplicación de mensajería.

| Canal | Observación |
|---|---|
| iMessage | Depende de la configuración de Messages en dispositivos Apple. |
| RCS | Depende del dispositivo, aplicación y operador. |
| SMS | Utiliza la red de mensajería del operador. |

Rabbit admite estas modalidades, pero no garantiza en la documentación consultada que todas estén disponibles con cualquier operador o número español. No damos por completado un emparejamiento hasta que una petición haya recibido respuesta.

## 🟠 Contexto y costes

Los mensajes de cada canal forman su propio hilo; las preferencias y el contexto pertinente pueden compartirse mediante la memoria OS3. No esperes que todos los mensajes del navegador aparezcan en Telegram.

Según Rabbit, estos canales no tienen un recargo propio por parte de OS3, independientemente de la modalidad de modelo; las tareas pueden consumir cuota o facturación BYOK. Tu operador puede cobrar SMS, datos o itinerancia.

Las llamadas telefónicas salientes de OS3 son otra función, limitada por Rabbit a números de Estados Unidos y Canadá. No son equivalentes a enviar mensajes; consulta los requisitos y minutos de la modalidad seleccionada antes de utilizarlas.

## 🟠 Prueba de aceptación

Define en el navegador una preferencia ficticia y comprueba si el canal la recupera. A continuación, solicita un borrador de texto sin autorizar ningún envío. Si pruebas una tarea en un ordenador conectado, revisa los permisos desde el portal y verifica el resultado en el nodo.

Evita acciones irreversibles desde notificaciones o interfaces donde no puedas comprobar los detalles.

## 🟠 Problemas de vinculación

Comprueba la cuenta, el token del bot y la verificación pendiente. Si el QR deja de ser válido, repite el procedimiento desde el portal. Existen informes comunitarios de errores de vinculación en Telegram e iPhone; no implican que todos los usuarios sufran el problema. Si persiste, documenta el mensaje exacto y contacta con soporte sin divulgar identificadores privados.

## 🟠 Desconectar un canal

Utiliza los controles de Channels para retirar el enlace. Si dejas de utilizar un bot, revoca su token mediante BotFather. La política de Rabbit indica que elimina los datos de conexión del canal al desvincularlo; esto no equivale a borrar el historial ni las copias del proveedor de mensajería. Revisa las opciones de privacidad de ambos servicios.

## 🟠 Fuentes oficiales y referencias

- [OS3 y canales compatibles](https://www.rabbit.tech/support/article/rabbitos-3)
- [Anuncio de lanzamiento y emparejamiento](https://forum.rabbitcommunity.tech/t/rabbit-os3-is-here-with-main-character-energy/15925)
- [Precios](https://www.rabbit.tech/support/article/os3-pricing)
- [Privacidad](https://www.rabbit.tech/privacy-policy)
- [Telegram: documentación de bots](https://core.telegram.org/bots)
- [Incidencia comunitaria de Telegram](https://forum.rabbitcommunity.tech/t/telegram-channel-stuck-on-unpair-and-connect-again-to-verify-your-account/15971)
- [Incidencia comunitaria de iPhone](https://forum.rabbitcommunity.tech/t/os3-pairing-to-iphone-wont-pair/15991)
