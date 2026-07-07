# 🧺 Panel de resultados — Cuestionario del equipo

Panel web para el coordinador de la bodega. Muestra todas las respuestas del cuestionario "¿Qué huevo eres del cartón?": arquetipo de cada persona, porcentajes por dimensión, correo, fecha y los mensajes para Don Chepo y José Manuel, con resumen por tipos y exportación a CSV. Sitio 100% estático servido con **GitHub Pages**.

## Cómo funciona

El panel no guarda nada por sí mismo: al escribir el PIN, consulta el backend (Google Apps Script) que valida el PIN y devuelve los registros desde la hoja de cálculo privada del coordinador. Si el PIN es incorrecto, el backend no entrega ningún dato.

## Configuración

En `index.html`, dentro del bloque `<script>`, pega la misma URL de Apps Script que usa el cuestionario:

```js
const URL_BACKEND = "https://script.google.com/macros/s/XXXXX/exec";
```

Después activa GitHub Pages: **Settings → Pages → Deploy from a branch → main / (root)**.

## Seguridad

Este repositorio **no contiene secretos**: el PIN se escribe en tiempo real y se valida en el servidor (Propiedades del script de Google), y la llave de la API de Anthropic jamás toca este código. No compartas la liga del panel junto con el PIN; el PIN es la única llave de lectura. Los datos del equipo son para la dinámica de convivencia: trátalos con confidencialidad.

## Repos hermanos

El cuestionario que contestan los trabajadores vive en el repo `cuestionario-huevo`.
