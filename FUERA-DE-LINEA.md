# Web fuera de línea (19-dic-2026)

Álvaro pidió cerrar nortecapital.es. No se ha borrado nada.

- `vercel.json` ahora manda todas las rutas a `fuera-de-linea.html` con código 503.
- La configuración anterior está intacta en `vercel.online.json`.

## Volver a poner la web en línea
1. Copia `vercel.online.json` encima de `vercel.json`.
2. Haz commit y push a `main`. Vercel despliega solo.
