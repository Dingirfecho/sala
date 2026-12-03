# SALA — Siguiendo Atentamente Los Acontecimientos

**Monitor OSINT de conflictos y situaciones geopolíticas globales** · 🔗 https://monitorsala.lat

Página única (`index.html`, sin build) publicada en GitHub Pages con dominio propio (`CNAME`).

## Qué trae

- **Noticias en vivo** en 6 columnas (Mundo, Américas, Europa, MENA, África, Asia) vía RSS. El navegador las pide a través de proxies CORS (rss2json → allorigins → corsproxy) y refresca cada 10 min. Si todo falla, muestra una captura estática.
- **Mapa Leaflet** con capas activables, filtro temporal y popups por conflicto.
- **KPIs e índice global** calculados a partir de los datos (`CONFLICTS`), sin cifras inventadas.
- **Bilingüe ES/EN**, ticker, reloj UTC, fuentes OSINT y webcams (enlaces).
- **Suscripción** a novedades e informes (ver abajo).

## Actualizar los datos editoriales

En el `<script>` de `index.html`:

1. Editar `CONFLICTS` (cada entrada tiene `upd: 'AAAA-MM-DD'`). Pasados 30 días (`STALE_DAYS`) aparece la etiqueta **DATO ANTIGUO**.
2. Actualizar `DATA_REVIEW` con la fecha de la última revisión.

## Suscripción (n8n + Google Drive)

Formulario modal → `POST` JSON al webhook de n8n (`SUBSCRIBE_URL` en el script) → validación (email, consentimiento, honeypot `website`) → fila en la planilla **"SALA — Suscriptores"** (Google Sheets en Drive), sin duplicados por email.

Campos: `email, name, lang, topics, whatsapp (opcional), source, consent, website`.
Columnas de la planilla: `timestamp, email, nombre, idioma, intereses, fuente, consentimiento, estado, whatsapp`.

Requisito: la cuenta de Google del credencial de n8n debe tener acceso de editor a la planilla. Todo envío de novedades debe incluir un enlace de baja (poner `estado = baja` en la fila).

## Deploy

Settings → Pages → Deploy from branch → `main` / root.
