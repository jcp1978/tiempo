# Agentes — Proyecto Tiempo (iPad 2, iOS 9.3.5)

## Objetivo

Mantener una mini-app web de una sola página que muestre el tiempo en un iPad 2 con iOS 9.3.5, en modo pantalla de inicio. Prioridad absoluta: **que siga funcionando en ese iPad**, no que use tecnología moderna.

## Restricciones duras

- **JavaScript ES5**: nada de `let`/`const`, funciones flecha, plantillas de cadena, `Promise`, `fetch`, `async`/`await`, `class`, `Object.assign`, `Array.from`, `padStart` ni APIs modernas.
- **XHR** para red (`XMLHttpRequest`), no `fetch`.
- **CSS compatible con iOS 9**: usar prefijos `-webkit-` junto a las propiedades estándar (flex, transiciones, gradientes, animaciones). No usar `gap` de flexbox, `backdrop-filter`, `:is()`, `clamp()` ni `position:sticky` sin comprobar.
- **Sin dependencias externas nuevas**: no añadir fuentes web, CDN, analíticas, frameworks ni APIs nuevas. Safari/iOS 9 falla con muchas webs HTTPS modernas.
- **No cambiar los endpoints que hoy funcionan**: `api.open-meteo.com`, `geocoding-api.open-meteo.com` y `photon.komoot.io`.
- Mantener `index.html` autocontenido (HTML + CSS + JS en un archivo).
- No usar `localStorage` para datos sensibles.

## Mapa de archivos

- `index.html`: la app completa.
- `.github/workflows/tiempo.yml` (en el repo; localmente `tiempo.yml`): workflow que actualiza `datos.json` cada 15 minutos con Barcelona.
- `datos.json`: datos de Barcelona generados por el workflow (puede no estar en la copia local).
- `prueba.html`: diagnóstico de 12 conexiones para ejecutar en el iPad. Es la primera herramienta si algo deja de cargar.
- `isrgrootx1.der`: certificado raíz ISRG Root X1. Es una ayuda de instalación manual; la app no lo usa desde el código.
- `agents.md`: este archivo.
- `memory.md`: estado, decisiones y registro de pruebas.
- `backup/`: copia de la versión conocida que funciona (no se sirve desde la app).

## Flujo de datos

- Tres ranuras en `localStorage` (`tiempoCiudades`). Barcelona es la ciudad por defecto.
- **Barcelona**: intenta `datos.json` del mismo sitio (si tiene menos de 3 horas) y, si falla, llama a Open-Meteo.
- **Otras ciudades**: llaman directamente a Open-Meteo.
- **Buscador**: Open-Meteo Geocoding y, como reserva, Photon.
- **Vista previa**: una ciudad buscada se muestra sin guardarse; el botón “Guardar en un círculo” permite elegir ranura.
- Caché por ciudad en `localStorage` (`tiempoC_*`); la vista previa no se guarda.
- Reintentos de 10 a 60 s; refresco cada 15 minutos.

## Certificados y TLS (contexto importante)

Comprobado en diciembre de 2026:

- `api.open-meteo.com` usa una cadena ECDSA: `YE2 → Root YE → ISRG Root X2` (con X2 firmada por X1).
- `jcp1978.github.io`, `geocoding-api.open-meteo.com`, `photon.komoot.io`, `wttr.in` y `nominatim` usan cadenas que terminan en `ISRG Root X1`.
- iOS 9.3.5 no trae X1 ni X2 de fábrica. En este iPad ya están resueltos (instalados o por la ruta de datos que funciona). **No reinstalar ni cambiar nada mientras funcione.**
- Si algún día deja de cargar, ejecutar `prueba.html` antes de tocar código. No asumir que es un bug de la app.
- Enlaces de referencia para una restauración: `https://letsencrypt.org/certs/isrgrootx1.der` y `https://letsencrypt.org/certs/isrg-root-x2.der`.

## Reglas de edición

1. Antes de cambiar: leer `memory.md` y confirmar que la app funciona en el iPad.
2. Hacer una copia de seguridad de `index.html` en `backup/` o etiquetar el commit.
3. Cambiar lo mínimo. No refactorizar lo que funciona.
4. Mantener el estilo del código: ES5, `var`, funciones con nombre, comentarios en español, una sola IIFE.
5. Subir la versión visible (`setStatus`, `· vNN`) en cada cambio funcional.
6. No tocar la capa de datos, certificados ni workflow salvo que el cambio lo requiera y se haya probado en el iPad.
7. Probar en escritorio y, cuando el cambio sea visual, en las dos orientaciones del iPad.

## Pruebas

### Escritorio

Servir la carpeta por HTTP (no abrir con `file://`, por CORS):

```powershell
python -m http.server 8123 --bind 127.0.0.1
```

Abrir `http://127.0.0.1:8123/index.html`. Comprobar consola, carga de datos, buscador, vista previa, guardado, reemplazo y borrado.

### iPad (obligatorio para cambios visuales)

- [ ] La versión de abajo coincide con la nueva (`v14`, `v15`…).
- [ ] Horizontal y vertical.
- [ ] De día y de noche.
- [ ] Buscar ciudad, ver vista previa y guardar en círculo vacío y ocupado.
- [ ] Descartar vista previa tocando una ranura ocupada.
- [ ] Quitar ciudad; no se puede quitar la última.
- [ ] El botón nuevo no tapa luna/sol, reloj, temperatura, días ni ranuras.
- [ ] Al aparecer/desaparecer el botón no se mueve nada de abajo.
- [ ] Panel de búsqueda y teclado utilizables.

## Qué no hacer

- No “modernizar” el código.
- No cambiar `datos.json` por una API directa sin probar en el iPad.
- No añadir proxies, frameworks, service workers ni módulos ES.
- No eliminar `datos.json`, `prueba.html` ni la copia de seguridad.
- No hacer commits automáticos desde la app.

## Entrega

- Cambios pequeños, explicados en español y con la versión visible actualizada.
- Indicar qué se probó en escritorio, qué en iPad y qué queda pendiente.
- Si algo falla en el iPad, adjuntar el resultado de `prueba.html`.
