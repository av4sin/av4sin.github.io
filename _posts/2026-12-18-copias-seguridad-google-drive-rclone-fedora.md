---
layout: post
title: "Copias de seguridad en Google Drive con rclone desde Fedora: OAuth, unidades compartidas y systemd"
date: 2026-12-18
categories: [linux, documentacion, tecnico]
tags: [rclone, google-drive, fedora, backups, oauth, systemd]
featured: true
pin: false
---

## Tener una copia es más fácil que recuperarla

Hay una diferencia importante entre tener archivos en el portátil y tener una copia de seguridad.

La primera opción significa que los archivos están en el equipo.

La segunda significa que, si el disco muere, el portátil se cae al suelo o simplemente borras una carpeta por accidente, todavía puedes recuperar el contenido desde otro lugar.

Mi intención era bastante concreta: copiar una carpeta de Fedora Linux a una unidad compartida de Google Drive, sin mantener rclone ejecutándose permanentemente y sin que una copia convierta automáticamente el destino en un espejo exacto del origen.

Para eso monté la siguiente solución:

- Fedora Linux con el entorno KDE Plasma;
- rclone;
- una unidad compartida de Google Drive;
- una aplicación OAuth propia creada en Google Cloud;
- el remoto `GoogleDriveCopiaSeguridad`;
- la carpeta `Backups` como destino;
- y un temporizador de usuario de systemd para ejecutar la copia una vez por hora (pero tengo claro que lo cambiaré en breve).

No es una solución en tiempo real.

Pero sí es una copia incremental bastante práctica.

---

## Por qué usar un cliente OAuth propio

rclone puede utilizar un identificador de cliente compartido, pero en este caso preferí crear las credenciales OAuth directamente en Google Cloud.

Así la autorización no depende de credenciales compartidas por todas las instalaciones que usan el ejemplo oficial de rclone.

El proceso se divide en cuatro partes:

1. crear un proyecto;
2. habilitar Google Drive API;
3. configurar la pantalla de consentimiento;
4. crear las credenciales OAuth.

La referencia principal es:

```text
https://rclone.org/drive/#making-your-own-client-id
```

### Crear el proyecto

El primer paso fue abrir Google Cloud Console e iniciar sesión con la cuenta que tiene acceso a la unidad compartida.

Después se crea un proyecto, por ejemplo:

```text
rclone-backups
```

Es importante seleccionar el proyecto recién creado antes de continuar. Google Cloud puede tener varias organizaciones, cuentas o proyectos visibles a la vez.

### Habilitar Google Drive API

Dentro de la biblioteca de APIs hay que buscar Google Drive API y habilitarla para el proyecto:

```text
https://console.cloud.google.com/apis/library/drive.googleapis.com
```

Sin esta API activada, las credenciales OAuth pueden existir perfectamente pero rclone no podrá utilizar Google Drive correctamente.

### Configurar la pantalla de consentimiento

En Google Auth Platform hay que configurar la aplicación OAuth.

Para una instalación personal suelen usarse estos valores orientativos:

- nombre de la aplicación: `rclone`;
- correo de contacto;
- público: `External` en una cuenta personal;
- `Internal` en algunas cuentas de Google Workspace, cuando el administrador y las políticas lo permitan.

Si la aplicación está en modo de pruebas, hay que añadir la cuenta que se utilizará para autorizar rclone como usuario de prueba.

### Crear el cliente OAuth

La credencial se crea como aplicación de escritorio:

```text
Tipo de aplicación: Desktop app
Nombre orientativo: rclone-linux
```

Google Cloud genera dos datos:

- `Client ID`;
- `Client Secret`.

El Client ID no es una contraseña en sentido estricto, pero el Client Secret sí debe protegerse como cualquier credencial privada.

No conviene publicarlo, incorporarlo a repositorios, enviarlo en capturas o pegarlo en registros.

La gestión de clientes OAuth está disponible en:

```text
https://console.cloud.google.com/auth/clients
```

---

## Instalar y configurar rclone en Fedora

En Fedora la instalación fue sencilla:

```bash
sudo dnf install rclone
```

Después comprobé que el programa estaba disponible:

```bash
rclone version
```

Para crear el remoto se utiliza el asistente:

```bash
rclone config
```

La configuración esencial fue:

```text
New remote: n
Name: GoogleDriveCopiaSeguridad
Storage: drive
Client ID: el generado en Google Cloud
Client Secret: el generado en Google Cloud
Scope: acceso completo a Drive
Service Account File: vacío
Advanced config: n
Auto config: y
```

El navegador abre el proceso de autorización. Después hay que iniciar sesión con la cuenta que tenga acceso a la unidad compartida y aceptar los permisos solicitados.

Cuando rclone pregunta si quiere usar una unidad compartida, hay que responder que sí y seleccionar la unidad correspondiente de la lista.

La selección queda asociada al remoto y no hace falta repetirla en cada copia.

Al terminar se sale del asistente con:

```text
q
```

---

## Comprobar que el remoto apunta al sitio correcto

Antes de empezar la primera copia conviene comprobar dónde estamos exactamente.

Para listar las carpetas visibles en la raíz del remoto:

```bash
rclone lsd GoogleDriveCopiaSeguridad:
```

Si se ha seleccionado una unidad compartida, el resultado tiene que corresponder al contenido de esa unidad y no simplemente a la raíz de «Mi unidad».

Para consultar el número de objetos y el tamaño de la carpeta de destino:

```bash
rclone size 'GoogleDriveCopiaSeguridad:Backups'
```

También se puede inspeccionar la configuración con:

```bash
rclone config show
```

Hay que hacerlo con cuidado. Dependiendo del contenido de `rclone.conf`, la salida puede contener datos sensibles como el token OAuth o credenciales que no deben compartirse ni publicarse.

---

## La primera copia

Una vez configurado el remoto, la operación básica es:

```bash
rclone copy /RUTA/ABSOLUTA/DE/TU/COPIA \
  'GoogleDriveCopiaSeguridad:Backups' -P
```

En mi caso el origen es una ruta real del equipo. El marcador `/RUTA/ABSOLUTA/DE/TU/COPIA` no debe dejarse escrito literalmente ni en la terminal ni en el servicio de systemd.

El significado de los parámetros es:

- `copy`: copia el contenido al destino sin eliminar archivos remotos que ya no existan en el origen;
- `GoogleDriveCopiaSeguridad:Backups`: identifica la unidad compartida y la carpeta `Backups`;
- `-P`: es el alias de `--progress`; muestra cantidad transferida, velocidad y tiempo estimado.

La barra de progreso describe la ejecución actual. No representa el historial acumulado de todas las ejecuciones anteriores.

### copy o sync

Hay una diferencia enorme entre `copy` y `sync`:

```text
rclone copy
- no elimina archivos del destino;
- añade archivos nuevos;
- actualiza archivos modificados;
- conserva archivos remotos borrados localmente.

rclone sync
- hace que el destino refleje el origen;
- puede borrar archivos del destino;
- reproduce también las eliminaciones locales.
```

Para una copia de seguridad es preferible `copy` en este caso concreto. Si se borra algo por accidente en el portátil, no quiero que el borrado destruya automáticamente la única copia que permanece en Google Drive.

No elimina automáticamente, pero tampoco sustituye a una estrategia de versiones. Si un archivo existente cambia y se vuelve a copiar con el mismo nombre, el contenido anterior puede quedar reemplazado en el destino.

Para conservar historial hacen falta carpetas fechadas, snapshots o una política de versionado adicional.

---

## Si se interrumpe la copia

Si el portátil se queda sin batería, pierde la conexión o se interrumpe manualmente con `Ctrl+C`, rclone detiene la operación.

En condiciones normales:

- los archivos que terminaron de subirse siguen en Google Drive;
- el archivo que estaba transfiriéndose puede no haberse completado como objeto final;
- los archivos originales del equipo no se modifican;
- volver a ejecutar el mismo comando permite comprobar de nuevo el estado y continuar.

No hace falta una base de datos externa de progreso. El estado se determina comparando el origen con el destino.

El contador puede volver a cero porque rclone vuelve a recorrer todo y comprobar qué coincide. Ver cero transferido no significa necesariamente que todos los archivos se estén enviando otra vez.

Rclone compara metadatos como el tamaño y la fecha de modificación y, cuando corresponde y el backend lo permite, también utiliza hashes. El funcionamiento exacto depende de los metadatos disponibles en Google Drive.

### Probar antes de subir

Para simular una copia sin modificar Google Drive:

```bash
rclone copy /RUTA/ABSOLUTA/DE/TU/COPIA \
  'GoogleDriveCopiaSeguridad:Backups' --dry-run -v
```

`--dry-run` evita las operaciones y `-v` aumenta el detalle del registro.

También es posible volver a consultar el destino:

```bash
rclone size 'GoogleDriveCopiaSeguridad:Backups'
```

Esto muestra cuántos objetos hay y cuánto espacio ocupa el destino, aunque por sí solo no demuestra que cada archivo sea idéntico al original.

### Qué pasa al añadir o modificar archivos

Al repetir la misma operación:

- los archivos nuevos se copian;
- los modificados se vuelven a copiar si rclone detecta diferencias;
- los que coinciden se omiten;
- los eliminados del origen permanecen en Google Drive por usar `copy`.

Por eso el mismo comando puede convertirse en una copia incremental periódica.

---

## Automatizar con systemd

Mantener rclone ejecutándose todo el tiempo no es necesario. Puede ejecutarse como servicio de usuario únicamente cuando el temporizador lo solicita.

El servicio puede ser de una sola ejecución:

```ini
[Unit]
Description=Copia de seguridad en Google Drive

[Service]
Type=oneshot
ExecStart=/usr/bin/rclone copy /RUTA/ABSOLUTA/DE/TU/COPIA 'GoogleDriveCopiaSeguridad:Backups'
```

Como he comentado antes, la ruta tiene que ser absoluta y accesible por el usuario que ejecuta el servicio.

La unidad se guarda como:

```text
~/.config/systemd/user/google-drive-backup.service
```

Se puede crear el directorio:

```bash
mkdir -p ~/.config/systemd/user
```

El temporizador asociado puede ser:

```ini
[Unit]
Description=Temporizador de copia de seguridad de Google Drive

[Timer]
OnCalendar=hourly
Persistent=true

[Install]
WantedBy=timers.target
```

Este archivo se guarda como:

```text
~/.config/systemd/user/google-drive-backup.timer
```

`OnCalendar=hourly` intenta lanzar una ejecución cada hora.

`Persistent=true` permite que systemd recuerde una ejecución perdida mientras el temporizador estaba inactivo y la recupere cuando vuelva a estar activo.

Pero no hace magia: si el portátil está apagado no puede subir archivos.

En una unidad de usuario, el gestor vuelve a estar disponible al iniciar sesión. Para equipos donde se quiera mantener el servicio activo sin una sesión abierta puede habilitarse lingering, pero no es necesario para el funcionamiento habitual.

### Activar la automatización

Primero se recarga la configuración:

```bash
systemctl --user daemon-reload
```

Después se habilita y arranca el temporizador:

```bash
systemctl --user enable --now google-drive-backup.timer
```

Para comprobar el estado:

```bash
systemctl --user list-timers
systemctl --user status google-drive-backup.timer
```

Para lanzar una copia manualmente:

```bash
systemctl --user start google-drive-backup.service
systemctl --user status google-drive-backup.service
```

Los registros sirven para saber qué hizo exactamente el servicio:

```bash
journalctl --user -u google-drive-backup.service
journalctl --user -u google-drive-backup.service -n 100
```

---

## Operación y mantenimiento

Los comandos que más suelo necesitar son:

```bash
# Comprobar la instalación
rclone version

# Ver las carpetas del remoto
rclone lsd GoogleDriveCopiaSeguridad:

# Consultar el destino
rclone size 'GoogleDriveCopiaSeguridad:Backups'

# Ejecutar una copia manual
rclone copy /RUTA/ABSOLUTA/DE/TU/COPIA \
  'GoogleDriveCopiaSeguridad:Backups' -P

# Simular una ejecución
rclone copy /RUTA/ABSOLUTA/DE/TU/COPIA \
  'GoogleDriveCopiaSeguridad:Backups' --dry-run -v

# Ver los temporizadores
systemctl --user list-timers

# Iniciar el servicio manualmente
systemctl --user start google-drive-backup.service

# Consultar registros
journalctl --user -u google-drive-backup.service

# Desactivar el temporizador
systemctl --user disable --now google-drive-backup.timer
```

La frecuencia se cambia editando el temporizador:

```ini
# Cada hora
OnCalendar=hourly

# Todos los días a las 02:00
OnCalendar=*-*-*02:00:00

# Todos los días a las 20:30
OnCalendar=*-*-*20:30:00
```

Después se recarga e reinicia:

```bash
systemctl --user daemon-reload
systemctl --user restart google-drive-backup.timer
```

### Si falla la autenticación

Cuando rclone deja de acceder a Google Drive hay que comprobar primero la conectividad y la autorización del remoto:

```bash
rclone config
```

Después se selecciona el remoto existente y se edita. No hace falta borrar ni recrear las credenciales por sistema automático sin antes comprobar la unidad compartida y el estado de autorización.

La configuración OAuth permite acceder a la cuenta. Por eso hay que:

- no publicar `rclone.conf` completo;
- no compartir el Client Secret ni el token OAuth;
- no incluir el archivo de configuración en repositorios Git;
- proteger la cuenta local;
- revocar o regenerar las credenciales si existe sospecha de que se han filtrado.

---

## Limitaciones

Esto no es una copia en tiempo real. Con un temporizador horario, un archivo recién creado puede tardar hasta una hora en subirse si el equipo está encendido y el gestor de usuario está activo.

El portátil tiene que estar encendido y tener conexión. Systemd no puede subir archivos si está apagado o desconectado.

No hay eliminación automática en Drive al usar `copy`. Esto protege contra borrados accidentales, pero también significa que el destino puede conservar versiones antiguas o archivos que ya no existan en el origen.

No sustituye una política de versiones. Para conservar el contenido histórico hay que definir una estrategia adicional.

El contador de progreso se reinicia en cada ejecución y no representa el total histórico subido.

También hace falta una ruta correcta. El servicio debe contener una ruta absoluta y accesible por el usuario que ejecuta systemd.

---

## Lista final de comprobación

Antes de dar por terminada la configuración, conviene comprobar:

- [ ] rclone está instalado y responde a `rclone version`;
- [ ] Google Drive API está habilitada;
- [ ] existe una credencial OAuth de tipo `Desktop app`;
- [ ] el remoto `GoogleDriveCopiaSeguridad` está guardado;
- [ ] apunta a la unidad compartida correcta;
- [ ] `rclone lsd GoogleDriveCopiaSeguridad:` muestra el contenido esperado;
- [ ] la ruta local aparece sustituida por una ruta absoluta real;
- [ ] la primera copia se ha completado;
- [ ] el contenido remoto se ha comprobado;
- [ ] el servicio y el temporizador están habilitados;
- [ ] se ha revisado el registro de una ejecución automática.

La solución termina siendo bastante simple:

```text
Fedora Linux
      ↓
rclone copy
      ↓
Google Drive API
      ↓
Unidad compartida
      ↓
Carpeta Backups
```

Y systemd se encarga solamente de volver a ejecutar esa operación con una periodicidad definida.

No hace falta mantener el proceso abierto ni levantar un servidor.

Solo hace falta que el portátil esté encendido, que tenga conexión y que la ruta y las credenciales sigan siendo válidas.

---

### Estado del sistema

**Sistema operativo**

- Fedora Linux;
- KDE Plasma.

**Herramienta**

- rclone.

**Remoto**

- `GoogleDriveCopiaSeguridad`;
- Google Drive;
- unidad compartida;
- carpeta `Backups`.

**Autenticación**

- OAuth 2.0;
- aplicación de escritorio;
- credenciales propias en Google Cloud.

**Automatización**

- servicio de usuario de systemd;
- temporizador horario;
- recuperación persistente de ejecuciones perdidas.

**Documentación oficial**

- [rclone Google Drive](https://rclone.org/drive/);
- [Creación de un Client ID propio](https://rclone.org/drive/#making-your-own-client-id);
- [Comando rclone copy](https://rclone.org/commands/rclone_copy/);
- [systemd timer](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html).


Espero que esto te sirva para montarte tu propio sistema de copias de seguridad... no quiero decir nada, pero si creas una unidad compartida de drive con una cuenta de workspace tienes 1TB para tu disfrute... y si creas 2, 1TB por cada una que crees... Lo dejo caer.

¡Nos vemos en el próximo log!