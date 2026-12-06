# Memoria del proyecto — Tiempo iPad 2

Última actualización: 6 de diciembre de 2026.

## Estado actual

- Versión visible: **v14**.
- La app funciona correctamente en el iPad 2 con iOS 9.3.5 (confirmado por el usuario antes de v14).
- v14 solo cambia la posición del botón de guardar vista previa: pasa de estar debajo de la ciudad (en el flujo) a estar fijo a la derecha, sin afectar al resto del diseño.
- No se han tocado datos, endpoints, certificados, `localStorage` ni workflow.
- Pendiente: confirmación visual de v14 en el iPad (horizontal/vertical, día/noche).

## Línea base conocida

- `backup/index-v13-funcionando.html`: copia de la v13 que funcionaba, hecha antes del cambio de v14.
- En GitHub, la v13 corresponde al commit `0f3477cc694618e00bb4daba25bc0f7c3ec4a8a5`.
- Si v14 falla en el iPad, restaurar esa copia o ese commit.

## Dispositivo y restricciones

- iPad 2, iOS 9.3.5, Safari/WebKit de 2016.
- La app se abre como mini-app desde la pantalla de inicio (`apple-mobile-web-app-capable`).
- Safari y las apps de iOS 9 no pueden con muchas webs HTTPS modernas; por eso la app evita dependencias externas y usa `datos.json` para Barcelona.
- El reloj del iPad debe estar bien (Ajustes > General > Fecha y hora, zona Madrid); una fecha incorrecta invalida los certificados.
- La app Tiempo original ya no es relevante; esta mini-app es independiente.

## Certificados (diciembre de 2026)

- `api.open-meteo.com` (previsión): `YE2 → Root YE → ISRG Root X2` (X2 firmada por X1). Es ECDSA.
- `geocoding-api.open-meteo.com`, `photon.komoot.io`, `jcp1978.github.io`, `wttr.in`, `nominatim`: cadenas que terminan en `ISRG Root X1` (RSA).
- iOS 9.3.5 no trae X1 ni X2. En este iPad ya está resuelto y la app funciona.
- `isrgrootx1.der` está en el repo, pero el código no lo usa. Es una ayuda para instalar el certificado a mano.
- Enlaces de restauración: `https://letsencrypt.org/certs/isrgrootx1.der` y `https://letsencrypt.org/certs/isrg-root-x2.der`.
- **No cambiar nada de esto mientras funcione.**

## Decisiones tomadas

1. Mantener `index.html` como un único archivo ES5, sin dependencias.
2. Mantener `datos.json` y el workflow para Barcelona; no sustituirlo por llamadas directas desde el iPad.
3. No usar proxies ni proveedores alternativos mientras la ruta actual funcione.
4. El botón de guardar vista previa se saca del flujo y se fija a la derecha (`right:4%`, `top:26%`) para que no mueva el contenido inferior. Se empezó con `top:27%`, pero en horizontal (1024×768) quedaba a solo 2-3 px de la temperatura; con `26%` quedan 10 px en horizontal y 16 px en vertical, y sigue por debajo de la luna.
5. En cada cambio funcional se sube la versión visible (`v13` → `v14`).

## Historial resumido

- v4–v6: fondos, sol/luna/estrellas, iconos SVG, correcciones de diseño y reloj.
- v7–v8: reintentos, mini-app frente a Safari.
- v9: `datos.json` + workflow cada 15 minutos.
- v10: previsión de 7 días.
- v11: mensajes de diagnóstico por fuente.
- v12–v13: buscador de ciudades, vista previa y guardado en ranuras. Con 3 ranuras llenas ya no se sustituye en silencio.
- v14: botón “Guardar en un círculo” fijo a la derecha, fuera del flujo.

## Pruebas realizadas

- v13: probada por el usuario en el iPad; funcionaba.
- v14 (6 de diciembre de 2026), escritorio con Chromium y servidor local:
  - Medido en 768×1024 (vertical) y 1024×768 (horizontal) con la app real dentro de un iframe del tamaño exacto del iPad.
  - Con y sin vista previa, la diferencia de posición y tamaño de reloj, fecha, ciudad, temperatura, detalles, 7 días, estado, luna y ranuras es **0 px** en todas las coordenadas.
  - Sin solapes con luna (`#sky`), amanecer/anochecer (`#sol`), reloj, fecha, ciudad, temperatura, días, estado ni ranuras.
  - Vertical: botón a la derecha (x 483–738), y 266–301; 16 px sobre la temperatura y 59 px bajo la luna.
  - Horizontal: botón a la derecha (x 728–983), y 200–234; 10 px sobre la temperatura y 2 px bajo el texto de la luna. Con `top:27%` el hueco sobre la temperatura era de 2 px, y con `25%` se solapaba con la luna; por eso se dejó en `26%`.
  - Flujos probados con datos reales de Open-Meteo: buscar Lisboa → vista previa → guardar en círculo vacío (BAR/LIS/+); buscar Oporto → reemplazar Barcelona (OPO/LIS/+); vista previa de Sevilla → tocar el círculo ocupado descarta la vista previa y vuelve a Lisboa; quitar Lisboa (OPO/+/+); con una sola ciudad, tocar su círculo no ofrece quitarla.
  - Consola sin errores de JavaScript. Los dos 404 locales son esperados: faltan `datos.json` y una foto de fondo.
  - Capturas tomadas en ambas orientaciones; el botón se ve junto a la zona de la ciudad, sin tapar nada.
- Pendiente de prueba en el iPad real (vertical/horizontal, día/noche, nombre de ciudad largo).

## Backlog (no hacer sin necesidad)

Prioridad alta solo si se manifiesta:

- Scroll en el panel de búsqueda cuando el teclado tapa los resultados.
- Elipsis para nombres de ciudad muy largos.
- Botón explícito para descartar una vista previa.
- Limpiar cachés `tiempoC_*` al quitar o reemplazar una ciudad.
- `esBCN()` usa un radio de 0,15°: Badalona/L'Hospitalet pueden mostrarse como Barcelona. Cambiar a una marca `bcn:true` o coordenadas exactas.
- `datos.json`: añadir `generated_at` en UTC para no depender del reloj local.
- Workflow: `concurrency` para evitar pushes solapados; valorar bajar la frecuencia o usar una rama de datos.
- Al arrancar de día sin datos, el fondo sigue siendo nocturno hasta que llegan datos.

## Contingencia si deja de recibir datos

1. Ejecutar `prueba.html` en la mini-app y en Safari.
2. Comprobar fecha/hora del iPad.
3. Si solo falla la previsión, valorar datos pregenerados en `datos.json` para las 3 ciudades guardadas.
4. Solo como temporal: probar un proxy o proveedor alternativo que funcione en el iPad.
5. No reescribir la app ni añadir tecnologías modernas.

## Enlaces y comandos útiles

```powershell
# Servidor local para probar en escritorio
python -m http.server 8123 --bind 127.0.0.1

# Ver la versión visible
Select-String -Path index.html -Pattern "· v"
```

- App: `index.html`
- Diagnóstico: `prueba.html`
- Workflow: `.github/workflows/tiempo.yml`
- Datos: `datos.json`
- Copia segura: `backup/index-v13-funcionando.html`
