# Residencias FAS (residencias.appsfas.com)

PWA estática en GitHub Pages: se publica sola al subir a `main`. No es oficial.

## Instrucciones del propietario
- Responde siempre en castellano, con explicaciones sencillas.
- No publiques (push a `main`) sin su confirmación expresa. Antes di repositorio y rama.
- No decidas por tu cuenta: si hay que elegir, pregúntale.
- No borres ni cambies `CNAME`.

## En cada versión nueva
1. Subir `const VERSION='1.xx'` en index.html y `const C='residencias-vNN'` en `sw.js`.
2. Poner lo nuevo al principio de `const CAMBIOS=[...]`: tras actualizar solo se enseña `CAMBIOS[0]` (versión 1.103, para que el aviso sea corto).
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

## Arranque más rápido (versión 1.90)
- `chk()` (comprobación de versión) ya no se lanza al abrir: solo al volver a la app (`focus`, `pageshow`) y cada 5 min, y como mucho una vez por minuto (`chkT`). Antes bajaba `index.html` tres veces al arrancar.
- El mapa se prepara con `requestIdleCallback(showMap,{timeout:2500})` (o `setTimeout` si no existe); mientras tanto `#map:empty::before` muestra «Cargando mapa…». No vuelvas a llamar a `showMap()` directamente al arrancar.

## Contador de instalaciones (versión 1.91) y visitas (1.92)
Visitas: página `/residencias` en GoatCounter en cada apertura (además de Cloudflare).
GoatCounter (`kasas1978.goatcounter.com`), evento `instalacion-residencias`: se envía una vez al abrir la app instalada (`localStorage` `gcInstalada`). No cuenta los dispositivos con `noContar`.

## Contadores visibles (1.93)
Al pie de la app, el elemento `#vis` muestra «👁 N visitas · 📲 M instalaciones» leyendo `kasas1978.goatcounter.com/counter/<ruta>.json` (visitas = la ruta de la app; instalaciones = el evento `instalacion-<app>`). Necesita activar en GoatCounter > Settings «Allow adding visitor counts on your website». Los últimos números se guardan en `localStorage` (`gcVisitas`, `gcInst`) y no se muestra nada si falla. Leer el contador no suma visitas, así que la exclusión `noContar` no cambia.

## Preparación para Google Play (versión 1.110, 16/12/2026)
- `privacidad.html`: política de privacidad (la pide Play), enlazada desde el aviso legal. Si cambia qué datos recoge la app (ubicación, mapa, contadores, buzón), actualízala.
- `.well-known/assetlinks.json`: paquete `com.residenciasfas.app`, con dos huellas SHA-256 de la clave de firma de la app de Play Console (20/12/2026): la clásica (`27:4F:…:00:55`, la que usan hoy los móviles) y la poscuántica (`A3:4B:…:15:CB`, en beta). Si Play cambia la clave, actualízalas. No inventarlas.
- `.nojekyll`: necesario para que GitHub Pages sirva la carpeta `.well-known`.
- `play/`: icono 512, gráfico de función 1024×500 y 3 capturas 780×1560 (proporción máx. 2:1).

## Texto de las normas (versión 1.122, 23/12/2026)
- `leyes.json`: texto literal de 7 normas (OM 13/2009 con el cambio de la OM 45/2022, OM 45/2022, OM 25/2026, DEF/1459/2015, INT/126/2021 con su corrección, DEF/2096/2015 y Ley 26/1999). Formato: `{id, g (grupo), t (título), s (de qué va), f (id del BOE), v, todo, pdf, a: [[ancla, título, html, capítulo]]}`. Los PDF del BOD están en `docs/`.
- `normas.js`: visor en ventana (`<dialog id="ajn">`). `data-ley="om13/a5"` abre ese apartado; `data-ley=""` abre la lista; `verNorma(ref, busqueda)` hace lo mismo desde código. El tercer elemento de cada norma de `N` es su id en `leyes.json`.
- Regla del propietario: no resumir quitando cosas; texto literal aparte y avisar de lo que no se incluya. Las normas internas (IT 04/26, IT 05/26, NT 02/26, NT 06/22, normas RMD del Aire, Instrucción 26/2024) no están copiadas enteras. Son internas (algunas con sello «USO OFICIAL»): no publicar sus PDF ni su texto.
- Versión 1.123: esas normas están explicadas punto por punto, con palabras propias, en los apartados «… normas al detalle» de Tierra (descanso, logísticas, estudiantes) y Aire (descanso, logísticas). Si cambia la norma, hay que cambiar el apartado. Fuera a propósito: lista de ALM, unidades a las que sirven, datos de ocupación, organización interna y contabilidad. Falta conseguir el texto de la Instrucción 21/2016 del Aire.
