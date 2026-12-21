# PWA Instalable - Sistema de Reportes de Faena

## Contenido del bundle (un solo index, sin redirección)

```
pwa/
├── index.html             # App completa (HTML+CSS+JS + registro de SW)
├── manifest.json          # Manifest PWA (MIME universal: lo reconocen GitHub Pages, cPanel y PWABuilder)
├── manifest.webmanifest   # Copia idéntica del manifest (compatibilidad extra)
├── sw.js                  # Service Worker (caché v8)
├── icon-192.png
├── icon-512.png
├── icon-maskable-512.png  # Android adaptativo
├── apple-touch-icon.png   # iOS
└── favicon-32.png
```

No hay archivo `reportes_app.html` ni redirección: **`index.html` es la app**. Esto evita
conflictos al generar el APK con PWABuilder / Bubblewrap (un único punto de entrada).

**IMPORTANTE al empaquetar: suba SIEMPRE la carpeta completa (todos los archivos juntos).**
Si sube solo `index.html` sin `manifest.json` y los iconos, el empaquetador no reconoce
el manifest ("manifest not recognized") porque los enlaces son relativos al mismo directorio.

## Publicar (necesita HTTPS o http://localhost para ser instalable)

### Servidor local (probar)
```bash
cd pwa && python3 -m http.server 8080
# abrir http://localhost:8080/
```

### Hosting estático
Suba TODO el contenido de `pwa/` a Netlify Drop, Vercel, GitHub Pages, Cloudflare Pages
o su propio servidor (cPanel: `public_html/despachos/`). Mantenga los archivos juntos.

### MIME del manifest (si su servidor no lo reconoce)
`manifest.json` usa el MIME estándar `application/json` y funciona sin configuración en
GitHub Pages, cPanel y Netlify. Solo si usa el alias `.webmanifest` en un servidor propio:
```
AddType application/manifest+json .webmanifest   (Apache .htaccess)
types { application/manifest+json webmanifest; } (Nginx)
```

## Empaquetar en GitHub Pages + PWABuilder (paso a paso)

### 1) Subir a GitHub Pages
1. Entre a https://github.com/new y cree un repositorio (ej: `reportes-faena`), público.
2. En el repo: **Add file → Upload files** y arrastre TODO el contenido de `pwa/`
   (los 9 archivos: index.html, manifest.json, manifest.webmanifest, sw.js y los 5 PNG).
   Confirme con **Commit changes**.
3. **Settings → Pages** → Source: `Deploy from a branch`, Branch: `main` / `(root)` → Save.
4. Espere 1-2 minutos. La app queda en `https://SU-USUARIO.github.io/reportes-faena/`
   (HTTPS automático, requisito para PWA y PWABuilder).
5. Pruebe la URL en el teléfono: debe abrir la app y ofrecer "Instalar aplicación".

### 2) Generar la APK con PWABuilder
1. Entre a https://www.pwabuilder.com y pegue la URL de GitHub Pages.
2. Debe mostrar el manifest válido (nombre, iconos 192/512, start_url). Si marca error,
   verifique que `manifest.json` y los iconos abran en el navegador (URL + nombre de archivo).
3. **Android → Generate package** → opciones por defecto (package id sugerido
   `com.suempresa.reportesfaena`, único para esta app) → descargue el ZIP.
4. Instale el `app-release-signed.apk` (o suba el `.aab` a Play Store).
5. Si el teléfono dice "app not installed": el paquete/firma ya existe → use un package id
   distinto o desinstale la versión anterior.

### 3) Alternativa: instalar directo desde Chrome (sin APK)
Android Chrome → abrir la URL → menú ⋮ → **Instalar aplicación**. Igual de válida y se
actualiza sola.

## Instalar la app
- **Android (Chrome/Edge/Samsung)**: Menú ⋮ → Instalar aplicación.
- **iOS (Safari)**: Compartir → Añadir a pantalla de inicio.
- **Escritorio (Chrome/Edge)**: icono Instalar en la barra.

## Novedades de esta versión (v8)
- **Colores de campos**: los campos que usted llena a mano van en **AMARILLO** (FAENA,
  OPERARIO, horas, PATENTE, horómetros, KM, M3, observaciones); los que el sistema completa
  van en **GRIS punteado** con etiqueta (AUTO) (N° REPORT, FECHA, RUT, equipo, marca,
  modelo, año, totales). Hay una leyenda de colores sobre el formulario.
- **WhatsApp directo en todos los Android**: el botón ya no fuerza el paquete
  `com.whatsapp`; abre la app de WhatsApp que el teléfono tenga instalada (WhatsApp normal
  **o WhatsApp Business** u otra variante). Si nada responde, reintenta con el esquema
  `whatsapp://` y por último abre la web wa.me.
- **Excel adjunto**: en móviles compatibles el Excel del reporte se **adjunta
  automáticamente** al mensaje (ventana de compartir: elija WhatsApp o WhatsApp Business).
  Si cancela esa ventana, el Excel queda descargado para adjuntarlo a mano.

## Actualizar tras cambios
Suba el nuevo `index.html`. Para forzar la actualización en los dispositivos, **suba
también el nuevo `sw.js`** con el número de versión cambiado:
```js
const CACHE_NAME = 'reportes-faena-v8';   // antes v7
```

## Vehículos / flota (83 patentes precargadas)
Los 83 vehículos de `patentes2.xlsx` se cargan solos al abrir la app. En el reporte, el
campo **PATENTE** tiene autocompletado: al escribir letras o números (ej: `LRVR`, `89`,
`mercedes`) se filtra y muestra la lista de coincidencias; al elegir una se llenan
automáticamente equipo, marca, modelo y año. Si la patente no existe, se completan a mano.

El admin gestiona la flota en **PERSONAL → VEHÍCULOS / FLOTA** (añadir, importar lista,
quitar). Formato de importación: `patente, equipo, marca, modelo, año` por línea.

## Servidor de Excel (WhatsApp con enlace automático)
El admin configura URL+token en **ESTADÍSTICAS → CONFIGURACIÓN DEL SERVIDOR DE EXCEL**.
Al enviar un report por WhatsApp desde escritorio, la app sube el Excel al endpoint PHP
(`upload_excel.php`, mismo token del camión petrolero) y el enlace se incluye en el
mensaje. En móvil se adjunta directamente vía Web Share API.

## Credenciales
- Administrador: `admin` / `explo26`
- Conductor: `conductor` / `Explonorte`
