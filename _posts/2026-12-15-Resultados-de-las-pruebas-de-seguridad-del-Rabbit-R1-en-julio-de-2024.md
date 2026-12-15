---
tags: ["Seguridad y Privacidad"]
---

Contenido elaborado con asistencia de IA (ChatGPT).

*Verificación documental: 15 de diciembre de 2026. Ejemplos propuestos, no pruebas físicas realizadas. MiRabbitOSr1 es una comunidad no oficial.*

*Acontecimiento histórico: 30 de julio de 2024. El informe técnico fue actualizado el 31 de julio.*

Los primeros meses del r1 estuvieron acompañados de preguntas sobre la seguridad de su infraestructura. En julio Rabbit publicó un comunicado sobre un ensayo de penetración encargado a Obscurity Labs y sobre su respuesta a una exposición de claves de servicios externos. Son asuntos relacionados con la seguridad, pero no constituyen una misma prueba.

## 🟠 Cronología documentada

| Fecha de 2024 | Acontecimiento |
|---|---|
| 29 de abril–10 de mayo | Obscurity Labs realiza las pruebas encargadas por Rabbit. |
| 25 de junio | Rabbit recibe noticia de una posible exposición de credenciales de servicios SaaS. |
| 26–27 de junio | Publica avances de investigación y medidas de rotación. |
| 5 de julio | Amplía su explicación del impacto potencial. |
| 30–31 de julio | Se publica el comunicado y el informe técnico, con aclaraciones posteriores. |

Es importante el orden: el ensayo de abril y mayo no pudo comprobar directamente todas las consecuencias del incidente posterior de junio.

## 🟠 Qué evaluó el ensayo

Obscurity Labs describe una evaluación del dispositivo y servicios, comenzando con conocimiento parcial del sistema y avanzando hacia una revisión con mayor acceso técnico.

El informe estudió el aislamiento de entornos virtuales, el manejo de sesiones, componentes de automatización web y mecanismos de transferencia de información. Sus autores comunicaron hallazgos y concluyeron que, dentro de ese alcance, no encontraron indicios que les llevaran a considerar que Rabbit manejaba indebidamente los datos de las consultas o de los clientes.

La aclaración del 31 de julio matizó los efectos de la manipulación de tokens de integraciones: se observaron posibilidades de interrumpir conexiones, pero no se demostró acceso a cuentas o datos de otros usuarios mediante esa vía.

El informe fue encargado por Rabbit y revisado con su participación antes de publicarse; es una fuente técnica primaria, no una certificación universal de seguridad.

## 🟠 Qué comunicó Rabbit sobre las claves

En su investigación de junio y julio, Rabbit atribuyó la filtración a una persona que trabajaba para la compañía. Informó de revocación y sustitución de secretos, traslado a un gestor de credenciales y revisión de registros. Según su comunicado, no detectó acceso a datos de clientes durante el incidente.

También reconoció riesgos potenciales asociados a servicios de voz y correo. Estas afirmaciones proceden de su propia investigación; no equivalen a una constatación forense independiente de la totalidad del incidente.

## 🟠 Lecciones para sistemas agénticos

- No guardar secretos en el código ni depender únicamente de ocultar repositorios.
- Limitar el alcance de las credenciales y registrar su utilización.
- Aislar sesiones y recursos de usuarios distintos.
- Rotar credenciales ante una exposición y verificar los efectos.
- Facilitar mecanismos responsables de comunicación de vulnerabilidades.

Una evaluación tiene un alcance temporal y técnico. La ausencia de una vulnerabilidad demostrada no garantiza que no existan otras.

## 🟠 Contexto en diciembre de 2026

OS3 amplía el acceso a ordenadores, proveedores y herramientas. No debemos trasladar automáticamente las conclusiones de un ensayo de 2024 a esa arquitectura. Para conocer las condiciones actuales, consulta la política de privacidad y los términos vigentes, y aplica permisos mínimos.

No hemos realizado una auditoría independiente ni intentado reproducir ataques contra Rabbit. Este artículo reconstruye el acontecimiento y contextualiza lo que las fuentes permiten afirmar.

## 🟠 Fuentes oficiales y referencias

- [Comunicado de Rabbit del 30 de julio](https://www.rabbit.tech/newsroom/security-pentest)
- [Informe de Obscurity Labs, 30–31 de julio](https://www.obscuritylabs.com/resources/blog/rabbit_pentest)
- [Investigación de las claves SaaS](https://www.rabbit.tech/security-investigation-062524)
- [Política de privacidad actual](https://www.rabbit.tech/privacy-policy)
- [Condiciones actuales](https://www.rabbit.tech/terms-of-use)
