# Catálogo web G Books

Proyecto listo para subir a GitHub y publicar gratuitamente en Vercel.

## Incluye

- Catálogo con búsqueda y filtros.
- Selección de varios libros.
- Combos.
- Lista completa enviada a WhatsApp.
- Sección de Instagram.
- Diseño adaptable a celular.
- Lectura automática del inventario desde Google Sheets.

## 1. Configurar WhatsApp

Copie `.env.example` como `.env` y reemplace:

```env
VITE_WHATSAPP_NUMBER=573000000000
```

Use el indicativo 57 para Colombia y no agregue `+`, espacios ni guiones.

En Vercel agregue la misma variable en:

`Settings → Environment Variables`

## 2. Preparar Google Sheets

Importe `catalogo-ejemplo.csv` en una hoja de Google Sheets. No cambie los encabezados:

`id, titulo, autor, categoria, precio, descripcion, portada, disponible, paleta`

En la columna `portada` use una URL pública directa de la imagen. En `disponible` escriba `Sí` o `No`.

Después seleccione:

`Archivo → Compartir → Publicar en la web → CSV`

Copie la URL publicada y configúrela como:

```env
VITE_CATALOG_CSV_URL=https://docs.google.com/spreadsheets/d/e/XXXXXXXX/pub?output=csv
```

Cada cambio publicado en la hoja aparecerá en el catálogo al actualizar la página.

## 3. Probar en el computador

```bash
npm install
npm run dev
```

## 4. Subir a GitHub

1. Cree un repositorio vacío en GitHub.
2. Extraiga este ZIP.
3. En GitHub seleccione `Add file → Upload files`.
4. Arrastre todos los archivos extraídos, no el ZIP.
5. Confirme con `Commit changes`.

## 5. Publicar en Vercel

1. Ingrese a Vercel con GitHub.
2. Seleccione `Add New → Project`.
3. Importe el repositorio.
4. Vercel detectará Vite automáticamente.
5. Agregue las dos variables de entorno.
6. Seleccione `Deploy`.

## 6. Conectar el dominio de GoDaddy

En Vercel abra:

`Project → Settings → Domains`

Agregue su dominio. Vercel mostrará los registros DNS que debe copiar en la zona DNS de GoDaddy.

## Antes de publicar

Reemplace el número de WhatsApp, el inventario de muestra, los combos y los textos definitivos de G Books.
