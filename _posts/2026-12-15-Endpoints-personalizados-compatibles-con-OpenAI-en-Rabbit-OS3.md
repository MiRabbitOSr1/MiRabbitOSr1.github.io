---
tags: ["Tecnología y Desarrollo"]
---

Contenido elaborado con asistencia de IA (ChatGPT).

*Verificación documental: 15 de diciembre de 2026. Ejemplos propuestos, no pruebas físicas realizadas. MiRabbitOSr1 es una comunidad no oficial.*

## 🟠 ¿En qué se diferencia de BYOK y Local model?

OS3 permite registrar un proveedor integrado, utilizar un modelo alojado en un nodo o señalar un proveedor personalizado que implemente una API compatible con OpenAI. Esta última opción es interesante cuando ya existe un gateway de modelos o un servicio de inferencia que queremos reutilizar.

La compatibilidad con el formato de una API no significa que todos los modelos soporten las mismas herramientas, contexto, imágenes o razonamiento. Verifica estas características por separado.

## 🟠 Preparación

Necesitas la URL base real del servicio, una credencial con permisos mínimos si exige autenticación y al menos un identificador de modelo disponible. Si el servicio solo escucha en localhost dentro de un ordenador registrado, considera la modalidad Local model en vez de publicar su puerto.

Ejemplo de referencia (dirección ficticia):

```text
https://inferencia.example.com/v1
```

No uses literalmente esa dirección. Consulta la documentación de tu servicio para saber si necesita el sufijo /v1 u otra ruta base.

## 🟠 Comprobar la API antes de registrarla

Desde un equipo autorizado, consulta el listado de modelos. El siguiente ejemplo Bash presupone una clave ya cargada de forma segura en la variable de entorno MODEL_API_KEY:

```bash
BASE_URL='https://inferencia.example.com/v1'
curl -sS --fail-with-body --max-time 30 \
  -H "Authorization: Bearer ${MODEL_API_KEY}" \
  "${BASE_URL}/models"
```

Ajusta el encabezado si el proveedor documenta otro mecanismo. No escribas la clave real en el historial de terminal ni en el repositorio. Un listado correcto demuestra conectividad y autorización, no compatibilidad completa con OS3.

Para verificar la generación, prueba una petición mínima de acuerdo con la API de tu proveedor. No supongas que todos los endpoints implementan todas las rutas de OpenAI.

## 🟠 Registrar el proveedor

1. En OS3 abre Settings → API keys y elige Custom model.
2. Si ya hay claves, utiliza Add provider.
3. Selecciona Custom provider e introduce la dirección de tu API y los datos de autenticación que solicite la interfaz.
4. Registra la clave y comprueba el modelo que aparece disponible.
5. Asigna el proveedor y el modelo al nivel Small o Standard y verifica la respuesta.

Rabbit verifica las claves y exige que los permisos permitan consultar modelos y utilizarlos. Para un proveedor personalizado, comprueba la lista y los campos que ofrece la interfaz vigente. La configuración de imágenes puede requerir otro modelo.

## 🟠 Errores habituales

| Error orientativo | Qué revisar |
|---|---|
| 401 o 403 | Credencial y permisos. |
| 404 | URL base, ruta y modelo. |
| 429 | Cuotas, límites o saldo. |
| Error TLS | Nombre del servidor y certificado; no desactives la validación. |
| Timeout | Red, latencia y capacidad de inferencia. |
| Herramientas no ejecutadas | Soporte real de llamadas a herramientas y formato de respuestas. |

Un proxy puede transformar los errores originales. Revisa sus logs sin incluir tokens ni contenido privado.

## 🟠 Seguridad y coste

Utiliza HTTPS en servicios remotos y restringe las credenciales. Configura límites de gasto en el proveedor. Al rotar una clave, registra la nueva, actualiza ambos niveles y comprueba el funcionamiento antes de revocar la anterior. Con un proveedor propio, el coste de inferencia corre por tu cuenta; una suscripción previa de Rabbit debe gestionarse por separado.

Esta guía no documenta una API privada de OS3: describe el uso de una API de inferencia propia mediante la opción oficialmente soportada.

## 🟠 Fuentes oficiales y documentación técnica

- [Rabbit: BYOK y Custom provider](https://www.rabbit.tech/support/article/dlam-byok)
- [Rabbit: planes](https://www.rabbit.tech/support/article/os3-pricing)
- [Rabbit: descripción de OS3](https://www.rabbit.tech/support/article/rabbitos-3)
- [Referencia de API OpenAI](https://platform.openai.com/docs/api-reference)
