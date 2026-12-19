# TrackDex

Aplicación web (PWA) para jugadores de Pokémon GO. Permite llevar el registro de los mejores Pokémon de cada tipo, analizar sus IVs, generar filtros de búsqueda listos para pegar en el juego y compartir el progreso con una comunidad.

**Demo en vivo:** https://alcaninex.github.io/trackdex/

## Funcionalidades

- **Álbum por tipos:** los mejores atacantes de cada tipo, con barras de progreso. Marcas los que tienes y ves cuáles te faltan.
- **Tracker de IVs:** ordenación (por ejemplo, peores primero) y comparador para decidir en qué Pokémon invertir recursos.
- **Generador de filtros:** crea un filtro de búsqueda, cópialo y pégalo directamente en Pokémon GO.
- **Planificador de equipos** para incursiones.
- **Comunidades:** registro e inicio de sesión, miembros, progreso compartido, chat y mensajes privados.
- **Instalable como app** (PWA) con service worker.

## Tecnologías

- HTML, CSS y JavaScript, sin frameworks
- Firebase Authentication y Cloud Firestore, con reglas de seguridad propias (`firestore.rules`)
- Firebase Hosting y GitHub Pages
- Service Worker y Web App Manifest

## Estructura

```
trackdex/
├── index.html        Interfaz de la aplicación
├── src/
│   ├── scripts/      Lógica de la app (UI, helpers, Firebase)
│   └── data/         Datos de Pokémon (estadísticas base, etc.)
├── rankings-data.js  Rankings de atacantes
├── sw.js             Service worker
├── manifest.json     Configuración de la PWA
└── firestore.rules   Reglas de seguridad de Firestore
```

## Cómo ejecutarlo en local

La app usa módulos de JavaScript, así que hay que abrirla con un servidor local (no con doble clic):

```bash
python -m http.server 8080
# y abre http://localhost:8080
```

## Autor

Alejandro Alcalá Romero · [LinkedIn](https://www.linkedin.com/in/alejandro-alcala-romero/)
