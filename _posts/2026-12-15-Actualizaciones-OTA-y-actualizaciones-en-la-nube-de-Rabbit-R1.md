---
tags: ["Guías y Tutoriales"]
---

Contenido elaborado con asistencia de IA (ChatGPT).

*Verificación documental: 15 de diciembre de 2026. Ejemplos propuestos, no pruebas físicas realizadas. MiRabbitOSr1 es una comunidad no oficial.*

Rabbit publica mejoras del r1 mediante distintos mecanismos. Conocer la diferencia permite diagnosticar por qué una función aparece en unos dispositivos y no en otros.

## 🟠 Tres mecanismos que no debemos confundir

| Mecanismo | Qué cambia |
|---|---|
| Cloud update | Servicios de Rabbit, sin instalar firmware en el r1. |
| OTA | Software del dispositivo, descargado e instalado en el r1. |
| Activación de OS3 | Configuración de la cuenta en el portal web. |

La activación de OS3 no exige esperar una OTA específica. Las funciones en la nube pueden cambiar aunque el número de versión del firmware permanezca igual.

## 🟠 Preparar el dispositivo

Conecta el r1 a una red Wi-Fi estable y, si es posible, a un cargador. La descarga automática requiere superar el umbral del 50 % de batería indicado por Rabbit. Recomendamos disponer de margen por encima de ese valor. Las actualizaciones OTA no se descargan mediante la SIM.

Antes de actualizar, guarda los datos importantes, anota la versión instalada y consulta las notas oficiales si existe una incidencia relacionada con una función que necesitas.

## 🟠 Comprobar e instalar una OTA

1. Abre la tarjeta Settings del dispositivo.
2. En Device, entra en OTA update.
3. Comprueba si hay una actualización y el estado de su descarga o instalación.
4. Espera a que termine el proceso.
5. Cuando aparezca la petición de reinicio, acepta en un momento adecuado.

El dispositivo permite seguir utilizándolo durante parte del proceso. No interrumpas deliberadamente la alimentación ni fuerces reinicios mientras instala software.

La duración depende del tamaño, la red y el estado inicial. Un aparato recién configurado puede necesitar varias actualizaciones consecutivas.

## 🟠 Qué hacer si no aparece la actualización

Comprueba la red Wi-Fi y el nivel de batería. Si no se ofrece una OTA, no deduzcas que una novedad en la web debe aparecer necesariamente como firmware. Consulta la fecha y tipo de actualización en las notas de versión.

Si ya se descargó, revisa si falta reiniciar. Si la función depende de OS3, comprueba la cuenta, la vinculación, Retro Mode y los ajustes correspondientes antes de intentar reinstalar el sistema.

## 🟠 Validación posterior

Anota versión anterior y nueva. Prueba los controles básicos, la cámara, la conectividad y una consulta sencilla. Si utilizas un agente externo o Creations, verifica una operación reversible.

Plantilla sugerida:

```text
Fecha:
Versión anterior:
Versión nueva:
Modo: OS3 / Retro Mode
Conectividad:
Pruebas realizadas:
Resultado observado:
Incidencias:
```

No atribuyas un cambio a la OTA solo porque lo observaste después de actualizar; puede proceder de una modificación remota del servicio.

## 🟠 Si una actualización falla

Registra el mensaje exacto y el punto donde se interrumpe. Verifica conectividad y alimentación. Si sigue fallando, consulta soporte antes de restablecer o flashear el r1. Factory reset no es una herramienta documentada para volver a una versión anterior.

Esta guía no recomienda instalar firmware de terceros para resolver una OTA pendiente. La recuperación de firmware mediante Developer Mode tiene riesgos diferentes.

No hemos instalado una OTA físicamente ni medido sus tiempos de descarga.

## 🟠 Fuentes oficiales y referencias

- [Actualizaciones OTA](https://www.rabbit.tech/support/article/rabbit-r1-software-updates)
- [Ajustes del r1](https://www.rabbit.tech/support/article/rabbit-r1-settings)
- [Configuración inicial](https://www.rabbit.tech/support/article/set-up-rabbit-r1)
- [Historial oficial](https://www.rabbit.tech/updates)
- [Notas de versión](https://forum.rabbitcommunity.tech/t/rabbitos-release-notes/40)
