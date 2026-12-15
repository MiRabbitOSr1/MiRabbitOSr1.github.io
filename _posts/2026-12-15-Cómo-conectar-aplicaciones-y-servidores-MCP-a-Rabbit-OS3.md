---
tags: ["Tecnología y Desarrollo"]
---

Contenido elaborado con asistencia de IA (ChatGPT).

*Verificación documental: 15 de diciembre de 2026. Ejemplos propuestos, no pruebas físicas realizadas. MiRabbitOSr1 es una comunidad no oficial.*

## 🟠 ¿Qué es MCP y por qué nos interesa?

MCP (Model Context Protocol) es un estándar mediante el que una aplicación de IA puede acceder a capacidades que ofrece otro programa. Por ejemplo, un servidor puede ofrecer una herramienta para consultar el estado de un proyecto, buscar registros o recuperar documentación.

En OS3, las aplicaciones conectadas permiten hablar con un servicio sin tener que abrir su interfaz gráfica. Rabbit anunció el 10 de octubre de 2026 la ampliación de esta función a servidores MCP personalizados, locales y remotos. La función continúa en beta.

## 🟠 Antes de conectar nada

Necesitas una cuenta OS3 y al menos un ordenador registrado mediante Rabbit Agent. Selecciona una máquina que controles y que pueda permanecer conectada durante la prueba. Para un servidor remoto necesitarás una dirección HTTPS válida y, cuando proceda, autenticación. Para uno local debes conocer el comando que inicia el programa.

Una conexión MCP no implica que todas sus operaciones sean seguras. Inspecciona la lista de herramientas y limita los permisos de la cuenta del servicio. Empieza por una conexión de lectura, con datos ficticios.

## 🟠 Conectar una aplicación disponible en el catálogo

1. Abre [OS3](https://os3.rabbit.tech/) y entra en Settings → Connected apps.
2. Selecciona el ordenador que alojará la conexión si tienes varios.
3. Busca el servicio en Add an app (por ejemplo, GitHub o Notion).
4. Utiliza Connect y completa la autenticación que solicite el servicio.
5. Comprueba que aparece en Your apps y revisa Settings → Permissions.

Las credenciales de esta conexión se guardan en la máquina seleccionada, según la documentación de Rabbit. No son las mismas que las claves de los modelos configuradas en API keys.

## 🟠 Servidor MCP remoto propio

En Connected apps, utiliza Add your own y asigna un nombre descriptivo. Selecciona la modalidad At an address. Introduce el endpoint HTTPS proporcionado por tu servidor MCP; no basta con la página principal de su web. Elige la autenticación que corresponda: página de inicio de sesión o clave API.

Ejemplo ilustrativo de dirección (no es un servidor disponible):

```text
https://mcp.example.com/mcp
```

Comprueba que el transporte y el método de autenticación son compatibles con OS3. Rabbit no documenta en detalle todas las variantes de transporte ni de autenticación para cada implementación, por lo que no se debe asumir compatibilidad universal.

## 🟠 Servidor MCP local

Selecciona On this computer en Add your own. Introduce el comando real de arranque del programa instalado en ese nodo. Por ejemplo, si has preparado y revisado tu propio servidor Python, el comando podría tener esta forma:

```text
python /ruta/absoluta/servidor_mcp.py
```

Es un ejemplo de estructura, no un script incluido con Rabbit. Utiliza el intérprete del entorno virtual que corresponda y comprueba previamente el arranque en terminal. El flujo local no solicita un inicio de sesión desde OS3; cualquier autorización adicional depende del programa. No incluyas secretos en los argumentos ni ejecutes paquetes desconocidos para descubrir qué hacen.

## 🟠 Prueba de aceptación

Pide: «Usa la conexión de pruebas para enumerar los proyectos de ejemplo. No crees, elimines ni modifiques nada». Compara la respuesta con el servicio original. Repite con una consulta distinta y verifica que la conexión se utiliza realmente, no que el modelo inventa resultados.

## 🟠 Diagnóstico y retirada

Si la aplicación no aparece, comprueba el nodo seleccionado. Si el servicio devuelve errores, revisa su disponibilidad, dirección, autorización y registro de eventos. Si falla el inicio de sesión remoto, prueba la opción Sign in on this computer que documenta Rabbit.

Desactiva la conexión cuando no la necesites. Eliminarla retira su configuración y credencial guardada en el ordenador; revoca además la autorización en el servicio de origen si corresponde. Una desconexión no deshace acciones realizadas previamente. Para operaciones que carezcan de interfaz directa, OS3 puede utilizar DLAM con autorización, pero es un mecanismo diferente.

## 🟠 Límites

Un servidor MCP puede devolver instrucciones maliciosas, datos erróneos o herramientas con efectos secundarios. No permitas que un texto recuperado amplíe por sí solo el alcance autorizado. Mantén un registro de qué herramientas has autorizado y evita tareas críticas o desatendidas mientras OS3 siga siendo experimental.

## 🟠 Fuentes oficiales y documentación técnica

- [Rabbit: aplicaciones conectadas](https://www.rabbit.tech/support/article/os3-connected-apps)
- [Rabbit: anuncio de octubre de 2026](https://forum.rabbitcommunity.tech/t/os3-just-levelled-up/15955)
- [Rabbit: términos de uso](https://www.rabbit.tech/terms-of-use)
- [Especificación oficial MCP](https://modelcontextprotocol.io/)
