# CV · Laura Mabel Sanchez Garcia

Currículum interactivo (ES/EN) publicado con GitHub Pages.

- `index.html` – la web (autocontenida).
- El botón «Descargar PDF» genera el PDF desde la propia página (idéntico a la web).
- `metrics.json` – citas e índice h; se actualiza cada lunes con GitHub Actions.

## Activar la actualización automática de indicadores
1. Crea una clave gratuita de la API de Scopus en https://dev.elsevier.com.
2. En el repositorio: *Settings › Secrets and variables › Actions › New repository secret* → nombre `SCOPUS_API_KEY`.
3. (Opcional) Si Google Scholar bloquea la lectura desde GitHub, añade `SERPAPI_KEY` (https://serpapi.com).
4. *Actions › Actualizar indicadores › Run workflow* para la primera ejecución.
