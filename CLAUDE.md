# Residencias FAS (residencias.appsfas.com)

PWA estática en GitHub Pages: se publica sola al subir a `main`. No es oficial.

## Instrucciones del propietario
- Responde siempre en castellano, con explicaciones sencillas.
- No publiques (push a `main`) sin su confirmación expresa. Antes di repositorio y rama.
- No decidas por tu cuenta: si hay que elegir, pregúntale.
- No borres ni cambies `CNAME`.

## En cada versión nueva
1. Subir `const VERSION='1.xx'` en index.html y `const C='residencias-vNN'` en `sw.js`.
2. Poner lo nuevo en `const CAMBIOS=[...]` (se enseña una vez al actualizar).
3. Probar y pedir confirmación antes de publicar.

## Buzón «Pregúntanos» (04/12/2026, versión 1.67)
Bloque al final de index.html (clases `bzaj-`): botón flotante «💬 Pregúntanos» por encima de la barra inferior y ventana con el formulario.
Envía por fetch no-cors al formulario de Google común a las apps (cuenta de Gmail aparte del propietario):
`https://docs.google.com/forms/d/e/1FAIpQLSc4XzfWEud9PoLEq25ov28etiHOUCStXFGeSAMMOui0YPuqNQ/formResponse`
con `entry.372053091` = «Residencias FAS», `entry.2126165734` = pregunta, `entry.192458388` = correo opcional.
`window.abrirBuzon(texto)` abre la ventana con la pregunta ya escrita.
Cola de reenvío (versión 1.84): si no hay conexión o falla el envío, la pregunta se guarda en `localStorage` (`bzajCola`, máximo 20) y se envía sola al volver la conexión (`online`, al abrir la app y al volver a ella).

## Revisión 05/12/2026 (versión 1.68)
- Calendario de Tierra (`CALY`, `CALG`, `CAL`): cierres y temporadas altas de 2026 según DIAPER. Cada año hay que cambiar `CALY` y las fechas.
- Próximas fechas (`CV` y `CVP`), calculadora (`CR`), cercanía y mapa (`COORD`, coordenadas aproximadas por localidad). Si se añade una residencia en una localidad nueva, hay que añadirla también a `COORD`.
- Mapa: Leaflet en `lib/leaflet/`, servido desde la propia web; el fondo del mapa viene de OpenStreetMap.
- Descarga sin conexión por partes (`OFF`): cada grupo lleva su lista de PDF y su tamaño en MB.
- Sin ALM de Tierra ni ALA de la Armada (decisión del propietario). Chereguini se quitó en la 1.68.

## Estilo de respuesta
- No narres lo que vas haciendo durante la tarea: da solo el resultado final.
