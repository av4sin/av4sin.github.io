---
layout: post
title: "Docker.raw, un monte de gigas lógicos y una carpeta que no se podía borrar"
date: 2026-12-19
categories: [linux, proyectos, tecnico]
tags: [docker, rclone, google-drive, fedora, fuse, jmtpfs, mtp]
featured: false
pin: false
---

## Cuando un archivo de 17 GB intenta ocupar 950 GB

Después de intentar hacer la copia de seguridad con el post anterior, hay archivos que te hacen sospechar que algo no encaja.

En mi caso era este:

```text
/home/av4sin/.docker/desktop/vms/0/data/Docker.raw
```

El explorador de archivos decía que ocupaba 17 GB.

Cuando rclone empezó a procesarlo, sin embargo, parecía que iba a subir casi 950 GB.

La diferencia es especialmente llamativa porque el portátil tenía aproximadamente 200 GB ocupados en total.

No tenía mucho sentido que un único archivo pequeño, según el explorador, estuviera intentando multiplicarse por 45.

---

## Docker.raw no es un fichero normal

`Docker.raw` es el disco virtual que Docker Desktop utiliza para almacenar internamente sus datos:

- imágenes;
- contenedores;
- configuración interna;
- volúmenes;
- bases de datos persistentes;
- cachés;
- y otros datos usados por Docker.

No es un archivo de datos convencional que vaya empaquetado con una aplicación.

Es un disco completo representado dentro de un único fichero.

Por eso puede tener dos tamaños muy distintos:

- el tamaño lógico o aparente;
- el espacio físico realmente ocupado en el disco.

Para distinguirlos se pueden consultar los dos tamaños:

```bash
FILE="$HOME/.docker/desktop/vms/0/data/Docker.raw"

# Tamaño aparente
du -h --apparent-size "$FILE"

# Espacio realmente ocupado
du -h "$FILE"

# Información detallada
stat "$FILE"
```

Si el resultado muestra (a mí es lo que me pasaba) algo parecido a:

```text
950G Docker.raw
17G Docker.raw
```

estamos ante un disco virtual con bloques no asignados o huecos. Puede comportarse como un fichero disperso incluso cuando solamente una parte de su tamaño lógico contiene datos reales.

Al leerlo, rclone puede interpretar su tamaño aparente completo y calcular una transferencia desproporcionada.

El problema no se arregla cambiando el contenido de `Docker.raw` ni intentando comprimirlo a mano. Lo primero que hay que decidir es si esos datos internos de Docker deben conservarse.

---

## Qué había dentro de Docker

Antes de borrar nada revisé el estado de Docker.

```bash
docker ps -a
docker images
docker volume ls
docker system df -v
```

El resultado mostró muchos contenedores, imágenes y volúmenes, pero en mi caso ninguno de esos datos necesitaba conservarse.

Las imágenes podían volver a construirse o descargarse.

Los proyectos tenían su código y sus archivos fuera de Docker.

Los contenedores eran pruebas o servicios que ya no necesitaba mantener.

Por eso sí tenía sentido eliminar el entorno interno de Docker Desktop y limpiar su almacenamiento.

Pero primero pensé en que excluir `Docker.raw` de la copia para que rclone era mejor idea que cortar de raiz.

---

## Excluir Docker.raw sin borrar Docker

Si la intención es conservar Docker pero omitir el disco virtual de la copia general, se puede usar `--exclude`.

Al copiar `/home`, la ruta relativa que rclone debe recibir no incluye `/home`.

Por ejemplo:

```bash
rclone copy /home 'GoogleDriveCopiaSeguridad:' -P -L \
  --exclude '/av4sin/.docker/desktop/vms/0/data/Docker.raw'
```

La explicación es importante:

- `rclone copy /home ...` establece `/home` como directorio de origen;
- el patrón de exclusión se interpreta relativo a ese origen;
- dentro de `/home`, el archivo real empieza en `av4sin/...`;
- por eso la ruta `/av4sin/.docker/desktop/vms/0/data/Docker.raw` funciona desde este origen.

En este caso no había que usar:

```text
/home/av4sin/.docker/desktop/vms/0/data/Docker.raw
```

como patrón absoluto cuando el origen era `/home`.

Para comprobar que el patrón funciona antes de subir nada:

```bash
rclone ls /home \
  --exclude '/av4sin/.docker/desktop/vms/0/data/Docker.raw' \
  | grep 'Docker.raw'
```

No debería aparecer ninguna entrada.

La opción `-L` activa el seguimiento de enlaces locales. Hay que usarla solo si de verdad se necesitan subir los archivos a los que apuntan esos enlaces; no cambia la lógica de `--exclude`.

Si una subida ya está ejecutándose, hay que detenerla y volver a lanzarla con el patrón añadido. Rclone conserva los archivos que hayan terminado de subirse correctamente y volverá a comprobar el origen al reiniciar.

---

## Y otra cosa: una carpeta que no se podía borrar

Después apareció otro problema distinto.

Había creado hace meses `/home/av4sin/galaxy` para un proyecto y el directorio no quería eliminarse ni con:

```bash
sudo rm -rf /home/av4sin/galaxy
```

La respuesta era siempre algo parecido a:

```text
rm: no se puede borrar '/home/av4sin/galaxy': Es un directorio
```

Al principio parecía un problema de permisos.

El resultado de `ls` incluso devolvía errores de entrada/salida.

Pero lo que pasaba era que yo no me acordaba de que ese directorio no era una carpeta normal.

Era un montaje MTP.

---

## Cómo detectarlo

Primero se puede comprobar si es un punto de montaje:

```bash
findmnt /home/av4sin/galaxy
```

En este caso mostró:

```text
TARGET              SOURCE FSTYPE      OPTIONS
/home/av4sin/galaxy jmtpfs fuse.jmtpfs rw,nosuid,nodev,relatime,user_id=1000,group_id=1000
```

La pieza importante es `jmtpfs`.

Es un sistema de archivos FUSE utilizado para presentar el almacenamiento de un dispositivo Android mediante MTP como si fuera una carpeta local.

Por eso `rm -rf` no podía borrar el contenido: primero intentaba trabajar sobre un punto de montaje administrado por el usuario y FUSE.

Comprobar atributos, procesos o permisos tampoco tenía mucho sentido mientras el montaje seguía activo:

```bash
lsattr -d /home/av4sin/galaxy
sudo fuser -vm /home/av4sin/galaxy
ls -ld /home/av4sin/galaxy
```

Con el dispositivo o el servicio MTP todavía conectado, esas comprobaciones pueden devolver errores de entrada/salida o permisos denegados.

No hace falta cambiar permisos ni atributos ni intentar usar más `sudo`.

La solución por tonta que parezca es desmontar el montaje.

---

## Desmontar el MTP

Para desmontar el sistema de archivos FUSE:

```bash
fusermount3 -u /home/av4sin/galaxy
```

Si aparece ocupado, se puede intentar:

```bash
fusermount3 -uz /home/av4sin/galaxy
```

La opción `-z` solicita un desmontaje diferido: desaparece la vista local del sistema de archivos aunque todavía haya procesos utilizándolo durante un instante.

Después ya se puede eliminar el directorio vacío:

```bash
rmdir /home/av4sin/galaxy
```

Para comprobar el resultado:

```bash
findmnt /home/av4sin/galaxy
ls -ld /home/av4sin/galaxy
```

Después de desmontarlo y eliminar el punto local, ambos deberían indicar que ya no existen.

Desmontar `jmtpfs` no borra archivos del dispositivo Android. Solo termina el acceso local al almacenamiento MTP.

---

## Dos problemas, una misma moraleja

Estos dos casos parecen completamente diferentes.

Uno tiene que ver con un disco virtual de Docker.

El otro con una carpeta que resultó ser un montaje FUSE.

Pero tienen una misma lección:

**un nombre de archivo o una carpeta no dicen toda la historia.**

`Docker.raw` podía parecer un archivo de 17 GB aunque su tamaño lógico era mucho mayor.

`galaxy` podía parecer un directorio normal aunque era un montaje remoto presentado por `jmtpfs`.

Antes de borrar, excluir o modificar hay que saber qué representa realmente el objeto.

En el caso de Docker:

- confirmar qué datos existen;
- decidir si deben conservarse;
- excluir `Docker.raw` si solo se necesita omitirlo

En el caso de MTP:

- comprobar `findmnt`;
- desmontar con `fusermount3`;
- borrar el directorio local con `rmdir`;
- recordar que desmontar no elimina el teléfono.

Al final, evitar una subida accidental de cientos de gigas y poder eliminar un directorio bloqueado no dependió de más permisos ni de ejecutar `rm` con más fuerza.

Dependió de entender qué había debajo.

¡Nos vemos en el próximo log!