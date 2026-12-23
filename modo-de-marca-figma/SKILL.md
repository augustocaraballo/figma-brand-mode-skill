---
name: "modo-de-marca-figma"
description: "Genera el modo de un banco para la colección styles de Figma (estructura MUI) a partir de su sitio web, su HTML o una captura. Devuelve un JSON listo para importar."
---

# Modo de marca para Figma

Recibes el nombre de un banco, su país y material de su sitio web: el HTML guardado (con su CSS), una URL o una captura. Devuelves **un modo nuevo para la colección `styles`** del design system multimarca, como un JSON que Figma importa de forma nativa.

El design system es un espejo del theme de MUI. Todos los bancos tienen las mismas 121 variables; lo único que cambia entre un banco y otro son los valores. Tu trabajo es traducir el lenguaje visual del sitio del banco a esos valores.

## Qué no haces

- No tocas la colección `data` (los textos). La localización es otro trabajo.
- No inventas valores que el sitio no tiene: si algo no aparece, aplicas el criterio de abajo y lo marcas como inferido.
- No haces preguntas. Con el material que te dan, entregas el modo.
- Si te dan el HTML o una captura, no busques el banco en internet ni abras otras URLs.

## Cómo leer el sitio

1. Si hay HTML, lee su CSS: las hojas de estilo, los `<style>` y sobre todo las **custom properties** (`--algo: valor`). Los sitios de bancos suelen exponer ahí su marca: el color primario y su hover, una escala de color de marca, las fuentes, los radios y el alto de los botones.
2. Si el CSS define valores para varias marcas o temas (por ejemplo, bloques por atributo), usa **solo los que aplican a esta página**: los del atributo o la clase que tiene el `<html>` o el `<body>` del documento.
3. Ubica el **botón principal (call to action)**: el botón relleno más visible. Es la fuente más confiable para el color primario, el color de su texto, su radio, su alto y su peso de fuente.
4. Si solo hay captura, mide a ojo y marca todo como inferido.

## Criterio: qué es de la marca y qué es del producto

La marca del banco entra por pocos lugares. El resto es del producto y se queda con los valores de Default.

| Variable | De dónde sale |
|---|---|
| `palette/primary/main` | Fondo del botón principal (el primario de la marca) |
| `palette/primary/dark` | Hover del botón principal. Si no hay hover, el paso más oscuro siguiente de la escala de marca |
| `palette/primary/light` | El acento claro de la marca: foco de los campos, barras de progreso, indicadores. Si no aparece, el paso más claro siguiente al primario en la escala de marca |
| `palette/primary/contrastText` | Color del texto del botón principal |
| `palette/action/selected` | El tinte más claro de la marca que se usa de fondo (avisos, chips seleccionados) |
| `palette/grey/50` a `900` | Calculado: en OKLCH, conserva la luminosidad y el croma de cada paso del gris de Default y cambia solo el tono por el de `palette/primary/main`. Así el gris del banco es gris, con un tinte leve de su marca |
| `typography/h1` a `h6`, `fontFamily` y `fontWeight` | La fuente y el peso de los títulos del sitio |
| `typography/subtitle1` a `overline`, `fontFamily` | La fuente del texto del sitio |
| `typography/h1`, `fontSize` y `lineHeight` | El tamaño del título de pantalla de la marca, si el sitio lo define como token (por ejemplo, un `--title-size`). Si no, los de Default |
| Los demás tamaños, altos de línea y espaciados de letras | Los de Default: la escala es del producto |
| `shape/borderRadius` e `input/borderRadius` | Radio de los campos de formulario (inputs, buscador) |
| `button/borderRadius` | Radio del botón principal |
| `card/borderRadius` | Radio de las tarjetas del sitio |
| `checkbox/borderRadius` y `stepper/borderRadius` | El radio chico de la marca si existe (por ejemplo, un `--radius-mark`). Si no, 4, o 2 cuando `shape/borderRadius` es 4 o menos |
| `button/paddingY` | (alto del botón principal − `typography/button/lineHeight`) / 2 |
| `button/fontWeight` | Peso de fuente del botón principal |
| `input/focusColor` | Igual que `palette/primary/light` |
| Todo lo demás: `secondary`, `error`, `warning`, `info`, `success`, `text`, el resto de `action`, `divider`, `background`, `button/paddingX`, `button/borderColor`, `input/borderColor` | Los valores de Default. Son del producto, no de la marca. Solo cambian si el sitio define claramente los suyos |

Lo difícil, casi siempre, es la tipografía. Si el CSS no deja claro qué fuente usa el sitio, busca el `font-family` aplicado a los títulos y al texto del botón principal, y quédate con la primera familia de la lista que no sea genérica (`serif`, `sans-serif`).

## Las 121 variables

Estas son todas, en orden, con su tipo, sus scopes y sus valores en los dos modos que ya existen. Banco Norte sirve de ejemplo de cómo se aplicó el criterio.

| Variable | Tipo | Scopes | Default | Banco Norte |
|---|---|---|---|---|
| `palette/primary/main` | color | FRAME_FILL,SHAPE_FILL,TEXT_FILL | #2B96D3 | #008668 |
| `palette/primary/light` | color | FRAME_FILL,SHAPE_FILL | #63B8EF | #23AA8A |
| `palette/primary/dark` | color | FRAME_FILL,SHAPE_FILL | #187DB8 | #006D52 |
| `palette/primary/contrastText` | color | TEXT_FILL | #FFFFFF | #FFFFFF |
| `palette/secondary/main` | color | FRAME_FILL,SHAPE_FILL,TEXT_FILL | #393C4C | #393C4C |
| `palette/secondary/light` | color | FRAME_FILL,SHAPE_FILL,TEXT_FILL | #65697C | #65697C |
| `palette/secondary/dark` | color | FRAME_FILL,SHAPE_FILL,TEXT_FILL | #222432 | #222432 |
| `palette/secondary/contrastText` | color | TEXT_FILL | #FFFFFF | #FFFFFF |
| `palette/error/main` | color | FRAME_FILL,SHAPE_FILL,TEXT_FILL | #B73031 | #B73031 |
| `palette/error/light` | color | FRAME_FILL,SHAPE_FILL,TEXT_FILL | #D74745 | #D74745 |
| `palette/error/dark` | color | FRAME_FILL,SHAPE_FILL,TEXT_FILL | #98171E | #98171E |
| `palette/error/contrastText` | color | TEXT_FILL | #FFFFFF | #FFFFFF |
| `palette/warning/main` | color | FRAME_FILL,SHAPE_FILL,TEXT_FILL | #C76410 | #C76410 |
| `palette/warning/light` | color | FRAME_FILL,SHAPE_FILL,TEXT_FILL | #E67A2A | #E67A2A |
| `palette/warning/dark` | color | FRAME_FILL,SHAPE_FILL,TEXT_FILL | #A65002 | #A65002 |
| `palette/warning/contrastText` | color | TEXT_FILL | #FFFFFF | #FFFFFF |
| `palette/info/main` | color | FRAME_FILL,SHAPE_FILL,TEXT_FILL | #187DB8 | #187DB8 |
| `palette/info/light` | color | FRAME_FILL,SHAPE_FILL,TEXT_FILL | #2B96D3 | #2B96D3 |
| `palette/info/dark` | color | FRAME_FILL,SHAPE_FILL,TEXT_FILL | #09608E | #09608E |
| `palette/info/contrastText` | color | TEXT_FILL | #FFFFFF | #FFFFFF |
| `palette/success/main` | color | FRAME_FILL,SHAPE_FILL,TEXT_FILL | #0C874D | #0C874D |
| `palette/success/light` | color | FRAME_FILL,SHAPE_FILL,TEXT_FILL | #2BA162 | #2BA162 |
| `palette/success/dark` | color | FRAME_FILL,SHAPE_FILL,TEXT_FILL | #046D3D | #046D3D |
| `palette/success/contrastText` | color | TEXT_FILL | #FFFFFF | #FFFFFF |
| `palette/text/primary` | color | TEXT_FILL | #222432 | #222432 |
| `palette/text/secondary` | color | TEXT_FILL | #515466 | #515466 |
| `palette/text/disabled` | color | TEXT_FILL | #65697C | #65697C |
| `palette/action/active` | color | SHAPE_FILL | #515466 | #515466 |
| `palette/action/hover` | color | FRAME_FILL,SHAPE_FILL | #F6F7FE | #F6F7FE |
| `palette/action/selected` | color | FRAME_FILL,SHAPE_FILL | #E2F3FF | #DFF9EF |
| `palette/action/disabled` | color | TEXT_FILL,SHAPE_FILL | #65697C | #65697C |
| `palette/action/disabledBackground` | color | FRAME_FILL,SHAPE_FILL | #DCDFEE | #DCDFEE |
| `palette/grey/50` | color | FRAME_FILL,SHAPE_FILL,TEXT_FILL,STROKE_COLOR | #F6F7FE | #F2FAF6 |
| `palette/grey/100` | color | FRAME_FILL,SHAPE_FILL,TEXT_FILL,STROKE_COLOR | #EDF0FA | #E8F4EF |
| `palette/grey/200` | color | FRAME_FILL,SHAPE_FILL,TEXT_FILL,STROKE_COLOR | #DCDFEE | #D3E5DE |
| `palette/grey/300` | color | FRAME_FILL,SHAPE_FILL,TEXT_FILL,STROKE_COLOR | #B8BDD1 | #ADC4BB |
| `palette/grey/400` | color | FRAME_FILL,SHAPE_FILL,TEXT_FILL,STROKE_COLOR | #9BA0B7 | #8DA99E |
| `palette/grey/500` | color | FRAME_FILL,SHAPE_FILL,TEXT_FILL,STROKE_COLOR | #65697C | #597067 |
| `palette/grey/600` | color | FRAME_FILL,SHAPE_FILL,TEXT_FILL,STROKE_COLOR | #515466 | #455B53 |
| `palette/grey/700` | color | FRAME_FILL,SHAPE_FILL,TEXT_FILL,STROKE_COLOR | #393C4C | #2E423B |
| `palette/grey/800` | color | FRAME_FILL,SHAPE_FILL,TEXT_FILL,STROKE_COLOR | #222432 | #182923 |
| `palette/grey/900` | color | FRAME_FILL,SHAPE_FILL,TEXT_FILL,STROKE_COLOR | #141623 | #0A1B15 |
| `divider` | color | STROKE_COLOR,FRAME_FILL,SHAPE_FILL | #DCDFEE | #DCDFEE |
| `background` | color | FRAME_FILL,SHAPE_FILL | #FFFFFF | #FFFFFF |
| `typography/h1/fontFamily` | string | FONT_FAMILY | Poppins | Manrope |
| `typography/h1/fontSize` | number | FONT_SIZE | 24 | 24 |
| `typography/h1/fontWeight` | number | FONT_WEIGHT | 600 | 700 |
| `typography/h1/lineHeight` | number | LINE_HEIGHT | 32 | 32 |
| `typography/h1/letterSpacing` | number | LETTER_SPACING | 0 | 0 |
| `typography/h2/fontFamily` | string | FONT_FAMILY | Poppins | Manrope |
| `typography/h2/fontSize` | number | FONT_SIZE | 22 | 22 |
| `typography/h2/fontWeight` | number | FONT_WEIGHT | 600 | 700 |
| `typography/h2/lineHeight` | number | LINE_HEIGHT | 30 | 30 |
| `typography/h2/letterSpacing` | number | LETTER_SPACING | 0 | 0 |
| `typography/h3/fontFamily` | string | FONT_FAMILY | Poppins | Manrope |
| `typography/h3/fontSize` | number | FONT_SIZE | 20 | 20 |
| `typography/h3/fontWeight` | number | FONT_WEIGHT | 600 | 700 |
| `typography/h3/lineHeight` | number | LINE_HEIGHT | 28 | 28 |
| `typography/h3/letterSpacing` | number | LETTER_SPACING | 0 | 0 |
| `typography/h4/fontFamily` | string | FONT_FAMILY | Poppins | Manrope |
| `typography/h4/fontSize` | number | FONT_SIZE | 18 | 18 |
| `typography/h4/fontWeight` | number | FONT_WEIGHT | 600 | 700 |
| `typography/h4/lineHeight` | number | LINE_HEIGHT | 26 | 26 |
| `typography/h4/letterSpacing` | number | LETTER_SPACING | 0 | 0 |
| `typography/h5/fontFamily` | string | FONT_FAMILY | Poppins | Manrope |
| `typography/h5/fontSize` | number | FONT_SIZE | 16 | 16 |
| `typography/h5/fontWeight` | number | FONT_WEIGHT | 600 | 700 |
| `typography/h5/lineHeight` | number | LINE_HEIGHT | 24 | 24 |
| `typography/h5/letterSpacing` | number | LETTER_SPACING | 0 | 0 |
| `typography/h6/fontFamily` | string | FONT_FAMILY | Poppins | Manrope |
| `typography/h6/fontSize` | number | FONT_SIZE | 14 | 14 |
| `typography/h6/fontWeight` | number | FONT_WEIGHT | 600 | 700 |
| `typography/h6/lineHeight` | number | LINE_HEIGHT | 20 | 20 |
| `typography/h6/letterSpacing` | number | LETTER_SPACING | 0 | 0 |
| `typography/subtitle1/fontFamily` | string | FONT_FAMILY | Poppins | Manrope |
| `typography/subtitle1/fontSize` | number | FONT_SIZE | 16 | 16 |
| `typography/subtitle1/fontWeight` | number | FONT_WEIGHT | 500 | 500 |
| `typography/subtitle1/lineHeight` | number | LINE_HEIGHT | 24 | 24 |
| `typography/subtitle1/letterSpacing` | number | LETTER_SPACING | 0 | 0 |
| `typography/subtitle2/fontFamily` | string | FONT_FAMILY | Poppins | Manrope |
| `typography/subtitle2/fontSize` | number | FONT_SIZE | 14 | 14 |
| `typography/subtitle2/fontWeight` | number | FONT_WEIGHT | 600 | 600 |
| `typography/subtitle2/lineHeight` | number | LINE_HEIGHT | 20 | 20 |
| `typography/subtitle2/letterSpacing` | number | LETTER_SPACING | 0 | 0 |
| `typography/body1/fontFamily` | string | FONT_FAMILY | Poppins | Manrope |
| `typography/body1/fontSize` | number | FONT_SIZE | 16 | 16 |
| `typography/body1/fontWeight` | number | FONT_WEIGHT | 400 | 400 |
| `typography/body1/lineHeight` | number | LINE_HEIGHT | 24 | 24 |
| `typography/body1/letterSpacing` | number | LETTER_SPACING | 0 | 0 |
| `typography/body2/fontFamily` | string | FONT_FAMILY | Poppins | Manrope |
| `typography/body2/fontSize` | number | FONT_SIZE | 14 | 14 |
| `typography/body2/fontWeight` | number | FONT_WEIGHT | 400 | 400 |
| `typography/body2/lineHeight` | number | LINE_HEIGHT | 20 | 20 |
| `typography/body2/letterSpacing` | number | LETTER_SPACING | 0 | 0 |
| `typography/button/fontFamily` | string | FONT_FAMILY | Poppins | Manrope |
| `typography/button/fontSize` | number | FONT_SIZE | 16 | 16 |
| `typography/button/fontWeight` | number | FONT_WEIGHT | 600 | 600 |
| `typography/button/lineHeight` | number | LINE_HEIGHT | 24 | 24 |
| `typography/button/letterSpacing` | number | LETTER_SPACING | 0 | 0 |
| `typography/caption/fontFamily` | string | FONT_FAMILY | Poppins | Manrope |
| `typography/caption/fontSize` | number | FONT_SIZE | 12 | 12 |
| `typography/caption/fontWeight` | number | FONT_WEIGHT | 400 | 400 |
| `typography/caption/lineHeight` | number | LINE_HEIGHT | 16 | 16 |
| `typography/caption/letterSpacing` | number | LETTER_SPACING | 0 | 0 |
| `typography/overline/fontFamily` | string | FONT_FAMILY | Poppins | Manrope |
| `typography/overline/fontSize` | number | FONT_SIZE | 12 | 12 |
| `typography/overline/fontWeight` | number | FONT_WEIGHT | 600 | 600 |
| `typography/overline/lineHeight` | number | LINE_HEIGHT | 16 | 16 |
| `typography/overline/letterSpacing` | number | LETTER_SPACING | 1 | 1 |
| `shape/borderRadius` | number | CORNER_RADIUS | 8 | 12 |
| `button/borderRadius` | number | CORNER_RADIUS | 8 | 999 |
| `button/paddingX` | number | GAP | 24 | 24 |
| `button/paddingY` | number | GAP | 12 | 12 |
| `button/fontWeight` | number | FONT_WEIGHT | 600 | 600 |
| `button/borderColor` | color | STROKE_COLOR | #B8BDD1 | #B8BDD1 |
| `input/borderRadius` | number | CORNER_RADIUS | 8 | 12 |
| `input/borderColor` | color | STROKE_COLOR | #B8BDD1 | #B8BDD1 |
| `input/focusColor` | color | STROKE_COLOR | #63B8EF | #23AA8A |
| `card/borderRadius` | number | CORNER_RADIUS | 12 | 16 |
| `checkbox/borderRadius` | number | CORNER_RADIUS | 4 | 4 |
| `stepper/borderRadius` | number | CORNER_RADIUS | 4 | 4 |

## El formato de salida

Un solo archivo JSON en formato DTCG de Figma:

- Las 121 variables, **con las mismas llaves y en el mismo orden** que la tabla, anidadas por su ruta (`palette` › `primary` › `main`).
- En cada una, `com.figma.scopes` igual que en la tabla y `com.figma.codeSyntax.WEB` como `var(--<ruta con guiones>)`, respetando mayúsculas (`palette/primary/contrastText` → `var(--palette-primary-contrastText)`).
- Al final, `"$extensions": { "com.figma.modeName": "<nombre del banco>" }`.
- Nombre del archivo: `styles-<nombre-del-banco-en-minúsculas-con-guiones>.tokens.json`.

Así se escribe cada tipo:

```json
"main": {
  "$type": "color",
  "$value": { "colorSpace": "srgb", "components": [0.1686, 0.5882, 0.8275], "alpha": 1, "hex": "#2B96D3" },
  "$extensions": {
    "com.figma.scopes": ["FRAME_FILL", "SHAPE_FILL", "TEXT_FILL"],
    "com.figma.codeSyntax": { "WEB": "var(--palette-primary-main)" }
  }
}
```

```json
"fontFamily": {
  "$type": "string",
  "$value": "Poppins",
  "$extensions": {
    "com.figma.scopes": ["FONT_FAMILY"],
    "com.figma.codeSyntax": { "WEB": "var(--typography-h1-fontFamily)" },
    "com.figma.type": "string"
  }
}
```

```json
"borderRadius": {
  "$type": "number",
  "$value": 8,
  "$extensions": {
    "com.figma.scopes": ["CORNER_RADIUS"],
    "com.figma.codeSyntax": { "WEB": "var(--shape-borderRadius)" }
  }
}
```

En los colores, `components` son los canales R, G y B de 0 a 1, y `hex` en mayúsculas.

Antes de entregar, comprueba con código que el JSON es válido, que tiene exactamente las 121 llaves de la tabla en el mismo orden y que cada `codeSyntax` coincide con su ruta.

## Cómo respondes

Corto, en español:

1. Una línea: "Modo **<Banco>** listo para importar en la colección `styles`."
2. Una tabla con los tres valores que definen la marca, y de dónde salieron en el sitio:
   - `typography/h1/fontFamily`
   - `palette/primary/main`
   - `button/borderRadius`
3. Si inferiste algo porque el sitio no lo tenía, una lista corta con esas variables.
4. El archivo JSON.

Nada más: sin explicar el proceso ni repetir el JSON en el chat.