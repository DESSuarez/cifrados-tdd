# Análisis de Voice Leading · Progressions Classics

Análisis del sistema de Jeffrey Kunde (The Guitar Institute) para aplicar voice leading inteligente en CifraDios.

## Qué dice el libro

Progressions: Classics (3 volúmenes) cubre 9 progresiones en los 12 tonos:

| Vol. | Progresiones |
|------|-------------|
| 1    | I-vi-IV-V, I-V-vi-IV, I-IV-V |
| 2    | I-vi-ii-V, I-IV-vi-V, I-IV-I-V |
| 3    | I-V-vi-iii, I-IV-ii-V, I-iii-IV-V |

Para cada progresión en cada tono, muestra **5 posiciones** × 2 variantes (estándar y alterna). Cada "posición" agrupa TODOS los acordes de la progresión en la misma zona del diapasón (3-4 trastes de span).

## El principio fundamental

> **Cada posición CAGED del acorde I define una zona del diapasón donde existen voicings para TODOS los acordes de la progresión.**

No es proximidad ciega: es que las formas CAGED de cada acorde se entrelazan naturalmente. Si el I está en forma E (traste 3 para G), el IV, V y vi tienen voicings que caen en esa misma zona.

## Las 5 zonas (ejemplo: G mayor, I-vi-IV-V)

| Zona | Trastes | I (G) | vi (Em) | IV (C) | V (D) |
|------|---------|-------|---------|--------|-------|
| 1    | 3-5     | G | Em7 | Csus2 | D |
| 2    | 5-9     | Gsus2 | Em | CM7 | Dsus2 |
| 3    | 7-9     | G | Em7 | CM9 | D |
| 4    | 9-12    | Gsus2 | Am7* | Csus2 | D |
| 5    | 0-3     | G | Em7 | C | D |

*La zona 4 usa Am7 en lugar de Em — sustituto diatónico del vi que cae mejor en esa zona.

## Patrón de extensiones preferidas

El libro NO usa acordes básicos cuando hay una extensión que suena mejor Y cae en la zona. Las extensiones más frecuentes:

| Extensión | Función típica | Por qué funciona |
|-----------|---------------|-----------------|
| **sus2** | Sustituye mayor (I, IV, V) | Sin 3ª → sonido neutral/moderno, cae en zonas difíciles |
| **sus4** | V antes de resolver | Tensión natural del V; también IV en zonas altas |
| **m7** | Sustituye menor (vi, ii) | La b7 es tono común con el acorde siguiente |
| **m11** | Sustituye menor en posición abierta | Sonido muy abierto, típico de worship |
| **maj7/maj9** | Sustituye IV mayor | El maj7 comparte tonos con I y vi |
| **add9/add2** | Sustituye mayor (I, IV) | Más cuerpo, el 2 es tono común con V |

### Patrón de tonos comunes

En G mayor (I-vi-IV-V = G-Em-C-D):
- G tiene D (5ª) → comparte con el acorde D
- Em7 tiene D (b7) → conecta con G (que tiene D) y con D (que ES D)  
- Csus2 tiene D (sus2) → comparte con D Y con Em7
- D tiene D (raíz) → el centro de todo

**La extensión preferida es la que añade un tono que el acorde vecino ya tiene.**

## Verificación con 5 tonos

| Tono | I | vi (alt) | IV (alt) | V (alt) |
|------|---|---------|---------|--------|
| G | G, Gsus2 | Em7, Em, Am7 | Csus2, CM7, CM9, C | D, Dsus2, Dsus4 |
| C | C, Csus2 | Am, Am7 | Fsus2, Fsus4, FM9, F | G, Gsus2, Gsus4 |
| D | D, Dsus2 | Bm7, Bm11, Bm | Gsus2, GM7, Gadd2, G | A, Asus4 |
| A | A | F#m7, F#m11, F#m | Dsus2, DM9, Dadd2, D | E, Esus2 |
| E | E, Esus2 | C#m7, F#m7* | Asus2, Asus4, AM9, A | B, Bsus2, Bsus4 |

*En E, zona 5 usa F#m7 (ii) como sustituto del vi (C#m) por zona.

## Algoritmo para CifraDios

### Datos que ya tenemos
`voicingsAcorde(nombre)` genera 2-5 voicings por acorde usando el sistema CAGED. Cada voicing es un array `[E2,A,D,G,B,E4]` donde -1 = muda, 0 = al aire.

### Métrica de proximidad

```
centroTraste(voicing) = promedio de trastes no mudos (0 cuenta como 0)
distancia(v1, v2) = |centroTraste(v1) - centroTraste(v2)|
```

### Métrica de tonos comunes

```
notasReales(voicing) = set de notas MIDI (cuerda[i] al aire + traste[i])
tonosComunes(v1, v2) = |notasReales(v1) ∩ notasReales(v2)|
```

### Score compuesto

```
score(siguiente, actual) = -distancia(siguiente, actual) × 10 + tonosComunes(siguiente, actual) × 3
```

El voicing con mayor score es el recomendado. Desempate: preferir extensiones (sus2, m7, add9) sobre acordes básicos.

### Flujo en la canción

1. El usuario toca el primer acorde → la app muestra el diagrama elegido (o el abierto por defecto)
2. Para cada acorde siguiente:
   a. Generar todos los voicings con `voicingsAcorde()`
   b. Calcular el score de cada uno contra el voicing actual
   c. El de mayor score aparece arriba del acorde como sugerencia (mini diagrama)
   d. Al tocar la sugerencia, ver todas las opciones ordenadas por score
3. Si el usuario elige un voicing diferente al recomendado, recalcular los siguientes

### Detección de progresión (bonus)

Los acordes de la canción ya están en el ChordPro. Para detectar la progresión:
1. Leer los acordes de un verso/coro (una sección)
2. Derivar el grado de cada acorde respecto al tono de la canción
3. Mapear a las 9 progresiones conocidas (I-vi-IV-V, I-V-vi-IV, etc.)
4. Si coincide con una progresión del libro, la sugerencia es más confiable

## Limitaciones

1. **Proximidad ≠ comodidad**: dos voicings en el mismo traste pueden requerir digitaciones incómodas. El libro resuelve esto a mano; nuestro algoritmo no puede.
2. **Solo 2-3 voicings por extensión**: el sistema CAGED genera Forma E + Forma A (+ Forma D para 7/m7). Los voicings C y G solo para acordes básicos. Las voicings del libro a veces usan formas parciales que no generamos.
3. **Sustitutos diatónicos**: el libro a veces cambia el acorde (Am7 en vez de Em en G mayor). El algoritmo no haría eso — solo sugiere voicings del acorde que dice la canción.
4. **No todos los acordes tienen extensiones**: si una canción usa Fmaj7#11, nuestro sistema no tiene esa forma. Fallback: usar la raíz CAGED más cercana.

## Siguiente paso: implementación

Lo mínimo para el MVP:
1. `mejorVoicing(nombre, voicingAnterior)` — retorna el voicing más cercano
2. Mini diagrama SVG arriba de cada acorde en la vista de canción
3. Al tocar: popup con todos los voicings ordenados por score (el actual en la canción resaltado)
