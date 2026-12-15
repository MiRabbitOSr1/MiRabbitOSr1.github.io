---
tags: ["Tecnología y Desarrollo"]
---

Contenido elaborado con asistencia de IA (ChatGPT).

*Verificación documental: 15 de diciembre de 2026. MiRabbitOSr1 es una comunidad no oficial. Ejemplos ilustrativos, no pruebas físicas realizadas.*

*Acontecimiento histórico: 20 y 27 de febrero de 2026.*

Tras presentar DLAM en enero, Rabbit abordó un problema habitual de los agentes: repetir un procedimiento conocido sin tener que explicar todos sus pasos cada vez. Las notas del 20 de febrero anunciaron Shortcuts; el 27 de febrero se publicó un artículo dedicado a su configuración.

## 🟠 Qué era un shortcut

Un shortcut permitía guardar instrucciones reutilizables para DLAM. Incluía nombre, descripción y cuerpo. El agente podía aplicar el procedimiento cuando lo consideraba pertinente, sin depender de una coincidencia textual exacta.

Esto lo diferenciaba de un comando de terminal convencional: el reconocimiento de intención y la ejecución seguían dependiendo de un modelo.

## 🟠 Configuración histórica

El flujo documentado en febrero requería conectar el r1 por USB, iniciar sesión en el portal DLAM y abrir sus ajustes. Allí se creaba un procedimiento y se guardaban sus instrucciones. Tras recargar la interfaz, el shortcut estaba disponible.

El portal y el mecanismo de conexión descritos pertenecen a la versión de febrero; no son los pasos recomendados para OS3 en diciembre.

## 🟠 Ejemplo de especificación

Una buena descripción no solo indica qué hacer, sino qué no hacer. Proponemos este ejemplo original para un trabajo de documentación:

```text
Nombre: inventario de notas
Descripción: enumerar documentos de una carpeta de pruebas.
Instrucciones:
- Pedir la ruta si no se ha indicado.
- Abrir únicamente la carpeta autorizada.
- Identificar los títulos de los documentos.
- Mostrar un resumen ordenado.
- No editar, publicar ni eliminar archivos.
- Detenerse ante cualquier petición de acceso adicional.
```

Antes de reutilizarlo, comprobaríamos el comportamiento con una carpeta vacía, otra con varios documentos y una ruta inexistente. Los casos de error importan tanto como el escenario ideal.

## 🟠 Repetibilidad frente a determinismo

Un prompt guardado reduce el esfuerzo de formular instrucciones, pero no garantiza una secuencia idéntica en cada ejecución. El estado del escritorio, la versión de una aplicación y las decisiones del modelo pueden cambiar el resultado.

Si una tarea necesita garantías fuertes de repetibilidad, considera una API o un script convencional con entradas y salidas definidas. El agente puede asistir en su preparación, sin reemplazar sus pruebas.

## 🟠 De Teach Mode a Skills

Teach Mode utilizaba demostraciones; Shortcuts empleaba instrucciones guardadas. OS3 añade mecanismos de capacidades reutilizables mediante Skills. Son aproximaciones relacionadas, pero sus formatos y permisos no son necesariamente intercambiables.

No hemos encontrado confirmación de una migración automática de todos los Shortcuts históricos a Skills. Conserva sus instrucciones y revisa sus dependencias antes de recrearlos.

Este artículo reconstruye el anuncio, no demuestra que los shortcuts históricos sigan ejecutándose.

## 🟠 Fuentes oficiales y referencias

- [Artículo original del 27 de febrero](https://dlam.rabbit.tech/blog/introducing-dlam-shortcuts)
- [Notas del 20 de febrero](https://forum.rabbitcommunity.tech/t/rabbitos-release-notes/40)
- [Teach Mode](https://www.rabbit.tech/newsroom/teach-mode-beta)
- [OS3 actual](https://www.rabbit.tech/support/article/rabbitos-3)
