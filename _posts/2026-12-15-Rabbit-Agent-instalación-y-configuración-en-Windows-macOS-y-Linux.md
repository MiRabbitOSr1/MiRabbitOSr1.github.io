---
tags: ["Tecnología y Desarrollo"]
---

Contenido elaborado con asistencia de IA (ChatGPT).

*Verificación documental: 15 de diciembre de 2026. Ejemplos propuestos, no pruebas físicas realizadas. MiRabbitOSr1 es una comunidad no oficial.*

Rabbit Agent conecta un ordenador a OS3. La idea es aprovechar programas y archivos existentes en una máquina elegida por el usuario, en vez de empezar cada tarea en un entorno vacío.

## 🟠 Requisitos

- Cuenta OS3 y ordenador Windows, macOS o Linux que controles.
- Conectividad estable y acceso a una sesión donde puedas instalar el programa.
- Una carpeta de pruebas sin secretos ni datos personales.

Elige un equipo que puedas dedicar a pruebas antes de conectar un ordenador de producción.

## 🟠 Instalación

En Settings → Rabbit agents, solicita el registro de un nuevo agente y selecciona el sistema operativo de destino. Copia el comando generado por OS3 y ejecútalo allí: PowerShell para Windows; terminal para macOS y Linux.

No incluimos una orden de instalación estática porque el registro contiene un token temporal. No publiques ese comando ni lo guardes en un repositorio.

Si utilizas la aplicación de escritorio de OS3 en Windows o macOS, la vinculación automática puede instalar el agente al iniciar sesión. Revisa esta opción si prefieres mantener el equipo sin conectar.

En macOS, las funciones de control de pantalla requieren permisos adicionales de accesibilidad y grabación. Concédelos solo si necesitas ese tipo de interacción.

## 🟠 Primera prueba reproducible

Crea una carpeta `rabbit-test` en una ubicación de tu elección y un archivo `prueba.txt` que contenga una frase ficticia. Desde OS3 pide:

> En el nodo que acabo de registrar, localiza la carpeta rabbit-test en la ruta que te indique. Lee prueba.txt y devuelve su contenido. No modifiques nada.

Compara el resultado con el archivo original. Repite con una escritura controlada de un archivo nuevo, si quieres probar esa capacidad, y revisa qué permisos solicita.

## 🟠 Organización de nodos

Asigna nombres inequívocos, por ejemplo, laboratorio-linux o escritorio-pruebas. Distingue entornos de pruebas y producción. No supongas que una tarea utilizará el equipo adecuado si no lo has especificado. Rabbit documenta un máximo de veinte ordenadores registrados.

## 🟠 Diagnóstico

| Síntoma | Comprobación |
|---|---|
| El nodo no aparece | Registro, token vigente y cuenta correcta. |
| No responde | Red, estado del equipo y agente. |
| La tarea se interrumpe | Suspensión o desconexión del equipo. |
| No puede abrir una aplicación gráfica | Sesión disponible y permisos específicos. |

Consulta Activity y reproduce el problema con una operación sencilla. No abras puertos ni eleves privilegios de forma indiscriminada para resolver un error.

## 🟠 Seguridad y retirada

Un agente local no convierte a OS3 en un sistema completamente offline. El contenido relevante puede pasar por los servicios de Rabbit y el proveedor seleccionado. Evita ejecutar el agente con privilegios administrativos cuando no los necesite. Revisa los permisos y las credenciales de cada aplicación.

Para retirar un equipo, desvincúlalo en Rabbit agents y desinstala el agente de la máquina. Comprueba por separado qué archivos de trabajo o credenciales deben conservarse o eliminarse.

## 🟠 Fuentes oficiales y documentación técnica

- [Instalación de Rabbit Agent](https://www.rabbit.tech/support/article/rabbit-agent)
- [OS3](https://www.rabbit.tech/support/article/rabbitos-3)
- [Condiciones del servicio](https://www.rabbit.tech/terms-of-use)
- [Privacidad](https://www.rabbit.tech/privacy-policy)
