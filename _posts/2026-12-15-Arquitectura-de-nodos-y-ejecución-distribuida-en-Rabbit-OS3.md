---
tags: ["Tecnología y Desarrollo"]
---

Contenido elaborado con asistencia de IA (ChatGPT).

*Verificación documental: 15 de diciembre de 2026. Ejemplos propuestos, no pruebas físicas realizadas. MiRabbitOSr1 es una comunidad no oficial.*

## 🟠 ¿Qué es un nodo?

Un nodo es un ordenador emparejado con OS3 mediante Rabbit Agent. Puede ser un equipo de escritorio, un servidor Linux o una máquina virtual bajo tu control. No es un modelo de IA ni una copia de tu ordenador en los servidores de Rabbit.

OS3 es un coordinador híbrido: utiliza servicios en la nube y puede trabajar con programas o recursos disponibles en máquinas registradas. El límite original de cinco equipos anunciado en septiembre de 2026 pasó a veinte en la actualización del 10 de octubre.

## 🟠 Arquitectura conceptual

```text
r1 / web / mensajería
          |
         OS3
     /     |      \
modelo  nodo A   nodo B
         |         |
       datos     herramientas
```

Este esquema representa relaciones funcionales, no la topología de red interna de Rabbit. Los datos pueden transitar por los servicios necesarios para cada operación; la inferencia local no significa que todo el sistema sea offline.

## 🟠 Preparar dos ordenadores

Registra cada máquina mediante Settings → Rabbit agents. Selecciona nombres que indiquen su función, por ejemplo, laboratorio-a y laboratorio-b. Configura un nodo predeterminado para peticiones que no especifiquen destino.

| Nodo de ejemplo | Rol propuesto |
|---|---|
| laboratorio-a | Lectura de documentación de prueba. |
| laboratorio-b | Elaboración de un informe en una carpeta temporal. |

Mantén permisos mínimos, evita información sensible y comprueba que ambos nodos están conectados. Una tarea puede detenerse si el equipo pierde la red o entra en suspensión.

## 🟠 Ejemplo de trabajo multinodo

En el primer ordenador prepara un Markdown con tres líneas ficticias. En el segundo crea una carpeta vacía de pruebas. Solicita:

> Lee únicamente el documento de prueba de laboratorio-a. Prepara un resumen y muéstramelo. Cuando lo apruebe, guarda el texto en un nuevo archivo de la carpeta de pruebas de laboratorio-b. No sobrescribas nada.

Primero verifica el resumen. Después de autorizar la escritura, revisa el contenido y el destino. Si se requiere transferencia de datos entre nodos, limita el material que autorizas a mover. No presupongas que las rutas de archivos tienen el mismo significado en ambos ordenadores.

## 🟠 Modelos, herramientas y almacenamiento

Un nodo puede ejecutar herramientas, alojar conexiones de aplicaciones o servir un modelo local. El modelo que interpreta una petición y el equipo que ejecuta una acción pueden ser distintos. No confundas el nombre del nodo con el identificador de un modelo.

La documentación indica que varios nodos pueden colaborar en un proyecto; no garantiza un planificador determinista, alta disponibilidad, transferencia arbitraria de archivos ni tolerancia a fallos. Si necesitas esas propiedades, evalúa una arquitectura de automatización específica.

## 🟠 Aislamiento y operación responsable

No registres directamente un servidor que contenga credenciales de producción o sistemas críticos solo para probar OS3. Define carpetas autorizadas y utiliza cuentas de servicio limitadas cuando sea viable. Una sesión remota con privilegios amplios puede afectar a toda la máquina.

Para retirar un nodo, desvincúlalo desde Rabbit agents y revisa la desinstalación del programa. Comprueba también aplicaciones y credenciales locales. Rabbit considera OS3 experimental: no lo trates como un servicio de ejecución desatendida ni de alta disponibilidad.

## 🟠 Fuentes oficiales y documentación técnica

- [Rabbit: agentes y nodos](https://www.rabbit.tech/support/article/rabbit-agent)
- [Rabbit: arquitectura OS3](https://www.rabbit.tech/support/article/rabbitos-3)
- [Rabbit: actualización de octubre](https://forum.rabbitcommunity.tech/t/os3-just-levelled-up/15955)
- [Rabbit: privacidad](https://www.rabbit.tech/privacy-policy)
- [Rabbit: términos](https://www.rabbit.tech/terms-of-use)
