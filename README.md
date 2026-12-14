# Astronomía observacional con datos de Las Cumbres Observatory

Notebooks de reducción de imágenes CCD y fotometría de apertura, trabajados con imágenes reales de los telescopios de 0,4 m de la red [Las Cumbres Observatory (LCO)](https://lco.global/), obtenidas entre septiembre y noviembre de 2023 para trabajos de curso de astronomía observacional.

## Notebooks

| # | Notebook | Contenido |
|---|---|---|
| 01 | [Reducción CCD, filtro ip](01_reduccion_ccd_filtro_ip.ipynb) | Overscan, bias, dark y flat field con `astropy` y `ccdproc` |
| 02 | [Fotometría de Plutón y masa de aire](02_fotometria_pluton_masa_de_aire.ipynb) | WCS, centroides, perfil radial, fotometría de apertura con anillo de fondo, masa de aire y magnitudes instrumentales |
| 03 | [Estrella estándar y recta de Bouguer](03_fotometria_estandar_recta_bouguer.ipynb) | Fotometría B y V de la estándar RU 149 y de X Cygni con funciones reutilizables; masa de aire y coeficiente de extinción |
| 04 | [Apuntes de photutils](04_apuntes_photutils.ipynb) | Práctica con imágenes sintéticas, basada en la documentación de photutils |

## Notas

- En el notebook 03, el coeficiente de extinción obtenido (k ≈ 3,2–3,4 mag/masa de aire) es mucho mayor que los valores típicos (≈ 0,1–0,3). Se debe a que se usó la magnitud de cielo del header (`SKYMAG`) como punto cero y a que las dos exposiciones tienen casi la misma masa de aire (≈ 1,09). Una calibración correcta requiere varias estándares observadas a distintas masas de aire.

## Herramientas

Python · NumPy · Matplotlib · Astropy · ccdproc · photutils · APLpy · SciPy

## Datos

Los archivos FITS no están en el repositorio por su tamaño. Ver [`DATOS.md`](DATOS.md).

## Cómo correrlo

```bash
pip install -r requirements.txt
jupyter notebook
```

## Autor

Sebastián Segura Alarcón — Licenciado en Astronomía, Universidad de Concepción.
