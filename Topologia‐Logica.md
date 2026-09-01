# Topología lógica

El tráfico se segmenta en VLANs por función para aislar dominios de difusión y aplicar políticas de seguridad diferenciadas. El enrutamiento entre VLANs ocurre en el núcleo (Capa 3), con una **puerta de enlace virtual redundante (VRRP)** compartida entre los dos switches core, de forma que la caída de uno de ellos es transparente para los equipos finales.

![Diagrama de topología lógica](diagrama-topologia-logica.png)

*Diagrama 2. Seis VLANs funcionales enrutadas por un gateway virtual redundante; el servidor interno controla toda la salida a Internet, incluyendo NAT, DNS y proxy.*

| VLAN | Nombre | Red | Propósito |
|---|---|---|---|
| 10 | Datos | 10.10.0.0/23 | 300 estaciones de trabajo (ambos edificios) |
| 20 | Voz IP | 10.10.2.0/24 | Telefonía IP, con QoS priorizado |
| 30 | CCTV | 10.10.3.0/24 | 30 cámaras IP y NVR/VMS, tráfico aislado |
| 40 | Wi-Fi corporativo | 10.10.4.0/24 | Acceso inalámbrico de empleados con roaming |
| 50 | Wi-Fi invitados | 10.10.5.0/24 | Acceso a Internet únicamente, sin visibilidad interna |
| 60 | Servidores | 10.10.6.0/24 | Clúster de servidor interno y gestión de red |
| 99 | Administración | 10.10.99.0/28 | Gestión out-of-band de switches y APs |

---
[[◀ Topología física|Topologia-Fisica]] · [[Siguiente: Cableado estructurado ▶|Cableado-Estructurado]]
