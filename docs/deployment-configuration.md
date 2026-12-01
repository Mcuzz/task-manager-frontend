
# Configuración de despliegue EC3 F3 A12

## Frontend
- Repositorio: https://github.com/Mcuzz/task-manager-frontend
- Rama: main
- Servicio: task-manager-frontend-natalia
- URL: https://task-manager-frontend-natalia.onrender.com
- Build: pnpm verify
- Publicación: dist
- VITE_API_URL: https://task-api-natalia.onrender.com/api
- Rewrite: /* hacia /index.html

## Backend relacionado
- Repositorio: https://github.com/Mcuzz/task-manager-backend.git
- URL: https://task-api-natalia.onrender.com
- CORS_ORIGIN: https://task-manager-frontend-natalia.onrender.com
- Salud: /health
- Salud de Atlas: /health/database
- Documentación: /api-docs

No copies MONGODB_URI, JWT_SECRET, tokens o contraseñas.
