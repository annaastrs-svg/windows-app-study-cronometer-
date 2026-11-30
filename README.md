Cronómetro de estudio

Un cronómetro para Windows que siempre está encima de todo. Lo puedes dejar en una esquina mientras ves un video de YouTube en pantalla completa, lees un PDF o haces la tarea, y no se esconde.

Lo hice porque quería ver cuánto estudio de verdad cada día y por materia, sin tener que abrir otra pestaña cada rato.

capturas

Descargar
Ve a Releases y baja el .zip más nuevo.
Descomprímelo (clic derecho > Extraer todo). No lo abras desde adentro del zip.
Abre Cronometro.exe.

La primera vez Windows te va a decir "Windows protegió tu PC" porque la app no está firmada. Dale a "Más información" y luego a "Ejecutar de todas formas".

Si ya tenías una versión anterior, ciérrala antes de abrir la nueva. Tus tiempos se pasan solos.

Qué hace
Cuenta horas y minutos (HH:MM). Le pones título, por ejemplo "Estudio mate", y le das play.
Con el cuadrito (stop) se guarda con título, fecha, hora y duración, y queda listo para el siguiente.
Cuenta cuántas veces le pusiste pausa y cuánto tiempo estuviste en pausa.
Siempre está encima de todas las ventanas, aunque tengas un video en pantalla completa. Se puede apagar con el botón del pin.
La ventana se puede hacer del tamaño que quieras y los números crecen o se achican solos.
Menú
Tiempos: tu historial. Puedes seguir con un tiempo que ya tenías (vuelve a salir en pantalla y sigue contando), cambiar de tema sin parar, reiniciar a 0, borrar, guardar una copia en .csv (se abre en Excel) e importar una copia.
Resumen: cuántos días llevas estudiando sumando todas tus materias, el total, cuánto es si lo juntas todo seguido, tu racha, tu mejor día, una gráfica de los últimos 7 días, tus pausas y cuánto llevas de cada materia.
Meta: te pones una meta de horas para el día. Abajo del cronómetro sale una barrita que se va llenando y te avisa cuando la cumples.
Fondos: fotos de gatos, transparente, tus propias fotos o GIFs, o un gadget.
Frases: frases motivacionales que van cambiando. Puedes agregar las tuyas y elegir cada cuánto cambian.
Gadgets

En vez de una foto, el cronómetro puede ser un aparato. El tiempo sale en su pantallita y sus botones sí funcionan:

Gadget	Play / pausa	Stop y guardar	Menú
Game Boy	A	B	START (SELECT abre tus tiempos)
Game & Watch	A o PAUSE/SET	B	GAME (TIME abre tus tiempos)
Tamagotchi	botón 1	botón 2	botón 3
Celular Panasonic	verde	rojo	centro
Pocket PC Qtek	izquierdo	derecho	centro
Modo limpio

Quita el título, los botones, la frase y la barrita, y deja solo el número con tu fondo. Clic en el número para play / pausa. Para que todo regrese, usa el ojito de la esquina o la tecla L.

Teclas
Tecla	Qué hace
Espacio	play / pausa
M	abrir o cerrar el menú
L	modo limpio
Esc	cerrar el menú
Ctrl + rueda del mouse	cambiar el tamaño
Ctrl + / Ctrl -	cambiar el tamaño

También puedes cambiar el tamaño jalando la esquinita de abajo a la derecha, y moverlo arrastrándolo desde cualquier parte.

Dónde se guardan mis datos

Todo se queda en tu compu, en %APPDATA%\Cronometro. No se sube a ningún lado. Si quieres un respaldo, usa "Guardar copia" en el menú de Tiempos.

Correrlo desde el código

Necesitas Node.js.

npm install --save-dev electron
npm start

Para hacer el .exe de Windows:

npx @electron/packager . Cronometro --platform=win32 --arch=x64 --asar
Archivos
main.js: la ventana (siempre encima, transparente, tamaño).
preload.js: conecta la ventana con la página.
index.html, style.css, app.js: el cronómetro y el menú.
gadgets.js: la lista de fondos, gadgets y frases, con la posición de la pantalla y los botones de cada gadget.
img/ y fonts/: imágenes y letras.
Cómo hace para quedarse encima de todo

Una página web normal no puede ponerse encima de otras ventanas, por eso es una app de escritorio hecha con Electron. La ventana usa setAlwaysOnTop(true, 'screen-saver'), que es el nivel más alto que deja Windows. Cada segundo y medio lo vuelve a pedir por si otra ventana se le puso encima.

Para que los gadgets tengan su forma real, la ventana es transparente. Las ventanas transparentes de Electron no se pueden redimensionar de la forma normal, así que el tamaño se cambia con la esquinita, Ctrl + rueda o las lupitas.

Cosas que no hace (todavía)
Algunos juegos en pantalla completa "exclusiva" sí lo pueden tapar. YouTube, Netflix y el navegador no.
Las partes transparentes alrededor de un gadget no dejan pasar clics a lo que está atrás.
Solo está probado en Windows.
Versiones
v2.3: cambiar tamaño en gadgets (esquinita, Ctrl + rueda, lupitas), modo limpio con fondo, seguir con un tiempo anterior, cambiar de tema, reiniciar a 0, agregar tus propios fondos.
v2.2: contador de pausas, modo solo el número.
v2: menú con resumen, meta diaria, fondos, gadgets y frases. Pasa solo tus tiempos de la v1.
v1: cronómetro que siempre está encima, con título e historial.
Créditos

Hecho por Anna Antunez

Letras Press Start 2P y VT323 (licencia SIL Open Font License).
Las fotos de los gadgets son de los productos originales y sus marcas son de sus dueños. Este es un proyecto personal sin fines de lucro.
