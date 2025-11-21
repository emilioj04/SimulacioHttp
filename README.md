# Resultados de la Práctica – Cliente HTTP con Fetch

| Método | URL | Código de estado | Tiempo de respuesta | CORS Permitido | Observaciones |
|--------|-----|------------------|---------------------|----------------|----------------|
| GET | https://jsonplaceholder.typicode.com/posts/1 | 200 |  204 ms | Sí | `Access-Control-Allow-Origin: *` |
| GET | https://ejemplo-bloqueado.com/data | BLOQUEADO | 162 ms | No | El navegador bloqueó la solicitud por política CORS |
