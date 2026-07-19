 WebRTC Leak Audit

Herramienta ligera para comprobar si tu **propia** IP real se filtra a través de WebRTC mientras usas una VPN, proxy o Tor.

## ¿Qué problema resuelve?

Los navegadores exponen APIs de WebRTC (`RTCPeerConnection`) que negocian conexiones peer-to-peer usando ICE candidates. Estos candidates pueden revelar tu IP local y, en algunos casos, tu IP pública real (`srflx`) **incluso si tu tráfico HTTP normal pasa por una VPN**. Esta herramienta te permite auditar tu propio navegador para detectar esa fuga antes de que alguien más lo haga.

## Cómo funciona

1. Se abre una `RTCPeerConnection` local (sin necesidad de un peer remoto real).
2. Se generan ICE candidates mediante uno o varios servidores STUN públicos.
3. El script intercepta `addIceCandidate` / `onicecandidate` y extrae las IPs presentes en los candidates (`host`, `srflx`, `relay`).
4. Se muestran en un panel flotante junto con el tipo de candidate, para que puedas comparar:
   - La IP que tu VPN dice que tienes (revisa `whatismyip.com` o similar).
   - La(s) IP(s) que WebRTC expone realmente.
5. Si aparece una IP distinta a la de tu VPN, tienes una fuga confirmada.

## Uso

1. Activa tu VPN/proxy.
2. Carga el script en la consola del navegador (o como extensión/bookmarklet) en cualquier pestaña.
3. Espera unos segundos a que se generen los ICE candidates.
4. Revisa el panel: compara la IP mostrada contra la IP pública esperada de tu VPN.

```bash
# Ejemplo de carga rápida vía consola del navegador
# 1. Abre DevTools (F12) > pestaña Console
# 2. Pega el contenido de webrtc-leak-audit.js y presiona Enter
```

## Mitigación si detectas una fuga

- Deshabilita WebRTC en el navegador (`about:config` → `media.peerconnection.enabled = false` en Firefox).
- Usa una extensión de bloqueo de WebRTC de tu propio navegador/VPN.
- Configura tu VPN para forzar el tráfico UDP de WebRTC a través del túnel (algunas VPNs lo ofrecen como opción).

## Alcance y limitaciones

- Esta herramienta solo audita **la sesión y el navegador donde se ejecuta** — no está pensada ni debe modificarse para inspeccionar o geolocalizar a otros usuarios remotos sin su consentimiento.
- No almacena ni envía datos a servidores externos salvo los propios servidores STUN necesarios para generar los candidates.
- Es un script de diagnóstico, no un servicio en producción — revisa y adapta el código antes de usarlo en un flujo automatizado.

