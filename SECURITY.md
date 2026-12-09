# Seguridad y publicación responsable

El repositorio es público según la documentación de Ciberseguridad. Mantener originales, credenciales, evidencias personales, firmas y datos no autorizados fuera de GitHub. Usar Secrets de Colab (`API_Feriados`), acceso restringido a Drive y mínimo privilegio. No introducir tokens en celdas, outputs, URLs, capturas o commits.

## Procedimiento de seguridad: cuenta de Google comprometida
### Objetivo
Definir los pasos que seguirá el grupo cuando la cuenta de Google de uno de sus integrantes sea comprometida, para contener el incidente, proteger los servicios del proyecto y recuperar la información.

### Medidas preventivas
Los tres integrantes del grupo activaron las alertas de seguridad de Google, de modo que cualquier inicio de sesión sospechoso o cambio crítico en la cuenta se notifica de inmediato.
### Procedimiento

1. Avisar al equipo
El integrante afectado, o quien detecte el problema, informa de inmediato a los otros dos integrantes por el canal de comunicación del grupo. Desde ese momento se considera un incidente activo y se evita usar la cuenta afectada hasta terminar la contención.

2. Cerrar sesiones
Desde la configuración de seguridad de la cuenta de Google, cerrar todas las sesiones y dispositivos activos para cortar el acceso del atacante.

3. Cambiar la contraseña
Cambiar la contraseña de la cuenta por una nueva, única y robusta. Verificar también que no existan cambios no autorizados en los datos de recuperación (correo y teléfono).

4. Rotar la clave de feriados.io y actualizar el Secret
Generar una nueva clave de API en feriados.io y revocar la anterior. Luego actualizar el Secret donde está almacenada la clave para que la aplicación use el nuevo valor.

5. Revisar la actividad de Drive y los commits recientes
  • Drive: revisar el historial de actividad y de versiones para detectar archivos modificados, eliminados, compartidos o descargados sin autorización.
  • Repositorio: revisar los commits recientes para identificar cambios que no hayan sido realizados por el integrante o por el equipo.

6. Restaurar desde el respaldo
Si se encuentran archivos o código alterados o eliminados, restaurarlos desde el respaldo más reciente que sea confiable y confirmar que el contenido quedó íntegro.

#### Cierre
Una vez completados los pasos, el equipo confirma que la cuenta quedó recuperada y que los servicios funcionan con normalidad. Se deja constancia breve de lo ocurrido: qué pasó, cuándo se detectó y qué acciones se tomaron.
