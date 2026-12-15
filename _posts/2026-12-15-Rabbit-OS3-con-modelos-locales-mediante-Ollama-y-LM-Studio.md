---
tags: ["Tecnología y Desarrollo"]
---

Contenido elaborado con asistencia de IA (ChatGPT).

*Verificación documental: 15 de diciembre de 2026. Ejemplos propuestos, no pruebas físicas realizadas. MiRabbitOSr1 es una comunidad no oficial.*

OS3 admite modelos servidos desde un ordenador conectado. Esto puede ser interesante para quienes ya disponen de una máquina de inferencia. Esta guía describe una configuración de referencia: no se ha probado físicamente con un r1 en esta revisión.

## 🟠 Arquitectura

```text
r1 / navegador
      |
     OS3
      |
Rabbit Agent (ordenador conectado)
      |
Servidor de inferencia local
```

La inferencia puede hacerse en el ordenador, pero OS3 continúa utilizando servicios de Rabbit. No equivale a un asistente completamente desconectado de Internet.

## 🟠 Requisitos

Un nodo registrado en OS3, un servidor de modelos funcionando en ese equipo, memoria suficiente para el modelo escogido y el identificador real del modelo. No hace falta exponer el servidor de inferencia directamente a Internet si el agente puede alcanzarlo en local.

## 🟠 Ejemplo con Ollama

Instala Ollama desde su [documentación oficial](https://docs.ollama.com/) y arranca su servicio mediante el procedimiento de tu sistema. Si no está ya en ejecución, puedes usar `ollama serve`.

Comprueba los modelos y el servicio desde la misma máquina:

```bash
ollama list
curl http://127.0.0.1:11434/api/tags
```

Escoge un modelo que aparezca en la lista. Si no tienes ninguno, descarga uno compatible con tus recursos desde el catálogo oficial. No confundas el nombre del archivo con el identificador del modelo.

## 🟠 Ejemplo con LM Studio

Descarga un modelo compatible y arranca el servidor local de LM Studio. En la interfaz comprueba su dirección y el identificador del modelo. Por ejemplo, si el servidor utiliza el puerto 1234:

```bash
curl http://127.0.0.1:1234/v1/models
```

Ajusta puerto y autenticación si has cambiado los valores del servidor. Consulta la [documentación de LM Studio](https://lmstudio.ai/docs).

## 🟠 Registrar el modelo en OS3

1. Verifica que el agente del equipo está conectado.
2. En Settings → API keys selecciona Custom model y Local model.
3. Elige el nodo, la dirección local que corresponda al servidor y el identificador exacto. Usa los valores ofrecidos por OS3 cuando coincidan con tu configuración.
4. Si el servidor exige autenticación, introduce su clave en el campo previsto.
5. Verifica la conexión y asigna el modelo a Small o Standard según proceda.

Las direcciones de ejemplo son para las comprobaciones del servidor; utiliza en OS3 el formato de endpoint que solicite su interfaz.

## 🟠 Diagnóstico básico

- **Conexión rechazada:** comprueba que el servicio está activo, dirección y puerto.
- **Modelo desconocido:** consulta la lista devuelta por el servidor.
- **Falta de memoria o respuesta lenta:** prueba un modelo o cuantización más pequeños.
- **Herramientas no funcionan:** comprueba que el modelo admite las capacidades que requiere el agente.
- **El nodo no responde:** revisa Rabbit Agent, red y suspensión del equipo.

No abras el puerto 11434 o 1234 a Internet sin autenticación y controles de acceso adecuados. Si trabajas con Docker, recuerda que loopback dentro de un contenedor no identifica necesariamente el mismo servicio del host.

## 🟠 Prueba de aceptación

Empieza con una consulta simple y observa el proceso de inferencia en el ordenador. Después prueba una tarea de lectura con datos ficticios. Registra el tiempo, uso de memoria y fallos. El hecho de recibir texto no garantiza que las herramientas agénticas funcionen correctamente.

Una configuración local puede reducir costes por token, pero requiere hardware, electricidad y mantenimiento.

## 🟠 Fuentes oficiales y documentación técnica

- [Modelos locales y BYOK](https://www.rabbit.tech/support/article/dlam-byok)
- [Rabbit Agent](https://www.rabbit.tech/support/article/rabbit-agent)
- [Ollama](https://docs.ollama.com/)
- [LM Studio](https://lmstudio.ai/docs)
- [Privacidad](https://www.rabbit.tech/privacy-policy)
