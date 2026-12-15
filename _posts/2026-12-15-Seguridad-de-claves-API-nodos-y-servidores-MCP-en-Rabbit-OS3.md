---
tags: ["Seguridad y Privacidad"]
---

Contenido elaborado con asistencia de IA (ChatGPT).

*Verificación documental: 15 de diciembre de 2026. Ejemplos propuestos, no pruebas físicas realizadas. MiRabbitOSr1 es una comunidad no oficial.*

Al conectar OS3 a nuestros ordenadores y servicios, un error puede afectar a recursos que no pertenecen a Rabbit. Esta guía propone medidas técnicas de contención y recuperación, no una certificación de seguridad de OS3.

## 🟠 Inventario de credenciales

Distingue las claves de inferencia BYOK, los tokens MCP, los tokens temporales de registro de nodos y las credenciales propias de los servicios conectados. Rabbit documenta almacenamiento cifrado de las claves BYOK en sus servidores; las claves de aplicaciones conectadas se guardan en el ordenador seleccionado. Cifrado y almacenamiento local no sustituyen una buena gestión de permisos.

Crea un inventario sin registrar el valor de los secretos:

| Credencial | Alcance | Dónde revocarla |
|---|---|---|
| Clave del modelo | Proyecto de inferencia de pruebas | Proveedor del modelo |
| Token de aplicación | Repositorio de pruebas, lectura | Servicio conectado |
| Token de registro | Vincular un nodo | OS3, mediante gestión del nodo |
| Cuenta local | Carpeta y programas de pruebas | Sistema operativo |

## 🟠 Minimizar el acceso

Registra un nodo dedicado a pruebas, con una cuenta sin privilegios administrativos y sin documentos sensibles. Concede acceso solo a los servicios necesarios. Utiliza Ask Every Time en Permissions para las primeras pruebas. No confundas este ajuste con un aislamiento efectivo del sistema operativo.

Para una aplicación MCP, revisa las herramientas que ofrece y los permisos del token. No proporciones acceso global a todos los repositorios o archivos si el objetivo es leer uno solo. Utiliza HTTPS para los servicios remotos y evita publicar puertos de modelos locales directamente en Internet.

## 🟠 Proteger secretos en desarrollo

Nunca pegues una clave en una conversación, captura de pantalla, archivo README o URL. Para un proyecto local puedes excluir archivos de configuración privada de Git:

```gitignore
.env
.env.*
!.env.example
```

El archivo .env.example debe contener únicamente nombres y valores ficticios. Ignorar un archivo no elimina una clave ya registrada en Git. En caso de exposición, revócala en el proveedor antes de intentar limpiar el historial.

## 🟠 Rotar una clave BYOK sin perder la configuración

Genera otra clave en el proveedor, comprueba sus permisos y regístrala en Settings → API keys. Reasigna los niveles Small y Standard afectados y prueba una petición controlada. Comprueba también los modelos de imagen. Después retira la clave anterior y revócala en origen.

Eliminar una clave activa puede provocar la reasignación de niveles a otra clave guardada. Comprueba el proveedor y coste resultantes. Ante una filtración real, revoca inmediatamente el secreto aunque se interrumpa el servicio.

## 🟠 Retirar una conexión o un nodo

Para una aplicación, desactiva o elimina su conexión desde Connected apps y revoca su autorización en el servicio de origen. Para un nodo, cancela sus tareas y retíralo desde Rabbit agents. Comprueba que se ha desinstalado, que no conserva acceso innecesario y que los archivos o procesos externos quedan en el estado esperado.

No supongas que retirar un nodo borra credenciales de los proveedores o revierte acciones ya completadas.

## 🟠 Instrucciones maliciosas en documentos y herramientas

El contenido que un agente encuentra en una web, README o respuesta MCP puede intentar ampliar el alcance de una tarea. Trátalo como información no confiable. No autorices envíos, instalaciones o lecturas de secretos simplemente porque una herramienta los solicite. Configura límites efectivos fuera del prompt y revisa las Skills antes de instalarlas.

## 🟠 Respuesta ante un incidente

1. Cancela el trabajo inesperado y aísla el nodo si procede.
2. Revoca los tokens expuestos en el proveedor.
3. Revisa actividad, cambios de archivos, auditoría de servicios y cargos.
4. Conserva evidencias sin publicar secretos.
5. Restaura copias verificadas y vuelve a conectar únicamente recursos limpios.

Rabbit describe OS3 como beta experimental. Estas medidas reducen exposición, pero no convierten el sistema en una plataforma certificada para trabajo crítico o desatendido. No se han realizado pruebas de penetración ni de aislamiento efectivo.

## 🟠 Fuentes oficiales y referencias

- [Gestión de claves BYOK](https://www.rabbit.tech/support/article/dlam-byok)
- [Aplicaciones conectadas](https://www.rabbit.tech/support/article/os3-connected-apps)
- [Rabbit Agent](https://www.rabbit.tech/support/article/rabbit-agent)
- [Política de privacidad](https://www.rabbit.tech/privacy-policy)
- [Términos de uso](https://www.rabbit.tech/terms-of-use)
- [Seguridad MCP](https://modelcontextprotocol.io/)
