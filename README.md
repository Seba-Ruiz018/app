# Mi Plan — app de entrenamiento

App web instalable (PWA) con tu rutina del día, un temporizador de circuito, el check-in diario y tu historial. Funciona sin internet y sin Claude. Los datos se guardan solo en tu iPhone.

## Subirla gratis a GitHub Pages (unos 5 minutos)

1. Crea un repositorio público en GitHub, por ejemplo `mi-plan`.
2. Sube los 6 archivos de esta carpeta a la raíz del repo: `index.html`, `sw.js`, `manifest.webmanifest` y los tres `icon-*.png`.
   - Desde la web: **Add file → Upload files**.
   - O desde la terminal:
     ```bash
     git init && git add . && git commit -m "Mi Plan"
     git branch -M main
     git remote add origin https://github.com/TU_USUARIO/mi-plan.git
     git push -u origin main
     ```
3. En el repo ve a **Settings → Pages**. En *Source* elige **Deploy from a branch**, rama `main`, carpeta `/ (root)` y guarda.
4. En uno o dos minutos tendrás la app en `https://TU_USUARIO.github.io/mi-plan/`.

## Instalarla en el iPhone

1. Abre ese enlace en **Safari** (en Chrome no se puede instalar en iPhone).
2. Toca **Compartir → Agregar a pantalla de inicio**.
3. Ábrela desde el ícono: se ve a pantalla completa, como una app.

## Para tener en cuenta

- **Tus datos** viven en el iPhone. Si borras la app o los datos de Safari, se pierden. Usa **Ajustes → Guardar respaldo** de vez en cuando.
- **Claude no ve tus check-ins.** Usa **Ajustes → Copiar resumen** y pégalo en el chat.
- **Sonido:** el temporizador pita al terminar cada paso. Si el iPhone está en modo silencio, no suena.
- **Pantalla:** durante la sesión la app intenta mantener la pantalla encendida (iOS 16.4 o superior).
- **Recordatorios:** iOS no deja que una app web así mande notificaciones sin un servidor. Los recordatorios siguen llegando por Claude o con una alarma del iPhone.
- **Actualizar:** si cambias algún archivo y lo vuelves a subir, la app se actualiza sola la próxima vez que la abras con internet.
