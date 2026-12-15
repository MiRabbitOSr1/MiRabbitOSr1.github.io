---
tags: ["Tecnología y Desarrollo"]
---

Contenido elaborado con asistencia de IA (ChatGPT).

*Verificación documental: 15 de diciembre de 2026. Ejemplos propuestos, no pruebas físicas realizadas. MiRabbitOSr1 es una comunidad no oficial.*

## 🟠 Del DLAM original a OS3

DLAM es la capacidad de utilizar la interfaz de un ordenador cuando el objetivo no se puede resolver adecuadamente por terminal o por una aplicación conectada. El DLAM independiente está siendo retirado: en el entorno actual forma parte de OS3 y emplea la configuración de modelos de la cuenta.

No hay que seguir automáticamente el tutorial de febrero de 2026 que exigía conectar el r1 por USB y entrar en el antiguo portal DLAM. Aquella guía documentaba otra etapa del producto.

## 🟠 Requisitos y preparación

- Cuenta OS3 y un ordenador compatible registrado mediante Rabbit Agent.
- Conexión activa a Internet y una sesión gráfica disponible cuando la tarea requiera pantalla.
- Modelo configurado en la cuenta y acceso suficiente para la tarea.
- Una aplicación de prueba sin documentos sensibles.

En un Mac, Rabbit Agent necesita autorización de accesibilidad y de captura de pantalla y audio del sistema para operar gráficamente. Revisa los permisos del nodo desde Rabbit agents. En otros sistemas, comprueba los requisitos de su sesión gráfica sin cambiar la configuración de seguridad de forma indiscriminada.

## 🟠 Primera interacción con la pantalla

1. Abre OS3 y comprueba el estado del nodo.
2. Desde Settings → Permissions configura el nivel de confirmación apropiado.
3. Abre una aplicación inocua en el ordenador, como una calculadora.
4. Solicita una tarea acotada: «En el ordenador de pruebas, abre la calculadora y comprueba mediante su interfaz gráfica el resultado de 23 × 17. No cambies ajustes ni abras otros programas».
5. Supervisa las acciones y compara el resultado con 391.

El sistema decide cómo resolver las tareas; una solicitud explícita de uso gráfico ayuda a distinguir esta prueba de un cálculo que el modelo puede hacer directamente. No des por demostrada la operación de pantalla solo porque aparezca el número correcto.

## 🟠 Elegir el mecanismo adecuado

| Necesidad | Vía preferible |
|---|---|
| Leer un archivo de texto | Terminal o herramienta de archivos. |
| Consultar un servicio que ofrece un conector | Aplicación conectada. |
| Interactuar con una aplicación sin API disponible | DLAM, cuando sea viable. |
| Repetir un procedimiento con criterios concretos | Skill revisada o automatización convencional. |

La interfaz gráfica resulta sensible a cambios de resolución, idioma, ventanas emergentes y versiones del programa. Para operaciones reproducibles es mejor utilizar interfaces estructuradas siempre que existan.

## 🟠 Permisos y control de efectos

Utiliza cuentas y archivos de prueba. Define qué aplicación se puede abrir, qué datos se pueden leer y qué cambios están permitidos. No concedas autorización general de administrador a un agente para superar un diálogo de permisos.

Antes de aceptar un envío, una compra, una publicación o un borrado, comprueba el contenido y el destinatario. Los errores de identificación visual pueden provocar acciones distintas de las esperadas. OS3 sigue en beta y Rabbit no lo destina a operaciones críticas o sin supervisión.

## 🟠 Resolución de problemas

Si no se ve la pantalla, comprueba la sesión y los permisos del sistema. Si el ordenador se suspende, la ejecución puede interrumpirse. Si el modelo se confunde, reduce la tarea a un objetivo observable y revisa cada cambio. Si una aplicación dispone de API, considera usarla en vez de insistir con clics.

## 🟠 ¿Qué ocurre con DLAM Shortcuts?

En febrero de 2026 se introdujeron instrucciones guardadas para procedimientos repetitivos, con nombre, descripción y cuerpo. En OS3 las capacidades reutilizables se agrupan alrededor de Skills y otras funciones del sistema. No hemos confirmado que todos los shortcuts antiguos se importen automáticamente; conserva sus instrucciones y recrea el procedimiento de forma controlada cuando haga falta.

## 🟠 Fuentes oficiales y documentación técnica

- [Rabbit: configuración actual de nodos](https://www.rabbit.tech/support/article/rabbit-agent)
- [Rabbit: BYOK y retirada de DLAM independiente](https://www.rabbit.tech/support/article/dlam-byok)
- [Rabbit: guía del r1](https://www.rabbit.tech/r1-user-guide)
- [Rabbit: anuncio histórico de DLAM Shortcuts](https://www.rabbit.tech/blog/introducing-dlam-shortcuts)
- [Rabbit: términos de uso](https://www.rabbit.tech/terms-of-use)
