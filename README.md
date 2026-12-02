# 🚆 Red del Centro de Control y Monitoreo — Via-Libre S.A.

Proyecto de **Redes de Computadores**: diseño, configuración y verificación en **Cisco Packet Tracer** de la red de un Centro de Control para una empresa ficticia de transporte ferroviario, conectado con dos líneas (Línea 2 y Línea 3).

## Arquitectura
Red jerárquica de **tres capas**: núcleo (3 routers Cisco 1841: Centro, Línea 2 y Línea 3), distribución (6 switches Cisco 2960) y acceso (PCs y 4 servidores). Es modular: sumar una línea nueva solo requiere un router, un enlace /30 y sus rutas.

- **Área Administrativa** (líneas 2 y 3): IPv4 con DHCP.
- **Área de Control** (Centro y líneas): IPv6 con direcciones fijas.

## Qué se implementó

| Tema | Detalle |
|---|---|
| Direccionamiento | IPv4 e IPv6 en paralelo (tablas abajo) |
| Enrutamiento | Rutas estáticas IPv4 e IPv6; las líneas salen por el Centro |
| DHCP | Servidor centralizado en el router Centro, con `ip helper-address` en las líneas (redes no contiguas) |
| Seguridad | Contraseña de privilegio cifrada, cifrado de contraseñas, usuarios locales, aviso legal y acceso remoto solo por SSH |
| Administración remota | SSH versión 2 en los 3 routers |
| Servidores | DNS (registros A), Web (HTTP/HTTPS), correo (SMTP/POP3) y FTP con permisos diferenciados |

## Plan de direccionamiento

**IPv4**

| Red | Uso |
|---|---|
| `192.168.10.0/24` | LAN Administrativa Línea 2 (DHCP) |
| `192.168.20.0/24` | LAN Administrativa Línea 3 (DHCP) |
| `192.168.30.0/24` | LAN de Servidores (IP fija `.10`–`.13`) |
| `10.0.0.0/30` | Enlace Centro ↔ Línea 2 |
| `10.0.0.4/30` | Enlace Centro ↔ Línea 3 |

**IPv6** (prefijo de documentación `2001:DB8::/32`)

| Red | Uso |
|---|---|
| `2001:DB8:1:1::/64` | LAN de Control, Centro |
| `2001:DB8:1:2::/64` | LAN de Control, Línea 2 |
| `2001:DB8:1:3::/64` | LAN de Control, Línea 3 |
| `2001:DB8:FF:1::/64` | Enlace Centro ↔ Línea 2 |
| `2001:DB8:FF:2::/64` | Enlace Centro ↔ Línea 3 |

## Estructura
```
└── packet-tracer/via-libre.pkt   # simulación (abrir con Cisco Packet Tracer)
```

## Cómo abrirlo
1. Instala [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer) (gratuito con cuenta de Networking Academy).
2. Abre `packet-tracer/via-libre.pkt` y revisa la configuración de cada router en la pestaña *CLI*.

> ⚠️ Es una simulación con datos de práctica; no usar estas configuraciones en producción sin cambiar contraseñas y endurecer la red.

## Tecnologías
Cisco Packet Tracer · IPv4/IPv6 · DHCP · SSH · DNS · HTTP/HTTPS · SMTP/POP3 · FTP
