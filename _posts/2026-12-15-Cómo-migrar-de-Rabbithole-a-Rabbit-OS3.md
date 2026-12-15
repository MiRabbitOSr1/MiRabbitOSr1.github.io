---
tags: ["Guías y Tutoriales"]
---

Contenido elaborado con asistencia de IA (ChatGPT).

*Verificación documental: 15 de diciembre de 2026. Ejemplos propuestos, no pruebas físicas realizadas. MiRabbitOSr1 es una comunidad no oficial.*

Si utilizabas el r1 en 2024 o 2025, probablemente recuerdes Rabbithole como el lugar donde consultabas el Journal y configurabas tus integraciones. OS3 ocupa ahora el espacio web de Rabbit, pero no reproduce exactamente el antiguo visor de historial.

## 🟠 Antes de migrar

No crees una segunda cuenta por error. Usa el correo de la cuenta original y verifica que reconoces el dispositivo vinculado. No borres datos ni restablezcas el r1 como primer paso.

## 🟠 Recuperar el archivo histórico

En [OS3](https://os3.rabbit.tech/) abre Settings → Account y busca la exportación de datos. Elige el alcance apropiado, inicia la preparación y descarga el ZIP desde esa misma pantalla cuando aparezca disponible.

Rabbit indica que el archivo preparado está disponible durante siete días. Si el enlace temporal deja de funcionar, vuelve a la pantalla de exportación. No necesitas contratar un plan ni registrar una clave API para recuperar tus datos.

## 🟠 Comprobar que el archivo es utilizable

Copia el ZIP a una carpeta segura, descomprímelo y revisa su manifiesto. Abre una muestra de los archivos que más te interesen: grabaciones, fotos, notas y resultados de Intern. Comprueba fechas y tamaño antes de eliminar ninguna copia anterior.

Si quieres verificar la integridad de la copia en GNU/Linux o macOS, calcula un hash SHA-256:

```bash
shasum -a 256 archivo-rabbit.zip
```

En PowerShell:

```powershell
Get-FileHash .\archivo-rabbit.zip -Algorithm SHA256
```

Usa el nombre real del fichero. El hash permite comparar copias posteriores del mismo ZIP; no demuestra que la exportación contenga todo lo que esperabas.

## 🟠 Recuperar las funciones cotidianas

Comprueba la asociación del dispositivo y prueba una consulta sencilla. Busca contenido reciente en Settings → r1 → r1 media. Revisa las integraciones y vuelve a configurarlas únicamente si existe una vía oficial vigente. Spotify, por ejemplo, ya no admite su antigua conexión nativa.

## 🟠 Qué no debes confundir

| Operación | Consecuencia |
|---|---|
| Exportar | Obtener una copia. |
| Limpiar conversación | Eliminar el hilo seleccionado, no necesariamente la memoria. |
| Desvincular r1 | Separar el hardware de tu cuenta. |
| Factory reset | Limpiar datos del dispositivo. |
| Eliminar cuenta | Cerrar la cuenta y borrar los datos asociados según la política. |

Las claves y archivos de equipos conectados deben gestionarse también en dichos equipos. La exportación puede contener información personal: no la subas a repositorios públicos.

## 🟠 Si faltan datos

Comprueba primero la cuenta y el alcance seleccionado para exportar. No confundas el catálogo público de Creations con un inventario de tu trabajo. Si sigue faltando contenido esperado, conserva el ZIP y contacta con soporte de Rabbit, indicando fechas y categorías de datos sin adjuntar información privada innecesaria.

## 🟠 Fuentes oficiales y documentación técnica

- [Exportación y eliminación](https://www.rabbit.tech/support/article/delete-rabbit-data)
- [Ajustes del r1](https://www.rabbit.tech/support/article/rabbit-r1-settings)
- [Spotify](https://www.rabbit.tech/support/article/rabbit-r1-spotify)
- [Privacidad](https://www.rabbit.tech/privacy-policy)
