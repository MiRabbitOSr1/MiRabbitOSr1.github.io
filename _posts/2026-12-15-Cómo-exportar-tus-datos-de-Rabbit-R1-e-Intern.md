---
tags: ["Seguridad y Privacidad"]
---

Contenido elaborado con asistencia de IA (ChatGPT).

*Verificación documental: 15 de diciembre de 2026. Ejemplos propuestos, no pruebas físicas realizadas. MiRabbitOSr1 es una comunidad no oficial.*

Si conservabas notas, fotografías o trabajos de Intern en el antiguo Rabbithole, el cambio de portal puede hacer que ya no los encuentres en una página web. Rabbit ofrece una exportación descargable desde OS3.

## 🟠 Preparar la recuperación

Necesitas acceso a la cuenta original y espacio suficiente en un ordenador. No compres una suscripción para exportar: Rabbit indica que no hace falta configurar un modelo ni aportar una clave API.

En la guía de soporte se explica cómo recuperar el Journal y los trabajos de Intern. La política de privacidad vigente añade que existen dos alcances:

- **All data:** conjunto de datos de OS3 y r1.
- **Only r1 data:** material del dispositivo e Intern, excluyendo las conversaciones según la política.

Si necesitas conservar también conversaciones, elige el alcance completo. Comprueba el manifiesto y no deduzcas que una exportación parcial contiene todo.

## 🟠 Solicitar el archivo

Accede a [OS3](https://os3.rabbit.tech/) con la cuenta original. En Settings → Account, abre Data export y solicita el alcance apropiado. Puedes regresar a esa pantalla cuando se haya preparado el ZIP. Solo se admite una exportación activa a la vez.

El archivo preparado permanece disponible siete días. Si caduca el enlace de descarga, solicita uno nuevo desde la pantalla de cuenta mientras el archivo siga disponible.

## 🟠 Qué buscar al descargar

El fabricante documenta entradas de Journal agrupadas temporalmente, sus archivos asociados y trabajos de Intern con artefactos y versiones. El manifiesto permite identificar los elementos incluidos.

Descomprime el ZIP en una carpeta nueva. Comprueba que se abren las grabaciones, fotos y documentos importantes y que encuentras las tareas esperadas. La galería pública de Creations es una selección, no un sustituto de la exportación.

## 🟠 Verificar el archivo sin modificarlo

En GNU/Linux puedes comprobar la estructura ZIP mediante:

```bash
unzip -t archivo-rabbit.zip
sha256sum archivo-rabbit.zip
```

En PowerShell:

```powershell
Get-FileHash .\archivo-rabbit.zip -Algorithm SHA256
Expand-Archive -LiteralPath .\archivo-rabbit.zip -DestinationPath .\rabbit-export-revision
```

Sustituye el nombre por el de tu descarga y utiliza un directorio de destino nuevo. La prueba ZIP detecta problemas de integridad del contenedor; el hash permite identificar copias idénticas. Ninguno demuestra que Rabbit incluyera todos los datos esperados.

## 🟠 Lista de comprobación antes de dar por concluida la exportación

- Revisar fechas y alcance del manifiesto.
- Abrir una muestra de cada tipo de archivo.
- Comprobar versiones de los trabajos de Intern.
- Conservar una copia cifrada en otra ubicación.
- No publicar el ZIP ni sus enlaces temporales.

Si faltan datos, verifica la cuenta y el alcance y contacta con soporte describiendo las categorías ausentes. No envíes la exportación completa salvo que sea necesario y exista un canal adecuado.

## 🟠 Exportar no equivale a borrar

La descarga es una copia. Limpiar una conversación, eliminar todos los datos conservando la cuenta y cerrar la cuenta son operaciones distintas. La exportación tampoco retira permisos de aplicaciones o elimina archivos de los nodos.

Si tu objetivo es dejar de usar Rabbit, verifica la copia antes de ejecutar cualquier acción irreversible. Este artículo cubre la recuperación; las operaciones de eliminación requieren su propia revisión de consecuencias.

## 🟠 Fuentes oficiales y referencias

- [Guía oficial de exportación](https://hole.rabbit.tech/support/article/delete-rabbit-data)
- [Política de privacidad (secciones 3.9 y 12)](https://www.rabbit.tech/privacy-policy)
- [Guía OS3](https://www.rabbit.tech/support/article/what-is-os3)
- [Contacto](https://www.rabbit.tech/contact-us)
