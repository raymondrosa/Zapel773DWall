# Plano guía (PDF / DXF / imagen)

La app incluye un **plano guía** en la vista de planta para calcar o levantar la estructura sobre una planta
existente. Está integrado en el mismo HTML (web y escritorio), funciona **sin servidor y sin conexión** y no
interviene en el cálculo.

## Uso

1. Abre la vista **Planta (XY)** (botón **Planta**).
2. Pulsa **🗺 Plano…** en la barra lateral (o el botón **Ajustes** del panel flotante del plano).
3. Elige **DXF**, **PDF** o una **imagen**:
   - **PDF**: selecciona página y resolución (1800/2500/3500 px). Se rasteriza la página elegida.
   - **DXF**: unidades automáticas (`$INSUNITS`) o forzadas (mm/cm/m/in/ft).
   - **Imagen**: PNG/JPG/WebP.
4. Ajusta: **Ajustar al modelo**, **Mover** (arrastrar), **Rotar** (arrastrar), **Calibrar** (dos clics sobre una
   distancia conocida + distancia real) o los campos de escala/giro/centro.
5. Opacidad, mostrar/ocultar, **Fijar** y capas DXF. El plano se guarda en el modelo (`PLANO` en el JSON) y se
   restaura con **Abrir**.

## Formatos

### DXF

Parser propio en JavaScript puro (`tools/underlay/dxf.js`, ~70 KB), sin dependencias:

- ASCII DXF R12–R2018 (binario/DWG se rechazan con aviso).
- LINE, LWPOLYLINE (bulges→arcos), POLYLINE/VERTEX 2D/3D, CIRCLE, ARC, ELLIPSE, SPLINE (NURBS), INSERT/MINSERT
  (bloques anidados con escala/rotación/desplazamiento, ciclos protegidos), HATCH (fronteras), TEXT/MTEXT,
  SOLID/TRACE/3DFACE, POINT; OCS/extrusiones con Arbitrary Axis Algorithm.
- Capas (`layers` + `segLayers`), unidades `$INSUNITS` (o forzadas), bbox en **metros**, textos opcionales.
- Límites: geometría 2D (Z proyectada); cotas/leaders/mline/3DSOLID/proxy se omiten con aviso; HATCH sin relleno.
- Rendimiento medido: 10,34 MB / 150.000 líneas → 1,1–1,6 s, 150.000 segmentos.
- Pruebas: `node tools/underlay/dxf-test.js` → **234 PASS / 0 FAIL** (10 fixtures).

### PDF

Rasterizado con **PDF.js 3.11.174** (Copyright 2023 Mozilla Foundation, **Apache-2.0**) incrustado en el HTML:

- Payload compacto (gzip+base64) de librería + worker: **507.969 B**; módulo de integración ~34,6 KB.
  Total añadido a la app ≈ 941 KB; no hay CDN ni peticiones de red.
- Worker: en `file://`/Electron Chromium bloquea `importScripts(blob:)`; se usa **precarga del worker como script
  normal en el hilo principal** (`workerMode:'src'`), que hace que PDF.js use su fake worker. Coste: el render de
  una página bloquea la UI unos cientos de ms (A4 a 1600 px ≈ 350 ms); se recomienda 1800–2200 px y cachear.
- Seguridad: `isEvalSupported:false` (mitigación CVE-2024-4367). Sin cmaps CJK (texto chino/japonés puede faltar).
- Licencia: conservar el aviso Apache-2.0 y el archivo `tools/underlay/pdf-proto/snippet/LICENSE-pdfjs-3.11.174.txt`.
- Evidencia: `tools/underlay/pdf-proto/test/out-cdp/` (Manual_ZAPEL_3D.pdf, 23 páginas; p1 2500 px → 2500×3536,
  559.327 B; 23/23 pruebas, 0 red).
- Pruebas de integración en la app: `node tools/verify/underlay-io-smoke.js` (14/14) y
  `node tools/verify/underlay-smoke.js` (33/33).

## Persistencia y modelo

- `saveModel` añade `PLANO` al JSON: transformación (escala, giro, centro, opacidad, bloqueo), capas y geometría
  (segmentos DXF o `dataURL` de la página PDF/imagen). `parseModel`/Abrir lo restauran.
- El plano **no** se envía al solver Rust ni se usa en análisis, revisión, sismo o viento.

## Reconstruir la app con el plano guía

```powershell
python tools/underlay/patch-app.py --base Zapel773DWall-revision-1.html --out Zapel773DWall-app-rev1-guia.html
```

El script inserta CSS/HTML/JS, el parser DXF, PDF.js y los hooks en `draw()`, `load()`, `saveModel()`,
`parseModel()`, `openModel()` y eventos de puntero/teclado. Falla si un ancla de la base cambia.

## Archivos

| Archivo | Contenido |
|---|---|
| `tools/underlay/dxf.js` | Parser DXF UMD |
| `tools/underlay/pdf-integration.js` | `window.PDFUnderlay` v1.1 (install/info/open/renderPage/...) |
| `tools/underlay/pdf-proto/snippet/embed-compact.html` | Payload PDF.js gzip+base64 |
| `tools/underlay/app-underlay.js` | UI/estado/render/persistencia del plano |
| `tools/underlay/patch-app.py` | Constructor de la app final |
| `tools/underlay/DXF-README.md`, `PDF-README.md` | Documentación técnica detallada |
