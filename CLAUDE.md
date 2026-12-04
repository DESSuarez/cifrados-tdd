# CLAUDE.md · Cifrados Tiempo de Dios

Todo en español: interfaz, textos, commits y comentarios. **Línea visual de Tiempo de Dios** (la de tiempodedios.mx, rediseño del 3 de diciembre de 2026), con sus tokens en `app/tema.css`: Night y crema (`#FEF9ED`) que se alternan y Flame como único acento; Baby blue, Deep sea green, Sol, Lavanda y Rosa solo para datos (estados, etiquetas, secciones de la canción); Archivo (condensada y en mayúsculas en los títulos) e IBM Plex Mono. Sin degradados; sombra solo en paneles flotantes. No inventes colores. El rediseño avanza en la rama `linea-visual` (pasos en la bitácora del manual): no se sube a `main` hasta que Diego lo apruebe.

**Manual:** `docs/MANUAL.md`. Actualízalo con cada cambio (sección + entrada en la bitácora). El análisis de SongbookPro está en `docs/ANALISIS-SONGBOOKPRO.md`.

## Propósito
Librería de cifrados compartida por todos los ministerios de Tiempo de Dios: transporte sin errores, tono guardado por artista, sets por ministerio en tiempo real, pistas con cambio de tono, constructor sencillo con acordes exactos sobre la sílaba, manual de señas y funcionamiento sin internet.

## Reglas
- Sin build: HTML/CSS/JS plano, librerías por CDN con versión fija (supabase-js 2.45.4, Tone.js 14.8.49, JSZip 3.10.1).
- Formato de canción: ChordPro (compatible con SongbookPro).
- Toda escritura pasa por `DATOS.guardar/borrar` (local + bandeja de salida). Nunca escribir directo a Supabase desde la UI.
- Cambios a `cifrado.js` → correr `node test/cifrado.test.js`.
- Cambios a cualquier archivo de `app/` → subir `VERSION` en `app/sw.js`.

## Probar
`cd app && python3 -m http.server 8000`. Sin `config.publico.js` lleno corre en modo local (IndexedDB).

## Despliegue
- Producción: `cifrados.tiempodedios.mx` (Hostinger). Repo `github.com/Tiempo-de-Dios/cifrados-tdd` (organización de GitHub de Tiempo de Dios desde el 2 de diciembre de 2026; antes `DESSuarez`), rama `main`.
- GitHub Actions por FTP (`.github/workflows/desplegar.yml`) en cada push a `main`, igual que la Bitácora. Secretos: `FTP_SERVIDOR`, `FTP_USUARIO`, `FTP_CONTRASENA` (cuenta FTP limitada a la carpeta del subdominio). El `.htaccess` sirve solo `app/`.
- Supabase: proyecto propio `cifrados-tdd` (no el de la Bitácora, para no mezclar cuentas).
- Después: Capacitor para Mac y iPhone con el mismo código.
