# ULTRATEMAS

Adivina la canción escuchando solo un trocito. Mientras menos tiempo necesites, más puntos ganas.

## Cómo jugar

1. Entra a la pestaña **Quiz**.
2. Carga tus canciones (mínimo 2, mira las opciones abajo).
3. Toca **Jugar**.
4. Toca **Escuchar** y escribe el nombre de la canción. Puedes elegir una sugerencia de la lista.
5. Si no la sabes, toca **Escuchar más** para oír un trozo más largo, o **Rendirme** para ver la respuesta.
6. Toca **Siguiente canción** para seguir.

## Puntos

Cada ronda empieza con un trozo de 0,1 segundos. Cada vez que pides más tiempo, el trozo crece y el premio baja.

| Trozo que escuchaste | Puntos si aciertas |
|---|---|
| 0,1 s | 1000 |
| 0,5 s | 800 |
| 1 s | 650 |
| 2 s | 500 |
| 4 s | 350 |
| 8 s | 200 |
| 16 s | 100 |

Si activas **Empezar en un punto al azar**, el trozo no parte desde el inicio de la canción (modo difícil).

## Cómo cargar canciones

- **Archivos de tu computador o celular:** toca **Elegir canciones** y selecciona tus archivos mp3, ogg, wav o flac. El nombre del archivo es la respuesta. Tus archivos no se suben a ningún lado.
- **Playlist de YouTube:** pega el link de una playlist pública o no listada y toca **Cargar**. El título de cada video es la respuesta. Funciona en el quiz y en el reproductor (cárgala en cada uno).
- **Tu cuenta de YouTube:** toca **Vincular cuenta de YouTube**, acepta el permiso de solo lectura de Google, marca con las casillas las playlists que quieras (incluye *Videos que me gustan*) y toca **Usar seleccionadas**. Sirve para las privadas también. Ver "Configurar la vinculación" más abajo.
- **Playlist de Spotify:** pega el link y suena en la pestaña **Reproductor** con el reproductor oficial de Spotify. No se puede usar en el quiz.

Puedes mezclar archivos y una playlist de YouTube en la misma lista.

**El quiz y el reproductor tienen listas separadas:** las canciones que cargas en una pestaña no aparecen en la otra. Así el reproductor no te revela la canción que estás adivinando.

## Reproductor

En la pestaña **Reproductor** puedes escuchar tus canciones como en cualquier reproductor, con buscador, modo aleatorio, repetir, volumen y visualizador. Si cambias de pestaña, la música sigue sonando en un mini reproductor.

## Cuenta y ranking

Puedes jugar sin cuenta. Si quieres guardar tus puntos y aparecer en el **Top 30**:

1. Toca **Iniciar sesión**.
2. Elige **Crear cuenta** (con tu correo y un nombre de jugador) o **Continuar con Google**.
3. Juega. Tus puntos se suman a tu total.

Para sumar al ranking, la partida debe tener **20 canciones o más** cargadas.

**¿Olvidaste tu contraseña?** En la pantalla de inicio de sesión escribe tu correo y toca **¿Olvidaste tu contraseña?**. Te llegará un enlace para crear una nueva (revisa también spam).

**Editar perfil:** una vez dentro, toca **Editar perfil** para cambiar tu nombre y subir tu foto de perfil.

**Borrar tu cuenta:** en **Editar perfil**, toca **Borrar mi cuenta** y confirma. Se eliminan tu perfil, tu foto y tus puntos, y no se puede deshacer.

## Consejos

- Cuantas más canciones tengas, más variada y difícil es la partida.
- Si una canción de YouTube no carga, puede que su dueño no permita reproducirla fuera de YouTube. Se salta sola.
- Para que el sonido funcione bien, toca la pantalla al menos una vez antes de empezar (los navegadores bloquean el audio hasta que interactúas).

## Configurar la vinculación con YouTube (una sola vez)

El botón necesita un ID de cliente de Google. Es un dato público, no es una contraseña.

1. En Google Cloud (proyecto `ultratemas-15042`), activa **YouTube Data API v3** en la Biblioteca de APIs.
2. En **Credenciales**, crea un **ID de cliente de OAuth** de tipo **Aplicación web**. En **Orígenes autorizados de JavaScript** agrega la dirección de tu página, por ejemplo `https://ultratemas.ultratemas-support.workers.dev`.
3. En la pantalla de consentimiento (**Google Auth Platform**), agrega el permiso `youtube.readonly` y, mientras la app esté en modo de prueba, agrega las cuentas de Google que podrán vincular como **usuarios de prueba**.
4. Copia el ID de cliente (termina en `.apps.googleusercontent.com`) y pégalo en `index.html`, en la línea `const YT_CLIENT_ID=''`.

Mientras la app esté en modo de prueba solo pueden vincular las cuentas que agregaste como usuarios de prueba. Para abrirla a cualquier persona, Google exige verificar la app.
