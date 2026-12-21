# 02 · Cortafuegos con ufw

**Hito:** 0 · Servidor preparado
**Fecha:** 2026-12-21

## Por qué un cortafuegos en casa

Detrás del router de casa, desde internet no se llega al servidor salvo que se abra un puerto.
Aun así:

- **Los programas abren puertos sin pedir permiso.** Cockpit y Docker escuchaban en `0.0.0.0`.
  Con «denegar por defecto», lo que se instale mañana queda cerrado hasta que yo lo abra
  (principio de mínima exposición).
- **La red de casa no es de fiar del todo:** móviles, tele, enchufes inteligentes, invitados…
- **El router puede abrir puertos solo** si tiene UPnP activado.
- **En la nube no hay router.** Un VPS tiene IP pública y recibe escaneos en minutos. Ahí el
  cortafuegos es imprescindible: el homelab sirve para practicarlo sin consecuencias.

Es **defensa en profundidad**: router, cortafuegos, SSH solo con clave y servicios en
`127.0.0.1`. Si falla una capa, quedan las demás.

## Qué es ufw

```
 ufw  ──►  iptables / nftables  ──►  netfilter (núcleo)
 reglas     reglas de bajo nivel       el que de verdad filtra
 sencillas
```

- **netfilter**, dentro del núcleo, decide qué paquetes pasan.
- **iptables/nftables** escriben reglas en netfilter (en Ubuntu reciente, `iptables` es
  `iptables-nft`, una capa sobre nftables).
- **ufw** traduce reglas sencillas (`ufw allow …`) a reglas de iptables y las persiste.

ufw no es el único que escribe en netfilter: **Docker, Tailscale y K3s escriben sus propias
reglas**, y eso explica casi todo lo que se descubrió después.

## Punto de partida

`ss -ltnup` (puertos en escucha; `ss` sustituye a `netstat`):

| Puerto | Servicio | Accesible desde |
|---|---|---|
| 22/tcp | SSH | Cualquier red |
| 80, 443, 8000/tcp | Caddy (Docker) | Cualquier red |
| 9090/tcp | Cockpit | Cualquier red |
| 41641/udp | Tailscale | Cualquier red |
| 5432, 8025, 8001… | Postgres, Mailpit… (Docker) | Solo `127.0.0.1` |

ufw estaba inactivo y la cadena `INPUT` tenía política `ACCEPT`: nada filtraba.

## Reglas

Política por defecto: **denegar entrante, permitir saliente, denegar enrutado.**

```bash
sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp comment 'SSH desde casa'
sudo ufw allow in on tailscale0 to any port 22 proto tcp comment 'Permitir SSH red interna Tailscale'
sudo ufw allow from 192.168.1.0/24 to any port 9090 proto tcp comment 'Cockpit desde casa'
sudo ufw allow in on tailscale0 to any port 9090 proto tcp comment 'Cockpit por Tailscale'
sudo ufw show added     # revisar antes de activar (con ufw inactivo, «status» no las muestra)
sudo ufw enable
```

Decisiones:

- **`proto tcp`:** cada puerto existe en TCP y en UDP. Sin `proto`, ufw abre los dos; SSH y
  Cockpit solo usan TCP.
- **Tailscale por interfaz (`in on tailscale0`) y no por rango de IP (`from 100.64.0.0/10`):**
  ese rango es CGNAT, compartido con operadores, y una regla por IP no mira por dónde llega el
  paquete (una IP `100.x` falsificada por la red de casa coincidiría).
- **Comentarios en cada regla:** `ufw status` dice para qué es cada una.
- **IPv4 e IPv6:** las reglas desde `192.168.1.0/24` solo existen en IPv4; las de `tailscale0`
  se crean también en IPv6 (`(v6)`), porque Tailscale da una dirección IPv6 a cada equipo.
- No hace falta abrir el 41641/udp de Tailscale ni el DHCP: son conexiones que inicia el
  servidor, y ufw deja pasar las respuestas.
- Orden de seguridad: añadir la regla que cubre la sesión SSH actual **antes** del `enable`, y
  probar desde otra terminal sin cerrar la primera.

Cómo se trabaja con `ufw`:

```bash
sudo ufw status verbose     # reglas y políticas
sudo ufw status numbered    # con número, para borrar: sudo ufw delete <n>
sudo journalctl -k | grep UFW    # paquetes bloqueados (Logging: on)
```

Error típico: mezclar la sintaxis corta (`ufw allow 22/tcp`) con la completa
(`ufw allow from … to any port 22`) da `Wrong number of arguments`.

## Antes y después en netfilter

**Antes:**

```
Chain INPUT (policy ACCEPT)
1    ts-input

Chain FORWARD (policy DROP)
1    DOCKER-USER
2    DOCKER-FORWARD
3    ts-forward
```

**Después:**

```
Chain INPUT (policy DROP)
1    ts-input
2    ufw-before-logging-input
3    ufw-before-input          → salta a ufw-user-input (mis reglas)
4    ufw-after-input
5    ufw-after-logging-input
6    ufw-reject-input
7    ufw-track-input

Chain FORWARD (policy DROP)
1    DOCKER-USER
2    DOCKER-FORWARD
3    ts-forward
4-9  ufw-…
```

El orden de las cadenas lo explica todo: **Tailscale va antes que ufw en `INPUT`, y Docker va
antes que ufw en `FORWARD`.**

## Descubrimiento 1: Tailscale acepta todo lo que llega por el túnel

```
$ sudo iptables -L ts-input -n -v
ACCEPT  all  lo          100.x.x.x (propia)   → el servidor hablando consigo mismo
ACCEPT  all  tailscale0  0.0.0.0/0             → TODO lo que entra por Tailscale
ACCEPT  udp  *           0.0.0.0/0  dpt:41641  → el puerto de Tailscale, abierto por él mismo
RETURN  all  !tailscale0 100.115.92.0/23       → excepción (rango que usa ChromeOS)
DROP    all  !tailscale0 100.64.0.0/10         → antisuplantación de IPs de Tailscale
```

- Las reglas de `tailscale0` en ufw **nunca se usan**: la regla 2 de `ts-input` ya ha aceptado
  el paquete. Se dejan como documentación y por si cambia la configuración de Tailscale.
- Por Tailscale es accesible **cualquier puerto** que escuche en `0.0.0.0`, no solo el 22 y el 9090.
- **El acceso por Tailscale se controla con las ACL de Tailscale**, no con ufw.
- La regla 5 resuelve el problema de filtrar por rango de IP.

## Descubrimiento 2: Docker se salta ufw

Prueba con `nc -zv -w 5 <servidor> <puerto>` desde otra máquina de la red (`nc` solo comprueba
el puerto, sin TLS ni HTTP de por medio):

| Puerto | Regla en ufw | Resultado | Lectura |
|---|---|---|---|
| 5000 | No | *timeout* | Nada escucha y ufw lo descarta (`DROP`): el cortafuegos funciona |
| 80 | **No** | `succeeded` | Publicado por Docker: **se salta ufw** |
| 8000 | **No** | `succeeded` | Publicado por Docker: **se salta ufw** |
| 443 | **No** | `refused` | Llega al contenedor (si no, sería *timeout*), pero Caddy no sirve el 443 |

Cómo leer `nc`:

- `succeeded`: hay servicio y el cortafuegos lo deja pasar.
- `Connection refused`: el paquete **llega**, pero no hay nada escuchando.
- *timeout*: nadie responde; casi siempre un cortafuegos que descarta en silencio.

**Por qué:** ufw filtra lo que va al propio servidor en `INPUT`. Al publicar un puerto, Docker
redirige el tráfico al contenedor (DNAT), así que el paquete recorre `FORWARD`, donde
`DOCKER-FORWARD` lo acepta antes de que lleguen las cadenas de ufw.

**Cómo se arreglaría** (pendiente; en casa solo es accesible desde la red local y el Compose
desaparece con K3s, pero **en la nube será obligatorio**):

- Publicar en una IP concreta si solo debe verse desde el propio servidor
  (`127.0.0.1:8000:8000` en vez de `8000:8000`).
- O reglas propias en la cadena `DOCKER-USER`, la que Docker reserva para el usuario y nunca toca.

## Pruebas finales

| Prueba | Resultado |
|---|---|
| SSH por la red de casa | ✅ |
| SSH por Tailscale | ✅ |
| Cockpit (9090) desde casa | ✅ `200 OK` |
| SSH por IPv6 link-local (`fe80::…%interfaz`) | *timeout*, coherente con reglas solo IPv4. **No concluyente:** no se probó antes de activar ufw y el cliente era una máquina virtual que podría estar en NAT |

## Lo aprendido

- **`ufw status` no cuenta toda la historia: la verdad está en las cadenas de netfilter.**
  Docker, Tailscale (y K3s) escriben sus propias reglas antes que ufw.
- `ss -ltnup` para saber qué escucha y desde dónde (`127.0.0.1` frente a `0.0.0.0`).
- `nc -zv` distingue «no hay servicio» (*refused*) de «cortafuegos» (*timeout*).
- Filtrar por interfaz es más preciso que por rango de IP cuando hay una interfaz dedicada.
- Un resultado que coincide con lo esperado no siempre prueba lo que se cree: hay que comparar
  con un caso de control (el puerto 5000) y con el estado de antes.
