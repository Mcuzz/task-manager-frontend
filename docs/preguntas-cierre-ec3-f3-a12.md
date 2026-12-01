# Preguntas de cierre EC3 F3 A12

## 1. ¿Qué diferencia existe entre prueba automatizada, humo y aceptación?

La prueba automatizada verifica funcionalidades mediante código. La prueba de humo comprueba que los servicios principales estén disponibles. La prueba de aceptación valida que el sistema cumpla los requisitos del usuario.

## 2. ¿Por qué Fetch simulado no demuestra que Atlas funciona?

Porque utiliza respuestas simuladas sin establecer una conexión real con el Backend ni con MongoDB Atlas.

## 3. ¿Qué comprueba una guarda y qué seguridad continúa en el Backend?

Una guarda controla el acceso a las rutas del Frontend. El Backend debe validar los tokens, los roles y los permisos en cada solicitud protegida.

## 4. ¿Por qué VITE_API_URL es pública y JWT_SECRET no?

VITE_API_URL indica la dirección pública de la API. JWT_SECRET es una clave privada utilizada para firmar y verificar tokens, por lo que debe permanecer exclusivamente en el Backend.

## 5. ¿Por qué cambiar VITE_API_URL exige otro build?

Porque Vite incorpora el valor de esta variable al código durante la compilación. Para actualizarlo es necesario generar un nuevo build.

## 6. ¿Qué función cumple la reescritura hacia index.html?

Permite que las rutas de la SPA funcionen al acceder directamente a ellas o recargar la página, delegando la navegación a React Router.

## 7. ¿Qué diferencia existe entre build, deploy y release?

Build genera los archivos de producción. Deploy publica esos archivos en un servidor. Release identifica y libera una versión del software para los usuarios.

## 8. ¿Por qué CORS_ORIGIN debe ser exacto?

Porque el navegador identifica un origen mediante su protocolo, dominio y puerto. Una configuración incorrecta puede impedir la comunicación entre el Frontend y el Backend.

## 9. ¿Qué diferencia existe entre 401 y 403?

El código 401 indica que el usuario no está autenticado correctamente. El código 403 indica que está autenticado, pero no tiene los permisos necesarios.

## 10. ¿Por qué ocultar Eliminar no sustituye la autorización?

Porque un usuario puede enviar solicitudes DELETE directamente a la API mediante herramientas como Postman. El Backend debe comprobar sus permisos.

## 11. ¿Cómo demuestras que v1.0.0 corresponde al deploy?

Comparando el commit asociado a la etiqueta v1.0.0 en GitHub con el commit desplegado en Render y verificando la versión reportada por el endpoint /health.

## 12. ¿Qué mejorarías para un sistema sensible?

Implementaría autenticación multifactor, permisos más específicos, auditorías, cifrado de datos sensibles, limitación de solicitudes y monitoreo continuo de seguridad.