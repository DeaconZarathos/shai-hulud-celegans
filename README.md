# Shai-Hulud · conectoma de *C. elegans*

Un gusano de arena de *Dune* cuyo "cerebro" es el conectoma real de *Caenorhabditis elegans*: 279 neuronas y más de 2 700 sinapsis cargadas desde datos publicados. El thumper y la especia estimulan neuronas sensoriales reales, la señal se propaga por las sinapsis, y de la actividad de la red salen la velocidad y el giro del gusano.

Todo corre en el navegador, en un solo archivo HTML (`index.html`), sin instalar nada.

> **Demo:** `https://deaconzarathos.github.io/shai-hulud-celegans/` (después de activar GitHub Pages, ver más abajo).

## Cómo ejecutarlo

**Opción A: GitHub Pages (la más simple).** En el repositorio: *Settings → Pages → Deploy from a branch → `main` / `(root)`*. Al abrir la página, los seis CSV de `data/` se cargan solos.

**Opción B: en tu computador.**

```bash
python3 -m http.server 8000
# abre http://localhost:8000
```

Con un servidor local los CSV se cargan solos. Si abres `index.html` con doble clic, los navegadores bloquean la carga automática: pulsa **CARGAR CONECTOMA (CSV, varios)**, selecciona los seis archivos de `data/` a la vez (Ctrl+A) o arrástralos sobre la página.

Sabrás que cargó bien si el encabezado dice `FUENTE: REAL`, `NEURONAS: 279` y `SINAPSIS: 2194 quím. / 514 gap`. Sin datos, el programa muestra una red sintética de demostración.

## Uso

- **THUMPER:** clic en el desierto para soltar uno. Emite vibración y atrae al gusano.
- **MELANGE:** suelta especia. Atrae al gusano y se consume cuando llega.
- El control deslizante cambia la intensidad de la vibración. **LIMPIAR** quita todo.

## Cómo funciona

1. **Red.** Cada CSV es una capa de conexiones (ACh, Glu, GABA, eléctrica, monoaminas, péptidos). Las sinapsis GABA inhiben, las gap junctions son simétricas y monoaminas y péptidos pesan menos (×0.3). Los pesos se normalizan por neurona receptora.
2. **Dinámica.** En cada fotograma cada neurona integra con fuga (`p' = 0.85·p + entradas − inhibición global`) y dispara con `máx(0, tanh(p − 0.2))`.
3. **Entradas.** El thumper activa los mecanorreceptores (ALM, PLM, AVM) y la especia los quimiorreceptores (ASE, AWA, AWB, AWC). Los receptores del lado opuesto al objeto no reciben señal.
4. **Salidas.** La **velocidad** sale de la actividad de interneuronas y motoras. El **giro** sale del balance de actividad derecha−izquierda de las interneuronas pares, tras una autocalibración al cargar (el conectoma no es simétrico).

## Limitaciones

Es un modelo simple, no una simulación biofísica como las de OpenWorm/c302.

- Los parámetros (ganancia, umbral, inhibición, escalas de velocidad) los ajusté probando; no vienen de mediciones fisiológicas.
- Dar rumbo con lateralidad izquierda/derecha en 2D es una simplificación. El gusano real compara concentraciones en el tiempo y mueve la cabeza en el plano dorsoventral.
- En el gusano real el toque produce **huida** (adelante→retroceso, atrás→avance). Aquí el thumper atrae, como en *Dune*.
- AWB en el animal real repele ciertos olores; aquí se trata como receptor de atracción.
- Las neuronas motoras de este modelo casi no disparan; por eso la velocidad se lee de interneuronas y motoras juntas.
- El cuerpo es una cadena de 32 segmentos con una onda sinusoidal, no lee DB/VB/DA/VA por separado.

## Datos y créditos

Los CSV de `data/` provienen del conjunto **"Multi-layer connection of C. elegans"** (Universidad de Kiel, CRC 1461 *Neurotronics*), publicado bajo **CC0 1.0**:

- Datos abiertos de Kiel: <https://opendata.uni-kiel.de/receive/fdr_mods_00000079>
- DOI: [10.57892/100-79](https://doi.org/10.57892/100-79)
- Según su descripción, combina datos de WormAtlas y de Bentley et al., *PLoS Comput. Biol.* 12, e1005283 (2016), y se usa en D. Sharma, M. Renz, P. Hövel, arXiv:2408.13263.

## Aviso

Proyecto de aficionado, sin relación con la obra *Dune* ni con sus titulares de derechos. Los nombres Shai-Hulud, thumper y melange se usan como homenaje; los dibujos son originales, hechos con canvas.

## Licencia

Código: MIT (ver `LICENSE`). Datos de `data/`: CC0 1.0 (dominio público).
