# Alta disponibilidad — sin puntos muertos

**Redundancia de enlaces**
- Dos rutas de fibra física y lógicamente separadas entre edificios.
- Agregación de enlaces (LACP) entre núcleo y distribución.
- RSTP como respaldo ante bucles, sin bloquear rutas primarias.

**Redundancia de equipos**
- Núcleo en stack de dos switches con doble fuente de poder.
- Gateway virtual VRRP compartido entre ambos switches core.
- Servidor interno en clúster activo-pasivo con failover automático.

**Redundancia eléctrica**
- UPS dedicado en cada cuarto técnico (autonomía ≥ 30 min).
- Doble circuito eléctrico hacia racks críticos.
- Puesta a tierra y protección contra sobretensión en enlaces exteriores.

**Cobertura sin zonas muertas**
- Diseño de Wi-Fi con solape de señal ≥ 15 % entre puntos de acceso.
- Mismo SSID y dominio de movilidad para roaming transparente.
- Sitio de estudio previo (site survey) para ubicar cada AP.

**Salida a Internet**
- ISP principal con enlace de respaldo (segundo proveedor o 4G/5G).
- Conmutación automática (failover) gestionada por el servidor interno.

**Monitoreo**
- Sistema de gestión de red (NMS) con SNMP y alertas proactivas.
- Revisión periódica de enlaces, temperatura de racks y UPS.

---
[[◀ Cableado estructurado|Cableado-Estructurado]] · [[Siguiente: Videovigilancia ▶|Videovigilancia]]
