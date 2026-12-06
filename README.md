# FCOI15 · Creación de contenidos digitales. Nivel básico

Recursos interactivos de la especialidad formativa **FCOI15**
(40 horas, familia Formación complementaria, área Informática
complementaria). Los códigos QR del libro llevan a estas páginas:

| Código | Tipo | Recurso |
|---|---|---|
| U1-01 | Ejecuta | Cuaderno de la unidad: texto, píxeles, formatos de imagen y sonido |
| U1-02 | Compruébalo | Test de la unidad: creación y edición de contenidos sencillos |
| U2-01 | Ejecuta | Cuaderno de la unidad: contraste, composición y licencias |
| U2-02 | Compruébalo | Test de la unidad: diseño, integración y reelaboración |
| U3-01 | Ejecuta | Cuaderno de la unidad: algoritmos, bucles y redondeo |
| U3-02 | Compruébalo | Test de la unidad: fabricación digital y programación |

Web: <https://digital-formacion.github.io/fcoi15/>

## Cómo funcionan los cuadernos

Los cuadernos se abren en **JupyterLite** y se ejecutan en el navegador
con Python (Pyodide), sin instalar nada. Repiten en Python algunos
cálculos del libro: los bytes de cada letra según la codificación, lo
que ocupa una imagen en cada formato, el tamaño de un sonido y de un
vídeo, el contraste de dos colores, los recortes para cada red, la
licencia Creative Commons adecuada, el algoritmo de un encargo, las
formas de redondear y la cantidad de plástico de una pieza impresa en
3D. Cada apartado termina con una comprobación contra las cifras del
libro.

En un ordenador funcionan igual con Jupyter, Python 3.14 y
`pip install -r requirements.txt`.

## Estructura

- `contenido/notebooks/u1/`, `u2/` y `u3/`: los cuadernos y, en los dos
  últimos, su carpeta `datos/`.
- `contenido/tests/`: preguntas de los tests de autoevaluación.
- `recursos.csv`: código, tipo, título y destino de cada recurso.
- `herramientas/construir.py`: genera la web en `_site/`; con
  `--sin-lab --libro main.tex` regenera el bloque de recursos del libro.
- `.github/workflows/pages.yml`: ejecuta los cuadernos con Python 3.14 y
  publica la web en GitHub Pages.

## Datos

`roscones.csv`: ventas ficticias de roscones del Horno de Santa Lucía,
generadas para el libro con semilla fija y publicadas con licencia CC0.

## Aviso

Este sitio no es un sitio oficial de ningún organismo público. No usa
cookies ni recoge, guarda o envía ningún dato: los tests se corrigen en
el propio navegador y los cuadernos trabajan solo en la memoria de la
pestaña.
