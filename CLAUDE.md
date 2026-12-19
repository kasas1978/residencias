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
- `.well-known/assetlinks.json`: paquete `com.residenciasfas.app`, con la huella SHA-256 `27:4F:66:AD:…:81:00:55`, que coincide con la «Clave de firma de aplicación» en uso de Play Console (Protegida con Play → Gestiona la firma de aplicaciones). No inventar huellas.
- `.nojekyll`: necesario para que GitHub Pages sirva la carpeta `.well-known`.
- `play/`: icono 512, gráfico de función 1024×500 y 3 capturas 780×1560 (proporción máx. 2:1).

## Verificación de la app de Play (19/12/2026)
- Comprobado: `assetlinks.json` se sirve bien (200, JSON, sin redirecciones) y la API de Google (`digitalassetlinks.googleapis.com/v1/assetlinks:check`) responde `linked: true` con esa huella. No hay que tocar la web ni el archivo.
- Síntoma: la app instalada desde la prueba interna de Play se abre con barra de navegador (pestaña personalizada) en vez de pantalla completa. Instalada directamente desde Chrome («Instalar aplicación») se ve bien, así que el fallo está solo en el paquete de Play.
- Ya descartado: caché y datos de Chrome, reinstalar, Chrome actualizado (159), Brave solo era una prueba. Android 17.
- Pendiente: con portátil y cable, `adb logcat -d | findstr /i "TWA assetlinks Verification DigitalAssetLinks"` tras abrir la app, para ver el motivo exacto. Si hace falta, regenerar el paquete en PWABuilder (host `residencias.appsfas.com`, sin crear clave nueva) y subirlo como versión nueva. Volver a probar antes de pedir producción.
