---
tags: ["Guías y Tutoriales"]
---

Contenido elaborado con asistencia de IA (ChatGPT).

*Verificación documental: 15 de diciembre de 2026. Ejemplos propuestos, no pruebas físicas realizadas. MiRabbitOSr1 es una comunidad no oficial.*

La aplicación de escritorio presenta el espacio de trabajo de OS3 en su propia ventana. No es un modelo de IA que se ejecute necesariamente en local, ni debe confundirse con Rabbit Agent.

## 🟠 Elegir el instalador correcto

Visita la [web oficial de Rabbit](https://www.rabbit.tech/) y utiliza su sección de descarga. La aplicación dispone de versiones para macOS (Intel y Apple silicon) y Windows (x64 y ARM). Comprueba la arquitectura de tu equipo antes de descargar.

En Windows puedes consultar Configuración → Sistema → Acerca de → Tipo de sistema. En macOS, abre Acerca de este Mac. Si utilizas Linux, accede al entorno web; Rabbit Agent sí dispone de versión Linux, pero la aplicación gráfica de escritorio no está documentada para ese sistema a fecha de revisión.

No descargues instaladores desde mirrors desconocidos. Si el sistema operativo advierte de una firma no válida, comprueba el origen antes de continuar.

## 🟠 Instalar y entrar

1. Descarga el instalador correspondiente desde la web de Rabbit.
2. Sigue el procedimiento de instalación del sistema operativo.
3. Abre OS3 e inicia sesión con la cuenta que ya utilizas en el navegador o el r1.
4. Comprueba los ajustes y el ordenador conectado.

La aplicación utiliza la misma cuenta y capacidades de trabajo que el portal. No se requiere comprar hardware Rabbit.

## 🟠 Importante: vinculación automática

Por defecto, iniciar sesión en la aplicación instala Rabbit Agent y registra el ordenador en tu cuenta. Si solo querías utilizar una interfaz de chat, desactiva la opción Connect this computer to OS3 automatically del menú rabbit OS3.

Si el ordenador ya está vinculado, la opción Disconnect this computer from OS3 lo desvincula y desactiva su conexión automática. Para retirar el agente completamente, revisa también su desinstalación del sistema.

Si más adelante necesitas conectarlo de nuevo, puedes hacerlo desde Settings → Rabbit agents.

## 🟠 Permisos adicionales en macOS

Para el control gráfico, el agente necesita acceso de accesibilidad y permiso de grabación de pantalla y audio del sistema. Concede estos permisos únicamente si vas a utilizar funciones que los requieren. Desde la ficha del nodo puedes comprobar qué permisos faltan; la máquina deberá estar disponible y desbloqueada para las operaciones que lo necesiten.

En Windows, no ejecutes la aplicación permanentemente como administrador solo para evitar restricciones.

## 🟠 Tres componentes diferentes

| Componente | Finalidad |
|---|---|
| OS3 web | Acceso al espacio de trabajo desde un navegador. |
| OS3 desktop | Interfaz de escritorio, con vinculación automática opcional. |
| Rabbit Agent | Programa que ejecuta acciones autorizadas en un ordenador. |

Instalar la aplicación no convierte todas las tareas en operaciones offline. El agente trabaja localmente, pero OS3 utiliza también servicios remotos y el proveedor de modelos configurado.

## 🟠 Prueba y resolución de problemas

Primero envía una consulta sin utilizar archivos. Si quieres probar la conexión local, comprueba que el nodo aparece en los ajustes y solicita leer un archivo ficticio. Verifica el resultado con una aplicación normal.

Si no puedes iniciar sesión, prueba la misma cuenta en el navegador y consulta la guía oficial de acceso. Si el nodo aparece desconectado, revisa el agente, la red y la suspensión. Si solo quieres quitar la aplicación gráfica, distingue su desinstalación de la retirada de Rabbit Agent y del borrado de cuenta.

No se ha comprobado la instalación en cada arquitectura. Las versiones mínimas, tamaños de descarga y procedimientos de instalación deben consultarse en la página vigente.

## 🟠 Fuentes oficiales y referencias

- [Descarga oficial](https://www.rabbit.tech/)
- [Qué es OS3](https://www.rabbit.tech/support/article/rabbitos-3)
- [Rabbit Agent](https://www.rabbit.tech/support/article/rabbit-agent)
- [Problemas de inicio de sesión](https://www.rabbit.tech/support/article/fix-os3-login-issues)
- [Privacidad](https://www.rabbit.tech/privacy-policy)
