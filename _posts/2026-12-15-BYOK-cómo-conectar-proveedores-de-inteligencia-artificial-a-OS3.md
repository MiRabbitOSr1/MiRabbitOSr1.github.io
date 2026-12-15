---
tags: ["Tecnología y Desarrollo"]
---

Contenido elaborado con asistencia de IA (ChatGPT).

*Verificación documental: 15 de diciembre de 2026. Ejemplos propuestos, no pruebas físicas realizadas. MiRabbitOSr1 es una comunidad no oficial.*

BYOK (Bring Your Own Key) permite elegir el proveedor que se utiliza para la inferencia de OS3. No es lo mismo que iniciar sesión en un chatbot ni que transferir una suscripción de ese servicio.

## 🟠 Modalidades

- **Rabbit-hosted model:** Rabbit gestiona la selección y facturación del modelo.
- **Custom model:** el usuario configura su proveedor, un servidor propio o un modelo local.

Comprueba la lista de proveedores en la interfaz. Entre los documentados están OpenAI, Anthropic, Google Gemini, OpenRouter y otros servicios. La lista puede cambiar.

## 🟠 Preparar una clave

Crea una clave de API en el proveedor elegido, con acceso solo a las operaciones necesarias. Configura límites de gasto en el proveedor si ofrece esta posibilidad. No pegues la clave en una conversación ni en un fichero público.

En OS3 abre Settings → API keys, elige Custom model y registra el proveedor desde la opción de añadir una clave. La interfaz verificará la credencial antes de almacenarla.

## 🟠 Elegir los modelos

OS3 distingue los niveles Small y Standard. Puedes asignar modelos o proveedores distintos a cada uno. Empieza con un modelo compatible y relativamente económico para operaciones sencillas y otro capaz de seguir instrucciones y usar herramientas para tareas más complejas. Cuando un proveedor ofrezca ajuste de razonamiento, conserva el valor predeterminado hasta tener mediciones propias.

No selecciones un modelo solo por aparecer en la lista: comprueba que cumple los requisitos de tus tareas. Las capacidades de imagen se configuran aparte cuando son necesarias.

## 🟠 Prueba de aceptación

1. Envía una petición de texto sencilla.
2. Verifica que el modelo seleccionado responde.
3. Revisa el consumo en el panel del proveedor.
4. Si vas a emplear herramientas, prueba una tarea reversible y comprueba el resultado real.
5. Repite la misma prueba con otro modelo antes de cambiar permanentemente.

Anota proveedor, modelo, coste, latencia y errores. Evita comparar resultados de tareas diferentes como si fueran un benchmark equivalente.

## 🟠 Rotar credenciales

Registra la clave nueva, reasigna los niveles que usaban la anterior y prueba la conexión. Retira después la clave vieja de OS3 y revócala en el proveedor si ya no se utiliza.

La clave registrada se muestra enmascarada. Según Rabbit, las claves BYOK se guardan cifradas en sus servidores; esto no las convierte en secretos exclusivamente locales.

## 🟠 Facturación y límites

Con Custom model, Rabbit no factura la inferencia del modelo, pero el proveedor sí puede cobrarla. Una suscripción activa del modelo alojado puede seguir renovándose aunque cambies a BYOK: revisa Billing y cancélala si no la necesitas.

Si recibes errores, comprueba saldo, permisos de la clave y modelo seleccionado. No generes claves nuevas repetidamente sin identificar la causa.

## 🟠 Fuentes oficiales y documentación técnica

- [Configuración BYOK](https://www.rabbit.tech/support/article/dlam-byok)
- [Planes y facturación](https://www.rabbit.tech/support/article/os3-pricing)
- [Condiciones de uso](https://www.rabbit.tech/terms-of-use)
