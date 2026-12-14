# PWA Instalable - Sistema de Reportes de Faena

## Contenido del bundle

```
pwa/
├── reportes_app.html      # App principal (con registro de Service Worker)
├── index.html             # Redirección a reportes_app.html
├── manifest.webmanifest   # Manifest de la PWA
├── sw.js                  # Service Worker (caché offline)
├── icon-192.png           # Icono 192x192
├── icon-512.png           # Icono 512x512
├── icon-maskable-512.png  # Icono maskable 512x512 (Android adaptativo)
├── apple-touch-icon.png   # Icono iOS 180x180
└── favicon-32.png         # Favicon 32x32
```

## Cómo publicarla (necesario para que sea instalable)

Una PWA **debe servirse por HTTPS** (o por `http://localhost`). No funciona abriendo el
archivo con `file://`. Cualquiera de estas opciones sirve:

### Opción A - Servidor local (para probar en el mismo PC)
```bash
cd pwa
python3 -m http.server 8080
# Abrir http://localhost:8080/ en el navegador
```

### Opción B - Hosting estático gratuito
Sube toda la carpeta `pwa/` a cualquiera de estos servicios (manteniendo la estructura):
- Netlify Drop (https://app.netlify.com/drop)
- Vercel
- GitHub Pages
- Cloudflare Pages
- Firebase Hosting

### Opción C - Tu propio servidor
Sube los archivos al directorio público de tu servidor web (Apache, Nginx, Caddy…).
Si tu servidor no reconoce el MIME del manifest, añade:
```
AddType application/manifest+json .webmanifest   (Apache)
types { application/manifest+json webmanifest; } (Nginx)
```

## Cómo instalar la app

### Android (Chrome / Edge / Samsung Internet)
1. Abre la URL de la PWA en el navegador.
2. Menú ⋮ → **Instalar aplicación** (o aparece un banner "Añadir a pantalla de inicio").
3. La app aparece en el launcher y se abre en pantalla completa, sin barra del navegador.

### iOS (Safari)
1. Abre la URL en Safari.
2. Botón Compartir → **Añadir a pantalla de inicio**.
3. Se crea un icono en el escritorio; al abrirlo funciona como app nativa.

### Escritorio (Chrome / Edge)
1. Abre la URL.
2. Aparece un icono "Instalar" en la barra de direcciones, o Menú → **Instalar esta app**.
3. Se abre en su propia ventana.

## Funcionamiento offline

- La primera vez que se carga, el Service Worker guarda en caché el HTML, el manifest
  y los iconos.
- Después la app funciona **sin conexión**: todos los reportes, personal y configuración
  se guardan en `localStorage` del dispositivo.
- El envío de WhatsApp abre la app de WhatsApp (requiere conexión solo para enviar).
- En **móvil** el Excel se adjunta automáticamente vía Web Share API (no requiere servidor).
- En **escritorio** el Excel se sube al servidor que configure el admin (ver sección
  siguiente) y el enlace público se incluye automáticamente en el mensaje de WhatsApp.
  Si no hay servidor configurado o falla la subida, el Excel se descarga en el dispositivo
  y se abre WhatsApp para adjuntarlo manualmente.

## Actualizar la app después de cambios

Cuando modifiques `reportes_app.html`, sube el nuevo archivo. Para que los usuarios
reciban la nueva versión, **sube también el nuevo `sw.js` cambiando el número de
versión** del caché:

```js
const CACHE_NAME = 'reportes-faena-v3';   // antes era v2
```

Esto fuerza al Service Worker a invalidar el caché antiguo y descargar la nueva versión.

## Servidor de Excel (para WhatsApp con enlace automático)

El admin configura la URL de su servidor en **ESTADÍSTICAS → CONFIGURACIÓN DEL SERVIDOR
DE EXCEL**. Al enviar un report por WhatsApp desde escritorio, la app sube el Excel a esa
URL (POST `multipart/form-data`, campo `file`) y espera la respuesta con el enlace público.

### Contrato del endpoint

- **Método**: `POST`
- **Body**: `multipart/form-data` con un campo `file` (el .xls binario)
- **CORS**: debe permitir el origen de la PWA (`Access-Control-Allow-Origin`)
- **Respuesta**: JSON con el enlace. La app busca el enlace en este orden:
  `url`, `link`, `href`, `location`, `download_url`, `public_url`, `fileUrl`,
  `data.url`, `data.link`, `file.url`, `file.link`, o `path` (relativo, se resuelve
  contra la base). También acepta texto plano que sea una URL `http(s)://`.

### Ejemplo mínimo en PHP

```php
<?php
header('Access-Control-Allow-Origin: *');
header('Content-Type: application/json');
if (!isset($_FILES['file'])) { echo json_encode(['error'=>'no file']); exit; }
$ext = pathinfo($_FILES['file']['name'], PATHINFO_EXTENSION);
$name = bin2hex(random_bytes(8)) . '.' . $ext;
$dest = __DIR__ . '/uploads/' . $name;
move_uploaded_file($_FILES['file']['tmp_name'], $dest);
echo json_encode(['url' => 'https://mi-servidor.com/uploads/' . $name]);
```

Cree la carpeta `uploads/` con permisos de escritura. Use el botón **PROBAR SUBIDA**
en la app para verificar que el endpoint responde correctamente.

## Registro de vehículos / flota

El admin registra los vehículos en **PERSONAL → VEHÍCULOS / FLOTA** (patente, equipo,
marca, modelo, año). Puede añadirlos uno a uno o **IMPORTAR LISTA** pegando texto con
una línea por vehículo: `patente, equipo, marca, modelo, año` (separados por coma o
tabulación).

Al crear un report, el campo **PATENTE** ofrece las patentes registradas; al elegir una
se autocompletan automáticamente el equipo y los datos del vehículo (marca, modelo, año),
que quedan guardados en el report y visibles al pulsar **VER**.

## Credenciales

- Administrador: usuario `admin` · contraseña `explo26`
- Conductor: usuario `conductor` · contraseña `Explonorte`
