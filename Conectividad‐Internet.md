# Conectividad a Internet vía servidor interno

Todo el tráfico hacia y desde Internet pasa por el **servidor interno en clúster de alta disponibilidad**, que centraliza:

- **Firewall/UTM** — control de acceso perimetral e inspección de tráfico.
- **NAT/enrutamiento de borde** — traduce direcciones privadas hacia el ISP.
- **DHCP** — asignación dinámica de direcciones por VLAN.
- **DNS** — resolución interna y externa.
- **Proxy** — control de navegación y caché para optimizar ancho de banda.

El clúster opera en modo activo-pasivo: si el nodo primario falla, el secundario asume el servicio sin intervención manual, y el enlace de respaldo a Internet se activa automáticamente si el ISP principal se cae.

---
[[◀ Videovigilancia|Videovigilancia]] · [[Siguiente: Red inalámbrica ▶|Red-Inalambrica]]
