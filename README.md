# SIMBOXX Portable System

Consola retro web con selector de ROMs (`GB`, `GBC`, `GBA`, `NES`, `SNES`, `ARCADE`) y flujo multijugador exclusivo para **Neo Geo** (`Partida privada` y `Partida multijugador` con renombrado de partida y unión como `P2`).

## Subir a GitHub y desplegar en Vercel
1. Crea un repositorio nuevo en **GitHub** y sube `index.html`, `vercel.json` y `README.md`.
2. Entra a **Vercel**, importa tu repositorio de GitHub y haz clic en **Deploy** (no requiere build step).
3. Abre la URL de Vercel en los dispositivos, carga tu `neogeo.zip` y tus ROMs de Neo Geo (`mslug.zip`, `kof98.zip`, etc.).

## Nota sobre descubrimiento entre distintos celulares
En el navegador, `BroadcastChannel` enlaza pestañas/ventanas en el mismo equipo. Para que dos celulares distintos en la misma red Wi-Fi descubran partidas activas automáticamente en Vercel, configura `NEOGEO_SIGNALING_WS_URL` en `index.html` apuntando a un servidor WebSocket ligero (`wss://...`).