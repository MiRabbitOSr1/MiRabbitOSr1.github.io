---
tags: ["Tecnología y Desarrollo"]
---

Contenido elaborado con asistencia de IA (ChatGPT).

*Verificación documental: 15 de diciembre de 2026. Ejemplos propuestos, no pruebas físicas realizadas. MiRabbitOSr1 es una comunidad no oficial.*

*Acontecimiento histórico: 1 de octubre de 2024.*

LAM Playground fue un paso importante entre las integraciones específicas del r1 original y los agentes generalistas que Rabbit desarrollaría posteriormente. Su objetivo era explorar la navegación web mediante instrucciones en lenguaje natural.

## 🟠 Qué era LAM Playground

Rabbit lo presentó como un agente experimental capaz de obtener información y actuar en páginas web sin depender exclusivamente de una integración diseñada para cada sitio. El comunicado posterior de Teach Mode confirma que se ofreció a los usuarios del r1 el 1 de octubre.

Se utilizaba a través del entorno histórico Rabbithole. No debe confundirse con la configuración de aplicaciones MCP o de nodos locales de OS3.

## 🟠 Planificación y grounding

El artículo de ingeniería de Rabbit distingue dos problemas. La planificación determina qué pasos aproximados permiten alcanzar un objetivo. El grounding traduce esa intención a operaciones concretas sobre una página cuya interfaz puede cambiar.

La aproximación descrita combinaba información visual de la página y datos estructurados de su código con un controlador de navegador. El agente podía ajustar su plan conforme descubría nuevos elementos y resultados.

Este esquema conceptual ayuda a entenderlo:

```text
Objetivo del usuario
        |
Plan inicial
        |
Observar página -> seleccionar acción -> comprobar resultado
        ^                                      |
        +-------------- ajustar plan ----------+
```

El bucle no garantiza éxito. Una interfaz desconocida, una página que cambia o una autorización insuficiente pueden impedir que se complete la tarea.

## 🟠 Ejemplo ilustrativo de uso en aquella época

Una solicitud inocua podría haber consistido en buscar documentación pública y devolver sus títulos y fechas, sin iniciar sesión, comprar ni modificar información.

La evaluación correcta sería comprobar los títulos y fechas directamente en los sitios consultados. Una respuesta que suene convincente no demuestra que el navegador haya ejecutado correctamente los pasos.

No presentamos este ejemplo como una ejecución conservada de 2024 ni como una instrucción vigente de acceso a Rabbithole.

## 🟠 De Playground a los agentes posteriores

En noviembre de 2024, Rabbit abrió la beta de Teach Mode. En febrero de 2025 presentó su Android Agent y describió Playground como antecedente de su trabajo sobre navegación generalista. Posteriormente evolucionó hacia DLAM y OS3.

La generación actual utiliza otras interfaces, incluidos nodos propios y aplicaciones conectadas. No hay evidencia en las fuentes consultadas de que el portal histórico LAM Playground deba utilizarse como vía de configuración en diciembre de 2026.

## 🟠 Limitaciones y relevancia técnica

Playground ilustra por qué la ejecución agéntica necesita observaciones posteriores a cada acción, manejo de fallos y verificación independiente del estado final. También plantea riesgos de permisos, datos no confiables en páginas y acciones irreversibles.

Para evaluar un agente de navegador, proponemos empezar por consultas públicas y medir éxito observable, coste, latencia y número de intervenciones. No hemos ejecutado un benchmark histórico de Playground ni conocemos todos los detalles internos del LAM original.

La importancia de este hito está en el cambio de alcance: intentar generalizar la interacción con la web, no en demostrar que el agente podía manejar cualquier página.

## 🟠 Fuentes oficiales y referencias

- [Artículo de ingeniería del 1 de octubre](https://hole.rabbit.tech/blog/a-peek-into-rabbit-s-progress-with-LAM-playground)
- [Anuncio de Teach Mode](https://www.rabbit.tech/newsroom/teach-mode-beta)
- [Android Agent](https://dlam.rabbit.tech/blog/first-look-at-rabbits-Android-agent)
- [Archivo de notas de 2024](https://forum.rabbitcommunity.tech/t/r1-rabbitos-release-notes-2024-archive/14639)
- [Historial](https://www.rabbit.tech/updates)
- [OS3](https://www.rabbit.tech/newsroom/rabbitos-3-launch)
