# Datos

Las imágenes son del archivo público de Las Cumbres Observatory: https://archive.lco.global/
Se pueden buscar por nombre de archivo.

## Notebook 01 (reducción CCD)

| Archivo | Tipo |
|---|---|
| `ipraw.fits.fz` | Imagen cruda, filtro ip |
| `coj0m405-sq37-20231116-bias-central30x30-bin1x1.fits.fz` | Bias |
| `coj0m405-sq37-20231113-dark-central30x30-bin1x1.fits.fz` | Dark |
| `coj0m405-sq37-20231114-skyflat-central30x30-bin1x1-ip.fits.fz` | Sky flat, filtro ip |

Para correr los notebooks, crea una carpeta `data/` junto a los notebooks y deja ahí estos archivos.

## Notebook 02 (Plutón)

| Carpeta | Archivo |
|---|---|
| `data/lco_dataup/` | `coj0m416-sq36-20231116-0056-e00.fits.fz` |
| `data/lco_datarp/` | `coj0m416-sq36-20231116-0077-e91.fits.fz` |

Otras imágenes de la misma noche (filtros G e ip): `coj0m421-sq37-20231116-0056`, `-0085`, `-0086`.

`e00` = imagen cruda, `e91` = imagen procesada por el pipeline BANZAI de LCO.

## Notebook 03 (estrella estándar)

Archivos procesados por BANZAI, en `data/estandar/`:

| Archivo | Objeto | Filtro |
|---|---|---|
| `RU149_V_1539_BANZAI.fz`, `RU149_V_1541_BANZAI.fz` | Estándar RU 149 | V |
| `RU149_B_1542_BANZAI.fz`, `RU149_B_1544_BANZAI.fz` | Estándar RU 149 | B |
| `XCYG_V_BANZAI.fz`, `XCYG_B_BANZAI.fz` | X Cygni | V, B |

Estos nombres fueron puestos a mano. En el archivo LCO se encuentran buscando por objeto (RU 149, X Cyg).
