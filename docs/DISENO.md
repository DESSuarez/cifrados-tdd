# Manual de diseño · Tiempo de Dios

Sistema de diseño compartido entre CifraDios, la Bitácora TDD y cualquier proyecto de Tiempo de Dios.
Todo en un solo archivo CSS embebido, sin framework, sin build.

---

## 1. Tokens de color

### Paleta base (7 colores institucionales)

| Nombre       | Variable     | Hex claro   | Uso principal                        |
|-------------|-------------|-------------|--------------------------------------|
| Night       | `--night`   | `#1B1C1A`   | Fondo oscuro, banda, texto en claro  |
| Flame       | `--flame`   | `#FF3D1A`   | Acento principal, CTAs, acordes      |
| Baby blue   | `--baby`    | `#98D5E0`   | Focus, hover en banda, links secundarios |
| Deep sea    | `--sea`     | `#457A7F`   | Secciones, chips, acentos terciarios |
| Sol         | `--sol`     | `#F2B33D`   | Avisos, estados pendientes, estrellas |
| Lavanda     | `--lav`     | `#7E5BD0`   | Señas, enlaces de red local          |
| Rosa        | `--rosa`    | `#D9558E`   | Perfil, favoritas, amistad           |

### Tokens semánticos

```css
:root {
  /* Fondos y texto */
  --bg: #FFFFFF;             /* fondo de página */
  --surface: #F4F7F7;        /* tarjetas, paneles, inputs */
  --fg: #1B1C1A;             /* texto principal */
  --muted: #5E6766;          /* texto secundario, placeholders */
  --line: #DDE5E5;           /* bordes, separadores */
  --band: #1B1C1A;           /* fondo del header/banda */

  /* Color de área (el acento de cada sección, por defecto Flame) */
  --area: var(--flame);
  --area-ink: var(--flame);   /* texto sobre fondo claro */
  --area-soft: var(--flame-soft); /* fondo sutil del área */
  --on-area: #FFFFFF;         /* texto sobre --area */

  /* Variantes suaves (fondos tenues) */
  --baby-ink: #2B7B8A;    --baby-soft: #E3F3F6;
  --flame-soft: #FFE7E1;
  --sea-text: #3A6A6F;    --sea-soft: #E2EEEF;
  --sol-ink: #8A5A00;      --sol-soft: #FDF1D8;
  --lav-ink: #5E3FAE;      --lav-soft: #EEE8FA;
  --rosa-ink: #B23A70;     --rosa-soft: #FBE6EF;
}
```

### Modo oscuro

```css
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    --bg: #1B1C1A;
    --surface: #242623;
    --fg: #F5F7F6;
    --muted: #A3ADAC;
    --line: #353835;
    --band: #121311;
    --sea-text: #8CC3C8;
    --baby-ink: #98D5E0;
    --baby-soft: #203033;
    --flame-soft: #3A2019;
    --sea-soft: #1F3133;
    --sol-ink: #F2B33D;
    --sol-soft: #352B17;
    --lav: #9A7BE6;      --lav-ink: #B9A3EE;  --lav-soft: #2A2440;
    --rosa: #E06A9C;     --rosa-ink: #F08BB7;  --rosa-soft: #3A1F2B;
    color-scheme: dark;
  }
}
/* También duplicar en :root[data-theme="dark"] para el toggle manual */
```

### Tema retro (opcional)

```css
:root[data-theme="retro"] {
  --night: #0B0221;  --flame: #FF2E88;  --baby: #00E5FF;
  --sea: #2BFF88;    --sol: #FFE600;
  --bg: #0B0221;     --surface: #170A3A;
  --fg: #F4ECFF;     --muted: #B9A6E8;  --line: #3A2373;
  --band: #05010F;
  /* ... más variantes neon */
}
```

---

## 2. Tipografía

### Fuentes

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Archivo:wdth,wght@62..125,400..900&family=IBM+Plex+Mono:wght@400;500&display=swap">
```

| Variable      | Fuente                     | Uso                              |
|--------------|---------------------------|----------------------------------|
| `--display`  | `"Archivo", "Arial Black", sans-serif` | Títulos, contadores, botones prominentes |
| `--body`     | `"Archivo", "Helvetica Neue", sans-serif` | Texto corrido, labels, controles |
| `--mono`     | `"IBM Plex Mono", ui-monospace, Menlo` | Tags, contadores, estados, tonos |

### Escala tipográfica

| Elemento     | Familia     | Peso         | Tamaño               | Extra             |
|-------------|-------------|-------------|----------------------|-------------------|
| h1          | `--display` | 900         | `clamp(30px, 6vw, 48px)` | `font-stretch: 112%`, `letter-spacing: -.02em` |
| h2 (caja)   | `--display` | 900         | `22px`               |                   |
| h3 (caja)   | `--display` | 900         | `18px`               |                   |
| Nombre set  | `--display` | 800         | `17px`               |                   |
| Fila librería | `--display` | 800       | `16px`               |                   |
| Body        | `--body`    | 400         | `15px`               | `line-height: 1.5` |
| Botón (.btn)| `--display` | 800         | `15px`               |                   |
| Chip        | —           | 700         | `12px`               |                   |
| Status/mono | `--mono`    | 500         | `13px`               |                   |
| Label (sidesec) | `--mono` | 500 → 600 | `11px`               | `letter-spacing: .12em`, `uppercase` |

---

## 3. Espaciado y layout

### Contenedor principal

```css
.wrap {
  max-width: 1040px;
  margin: 0 auto;
  padding-left: max(16px, env(safe-area-inset-left));
  padding-right: max(16px, env(safe-area-inset-right));
}
```

### Shell (layout maestro)

```css
.shell { display: flex; min-height: 100vh; }
.maincol { flex: 1; min-width: 0; }
.side { width: 264px; flex: none; position: sticky; top: 0; height: 100dvh; }
```

- En `≤ 900px`: sidebar se vuelve drawer (position fixed, translateX).
- En `> 900px` con `data-lateral="oculta"`: sidebar se esconde y aparece al hover izquierdo.

### Zonas seguras (PWA / iPhone)

```css
.band { padding-top: env(safe-area-inset-top); }
.barramovil { padding-bottom: calc(6px + env(safe-area-inset-bottom)); }
@media (display-mode: standalone) {
  .band { padding-top: calc(env(safe-area-inset-top) + 10px); }
  .maincol { padding-bottom: calc(84px + env(safe-area-inset-bottom)) !important; }
}
```

### Gap estándar

| Contexto       | Gap     |
|---------------|---------|
| Entre cards   | `10px`  |
| Dentro de card| `14px`  |
| Form fields   | `12px`  |
| Chips         | `6px`   |
| Botones row   | `8px`   |
| Contenido main| `24px`  |

---

## 4. Componentes

### 4.1 Banda (header)

```css
.band {
  background: var(--band);    /* Night / más oscuro */
  color: #fff;
  border-bottom: 8px solid var(--area);  /* Flame por defecto */
}
```

- **Tag de área**: pill coloreado con `--area`, texto uppercase, font-display 800, 12px
- **Título**: h1 con font-display 900, font-stretch 112%
- **Sub**: font-mono 13px, color `#C9D2D1`, datos separados por `·`
- **NavBtn**: pill transparente con borde `#4A4D49`, hover → baby blue

### 4.2 Sidebar (menú lateral)

```css
.areanav a {
  display: flex; align-items: center; gap: 10px;
  padding: 7px 10px; border-radius: 10px;
  font-weight: 700; font-size: 14.5px;
}
.areanav a[aria-current="page"] {
  background: color-mix(in srgb, var(--c) 20%, transparent);
}
/* Indicador izquierdo */
.areanav a[aria-current="page"]::before {
  width: 4px; border-radius: 4px; background: var(--c);
}
/* Icono */
.areanav .ic {
  width: 30px; height: 30px; border-radius: 9px;
  background: var(--c); color: #fff;
}
/* Contador */
.areanav .cnt {
  font: 500 11.5px var(--mono); border: 1px solid var(--line);
  border-radius: 99px; padding: 1px 8px;
}
```

Cada enlace recibe `style="--c:var(--flame)"` (o `--sea`, `--sol`, etc.) para su color.

### 4.3 Botones

```css
/* Primario */
.btn {
  height: 46px; border: 0; border-radius: 10px; padding: 0 20px;
  font: 800 15px var(--display);
  background: var(--area); color: var(--on-area);
}
.btn:hover { filter: brightness(.94); }

/* Ghost */
.btn.ghost {
  background: transparent; color: var(--fg);
  border: 1.5px solid var(--line);
}
.btn.ghost:hover { border-color: var(--area-ink); }

/* Tamaños */
.btn.sm { height: 34px; font-size: 13px; border-radius: 8px; }
.btn.xs { height: 28px; font-size: 12px; border-radius: 7px; }
```

### 4.4 Campos de formulario

```css
.field {
  height: 46px;
  border: 1.5px solid var(--line);
  background: var(--bg);
  border-radius: 10px;
  padding: 0 14px;
}
.field:focus {
  border-color: var(--area-ink);
  outline: none;
}
```

### 4.5 Chips

```css
.chip {
  display: inline-flex; align-items: center; gap: 4px;
  height: 24px; padding: 0 9px; border-radius: 99px;
  background: var(--surface); color: var(--muted);
  font-weight: 700; font-size: 12px;
  border: 1px solid var(--line);
}
/* Variantes */
.chip.tono  { font-family: var(--mono); color: var(--fg); }
.chip.mio   { background: var(--flame-soft); color: var(--flame); border-color: transparent; }
.chip.pista { background: var(--baby-soft); color: var(--baby-ink); border-color: transparent; }
.chip.est   { background: transparent; color: var(--sol); border-color: var(--sol); }
```

### 4.6 Toggle chips (filtros)

```css
.tchip {
  height: 30px; padding: 0 12px; border-radius: 99px;
  border: 1.5px solid var(--line);
  font-size: 13px; font-weight: 700;
  color: var(--fg); background: var(--bg);
}
.tchip:hover { border-color: var(--c, var(--area)); }
.tchip.on {
  background: var(--c, var(--area));
  border-color: var(--c, var(--area));
  color: #fff;
}
```

### 4.7 Tarjetas

```css
.caja {
  border: 1px solid var(--line);
  border-radius: 16px;
  padding: 18px;
  background: var(--surface);
}
.caja h3 {
  margin: 0 0 10px;
  font: 900 18px var(--display);
}
```

### 4.8 Listas (canciones, sets)

```css
/* Fila de canción */
.srow {
  display: flex; align-items: center; gap: 12px;
  padding: 12px; border-bottom: 1px solid var(--line);
  border-radius: 10px;
  transition: background .18s, box-shadow .18s, transform .18s;
}
.srow:hover {
  background: var(--surface);
  box-shadow: 0 2px 8px rgba(0,0,0,.06);
  transform: translateY(-1px);
}

/* Tarjeta de set */
.setcard {
  display: grid;
  grid-template-columns: 76px 1fr auto;
  gap: 14px; align-items: center;
  padding: 14px;
  border: 1px solid var(--line);
  border-radius: 14px;
  background: var(--surface);
  transition: border-color .18s, box-shadow .18s, transform .18s;
}
.setcard:hover {
  border-color: var(--area);
  box-shadow: 0 4px 16px rgba(0,0,0,.08);
  transform: translateY(-2px);
}
```

### 4.9 Separadores de sección

```css
.letra-h {
  font: 500 12px var(--mono);
  letter-spacing: .12em;
  color: var(--muted);
  padding: 14px 4px 6px;
  border-bottom: 1px solid var(--line);
  position: sticky; top: 0;
  background: var(--bg);
  z-index: 2;
}
```

### 4.10 Estado vacío

```css
.empty {
  border: 1.5px dashed var(--line);
  border-radius: 18px;
  padding: 40px 28px;
  display: flex; flex-direction: column;
  gap: 12px; align-items: center; text-align: center;
  background: linear-gradient(135deg,
    color-mix(in srgb, var(--area-soft) 40%, var(--bg)), var(--bg));
}
.empty .eic {
  width: 56px; height: 56px; border-radius: 16px;
  background: var(--area-soft); color: var(--area-ink);
}
.empty strong { font: 900 20px var(--display); }
.empty p { color: var(--muted); max-width: 48ch; }
```

### 4.11 Toasts

```css
.toast {
  position: fixed; left: 50%; bottom: 20px;
  transform: translateX(-50%);
  background: var(--night); color: #fff;
  padding: 10px 18px; border-radius: 99px;
  font-weight: 600; font-size: 14px;
  border: 1.5px solid var(--sea);
  z-index: 90;
}
```

### 4.12 Diálogos

```css
dialog {
  border: 0; border-radius: 18px; padding: 0;
  background: var(--bg); color: var(--fg);
  max-width: min(560px, calc(100vw - 32px));
  box-shadow: 0 30px 80px rgba(0,0,0,.4);
}
dialog::backdrop { background: rgba(0,0,0,.5); }
.dlg {
  padding: 22px;
  display: flex; flex-direction: column; gap: 14px;
}
.dlg h2 { font: 900 22px var(--display); }
```

### 4.13 Avatares

```css
.av {
  width: 32px; height: 32px; border-radius: 50%;
  background: var(--flame); color: #fff;
  display: grid; place-items: center;
  font-weight: 800; font-size: 13px;
}
/* XXL (perfil) */
.av.xxl {
  width: 176px; height: 176px; font-size: 64px;
  border: 6px solid var(--surface);
}
```

### 4.14 Indicador de sync

```css
.sync {
  display: flex; align-items: center; gap: 8px;
  font: 500 12px var(--mono); color: var(--muted);
  padding: 8px 10px; border-radius: 10px;
  background: var(--bg); border: 1px solid var(--line);
}
.sync i { width: 9px; height: 9px; border-radius: 50%; background: #1DB954; }
.sync.pend i { background: var(--sol); }
.sync.off i  { background: var(--muted); }
.sync.err i  { background: var(--flame); }
```

### 4.15 Barra móvil (bottom nav)

```css
@media (max-width: 900px) {
  .barramovil {
    display: flex; position: fixed;
    left: 0; right: 0; bottom: 0; z-index: 40;
    background: color-mix(in srgb, var(--bg) 92%, transparent);
    backdrop-filter: blur(12px);
    border-top: 1px solid var(--line);
  }
  .barramovil a {
    flex: 1; flex-direction: column; align-items: center;
    gap: 2px; font: 700 11px var(--body);
    color: var(--muted);
  }
  .barramovil [aria-current="page"] {
    color: var(--fg);
    background: color-mix(in srgb, var(--flame) 14%, transparent);
  }
  .barramovil [aria-current="page"] .ic { color: var(--flame); }
}
```

---

## 5. Patrones de estilo

### Focus visible

```css
:focus-visible {
  outline: 3px solid var(--baby);
  outline-offset: 2px;
  border-radius: 6px;
}
```

### Hover con elevación (cards/filas)

```css
transition: background .18s ease, box-shadow .18s ease, transform .18s ease;
/* hover: */
background: var(--surface);
box-shadow: 0 2px 8px rgba(0,0,0,.06);
transform: translateY(-1px);  /* -2px para cards grandes */
```

### Color de área por sección (nav)

Cada enlace usa `style="--c:var(--flame)"` y los estilos usan `var(--c)` para el icono, el indicador activo y el hover. Colores por sección:

| Sección      | Variable      |
|-------------|--------------|
| Librería    | `--flame`    |
| Sets        | `--sea`      |
| Nueva       | `--sol`      |
| Banco       | `--baby-ink` |
| Perfil      | `--rosa`     |
| Ministerios | `--rosa`     |
| Amigos      | `--sea`      |
| Usuarios    | `--sol`      |
| Ajustes     | `--baby-ink` |
| Señas       | `--lav`      |
| Stats       | `--lav`      |

### Glassmorphism (controles sticky)

```css
background: color-mix(in srgb, var(--bg) 92%, transparent);
backdrop-filter: blur(8px);
-webkit-backdrop-filter: blur(8px);
```

### Border radius

| Elemento    | Radio    |
|------------|----------|
| Pills/chips| `99px`   |
| Tarjetas   | `14-18px`|
| Botones    | `10px`   |
| Inputs     | `10px`   |
| Iconos nav | `9px`    |
| Badges     | `6-7px`  |

---

## 6. Breakpoints

| Breakpoint  | Comportamiento                                      |
|------------|-----------------------------------------------------|
| `> 900px`  | Sidebar fija, layout de 2 columnas                   |
| `≤ 900px`  | Sidebar drawer, bottom nav visible, padding extra    |
| `≤ 640px`  | Controles de canción en grid, items compactos        |
| `≤ 600px`  | Tablas más compactas (stats)                         |

---

## 7. Receta para un proyecto nuevo

```html
<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
  <meta name="theme-color" content="#1B1C1A">
  <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Archivo:wdth,wght@62..125,400..900&family=IBM+Plex+Mono:wght@400;500&display=swap">
  <style>
    :root {
      --night:#1B1C1A; --flame:#FF3D1A; --baby:#98D5E0; --sea:#457A7F; --sol:#F2B33D;
      --lav:#7E5BD0; --rosa:#D9558E;
      --bg:#FFFFFF; --surface:#F4F7F7; --fg:#1B1C1A; --muted:#5E6766; --line:#DDE5E5;
      --baby-ink:#2B7B8A; --baby-soft:#E3F3F6;
      --flame-soft:#FFE7E1; --sea-soft:#E2EEEF; --sea-text:#3A6A6F;
      --sol-ink:#8A5A00; --sol-soft:#FDF1D8;
      --lav-ink:#5E3FAE; --lav-soft:#EEE8FA;
      --rosa-ink:#B23A70; --rosa-soft:#FBE6EF;
      --band:#1B1C1A;
      --area:var(--flame); --area-ink:var(--flame); --area-soft:var(--flame-soft); --on-area:#fff;
      --display:"Archivo","Arial Black",sans-serif;
      --body:"Archivo","Helvetica Neue",sans-serif;
      --mono:"IBM Plex Mono",ui-monospace,Menlo,monospace;
    }
    @media (prefers-color-scheme:dark){:root:not([data-theme="light"]){
      --bg:#1B1C1A;--surface:#242623;--fg:#F5F7F6;--muted:#A3ADAC;--line:#353835;
      --band:#121311;--baby-ink:#98D5E0;--baby-soft:#203033;--flame-soft:#3A2019;
      --sea-soft:#1F3133;--sea-text:#8CC3C8;--sol-ink:#F2B33D;--sol-soft:#352B17;
      --lav:#9A7BE6;--lav-ink:#B9A3EE;--lav-soft:#2A2440;
      --rosa:#E06A9C;--rosa-ink:#F08BB7;--rosa-soft:#3A1F2B;
      color-scheme:dark
    }}
    *{box-sizing:border-box}
    body{background:var(--bg);color:var(--fg);font:15px/1.5 var(--body);margin:0}
    button,input,select,textarea{font:inherit;color:inherit}
    button{cursor:pointer}
    a{color:var(--area-ink)}
    :focus-visible{outline:3px solid var(--baby);outline-offset:2px;border-radius:6px}
    /* Pegar aquí los componentes que necesites del catálogo de arriba */
  </style>
</head>
<body>
  <!-- Tu app -->
</body>
</html>
```

---

## 8. No inventar

- **Solo los 7 colores** de la paleta y sus variantes `-ink`, `-soft`. No agregar grises nuevos; usar `--muted`, `--line`, `--surface`.
- **Solo Archivo e IBM Plex Mono.** No mezclar otras fuentes.
- **`color-mix(in srgb, ...)` para transparencias** en vez de `rgba` con colores hardcodeados.
- **`var(--c)` en componentes** para que el color venga del padre, no hardcodeado.
- **Bordes de `1.5px`** (inputs, botones ghost, cards activas) y `1px` (separadores, cards pasivas).
