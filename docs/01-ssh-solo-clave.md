# 01 · SSH solo con clave

**Hito:** 0 · Servidor preparado
**Fecha:** 2026-12-21

## Situación de partida

Ubuntu Server recién revisado. `sshd -T` mostraba:

```
permitrootlogin prohibit-password
passwordauthentication yes
```

Es decir, se podía entrar con contraseña, que es vulnerable a ataques de fuerza bruta.
Root no podía entrar con contraseña, pero sí con clave.

## Objetivo

- Entrar solo con clave pública (`PasswordAuthentication no`).
- Root no entra nunca por SSH (`PermitRootLogin no`); se usa un usuario normal con `sudo`.

## Solución

Un fichero propio en `/etc/ssh/sshd_config.d/`, sin tocar `/etc/ssh/sshd_config`:

```
# /etc/ssh/sshd_config.d/10-endurecimiento.conf  (root:root)
PasswordAuthentication no
PermitRootLogin no
```

### Por qué un fichero *drop-in* y no editar `sshd_config`

- `sshd_config` pertenece al paquete `openssh-server`. Si lo modifico, las actualizaciones del
  paquete chocan con mis cambios (`apt` pregunta qué versión quedarse, o se pierde uno de los dos).
  Los ficheros de `sshd_config.d/` son míos y el paquete no los toca.
- Se ve de un vistazo qué he cambiado: dos líneas, no un fichero de cien.
- Deshacerlo es borrar el fichero y recargar.
- El fichero solo lleva las opciones que cambio, no una copia del original: lo demás sigue con
  el valor del principal o el valor por defecto.
- Es el mismo patrón que `sysctl.d/`, `sudoers.d/`, `apt.conf.d/` o los *drop-ins* de systemd.

## La trampa: en sshd gana el primer valor

- `sshd_config` carga la carpeta con `Include /etc/ssh/sshd_config.d/*.conf`, así que el
  fichero **tiene que acabar en `.conf`**; si no, se ignora sin avisar.
- Los ficheros se leen **por orden alfabético** y, al contrario que en muchos programas, en sshd
  **gana el primer valor que se lee**, no el último.
- Ubuntu trae `50-cloud-init.conf` con `PasswordAuthentication yes`. Para que mande el mío,
  tiene que leerse antes: por eso empieza por `10-`.
- El orden es alfabético, no numérico: `100-algo.conf` se leería **antes** que `50-…`
  (`1` < `5`). Funcionaría, pero engaña a quien lo lea. Por eso se usan siempre dos cifras.

## Permisos

Toda la configuración de `sshd` es de `root`: solo root debe poder cambiar quién entra al
servidor, y `sshd`, que corre como root, solo se fía de ficheros que nadie más puede modificar.
El fichero se crea con `sudo`, propietario `root:root` y permisos `600` o `644` (nunca escribible
por otros usuarios).

## Pasos y comprobaciones

1. Comprobar **antes** que se entra con clave, o el cambio deja fuera:

   ```bash
   ssh -o PasswordAuthentication=no <usuario>@<servidor> 'echo entro con clave'
   ```

2. Crear el fichero y validar la sintaxis y el resultado final:

   ```bash
   sudo sshd -t && sudo sshd -T | grep -Ei '^(passwordauthentication|permitrootlogin)'
   ```

   - `sshd -t` solo valida la sintaxis (no muestra nada si está bien).
   - `sshd -T` vuelca la configuración **efectiva**: combina todos los ficheros y los valores por
     defecto. Es lo que hay en los ficheros, no lo que usa el servicio en marcha.

3. Recargar el servicio (en Ubuntu se llama `ssh`) con una sesión SSH de reserva abierta:

   ```bash
   sudo systemctl reload ssh
   ```

   `reload` relee la configuración sin cortar las sesiones abiertas.

4. Comprobar desde fuera:

   ```bash
   ssh -o PasswordAuthentication=no <usuario>@<servidor> 'echo entro con clave'
   # entro con clave

   ssh -o PubkeyAuthentication=no <usuario>@<servidor>
   # Permission denied (publickey).   ← sin llegar a pedir contraseña
   ```

## Cómo deshacerlo

```bash
sudo rm /etc/ssh/sshd_config.d/10-endurecimiento.conf
sudo sshd -t && sudo systemctl reload ssh
```

## Lo aprendido

- Configurar con *drop-ins*, nunca editando el fichero del paquete.
- Comprobar la configuración efectiva (`sshd -T`), no fiarse de leer los ficheros.
- Validar antes de aplicar (`sshd -t`), igual que `nginx -t` o `kubectl apply --dry-run`.
- No cerrar nunca la última sesión hasta comprobar que se puede volver a entrar.
