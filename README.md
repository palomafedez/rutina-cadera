# Rutina de cadera

App de una sola página para seguir una rutina de ejercicios guiada, pensada
para móvil. Encadena los ejercicios con temporizadores, series bilaterales y
secuencias por fases, agrupados en bloques (regulación autonómica,
descompresión, glúteo profundo y cadera, activación).

Es un único archivo `index.html`, sin dependencias, sin build y sin servidor:
basta con abrirlo en el navegador.

## Editar la rutina

La rutina vive en el array `RUTINA` dentro del `<script>` de `index.html`
(sección `DATOS`, al principio del script). Cada elemento es un ejercicio con
su bloque, tipo (`breathing`, `timed`, `bilateral`, `sequence`, `reps`),
duración, dosis y texto. Los bloques se definen justo encima, en `BLOQUES`.
Editá ese array para cambiar, añadir o quitar ejercicios.

## Publicación

Servida con GitHub Pages desde la rama `main`, carpeta raíz.
