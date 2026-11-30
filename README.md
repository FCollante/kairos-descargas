<p align="center">
  <img src="docs/banner.webp" alt="Kairos: graba tus partidas de League of Legends y encuentra en qué fallaste" width="100%">
</p>

<p align="center">
  <a href="https://github.com/FCollante/kairos-descargas/releases/latest/download/Kairos-Windows.exe"><img src="docs/btn-win.png" alt="Descargar para Windows" height="76"></a>
  &nbsp;
  <a href="https://github.com/FCollante/kairos-descargas/releases/latest/download/Kairos-Mac.dmg"><img src="docs/btn-mac.png" alt="Descargar para Mac" height="76"></a>
</p>

<p align="center">
  <a href="https://github.com/FCollante/kairos-descargas/releases/latest"><img src="https://img.shields.io/github/v/release/FCollante/kairos-descargas?label=versi%C3%B3n&color=ffc928&labelColor=121727&style=flat-square" alt="Versión"></a>
  <img src="https://img.shields.io/badge/precio-gratis-3f9bff?labelColor=121727&style=flat-square" alt="Gratis">
  <img src="https://img.shields.io/badge/actualizaci%C3%B3n-con%20un%20clic-3ad08f?labelColor=121727&style=flat-square" alt="Actualización con un clic">
</p>

<br>

<p align="center">
  <img src="docs/shot-main.webp" alt="Pantalla de partidas de Kairos" width="100%">
</p>

## Qué hace

**Graba solo.** Abres Kairos una vez y queda en la bandeja. Cuando entras a la selección de campeón empieza a grabar, y al terminar la partida guarda el video. Si alguien dodgea, lo descarta.

**Te dice en qué fallaste.** Cada partida trae una lista de errores con el minuto exacto, por qué fue un error y qué hacer distinto: morir con oro sin gastar, morir con Destello disponible, morir en la jungla rival, morir justo antes de un objetivo. Un clic y el video salta a ese momento.

**Revisas como un coach.** Línea de tiempo con kills, objetivos, peleas y vueltas a base; tu mouse y tus clics dibujados encima del video; notas y dibujos en cualquier momento; clips para mandar al Discord.

**Ves cómo vas.** Tendencias de tus últimas partidas: qué error se repite, tu CS, tus muertes, tu liga. Una meta por partida para trabajar una cosa a la vez.

<table>
  <tr>
    <td width="40%"><img src="docs/shot-errores.webp" alt="Lista de errores de una partida"></td>
    <td width="60%"><img src="docs/shot-tendencias.webp" alt="Tendencias de las últimas partidas"></td>
  </tr>
  <tr>
    <td align="center"><sub>Cada error con su porqué y qué cambiar</sub></td>
    <td align="center"><sub>Lo que se repite, partida a partida</sub></td>
  </tr>
</table>

## No arriesga tu cuenta

Kairos mira el juego **solo desde afuera**, igual que un programa para grabar la pantalla:

- usa la API en vivo que el propio cliente de Riot abre durante la partida;
- graba la ventana del juego con las herramientas de Windows;
- no lee ni escribe la memoria del juego, no se inyecta, no dibuja encima, no manda teclas ni clics y no acepta partidas por ti.

Tus grabaciones quedan en tu PC, en `Videos/Kairos`. No hay cuenta ni servidor nuestro.

## Instalar

### Windows

1. Baja **[Kairos-Windows.exe](https://github.com/FCollante/kairos-descargas/releases/latest/download/Kairos-Windows.exe)** y ábrelo.
2. Si aparece **"Windows protegió su PC"**, toca **Más información → Ejecutar de todas formas**. Sale porque el instalador todavía no tiene una firma comprada; no es un virus.
3. Juega en modo **Sin bordes** o **Ventana**. En pantalla completa exclusiva la grabación puede cortarse al cambiar de ventana.

### Mac <sub>(en prueba)</sub>

1. Baja **[Kairos-Mac.dmg](https://github.com/FCollante/kairos-descargas/releases/latest/download/Kairos-Mac.dmg)** y arrastra Kairos a Aplicaciones.
2. La primera vez ábrela con **clic derecho → Abrir**.
3. Dale permiso de **Grabación de pantalla**, **Micrófono** y **Accesibilidad** en Ajustes del Sistema.

En Mac todavía graba la pantalla entera (no solo el juego), sin el audio del sistema, y no se ha probado en un Mac de verdad. Si lo pruebas, cuéntanos cómo te fue.

### Actualizaciones

Cuando sale una versión nueva, Kairos te avisa en la pantalla principal y se instala con un clic.

## Análisis con IA (opcional)

En el resumen de cada partida hay un botón que le pide a Claude un análisis escrito: qué decidió la partida, qué mirar en el video y qué practicar. Necesita tu propia clave de [Anthropic](https://console.anthropic.com) (cada análisis cuesta unos centavos de dólar). Se envía un resumen en texto, nunca el video ni tu nombre de invocador. Sin clave, todo lo demás funciona igual.

<details>
<summary><b>Atajos del visor</b></summary>

| Tecla | Acción |
| --- | --- |
| Espacio | Reproducir / pausar |
| ← → | 5 segundos (con Mayús, 1 segundo) |
| , . | Cuadro anterior / siguiente |
| Q E | Evento anterior / siguiente |
| D | Dibujar sobre el video |
| Z | Deshacer el último trazo |
| N | Nota en este momento |
| T / C | Mostrar u ocultar el rastro del mouse / los clics |
| I / O | Inicio y final de un clip |
| M / F | Silenciar / pantalla completa |
| F8 | Mientras juegas: marcar un momento para revisarlo después |

</details>

<details>
<summary><b>English</b></summary>

Kairos records your League of Legends games automatically and helps you review them: a list of mistakes with the exact minute and what to do instead, a timeline of kills, objectives and fights, your mouse trail drawn over the video, notes, clips and trends across games. The app is available in Spanish and English (flag in the top bar).

It only watches the game from the outside — Riot's live client API and Windows screen capture. It never reads or writes game memory, injects anything, draws over the game or sends input, so it doesn't put your account at risk.

**Windows:** download [Kairos-Windows.exe](https://github.com/FCollante/kairos-descargas/releases/latest/download/Kairos-Windows.exe). If SmartScreen says "Windows protected your PC", click **More info → Run anyway** (the installer isn't code-signed yet). **Mac** builds exist but are untested.

</details>
