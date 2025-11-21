# Resultados de la Práctica – Cliente HTTP con Fetch

## 🟦 Instrucciones de Ejecución

1. **Descargar o clonar el proyecto.**

2. Ubicarse dentro de la carpeta donde están los archivos:
   - `index.html`
   - `app.js`

3. **Ejecutar la página directamente** haciendo **doble clic sobre `index.html`**.  
   Esto abrirá la aplicación en el navegador.

4. Una vez cargada la página, presionar el botón:
   - **“Realizar GET”**  
     Esto enviará una petición HTTP al servidor y mostrará el resultado en pantalla.

5. Para ver los detalles técnicos de la petición:
   - Abrir las herramientas de desarrollador con **F12**.
   - Ir a la pestaña **Network**.
   - Seleccionar la petición realizada para observar:
     - Request Headers  
     - Response Headers  
     - Código de estado  
     - Política de CORS aplicada  
     - Tiempo de respuesta  





| Método | URL | Código de estado | Tiempo de respuesta | CORS Permitido | Observaciones |
|--------|-----|------------------|---------------------|----------------|----------------|
| GET | https://jsonplaceholder.typicode.com/posts/1 | 200 |  204 ms | Sí | `Access-Control-Allow-Origin: *` |
| GET | https://ejemplo-bloqueado.com/data | BLOQUEADO | 162 ms | No | El navegador bloqueó la solicitud por política CORS |


