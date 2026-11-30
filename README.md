# Hotel Mainumby — Landing

Sitio estático del **Hotel Mainumby** (Urquiza 1040, Chajarí, Entre Ríos).

- `Mainumby.html` — landing completa (HTML + CSS + JS en un solo archivo).
- `assets/` — fotos optimizadas, logos y favicon.
- `vercel.json` — hace que la raíz `/` sirva `Mainumby.html`.

## Ver en local

Abrí `Mainumby.html` en el navegador. No necesita build ni dependencias locales.

## Deploy en Vercel

1. Entrá a [vercel.com/new](https://vercel.com/new) e importá este repositorio.
2. Framework preset: **Other**.
3. Build command: vacío. Output directory: vacío (o `.`).
4. Deploy.

La rewrite de `vercel.json` muestra la landing en la raíz del dominio.

## Contacto del hotel

Los datos de contacto y redes se editan en el objeto `CONFIG` dentro de `Mainumby.html`:

- WhatsApp: Ventas y reservas.
- Email, Instagram, Facebook y Google Maps.

## Notas

- Las carpetas de fotos originales y los informes internos no se versionan acá; solo se publican las copias optimizadas de `assets/`.
- Las fotos pendientes se muestran con un marcador punteado hasta que se agreguen.
