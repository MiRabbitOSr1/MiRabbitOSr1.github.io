---
tags: ["Tecnología y Desarrollo"]
---

Contenido elaborado con asistencia de IA (ChatGPT).

*Verificación documental: 15 de diciembre de 2026. Ejemplos propuestos, no pruebas físicas realizadas. MiRabbitOSr1 es una comunidad no oficial.*

Creations permite añadir pequeñas aplicaciones de pantalla completa al r1 sin sustituir el firmware. Podemos crear utilidades, contadores y juegos, utilizando OS3 o nuestros propios archivos web.

## 🟠 Qué necesitamos

Para generar una Creation con OS3, prepara una cuenta, un modelo disponible y un ordenador conectado mediante Rabbit Agent que permanezca en línea durante el trabajo. Si quieres que OS3 la publique e instale, vincula también un r1. Desactiva Retro Mode si la petición comienza en el dispositivo.

## 🟠 Crear una aplicación con OS3

Abre la tarjeta Creations del r1 y toca Create with Intern, o solicita una Creation desde el navegador. Aunque el botón mantiene la denominación Intern, el trabajo lo realiza OS3.

Ejemplo de especificación:

> Crea un contador de sesiones de práctica musical para r1. Debe mostrar un número grande, permitir aumentarlo mediante un botón táctil y reiniciarlo tras confirmación. Usa un diseño de alto contraste para 240 × 282 píxeles. No necesita cuentas, red ni datos personales. Antes de publicar, indícame qué archivos se han creado.

Antes de construir y alojar la aplicación, OS3 solicita autorización para publicarla en una URL pública e instalarla en el r1. Si no quieres publicar, pide que te entregue los archivos para revisarlos y alojarlos por tu cuenta. No incluyas información privada: cualquiera que disponga de la URL puede acceder a la Creation.

## 🟠 Crear una aplicación manualmente

El repositorio oficial [creations-sdk](https://github.com/rabbit-hmi-oss/creations-sdk) incluye una demostración de las funciones del dispositivo y un generador de QR. La documentación todavía es limitada, de modo que no asumimos que cualquier API web o periférico esté disponible sin probarlo.

Para empezar, podemos utilizar HTML, CSS y JavaScript básicos. Guarda este ejemplo original como index.html:

```html
<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Contador r1</title>
  <style>
    body { margin: 0; background: #171717; color: white;
      font: 16px system-ui; text-align: center; padding: 12px; }
    output { display: block; font-size: 64px; margin: 12px; }
    button { padding: 10px 16px; background: #ff6a00;
      color: #141414; border: 0; border-radius: 6px; }
  </style>
</head>
<body>
  <h1>Sesiones</h1>
  <output id="count">0</output>
  <button id="add">+1</button>
  <script>
    let n = 0;
    const count = document.getElementById('count');
    document.getElementById('add').onclick = () => {
      count.textContent = String(++n);
    };
  </script>
</body>
</html>
```

El contador es voluntariamente efímero: vuelve a cero al recargar la página. Sirve para comprobar el diseño y la entrada táctil, no para demostrar almacenamiento persistente ni integración con el botón físico.

Prueba el HTML desde un navegador, con una ventana pequeña, y comprueba que los controles son legibles y accesibles. Para utilizar sensores o entradas propias del r1, consulta el plugin-demo oficial y valida cada capacidad de forma aislada.

## 🟠 Alojar e instalar

Sube únicamente los archivos web revisados a un alojamiento HTTPS de tu elección, como GitHub Pages. No incluyas claves privadas en JavaScript: los usuarios pueden inspeccionar el código publicado.

Utiliza el generador de QR del SDK y completa los campos que solicite con la dirección y los metadatos de tu aplicación. En el r1, abre Creations → Create → Add via QR code y escanea el código. También puedes instalar aplicaciones de la pestaña pública o visitar la galería oficial.

## 🟠 Límites del dispositivo

- Pantalla vertical de 240 × 282 píxeles.
- Recursos de procesamiento y almacenamiento limitados.
- Una Creation activa simultáneamente.
- Aplicaciones formadas por archivos web; no disponen de un backend propio en el alojamiento de Rabbit.

Si necesitas un servidor, utiliza uno externo con su propia autenticación. No presupongas que el navegador del r1 admite todas las APIs de un navegador de escritorio.

## 🟠 Actualizar, compartir y eliminar

Las Creations publicadas mediante OS3 aparecen en Settings → r1 → Creations. Si pides una actualización, OS3 genera una nueva dirección, mantiene los datos guardados en tu dispositivo según su documentación y no sustituye automáticamente la versión que otras personas instalaron.

Eliminar la aplicación del r1 no retira su copia publicada. Al cerrar la cuenta Rabbit elimina las Creations que alojó para ti, incluidas versiones anteriores. Si quieres controlar el ciclo de vida de una aplicación pública, conserva el código, versión y alojamiento por separado.

## 🟠 Pruebas recomendadas

Comprueba instalación mediante QR, carga, entrada táctil, dimensiones, ausencia de errores y consumo de recursos. Si usas red o sensores, prueba permisos y comportamiento cuando no están disponibles. Este ejemplo HTML no se ha ejecutado físicamente en un r1.

## 🟠 Fuentes oficiales y referencias

- [Guía de Creations](https://dlam.rabbit.tech/support/article/how-to-use-r1-creations)
- [SDK oficial](https://github.com/rabbit-hmi-oss/creations-sdk)
- [Galería](https://www.rabbit.tech/creations)
- [Rabbit Agent](https://www.rabbit.tech/support/article/rabbit-agent)
- [Precios](https://www.rabbit.tech/support/article/os3-pricing)
