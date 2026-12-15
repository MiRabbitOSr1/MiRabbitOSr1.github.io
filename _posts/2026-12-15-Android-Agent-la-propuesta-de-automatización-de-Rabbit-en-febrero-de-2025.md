---
tags: ["Tecnología y Desarrollo"]
---

Contenido elaborado con asistencia de IA (ChatGPT).

*Verificación documental: 15 de diciembre de 2026. MiRabbitOSr1 es una comunidad no oficial. Ejemplos ilustrativos, no pruebas físicas realizadas.*

*Acontecimiento histórico: 19 de febrero de 2025.*

Rabbit publicó en febrero de 2025 una demostración de un agente capaz de operar aplicaciones y ajustes del sistema Android. A diferencia de LAM Playground, que se centraba en un navegador, este proyecto exploraba tareas que atravesaban varias aplicaciones.

## 🟠 Una demostración de investigación

El artículo de ingeniería identifica el proyecto como una vista previa de investigación. No anunciaba una aplicación de Android de acceso general ni una actualización que permitiese controlar cualquier teléfono desde el r1.

Entre las operaciones mostradas figuraban cambiar notificaciones, buscar un vídeo y trasladar información entre una aplicación de recetas y una lista de compras. También se ilustraron tareas que implicaban comunicación y edición de documentos.

Son ejemplos mostrados por Rabbit, no ensayos independientes de precisión o compatibilidad.

## 🟠 El problema de coordinar aplicaciones

Una tarea sencilla puede abarcar varios contextos: recuperar información en una aplicación, transformarla y escribir un resultado en otra. El agente necesita saber si la acción anterior funcionó, si el destino es correcto y si el usuario ha autorizado el siguiente cambio.

Ejemplo conceptual:

```text
Objetivo: preparar una lista de ingredientes.
1. Leer una receta de prueba.
2. Extraer los ingredientes y cantidades.
3. Identificar la lista de destino.
4. Proponer las nuevas entradas.
5. Tras autorización, comprobar el resultado.
```

Este ejemplo describe una estrategia de evaluación, no la implementación interna de Android Agent.

## 🟠 Diferencia respecto a LAM Playground

| Aspecto | Playground | Android Agent |
|---|---|---|
| Entorno mostrado | Navegador web | Aplicaciones y ajustes Android |
| Acontecimiento | Lanzamiento de octubre de 2024 | Vista previa de febrero de 2025 |
| Reto añadido | Navegación generalista | Coordinación entre aplicaciones y estado del dispositivo |

El propio equipo advertía que faltaba optimizar velocidad, reconocimiento del estado e inteligencia de ejecución. No existe en el anuncio una tasa de éxito que permita comparar el proyecto con otros agentes.

## 🟠 Seguridad y límites

Un agente que modifica ajustes o envía mensajes tiene efectos más amplios que uno que recupera información pública. Una evaluación responsable empieza con datos ficticios y aplicaciones de prueba, sin autorizar mensajes reales, instalaciones o cambios de seguridad innecesarios.

El usuario debe poder comprobar el resultado antes de dar por terminada una tarea. No basta con que el asistente declare que una acción ha tenido éxito.

## 🟠 Contexto posterior

La evolución de Rabbit hacia DLAM y OS3 amplió la operación sobre ordenadores registrados. No hemos verificado que el Android Agent mostrado en febrero esté disponible como servicio independiente o que exista un Rabbit Agent para teléfonos Android en la actualidad.

Este hito documenta una línea de investigación multiplataforma, no una guía actual de instalación.

## 🟠 Fuentes oficiales y referencias

- [Artículo original del 19 de febrero](https://hole.rabbit.tech/blog/first-look-at-rabbits-Android-agent)
- [Historial](https://www.rabbit.tech/updates)
- [Lanzamiento de OS3](https://www.rabbit.tech/newsroom/rabbitos-3-launch)
- [Rabbit Agent actual](https://www.rabbit.tech/support/article/rabbit-agent)
