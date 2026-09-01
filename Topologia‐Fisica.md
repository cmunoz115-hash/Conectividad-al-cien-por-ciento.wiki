# Topología física

El **Edificio A** aloja el centro de datos principal (MDF): núcleo redundante, clúster de servidores internos y el borde de Internet. El **Edificio B** aloja un cuarto de telecomunicaciones (IDF) con un switch de distribución que se conecta al núcleo mediante **dos rutas de fibra óptica físicamente separadas** —una canalización subterránea y otra por fachada opuesta— para que un corte de fibra en una ruta nunca aísle al edificio secundario.

![Diagrama de topología física](diagrama-topologia-fisica.png)

*Diagrama 1. El Edificio A concentra el núcleo redundante, el servidor interno y el centro de videovigilancia; el Edificio B se conecta por dos rutas de fibra físicamente independientes, de modo que la caída de una ruta no interrumpe el enlace.*

## Distribución por edificio

| Elemento | Edificio A | Edificio B |
|---|---|---|
| Puntos de datos (cobre Cat6A) | 200 | 100 |
| Cuarto técnico | MDF — centro de datos principal | IDF — cuarto de telecomunicaciones |
| Núcleo / distribución | 2× switch core L3 apilado (redundante) | 1× switch de distribución L3 |
| Cámaras IP en perímetro propio | 18 | 12 |
| Puntos de acceso Wi-Fi 6 | 9 | 5 |

---
[[◀ Volver al inicio|Home]] · [[Siguiente: Topología lógica ▶|Topologia-Logica]]
