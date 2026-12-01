# Notas del proyecto (para retomar el trabajo en cualquier sesión)

App personal de seguimiento de activos en **un solo HTML** (`index.html`), sin servidor. Datos en `localStorage` del navegador.

## Reglas
- NUNCA subir al repositorio copias con datos reales (`watchlist_config.json`): están en `.gitignore`.
- El repositorio es público (necesario para GitHub Pages gratuito). El código es visible; los datos no, porque viven en el navegador del usuario.

## Estado (V11)
- Watchlist con listas desplegables, ordenables (activos y listas), gráfico TradingView o gráfico propio (Yahoo) con periodo y vela, medida con Shift+clic.
- Varias carteras; cada una con su tabla, su histórico de operaciones y su Evolución. Solo se muestran activos con acciones.
- Alertas (una vez / cruce repetido), avisos en esquina que se cierran a los 8 s.
- ISIN, ticker de Yahoo manual, enlaces de info, nombres editables, exportación a Excel, copia ⤓/⤒.

## Pendiente / ideas acordadas
1. (HECHO) Caché incremental de Evolución en IndexedDB (`wl_cache`): se guarda el histórico diario por activo y solo se piden los últimos días (con 6 de solape). Recarga completa cada 7 días, si los precios pasados cambian (split) o con ↻ Recalcular. Sin conexión usa lo guardado.
2. Dividir el código en varios archivos.
3. (HECHO) Publicada con GitHub Pages: https://aisametal7-cmd.github.io/watchlist/ (rama main, raíz). (HECHO) PWA instalable: `manifest.webmanifest`, `sw.js` (red primero, solo archivos propios; subir `CACHE` en sw.js si se cambia la lista de archivos), `icons/`.
4. Opcional: Firebase (plan Spark, gratis, sin tarjeta) para sincronizar entre dispositivos. Las Cloud Functions requieren plan de pago.
5. Informes con Gemini (versión semiautomática: copiar petición y pegar respuesta; o clave gratuita de AI Studio).

## Límites conocidos
- Yahoo se consulta vía proxies gratuitos (pueden fallar). Fondos nuevos (p. ej. Silverway Apex, LU3256039929) aún no están en Yahoo.
- Las alertas solo funcionan con la página abierta.
