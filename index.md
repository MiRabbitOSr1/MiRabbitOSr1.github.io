---
layout: page
---

<style>
  .rabbit-home-media {
    display: block;
    box-sizing: border-box;
    width: 100%;
    max-width: 100%;
    margin: 10px auto;
    padding: 0 10px;
    text-align: center;
  }
  .rabbit-home-media a {
    display: block;
    width: 100%;
    max-width: 100%;
  }
  .rabbit-home-media video {
    display: block;
    width: 40%;
    max-width: 100%;
    height: auto;
    margin: 0 auto;
    pointer-events: none;
  }
  .page-content img {
    max-width: 100%;
    height: auto;
  }
  @media (max-width: 768px) {
    .rabbit-home-media video {
      width: 60%;
    }
  }
</style>

<div class="rabbit-home-media">
  <a href="https://forum.rabbitcommunity.tech/t/r1-en-espana/9110">
    <video autoplay loop muted playsinline>
      <source src="{{ '/assets/videos/rabbit-idle.mp4' | relative_url }}" type="video/mp4">
    </video>
  </a>
</div>

<br/>

## Cómo instalar Rabbit Agent

Conecta tu ordenador a Rabbit OS3 para trabajar con tus archivos, herramientas y aplicaciones desde OS3 o tu Rabbit R1. Rabbit Agent está disponible para **Windows, macOS y Linux**.

1. Accede a [Rabbit OS3](https://www.rabbit.tech/) e inicia sesión con tu cuenta de Rabbit.
2. Abre **Settings → Rabbit agents → Register rabbit agent**.
3. Selecciona el sistema operativo del ordenador que quieres conectar.
4. Copia el comando de instalación que genera OS3 y ejecútalo en **PowerShell** (Windows) o en una **terminal** (macOS/Linux). No lo ejecutes dentro de Claude Code ni de otro agente.
5. Comprueba que el ordenador aparece registrado en **Settings → Rabbit agents**.

**¿Usas la aplicación de escritorio de OS3?** En Windows y macOS, al iniciar sesión, la aplicación instala y vincula Rabbit Agent automáticamente, salvo que desactives esa opción.

**¿Quieres utilizar Claude Code, Hermes Agent u OpenClaw desde el R1?** Instala y configura primero el agente de terceros en tu ordenador. Después, desliza hacia la izquierda en la pantalla de inicio del R1 hasta encontrar su sección y pulsa la opción de actualizar. Mantén el ordenador encendido y conectado a Internet.

**Importante:** el comando de instalación contiene un token temporal de vinculación. Genéralo desde tu cuenta y no lo compartas. Si caduca, registra el agente de nuevo. En macOS, concede los permisos de accesibilidad y grabación de pantalla solo si necesitas controlar la interfaz gráfica. Vincula únicamente equipos bajo tu control y revisa los permisos antes de autorizar tareas.

[![Abrir Rabbit OS3](https://img.shields.io/badge/Rabbit_OS3-Empezar-ff4d00)](https://www.rabbit.tech/)

[Guía oficial de instalación de Rabbit Agent](https://www.rabbit.tech/support/article/rabbit-agent) · [Guía oficial de agentes de terceros en R1](https://www.rabbit.tech/support/article/agents-on-rabbit-r1)

---

<p>Somos un grupo de apasionados por Rabbit R1, siempre buscando aprender más y colaborar en la evolución de la comunidad. Únete a nuestro <a href="https://t.me/mirabbitosr1_es" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Telegram-¡Únete!-ff4d00" alt="Canal de Telegram"></a> para participar en la conversación. Haz clic en el botón <span style="color: #ff4d00;">`Únete`</span> para ser parte de nuestra comunidad y mantenerte al tanto de todo lo relacionado con Rabbit R1. (¡Este paso es opcional, pero te hará una persona genial! 😁)</p>

<p>Además, te invitamos a explorar nuestro <a href="{{ '/archivo.html' | relative_url }}"><img src="https://img.shields.io/badge/Blog-Archivo-blue" alt="Blog Archivo"></a> donde encontrarás artículos interesantes y más información sobre el Rabbit R1. Este recurso es una excelente manera de profundizar tus conocimientos y mantenerte actualizado sobre este apasionante tema. (¡No te lo pierdas!)</p>

<br/>

<br/>