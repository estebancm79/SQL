
Para ejecutar el script
mysql -u tu_usuario -p tu_basededatos < setup_sesiones_mysql.sql

La tabla se crea
Se limpian sesiones expiradas automáticamente cada 10 minutos
Puedes buscar por user_id rápidamente
Todo optimizado para producción

Recomendaciones de producción
Aspecto,Recomendación
Tamaño de session_id,Usa 32–128 caracteres (SHA-256 o UUID v4)
Tiempo de expiración,15–60 minutos (ajustable)
Limpieza,Evento cada 5–15 min
Backups,No es crítico (datos volátiles)
Seguridad,Usa HTTPS + HttpOnly cookies
