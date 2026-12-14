# Fútbol entre amigos — versión de desarrollo

Cambios:
- MVP oculto hasta que exista un partido y el administrador active la votación.
- Administración de jugadores, partidos y equipos reservada al creador.
- Posiciones: portero, defensa, lateral, centrocampista, extremo, delantero y me da igual.
- Reparto automático de todos los asistentes; si el total es impar, un equipo tendrá uno más.
- Registro de altas y bajas con fecha y hora; para quitarse se exige motivo.
- Valoración privada 1–3 utilizada para equilibrar equipos.

IMPORTANTE: este ZIP es un prototipo local. La contraseña está pendiente de definir y la seguridad real no está implementada todavía. No lo publiques ni lo uses con datos privados hasta configurar Firebase Authentication y Firestore Rules. La versión online deberá garantizar desde el servidor que solo la cuenta del creador puede modificar jugadores, crear partidos, activar MVP y generar equipos; los datos privados de valoración no deben enviarse a los navegadores de los jugadores.

Los datos actuales se guardan en el navegador de un único dispositivo y no se sincronizan entre amigos.
