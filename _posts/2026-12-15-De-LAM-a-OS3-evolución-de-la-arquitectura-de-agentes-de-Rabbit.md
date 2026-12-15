---
tags: ["Tecnología y Desarrollo"]
---

Contenido elaborado con asistencia de IA (ChatGPT).

*Verificación documental: 15 de diciembre de 2026. Ejemplos propuestos, no pruebas físicas realizadas. MiRabbitOSr1 es una comunidad no oficial.*

La historia de Rabbit puede leerse como una búsqueda de distintas formas de convertir lenguaje en acciones. En esta revisión separamos los hitos anunciados por la compañía de la arquitectura que hoy documenta; no pretendemos reconstruir sus componentes internos no publicados.

## 🟠 2024: LAM y el asistente de bolsillo

En enero Rabbit presentó el r1 con la propuesta de un Large Action Model (LAM) capaz de actuar en interfaces de servicios. El aparato comenzó a entregarse en abril. Rabbithole funcionaba como portal de cuenta, conexiones y contenidos.

El enfoque inicial dependía de servicios conectados específicos. En octubre, LAM Playground amplió la experimentación con tareas en la web. En noviembre, Teach Mode abrió la enseñanza de procedimientos mediante demostraciones. Estas experiencias pertenecen a distintas etapas y no deben confundirse con los conectores actuales de OS3.

## 🟠 2025: hacia un agente generalista

El 19 de febrero se anunció Android Agent, orientado a operar aplicaciones y dispositivos. En abril se presentó Intern, con capacidades de planificación, investigación y programación; el 13 de junio se lanzó como producto independiente.

El 8 de septiembre llegó rabbitOS 2, con un diseño basado en tarjetas y la posibilidad de crear herramientas y juegos. Las funciones de creación y los agentes seguían ampliando el papel del dispositivo más allá de las consultas de voz.

## 🟠 2026: del control de pantalla a la coordinación de equipos

| Fecha | Hito documentado |
|---|---|
| 29/01/2026 | DLAM, acceso inicial a OpenClaw y anuncio de Project Cyberdeck. |
| 06/04/2026 | rabbitOS 2.1, Journal y cambios de personalización. |
| 18/06/2026 | rabbitOS 2.2, acceso a Claude Code y regreso del terminal. |
| 10/07/2026 | rabbitOS 2.3, Hermes y BYOK para DLAM. |
| 22/09/2026 | Disponibilidad general de OS3. |
| 10/10/2026 | Ampliación de conexiones y de la capacidad multinodo. |
| 05/11/2026 | Nuevas modalidades comerciales del modelo alojado. |

La disponibilidad general de OS3 no elimina su naturaleza experimental. Las condiciones vigentes siguen describiendo riesgos y límites de la ejecución agéntica.

## 🟠 Arquitectura funcional actual

```text
Canales de entrada (r1, web, escritorio, mensajes)
                     |
                    OS3
         ____________|____________
        |            |            |
      Modelos      Contexto      Skills
        |                         |
        +------- Nodos y herramientas
                       |
            terminal / apps / DLAM
```

Es un esquema conceptual: no describe las comunicaciones internas exactas ni garantiza que cada solicitud siga ese orden. OS3 utiliza un modelo alojado por Rabbit o uno elegido mediante BYOK. Rabbit Agent proporciona ejecución local en equipos registrados. Los conectores aportan interfaces estructuradas; DLAM puede operar gráficamente si la tarea lo requiere y el usuario lo permite.

La documentación de lanzamiento mencionaba cinco dispositivos; la guía vigente documenta hasta veinte ordenadores. La memoria y las capacidades reutilizables se conservan al cambiar de modelo compatible. Los canales tienen hilos propios y comparten contexto pertinente.

## 🟠 Qué ha cambiado y qué permanece

| 2024 | OS3 en 2026 |
|---|---|
| r1 como vía principal de acceso | r1 como canal opcional |
| Conexiones específicas en Rabbithole | Aplicaciones conectadas en un nodo y otras herramientas |
| Modelo y servicios definidos por Rabbit | Selección de proveedores, endpoints y modelos locales compatibles |
| Experimentación con Teach Mode y Playground | Skills, agentes y procedimientos reutilizables |
| Consultas y acciones puntuales | Tareas sobre recursos propios, incluso entre equipos |

No todas las funciones históricas tienen una equivalencia directa. Intern dejó de ofrecerse como producto público separado; algunas capacidades pasaron a OS3. Retro Mode conserva el asistente clásico del r1 y su propia memoria.

## 🟠 Conclusión

El cambio fundamental es de alcance: de intentar manejar servicios desde un dispositivo dedicado a coordinar recursos y modelos accesibles por varios canales. Eso no demuestra que OS3 resuelva cualquier tarea con fiabilidad.

Para evaluar cada generación, conviene medir qué acciones se completan, con qué permisos, latencia, coste y posibilidad de reversión. No disponemos de benchmarks homogéneos de todas las versiones ni de una descripción pública completa de los modelos internos de Rabbit.

## 🟠 Fuentes oficiales y referencias

- [Historial oficial de hitos](https://www.rabbit.tech/updates)
- [Preguntas sobre LAM en 2024](https://www.rabbit.tech/newsroom/r1-lam-updates)
- [Lanzamiento de OS3](https://dlam.rabbit.tech/newsroom/rabbitos-3-launch)
- [Arquitectura vigente](https://www.rabbit.tech/support/article/rabbitos-3)
- [Actualización de octubre](https://forum.rabbitcommunity.tech/t/os3-just-levelled-up/15955)
- [Planes de noviembre](https://forum.rabbitcommunity.tech/t/os3-your-way-our-latest-update/15966)
- [Condiciones de uso](https://www.rabbit.tech/terms-of-use)
