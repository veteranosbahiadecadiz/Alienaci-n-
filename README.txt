# Fútbol entre amigos — nueva estructura

## Pestañas
1. Partido: día, hora y campo.
2. Jugadores: lista pública que muestra únicamente nombres; incluye alta con posición y valoración interna, que no aparecen en la lista.
3. Asistencia: confirmación táctil mediante tick, con límite de 26.
4. Equipos: lista pública de asistentes con tick verde. La generación de equipos queda bloqueada hasta configurar el acceso de administrador.
5. Resumen del partido: marcador, goles y asistencias.
6. MVP: espacio de votación con tres candidatos; la selección de candidatos queda pendiente de la configuración de administrador.
7. Resumen: resultado, goles, asistencias y MVP.

## Importante
Esta entrega es un prototipo local. Guarda datos en el navegador del dispositivo y NO sincroniza los cambios entre móviles.
La contraseña de administrador se añadirá más adelante. No se ha simulado una contraseña en JavaScript porque eso no protegería realmente las funciones.
El archivo `firestore.rules` que se facilitó inicialmente permite lectura y escritura pública (`allow read, write: if true`). No debe publicarse así para una aplicación compartida. Antes de abrirla a todos hay que configurar Firebase Authentication y reglas que protejan las operaciones de administrador.
