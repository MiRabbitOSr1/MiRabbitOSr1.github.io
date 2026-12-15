---
tags: ["Guías y Tutoriales"]
---

Contenido elaborado con asistencia de IA (ChatGPT).

*Verificación documental: 15 de diciembre de 2026. Ejemplos propuestos, no pruebas físicas realizadas. MiRabbitOSr1 es una comunidad no oficial.*

El r1 depende de Internet para buena parte de sus funciones. Podemos conectarlo a una red Wi-Fi, utilizar una SIM propia o compartir la conexión de un teléfono.

## 🟠 Conectar a Wi-Fi

En Settings → Network activa Wi-Fi, selecciona la red e introduce sus credenciales. Para redes con nombre oculto, utiliza Add network e indica el SSID exacto y el protocolo de seguridad adecuado. Las redes con portal cautivo permiten completar el acceso mediante la pantalla táctil.

El dispositivo admite las bandas Wi-Fi de 2,4 y 5 GHz, pero no el estándar Wi-Fi 6 (802.11ax). Un router moderno puede ser compatible si permite modos anteriores. No desactives la seguridad de toda tu red para resolver una conexión: prueba una red de invitados compatible.

## 🟠 Utilizar una nano-SIM

El r1 admite datos móviles hasta 4G LTE con nano-SIM física. No admite eSIM ni 5G. Rabbit advierte sobre posibles incompatibilidades de SIM restringidas y algunos operadores virtuales.

En España, la lista oficial recoge experiencias compatibles con Jazztel, O2 y Vodafone. No equivale a certificar todos sus planes ni a descartar otros operadores. Consulta las condiciones de tu tarjeta.

Retira con cuidado la bandeja situada junto al puerto USB-C, coloca la SIM con sus contactos hacia la pantalla y vuelve a introducirla sin forzarla. En Network, activa Cellular y espera a que reconozca la tarjeta. Introduce el PIN si lo solicita. Con Wi-Fi disponible, el r1 prioriza esa red.

## 🟠 APN y problemas de datos

El APN es la configuración que permite a una SIM utilizar el acceso de datos de su operador. No hemos localizado un procedimiento oficial vigente para editar manualmente el APN desde los menús del r1. No afirmamos que un menú Android oculto o una modificación del firmware sea una solución admitida.

Si tienes cobertura pero no Internet:

1. Comprueba que Cellular está habilitado y que la SIM es reconocida.
2. Verifica el saldo o cuota disponible y las restricciones del operador.
3. Prueba la SIM en otro dispositivo compatible y consulta si el operador exige un APN personalizado.
4. Si la SIM funciona fuera del r1 pero necesita ajustes no expuestos en este, consulta a Rabbit y al operador antes de cambiar de firmware.

El PIN de la SIM no es el del r1. Evita intentar códigos al azar: los intentos fallidos pueden bloquear la tarjeta.

## 🟠 Compartir Internet desde el móvil

Activa el punto de acceso Wi-Fi del teléfono y conecta el r1 como a cualquier otra red. Utiliza una contraseña fuerte. Si hay incompatibilidad, prueba el modo de máxima compatibilidad del teléfono y verifica las restricciones de tethering del plan.

El r1 no admite tethering por USB o Bluetooth y no puede funcionar como hotspot para otros equipos.

## 🟠 Diagnóstico por descarte

| Síntoma | Primera prueba |
|---|---|
| No aparece la red | Acércate al router y comprueba sus bandas y modo compatible. |
| Error al conectar | Revisa la contraseña y vuelve a registrar la red. |
| Wi-Fi sin Internet | Prueba otro equipo en la misma red y comprueba si hay portal cautivo. |
| SIM reconocida sin datos | Revisa cobertura, plan y compatibilidad. |
| Hotspot no visible | Prueba el modo compatible del teléfono. |
| Todas las conexiones fallan | Reinicia el dispositivo y comprueba otra red independiente. |

Para apagar el r1, la guía de resolución de problemas indica ocho pulsaciones rápidas del botón lateral. Una vez apagado, mantenlo pulsado aproximadamente cinco segundos para encenderlo de nuevo. No confundas este reinicio con un borrado de fábrica.

Las OTA requieren Wi-Fi. Una conexión mediante hotspot puede consumir los datos del teléfono, incluso cuando el r1 la identifica como Wi-Fi; comprueba el límite de tu tarifa.

No hemos probado operadores españoles, APN personalizados ni portales cautivos físicamente.

## 🟠 Fuentes oficiales y referencias

- [Wi-Fi](https://dlam.rabbit.tech/support/article/connect-rabbit-r1-wifi)
- [Resolución de fallos Wi-Fi](https://hole.rabbit.tech/support/article/rabbit-fix-wifi)
- [SIM y PIN](https://www.rabbit.tech/support/article/rabbit-r1-sim-card)
- [Operadores compatibles](https://www.rabbit.tech/support/article/rabbit-working-sim-cards)
- [Problemas de datos móviles](https://www.rabbit.tech/support/article/rabbit-fix-mobile-data)
- [Hotspot](https://hole.rabbit.tech/support/article/rabbit-internet-hotspot)
- [OTA](https://www.rabbit.tech/support/article/rabbit-r1-software-updates)
