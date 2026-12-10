# Streaming Hub

Un solo icono para todas tus plataformas de streaming.

**Streaming Hub v1.2** — Android · paquete `es.streaminghub.app`

## Qué es

Un hub / lanzador para tus suscripciones. No reproduce el contenido dentro de la app ni guarda tus contraseñas: cada plataforma se abre con su propia app y su propia sesión.

## Plataformas incluidas

- **De pago:** Netflix, HBO Max, SkyShowtime, Rakuten TV, Disney+, Prime Video
- **Gratis:** RTVE Play, Pluto TV, Tubi, VLC
- **Audio:** Spotify, iVoox

Toca una plataforma y se abre su app instalada. Si no está instalada, se abre su web o Google Play.

## Mis sesiones (v1.2)

Apartado para marcar en cuáles ya has iniciado sesión, con enlace directo a "Iniciar sesión" de cada plataforma. El Hub no guarda contraseñas, solo la marca.

No se puede unificar el inicio de sesión: cada plataforma guarda su sesión aparte, cifrada, y Android no deja que otra app la lea.

## Mi lista única con JustWatch (v1.2)

Como las plataformas no comparten su lista, usa una cuenta gratis de JustWatch como lista única: marca tus plataformas en JustWatch y añade títulos a tu lista, y desde el Hub la abres con un toque.

## Seguir viendo

Lista manual dentro del Hub: título, plataforma, temporada/episodio y progreso %.

Se guarda solo en el móvil, sin cuenta.

> Por qué es manual: Netflix, Max, Disney+, Prime y SkyShowtime no ofrecen a apps externas acceso a tu historial ni a tu "seguir viendo", y su DRM / sesión impide embeber su reproductor en otra app.

## Recomendaciones y búsqueda

- Elige tus géneros y ve a lo más visto en España en ese género en JustWatch.
- Busca un título: JustWatch España te dice en cuál de tus plataformas está.

## Instalación

Descarga `streaming-hub-1.2.apk` e instálala en Android.

- APK v1.2, versionCode 3
- Firmada con debug keystore, igual que Nómina Pro y Cursos Gratis
- `streaming-hub.html` es la app web que lleva la APK dentro (`assets/index.html`)

## Archivos

- `README.md` — este archivo
- `streaming-hub.html` — app del Hub
- `streaming-hub-1.2.apk` — APK instalable v1.2
