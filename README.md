# MiGarage

App web para llevar el mantenimiento, los consumibles, la ITV y el seguro de mis coches.

- Abre: https://victorverin.github.io/migarage/
- Los datos se guardan solo en el móvil (no se suben a GitHub ni a ningún servidor).
- Funciona sin conexión.

## iPhone

- Úsala siempre desde **Safari** y añádela a Favoritos. No la añadas a la pantalla de inicio: en iPhone esa versión guarda los datos aparte de Safari, y las pegatinas NFC abren Safari.
- Cuando hagas cambios, la app te pedirá **Guardar copia**: pulsa *Guardar en Archivos → iCloud Drive* (siempre la misma carpeta).
- Si cambias de iPhone o Safari borra los datos: pestaña **Copia** → elige la copia más reciente de iCloud Drive → **Reemplazar todo**.

## Pegatinas NFC

En la ficha de cada coche, **Copiar enlace NFC** y grábalo con la app *NFC Tools*: Escribir → Añadir un registro → URL/URI → pegar → Escribir.

## Actualizar la app

Sube el `index.html` nuevo (Add file → Upload files) y en `sw.js` cambia `migarage-1` por `migarage-2`. Tus datos no se tocan.
