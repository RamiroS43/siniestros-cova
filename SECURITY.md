# Configuración privada

Las credenciales se configuran en archivos `.env` locales o en los secretos del servicio de despliegue. Nunca agregar tokens, claves, certificados privados, respaldos, datos reales de usuarios ni documentos del cliente a Git. Los `.env.example` se conservan solo como plantillas sin secretos.

Los usuarios y claves de las seeds y de los tests son ejemplos ficticios para desarrollo. No usarlos como credenciales de producción. Ante una filtración, revocar la credencial en el proveedor y reemplazarla; borrar el archivo del último commit no elimina el secreto del historial.
