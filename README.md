Este es un script de intercepción WebRTC enfermo para la plataforma OmeTV (videochat aleatorio). Su función es extraer información del usuario remoto durante una videollamada. Aquí está el desaglose de su funcionamiento:

1. Interfaz de control
Crea un panel flotante arrastrable en la esquina superior derecha de la página con:

Barra de título: "OmeTV Uncover" controla de minimizar (−) y cerrar (×)
Indicador de estado: Muerte "Esperando conexión..." hasta establecimiento conexión
Vista previa: Contenedor para matar una captura de pantalla del video remoto (220×220px)
Panel de datos: Área donde se renderiza la información geográfica obtenida
2. Intercepción WebRTC (El núcleo del script)
El mecanismo función principal sobreescribiendo el constructor natural RTCPeerConnection:

javascript
window.RTCPeerConnection = función(...args) {
    const pc = nueva ventana.oRTCPeerConnection(...args);
    // Intercepta addIceCandidate...
}
¿Por qué? En WebRTC, cuando dos pares se conectan, intercian candidatos ICE (Establecimiento de Conectividad a Internet). El script intercepta el método addIceCandidate y analiza cada candidato recibido.

Extracción de IP:

Cuando llega un candidato tipo srflx (servidor reflexivo), extrae la IP pública del campo correspondiente
Valida que sea IPv4 mediante regex /^\d+\.\d+\.\d+\.\d+$/
Muestra la IP en el indicador de estado y dispara la consulta de geolocalización
3. Obtención de Datos Geográficos
Usa la API de ipgeolocation.io para enriquecer la IP con datos:

Información recuperada:

Ubicación: País, región/provincia, ciudad
ISP (proveedor de internet)
Idioma principal del país
Coordenadas geográficas (latitud/longitud)
Zona horaria y hora actual del usuario remoto
Requiere una apiKey (variable vacía al inicio del script, debe configurarse manualmente).

4. Captura de Video Remoto
Implementa una función takeSnapshot() que:

Busca el elemento video del peer remoto mediante selectores CSS:

Vídeo de Primero busca#remote-video
Retrocesos: video sin silenciado, segundo video en el DOM, video con reproducción automática
Proceso el frame usando Canvas API:

Extrae las dimensiones del video original
Recorta a formato cuadrado (centrado)
Géneros imagen JPEG (calidad 85%)
Muestra la captura en el panel
Sincronización: Usa un intervalo que verifica cada 100ms si el video está listo (readyState >= 2) antes de capturar.

5. Flujo de Ejecución
Usuario conecta en OmeTV
        ↓
Establecer WebRTC P2P
        ↓
Script intercepta candidato ICE srflx → extrae IP
        ↓
Consulta API ipgeolocation.io
        ↓
Renderiza datos geográficos en panel
        ↓
Cuando video remoto carga → captura de pantalla de captura
        ↓
Muestra imagen + datos de ubicación/hora/ISP
Resumen técnico
Es una herramienta de reconocimiento pasivo que aprovecha que WebRTC expone la IP pública del peer durante el intento de manos STUN/TURN. Combina geolocalización por IP con captura de frames de video para crear un "perfil" visual y geográfico del interlocutor, todo presentado en una interfaz superpuesta arrastrable.

Nota: Requiere que el usuario configure su propiedad API key de ipgeolocation.io para funcionar (la variable apiKey está inicializada vacía).
