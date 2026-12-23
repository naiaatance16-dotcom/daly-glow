DAILY GLOW — PRIMERA VERSIÓN

Incluye:
- Diseño adaptable a iPhone.
- Navegación: Inicio, Mi día, Hábitos, Estudios, Semana, Diario y Ajustes.
- Guardado local en el navegador (localStorage).
- Exportación de copia de seguridad JSON.
- Temporizador de concentración.
- Estructura PWA y modo sin conexión básico.

IMPORTANTE SOBRE PRIVACIDAD:
Los datos se guardan en el almacenamiento local del navegador de este dispositivo. No hay cuenta ni servidor de datos. Si borras los datos del sitio o cambias de navegador/dispositivo, puedes perderlos; exporta copias de seguridad regularmente.
El código publicado en GitHub Pages será visible públicamente, pero tus entradas y tareas locales no se publican.

PUBLICAR GRATIS CON GITHUB PAGES:
1. En un ordenador, entra en https://github.com y crea una cuenta si no tienes.
2. Crea un repositorio nuevo llamado daily-glow (puede ser público).
3. Sube index.html, manifest.json, sw.js e icon.svg a la raíz del repositorio.
4. En Settings > Pages, en Build and deployment elige Deploy from a branch.
5. Selecciona la rama main y la carpeta /(root), y guarda.
6. Espera a que GitHub Pages publique la web. La dirección será https://TU-USUARIO.github.io/daily-glow/
7. En el iPhone, abre esa dirección con Safari > botón Compartir > Añadir a pantalla de inicio.

NOTIFICACIONES:
Esta primera versión solicita permiso y puede mostrar una notificación al terminar un temporizador si la página sigue activa. Los recordatorios programados fiables cuando la app está cerrada requieren configurar un servicio de notificaciones push; lo abordaremos en una fase posterior. En iOS, las notificaciones web push requieren añadir la app a la pantalla de inicio y conceder permiso.

Para uso privado: mantén los datos personales fuera del código. El repositorio puede ser público, aunque la información guardada en el iPhone permanece local.
