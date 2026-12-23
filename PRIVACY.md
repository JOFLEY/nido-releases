# Nido · Privacy

**English** · [Español](#nido--privacidad)

Updated December 23, 2026 · applies to Nido from the Microsoft Store, winget and the direct installer.

Nido works on your PC. It has no accounts, shows no ads and never sells or shares your data with anyone. Your files, your Nido folders and your settings stay on your PC.

## What stays on your PC

To organize your desktop, Nido reads your desktop icons and shortcuts, and for some features also your installed games, the apps that start with Windows (in PC health) or the Windows clipboard history (in wheel gestures). All of that is used right there, on your PC, and is never sent anywhere.

What Nido saves (your groups, your settings, the shelf, the agenda and a technical log to find bugs) lives in one folder:

- **Nido from the Microsoft Store:** `%LOCALAPPDATA%\Packages\JOFLEY.NidoDesktop_9xxgzbzayh3c4\LocalState\Nido`. Windows deletes it when you uninstall Nido.
- **Nido from winget or the direct installer:** `%APPDATA%\Nido`. You can delete it whenever you want.

The technical log is never sent.

## The only things that leave your PC

Nido uses the internet only for these things, each with a specific purpose:

- **Count this PC.** To know how many people use Nido, every 30 minutes it sends a random number created on your PC, the Nido version, the Windows version and the language. Never your files, your name or your account. The counter (on Cloudflare) does not store your IP address. Turn it off in *Customize Nido › General › Count this PC*.
- **Updates.** Nido from the Microsoft Store is updated by the Store. Nido from winget or the direct installer checks [GitHub](https://github.com/JOFLEY/nido-releases) for new versions and downloads them from there.
- **Weather.** Only with the weather widget on. Nido asks [Open-Meteo](https://open-meteo.com/) about the city you type and then for that location's forecast. No account and nothing about you. The widget's ↗ button opens a search for the forecast in your browser.
- **Music cover art.** Only with the music widget on. If Windows doesn't provide the song's cover, Nido looks up the artist and title in Apple Music's public search to show it. Each song is looked up only once.
- **Shelf link previews.** Only if you ask or turn it on in the shelf settings. Nido visits the address you saved on the shelf, as a browser would, to show its title and image.
- **AI usage in Nidobar.** Off by default. If you turn this indicator on and you're signed in to Claude Code, Codex or Gemini CLI on your PC, Nido reads that session on the spot to ask each service how much of your limit is used. It doesn't save it or send it anywhere else.
- **To phone and From phone.** To move things between your PC and your phone, Nido opens a private address for 15 minutes on your Wi-Fi network only. What you send goes straight from one device to the other, with no servers in between.

## What Nido doesn't do

- It doesn't ask for accounts or sign-ins.
- It shows no ads and uses no trackers.
- It doesn't upload your files, your photos or what you type.
- It doesn't sell or share data with third parties.

## Contact and changes

If you have a question about your privacy, post it [here](https://github.com/JOFLEY/nido-releases/issues). If this page changes, the date at the top says so.

---

# Nido · Privacidad

[English](#nido--privacy) · **Español**

Actualizada el 23 de diciembre de 2026 · se aplica a Nido de Microsoft Store, de winget y del instalador directo.

Nido funciona en tu PC. No tiene cuentas, no muestra publicidad y no vende ni comparte tus datos con nadie. Tus archivos, tus carpetas de Nido y tus ajustes se quedan en tu PC.

## Lo que se queda en tu PC

Para ordenar tu escritorio, Nido lee los íconos de tu escritorio y los accesos directos, y para algunas funciones también tus juegos instalados, los programas que abren con Windows (en Salud del equipo) o el historial del portapapeles de Windows (en los gestos con la rueda). Todo eso se usa en el momento, en tu PC, y no se manda a ningún lado.

Lo que Nido guarda (tus grupos, tus ajustes, el estante, la agenda y un registro técnico para encontrar errores) está en una sola carpeta:

- **Nido de Microsoft Store:** `%LOCALAPPDATA%\Packages\JOFLEY.NidoDesktop_9xxgzbzayh3c4\LocalState\Nido`. Windows la borra cuando desinstalas Nido.
- **Nido de winget o del instalador directo:** `%APPDATA%\Nido`. Puedes borrarla cuando quieras.

El registro técnico nunca se envía.

## Lo único que sale de tu PC

Nido usa internet solo para estas cosas, cada una con un fin concreto:

- **Contar esta PC.** Para saber cuántas personas usan Nido, cada 30 minutos manda un número al azar creado en tu PC, la versión de Nido, la versión de Windows y el idioma. Nunca tus archivos, tu nombre ni tu cuenta. El contador (en Cloudflare) no guarda tu dirección de internet. Se apaga en *Personalizar Nido › General › Contar esta PC*.
- **Actualizaciones.** Nido de Microsoft Store lo actualiza la Store. Nido de winget o del instalador directo busca versiones nuevas en [GitHub](https://github.com/JOFLEY/nido-releases) y las descarga de ahí.
- **El clima.** Solo con el widget del clima puesto. Nido le pregunta a [Open-Meteo](https://open-meteo.com/) por la ciudad que escribes y después por el pronóstico de esa ubicación. Sin cuenta ni datos tuyos. El botón ↗ del widget abre una búsqueda del pronóstico en tu navegador.
- **La portada de la música.** Solo con el widget de música puesto. Si Windows no da la portada de la canción, Nido busca el artista y el título en el buscador público de Apple Music para mostrarla. Cada canción se busca una sola vez.
- **Vistas previas de enlaces del estante.** Solo si lo pides o lo activas en los ajustes del estante. Nido visita la dirección que guardaste en el estante, como lo haría un navegador, para mostrar su título y su imagen.
- **Uso de las IA en Nidobar.** Apagado de fábrica. Si activas este indicador y tienes abierta una sesión de Claude Code, Codex o Gemini CLI en tu PC, Nido lee esa sesión en el momento para preguntarle a cada servicio cuánto de tu límite va usado. No la guarda ni la manda a ningún otro lado.
- **Al celular y Del celular.** Para pasar cosas entre tu PC y tu teléfono, Nido abre por 15 minutos una dirección privada solo en tu red Wi-Fi. Lo que pasas va directo de un equipo al otro, sin servidores de por medio.

## Lo que Nido no hace

- No pide cuentas ni inicios de sesión.
- No muestra publicidad ni usa rastreadores.
- No sube tus archivos, tus fotos ni lo que escribes.
- No vende ni comparte datos con terceros.

## Contacto y cambios

Si tienes una pregunta sobre tu privacidad, escríbela [aquí](https://github.com/JOFLEY/nido-releases/issues). Si esta página cambia, la fecha de arriba lo dice.
