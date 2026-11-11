# 12. Retos y soluciones por capa TCP/IP

Estos son los problemas que aparecieron durante el montaje y la configuración, clasificados según la capa del modelo TCP/IP en la que ocurrieron.

| Problema | Causa | Solución |
| --- | --- | --- |
| El túnel GRE no llevaba IPv6 | Comportamiento de PT con `tunnel mode gre ip` | Usar `tunnel mode ipv6ip` (6in4) [2] |
| El tráfico se cortó al activar IPsec | La ACL crypto con `permit gre` no coincidía con el 6in4 | Usar `permit ip host 86.106.78.22 host 86.106.78.26` |
| Las redes de Madrid no aparecían en R1_BOG | El 3650 no anunciaba sus SVIs por OSPFv3 | Estática a EB22::/48 en R2_ESP con `redistribute static`, y ruta por defecto en el MLSW |
| Las ACLs podían cortar otros servicios | El deny implícito al final de toda ACL | Terminar cada ACL con `permit ipv6 any any` |
| El MLSW 3650 no responde SNMP | Limitación de PT | Se documentó; se gestionan los routers y los 2960 |


## Limitaciones que quedan

- **SNMP en MLSW_MAD:** no responde al MIB Browser aunque tiene las comunidades configuradas (captura 29).
- **Vista web del Dashboard:** no se implementó.
- **SNMP por IPv6:** la gestión se hace por IPv4 privado (servicio adicional) y no por IPv6.
