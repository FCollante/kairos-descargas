<p align="center">
  <img src="docs/banner.webp" alt="Kairos: graba tus partidas de League of Legends y encuentra en qué fallaste" width="100%">
</p>

<p align="center">
  <a href="https://github.com/FCollante/kairos-descargas/releases/latest/download/Kairos-Windows.exe"><img src="docs/btn-win.png" alt="Descargar para Windows" height="76"></a>
  &nbsp;
  <a href="https://github.com/FCollante/kairos-descargas/releases/latest/download/Kairos-Mac.dmg"><img src="docs/btn-mac.png" alt="Descargar para Mac" height="76"></a>
</p>

<p align="center">
  <a href="https://github.com/FCollante/kairos-descargas/releases/latest"><img src="https://img.shields.io/github/v/release/FCollante/kairos-descargas?label=versi%C3%B3n&color=ffc928&labelColor=0d1260&style=flat-square" alt="Versión"></a>
  <img src="https://img.shields.io/badge/precio-gratis-4460f4?labelColor=0d1260&style=flat-square" alt="Gratis">
  <img src="https://img.shields.io/badge/actualizaci%C3%B3n-con%20un%20clic-ffc928?labelColor=0d1260&style=flat-square" alt="Actualización con un clic">
</p>

<br>

<p align="center">
  <img src="docs/shot-main.webp" alt="Pantalla de partidas de Kairos" width="100%">
</p>

## Qué hace

**Graba solo.** Abres Kairos una vez y queda en la bandeja. Cuando entras a la selección de campeón empieza a grabar, y al terminar la partida guarda el video. Si alguien dodgea, lo descarta.

**Te dice en qué fallaste.** Cada partida trae una lista de errores con el minuto exacto, por qué fue un error y qué hacer distinto: pelear con menos gente que el rival, que te atrapen solo, seguir en el mapa casi sin vida, ceder un objetivo sin sacar nada a cambio. Marca decisiones, no resultados: una muerte que salió a cuenta no es un error. Un clic y el video salta a ese momento.

**Revisas como un coach.** La línea de tiempo muestra el oro de tu equipo como una veta que sube y baja, con las kills, objetivos, peleas y vueltas a base encima. Además, tu mouse y tus clics dibujados encima del video; notas y dibujos en cualquier momento; clips para mandar al Discord.

**Ves dónde pasó.** Un mapa con los diez jugadores segundo a segundo, leído del minimapa de tu propia grabación: tu equipo siempre y los rivales mientras tu equipo los veía. También tus wards, tus muertes y la ruta de los dos junglas.

**Te comparas con tu rival.** Con los datos oficiales de Riot: tú contra quien jugó tu misma línea (muertes, CS a los 10, kills en solitario, placas, daño, visión, habilidades acertadas y esquivadas), los wards rivales que rompiste y por dónde empezó y cuántas veces te visitó el jungla rival.

**Ves cómo vas.** Tendencias de tus últimas partidas, también las que jugaste sin grabar: qué error se repite, tu CS, tus muertes y tu liga en solo/dúo y en flexible. Una meta por partida para trabajar una cosa a la vez.

<p align="center">
  <img src="docs/shot-visor.webp" alt="El visor: errores a la izquierda, el video y la línea de tiempo abajo" width="100%">
</p>

<table>
  <tr>
    <td width="38%"><img src="docs/shot-errores.webp" alt="Un error abierto, con su porqué y qué cambiar"></td>
    <td width="62%"><img src="docs/shot-mapa.webp" alt="Mapa con los diez jugadores en un segundo de la partida"></td>
  </tr>
  <tr>
    <td align="center"><sub>Cada error con su porqué y qué cambiar</sub></td>
    <td align="center"><sub>Dónde estaba cada uno, segundo a segundo</sub></td>
  </tr>
</table>

<p align="center">
  <img src="docs/shot-tendencias.webp" alt="Tendencias de las últimas partidas" width="100%">
</p>

<p align="center"><sub>Las partidas y la liga de estas capturas son de ejemplo.</sub></p>

## No arriesga tu cuenta

Kairos mira el juego **solo desde afuera**, igual que un programa para grabar la pantalla:

- usa la API en vivo que el propio cliente de Riot abre durante la partida;
- le pide al cliente de LoL, solo para leer, tu historial y el detalle de tus partidas;
- graba la ventana del juego con las herramientas de Windows;
- no lee ni escribe la memoria del juego, no se inyecta, no dibuja encima, no manda teclas ni clics y no acepta partidas por ti.

Tus grabaciones quedan en tu PC, en `Videos/Kairos`, y nunca se suben a ningún lado. No hay que crear cuenta.

## Datos de Riot

Lo de tu rival, el jungla rival, los wards rotos y las partidas que no grabaste sale de la API oficial de Riot. Por ahora es para un grupo cerrado: la clave de Riot que usamos es personal y no da para más.

- Si estás en el grupo, no tienes que hacer nada: Kairos saca tu Riot ID del cliente de LoL.
- Si te pasaron un **código de invitación**, pégalo en **Ajustes → Datos de Riot**.
- Sin eso, todo lo demás funciona igual.

Para pedirle esos datos a Riot, Kairos manda tu Riot ID y el número de la partida a un servidor nuestro, que es el que guarda la clave. El servidor solo te entrega partidas en las que jugaste, sin los nombres ni las cuentas de los demás jugadores, y no guarda tu IP.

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

Cuando sale una versión nueva, Kairos te avisa en la pantalla principal y se instala con un clic, en su propia ventana y mostrando el avance.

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
| G | El mapa en grande |
| I / O | Inicio y final de un clip |
| M / F | Silenciar / pantalla completa |
| F8 | Mientras juegas: marcar un momento para revisarlo después |

</details>

<details>
<summary><b>English</b></summary>

Kairos records your League of Legends games automatically and helps you review them: a list of mistakes (decisions, not results) with the exact minute and what to do instead, a timeline with your team's gold, kills, objectives and fights, a map of all ten players second by second read from the minimap in your own recording, your mouse trail drawn over the video, notes, clips and trends across games. With Riot's official data it also compares you with your lane opponent and fills your trends with games you didn't record (for now only for a small invite-only group; enter your code in Settings → Riot data). The app is available in Spanish and English (flag in the top bar).

It only watches the game from the outside — Riot's live client API, read-only requests to the League client and Windows screen capture. Your recordings never leave your PC. It never reads or writes game memory, injects anything, draws over the game or sends input, so it doesn't put your account at risk.

**Windows:** download [Kairos-Windows.exe](https://github.com/FCollante/kairos-descargas/releases/latest/download/Kairos-Windows.exe). If SmartScreen says "Windows protected your PC", click **More info → Run anyway** (the installer isn't code-signed yet). **Mac** builds exist but are untested.

</details>
