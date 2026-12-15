---
tags: ["Guías y Tutoriales"]
---

Contenido elaborado con asistencia de IA (ChatGPT).

*Verificación documental: 15 de diciembre de 2026. Ejemplos propuestos, no pruebas físicas realizadas. MiRabbitOSr1 es una comunidad no oficial.*

El r1 dispone de Bluetooth para conectar accesorios compatibles. Esta guía se centra en el emparejamiento, la ruta de audio y los problemas que podemos aislar sin restablecer todo el dispositivo.

## 🟠 Qué accesorios podemos conectar

Rabbit documenta auriculares, altavoces y teclados Bluetooth, aunque no garantiza compatibilidad con todos los teclados. Android Auto y Apple CarPlay no están soportados. Tampoco se documenta el control de otros teléfonos o dispositivos IoT mediante Bluetooth.

El soporte de una salida de audio no implica que todos los micrófonos de auriculares funcionen como entrada ni que existan códecs de baja latencia seleccionables. No hemos confirmado estos extremos.

## 🟠 Emparejar un accesorio

1. Enciende los auriculares o altavoz y activa su modo de emparejamiento.
2. Abre Settings → Bluetooth en el r1.
3. Activa Bluetooth si estaba apagado.
4. Localiza el accesorio entre los dispositivos disponibles y selecciona Connect.
5. Comprueba que aparece guardado en My devices y realiza una consulta sencilla.

Puedes abrir los ajustes por voz, pero si hay un problema de audio es preferible comprobar la conexión en pantalla.

Para cambiar de accesorio, utiliza las opciones Connect o Disconnect del dispositivo guardado. Forget device elimina el emparejamiento y obliga a establecerlo otra vez.

## 🟠 Comprobar la ruta de audio

Ajusta inicialmente el volumen a un nivel bajo. Con el accesorio desconectado, pide una respuesta breve y comprueba el altavoz integrado. Conecta después el accesorio y repite la misma consulta.

Si hay texto en pantalla pero no sonido, revisa volumen, estado de conexión y ruta de audio. Si no aparece respuesta, puede tratarse de conectividad o de la inferencia, no necesariamente de Bluetooth.

Magic Voice modifica el timbre generado, no los permisos de conexión del accesorio. Para descartar un problema del perfil de voz, vuelve temporalmente a la voz predeterminada.

## 🟠 Problemas de cortes y latencia

| Síntoma | Comprobación |
|---|---|
| No aparece el accesorio | Modo de emparejamiento y proximidad. |
| Se conecta, pero no suena | Volumen, selección del dispositivo y conexión a otros equipos. |
| Sonido entrecortado | Distancia, obstáculos y conexiones simultáneas. |
| Se desconecta | Batería del accesorio, interferencias y emparejamiento guardado. |
| Respuesta tardía incluso sin Bluetooth | Red, modelo y funciones de generación. |

Desconecta accesorios que no utilices, acerca el r1 y evita guardarlo en un lugar que atenúe la señal. Reinicia ambos dispositivos. Si persiste el problema, elimina el accesorio de My devices y realiza un emparejamiento nuevo.

El procedimiento de reinicio oficial del r1 utiliza ocho pulsaciones rápidas del botón lateral para apagarlo y una pulsación mantenida de unos cinco segundos para encenderlo.

## 🟠 Prueba de diagnóstico reproducible

Utiliza una frase breve en condiciones idénticas con y sin Bluetooth. Anota accesorio, distancia, versión del r1, volumen, momento en que aparece texto y momento en que comienza el sonido.

Esta prueba permite localizar diferencias percibidas, pero no constituye una medición de latencia de códec. Para una medición precisa se necesitan instrumentos y señales de referencia.

Si quieres probar reproducción musical, utiliza únicamente una función vigente y confirma dónde se reproduce el audio. La retirada de Spotify nativo no es un fallo de Bluetooth. Una tarea musical ejecutada en un nodo no implica que el sonido se transmita al r1.

## 🟠 Cuándo contactar con soporte

Si varios accesorios compatibles fallan y el r1 funciona con su altavoz, aporta modelo, versión, pasos reproducibles y resultado. Si falla también el altavoz integrado, documenta ambos casos. No recurras a flashear firmware o desactivar protecciones para solucionar un emparejamiento.

No hemos medido calidad sonora, latencia ni compatibilidad de accesorios específicos.

## 🟠 Fuentes oficiales y referencias

- [Conectar dispositivos Bluetooth](https://hole.rabbit.tech/support/article/rabbit-r1-headphones-and-speakers)
- [Resolución de problemas Bluetooth](https://dlam.rabbit.tech/support/article/fix-bluetooth-rabbit)
- [Ajustes](https://www.rabbit.tech/support/article/rabbit-r1-settings)
- [Guía del r1](https://www.rabbit.tech/r1-user-guide)
- [Spotify](https://www.rabbit.tech/support/article/rabbit-r1-spotify)
