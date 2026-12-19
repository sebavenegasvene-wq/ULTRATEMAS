# ULTRATEMAS

Elige tus canciones (minimo 2) y juega.

- **Archivos locales:** abre `index.html` con doble clic y elige tus mp3, ogg, wav o flac.
- **Playlist de YouTube:** pega el link de una playlist publica o no listada y cargala sin descargar nada. Sirve para el quiz y el reproductor. Para que YouTube la deje reproducir, abre la pagina desde internet (por ejemplo GitHub Pages) o con un servidor local (`python -m http.server`); con doble clic YouTube suele bloquearlo.
- **Playlist de Spotify:** pega el link y se carga con el reproductor oficial de Spotify en la pestana Reproductor (no se puede usar en el quiz).

## Cuentas y ranking (Firebase)

El login, la recuperación de contraseña, el perfil con foto y el ranking Top 30 usan Firebase (plan gratis Spark). Sin configurarlo, el juego funciona igual pero sin cuentas.

1. Entra a https://console.firebase.google.com y crea un proyecto (puedes desactivar Analytics).
2. **Authentication > Sign-in method**: activa **Correo/contraseña** y, si quieres, **Google**.
3. **Authentication > Settings > Authorized domains**: agrega tu dominio de GitHub Pages (por ejemplo `tuusuario.github.io`) y tu dominio propio si lo tienes.
4. **Firestore Database > Crear base de datos** (modo producción). En la pestaña **Rules** pega esto y publica:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{db}/documents {
    match /users/{uid} {
      allow read: if true;
      allow create: if request.auth != null && request.auth.uid == uid
        && request.resource.data.points == 0
        && request.resource.data.name.size() >= 1 && request.resource.data.name.size() <= 20
        && request.resource.data.photo.size() <= 30000;
      allow update: if request.auth != null && request.auth.uid == uid
        && request.resource.data.name.size() >= 1 && request.resource.data.name.size() <= 20
        && request.resource.data.photo.size() <= 30000
        && request.resource.data.points >= resource.data.points
        && request.resource.data.points <= resource.data.points + 1000;
    }
  }
}
```

5. **Configuración del proyecto > Tus apps > Web (`</>`)**: registra la app y copia `apiKey`, `authDomain`, `projectId` y `appId`. Pégalos en `index.html`, en la línea `const CFG={...}`.
6. Sube los cambios a GitHub. Las claves de Firebase para web son públicas por diseño; lo que protege tus datos son las reglas del paso 4.

