# Residencias FAS (residencias.appsfas.com)

PWA estática en GitHub Pages: se publica sola al subir a `main`. No es oficial.

## Reglas comunes (iguales en todos los repositorios; 25/12/2026)

### Cómo trabajar
- Responde en español, directo y sin tecnicismos. Sin preámbulos, sin contar los pasos y sin resumen final: solo el resultado y las dudas.
- Lee antes de escribir y no releas lo que no ha cambiado.
- Edita solo lo que cambia; no reescribas archivos enteros ni repitas código sin cambios.
- No decidas por tu cuenta: pregunta antes y da todas las opciones de una vez, con pros y contras.
- Si ves un error, un riesgo o una idea excesiva, dilo claramente.
- Prueba antes de dar algo por terminado. Si no puedes probarlo, dilo.

### Publicar
- `main` es lo publicado: GitHub Pages lo sube solo. No borres ni cambies `CNAME`.
- No subas ni fusiones nada en `main` sin confirmación expresa del propietario. Antes di repositorio y rama.
- En cada cambio de la app sube la versión y la caché (abajo se dice dónde); si no, no sale el aviso «Actualizar».
- Nunca guardes contraseñas ni tokens en el repositorio.
- El repositorio es público: en `CLAUDE.md`, `NOTAS.md` y los commits, ni datos personales ni nada de documentos internos.

### Botón atrás
- Desde cualquier menú, ventana o subpantalla vuelve a la pantalla anterior; nunca cierra la app.
- Solo se sale desde la pantalla de inicio y con un aviso. En web: `history.pushState` + `popstate`.

### Contenido
- No inventes nada. No resumas quitando cosas: explicación punto por punto, texto literal aparte y avisar de lo que no se incluya.
- Si cambia una norma, actualiza el texto literal y la explicación.
- Texto literal, solo de normas publicadas en un boletín oficial. De lo demás, ni PDF ni texto: solo explicación con palabras propias.

## En cada versión nueva
1. Subir `const VERSION='1.xx'` en index.html y `const C='residencias-vNN'` en `sw.js`.
2. Poner lo nuevo al principio de `const CAMBIOS=[...]`: tras actualizar solo se enseña `CAMBIOS[0]` (versión 1.103, para que el aviso sea corto).
3. Probar y pedir confirmación antes de publicar.

## No romper
- Al arrancar no llames a `showMap()` directamente ni a `chk()`: frenan la apertura.
- Residencia en una localidad nueva: añádela también a `COORD`.
- Cada año: cambia `CALY` y las fechas del calendario de Tierra.
- `.nojekyll` y `.well-known/assetlinks.json` son necesarios para la app de Google Play. No inventes huellas.
- Si cambia qué datos recoge la app, actualiza `privacidad.html`.
- Sin ALM de Tierra ni ALA de la Armada (decisión del propietario).

## Detalle
`NOTAS.md`: buzón, calendario, mapa, contadores, Google Play y texto de las normas. Lee solo el apartado que vayas a tocar y apunta ahí los cambios de cada versión, no aquí.
