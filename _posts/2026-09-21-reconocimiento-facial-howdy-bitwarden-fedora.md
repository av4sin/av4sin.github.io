---
layout: post
title: "Como hice que mi portatil me reconociera: Howdy, Fedora y Bitwarden"
date: 2026-09-21
categories: [fedora, linux, seguridad, tecnico]
tags: [fedora, kde, howdy, dlib, pam, selinux, bitwarden, biometria]
---

## La idea

Hay pequeñas comodidades que, una vez que las pruebas, empiezan a parecer imprescindibles.

Desbloquear el portatil mirando a la pantalla es una de ellas.

No porque escribir una contraseña sea una tarea especialmente complicada. En realidad no lo es. Pero si el portatil tiene una camara infrarroja integrada, resulta un poco absurdo tenerla ahi quieta mientras seguimos haciendo todo como si no existiera.

Asi que me propuse aprovecharla en Fedora KDE.

La idea era instalar **Howdy**, configurarlo para usar la camara IR y conseguir que el sistema utilizase el reconocimiento facial a traves de PAM. Despues queria aprovechar esa misma autenticacion del sistema para desbloquear tambien Bitwarden.

La teoria parecia sencilla.

La practica incluia compilar dlib, instalar un modulo PAM, perseguir rutas de Python y recordar que una camara puede aparecer como cualquiera de varios dispositivos `/dev/video*`.

## El primer tropiezo: la ruta que no existia

El primer paso de la guia que estaba siguiendo proponia trabajar en `~/Applications`.

En mi equipo intente entrar en una carpeta llamada `.Apps`:

```bash
cd .Apps
```

Y Fedora respondio con la sinceridad habitual:

```text
cd: no existe el fichero o el directorio: .Apps
```

No era un problema de Howdy. Ni de Python. Ni de dlib.

Simplemente estaba intentando entrar en una carpeta que no existia.

Continue desde `Downloads` para clonar dlib y, mas tarde, cree una carpeta propia llamada `~/.unlock` para guardar Howdy. No es una decision especialmente importante, pero deja una leccion bastante util: antes de copiar una guia literalmente, conviene comprobar que las rutas de la guia existen en nuestro equipo.

## Preparar Fedora

Instale las dependencias de compilacion y las bibliotecas que necesitaban dlib y Howdy:

```bash
sudo dnf install -y \
    python3 python3-pip python3-setuptools python3-wheel \
    meson ninja-build cmake gcc gcc-c++ \
    pam-devel inih-devel libevdev-devel \
    python3-opencv opencv-devel \
    python3-devel libX11-devel openblas-devel lapack-devel
```

En mi caso ya tenia instalados Python, OpenCV, CMake, GCC y algunas de las herramientas. Fedora se encargo de instalar el resto, incluyendo Meson, las bibliotecas de BLAS y LAPACK y los paquetes de desarrollo necesarios.

La lista puede parecer exagerada para algo que, desde fuera, solo consiste en mirar a una camara. Pero Howdy necesita varias piezas: procesamiento de imagen, reconocimiento facial, acceso a dispositivos de video y un modulo que pueda hablar con PAM.

## Compilar dlib

Howdy utiliza dlib para detectar y reconocer caras. En lugar de instalar una version precompilada, compile dlib desde su repositorio:

```bash
cd ~/Downloads
git clone https://github.com/davisking/dlib.git
cd dlib
sudo rm -rf build dist *.egg-info
sudo pip3 install . --break-system-packages
```

El parametro `--break-system-packages` no es precisamente tranquilizador, pero en Fedora 44 Python protege el entorno del sistema y pip no permite modificarlo sin confirmarlo de forma explicita.

No es una opcion que utilizaria a la ligera en cualquier equipo. En este caso queria que dlib quedase disponible para el proceso que ejecuta PAM, no solo dentro de un entorno virtual de mi usuario.

La instalacion termino correctamente:

```text
Successfully built dlib
Successfully installed dlib-20.0.99
```

La comprobacion fue:

```bash
sudo python3 -c "import dlib; print(dlib.__version__); print(dlib.__file__)"
```

Y obtuve:

```text
20.0.99
/usr/local/lib64/python3.14/site-packages/dlib/__init__.py
```

Esto era importante. No bastaba con que `import dlib` funcionase en mi usuario. Howdy tendria que encontrarlo cuando lo llamase PAM.

## Compilar Howdy

Cree una carpeta para este experimento y clone el repositorio:

```bash
mkdir ~/.unlock
cd ~/.unlock
git clone https://github.com/boltgolt/howdy.git
cd howdy
```

El proyecto utiliza Meson y Ninja:

```bash
meson setup build
meson compile -C build
sudo meson install -C build
```

La compilacion fue bien. Solo aparecio una advertencia de C++ relacionada con el destructor de `optional_task`, pero no impidio generar el modulo PAM.

Howdy se instalo en `/usr/local`. El modulo quedo en:

```text
/usr/local/lib64/security/pam_howdy.so
```

Fedora, sin embargo, busca los modulos PAM en `/usr/lib64/security`. Para que ambas partes se encontrasen cree un enlace simbolico:

```bash
sudo mkdir -p /usr/lib64/security
sudo ln -sf /usr/local/lib64/security/pam_howdy.so \
    /usr/lib64/security/pam_howdy.so
```

## El problema de Python aislado

Aqui aparecio una de las partes menos evidentes.

Un proceso lanzado por PAM no hereda necesariamente el entorno de mi terminal. Por tanto, aunque dlib estuviese instalado, Howdy podia fallar con un mensaje parecido a:

```text
No module named 'dlib'
```

La solucion fue indicar explicitamente a Howdy donde estaba Python y donde estaban los paquetes. Edite:

```bash
sudo nano /usr/local/lib64/howdy/compare.py
```

Y añadi al principio del archivo:

```python
#!/usr/bin/env python3
import os
import sys

os.environ['PATH'] = '/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin'
os.environ['PYTHONPATH'] = '/usr/local/lib64/python3.14/site-packages'

sys.path.insert(0, '/usr/local/lib64/python3.14/site-packages')
sys.path.insert(0, '/usr/local/lib/python3.14/site-packages')
sys.path.insert(0, '/usr/lib64/python3.14/site-packages')
```

La version de Python forma parte de esas rutas. Si Fedora utiliza otra, hay que cambiar `python3.14` por la version correspondiente.

## Encontrar la camara infrarroja

Mi portatil tiene varias camaras expuestas como dispositivos de video:

```bash
ls /dev/video*
```

El resultado fue:

```text
/dev/video0  /dev/video1  /dev/video2  /dev/video3
```

No conviene asumir que la camara IR es siempre `video2`. En equipos con camara normal y camara infrarroja suele ser una de las ultimas, pero hay que probarlo.

Abri la configuracion de Howdy con:

```bash
sudo howdy config
```

Y configure el dispositivo correspondiente:

```ini
device_path = /dev/video2
```

El numero exacto depende del equipo. Si la imagen aparece negra o Howdy no consigue abrir la camara, ese es uno de los primeros valores que revisaria.

## Descargar los modelos y registrar la cara

La primera vez que ejecute:

```bash
sudo howdy add
```

Howdy aviso de que faltaban los modelos de dlib. El propio proyecto instala un script para descargarlos:

```bash
cd /usr/local/share/dlib-data
sudo ./install.sh
```

Se descargaron tres archivos: el modelo de reconocimiento facial, el detector de caras y el predictor de puntos faciales.

Despues repeti el registro:

```bash
sudo howdy add
```

Le puse la etiqueta `hello-world`, mire de frente a la camara y el proceso termino con:

```text
Scan complete
Added a new model to av4sin
```

Para probar la camara y el reconocimiento utilice:

```bash
sudo howdy test
```

Howdy abrio una ventana con la imagen de la camara. Con `Ctrl+C` se cierra la prueba desde el terminal.

Tambien se pueden guardar varios modelos, por ejemplo con gafas y sin gafas. La idea es que el reconocimiento no dependa de una unica fotografia perfecta.

## Howdy solo donde lo necesito

Al principio pense en añadir Howdy a la autenticacion global. Eso habria hecho posible utilizar la cara con `sudo`, en el inicio de sesion y en otros servicios, pero no era exactamente lo que queria.

Mi objetivo era mas concreto: usar la camara para desbloquear la pantalla de KDE y para abrir Bitwarden. El inicio normal de KDE y `sudo` seguirian utilizando contraseña.

Por eso quite las entradas `pam_howdy.so` de los perfiles globales. Primero comprobe donde aparecian:

```bash
grep -Rni "pam_howdy" /etc/pam.d/ /etc/authselect/ 2>/dev/null
```

Elimine las lineas siguientes de los archivos globales y del perfil personalizado de `authselect`:

```text
auth sufficient pam_howdy.so
```

Entre los archivos revisados estaban:

```text
/etc/pam.d/system-auth
/etc/pam.d/password-auth
/etc/authselect/system-auth
/etc/authselect/password-auth
/etc/authselect/custom/howdy/system-auth
/etc/authselect/custom/howdy/password-auth
```

Despues comprobe de nuevo que Howdy no siguiera en la autenticacion global. El perfil de `authselect` quedo sin caracteristicas adicionales:

```bash
authselect current
```

La idea era que el resultado indicase que el perfil seguia activo, pero sin caracteristicas especiales:

```text
ID del perfil: custom/howdy
Caracteristicas activas: Ninguna
```

### Añadirlo a la pantalla de bloqueo de KDE

KDE utiliza su propio archivo PAM para la pantalla de bloqueo. Comprobe primero su contenido:

```bash
cat /etc/pam.d/kde
```

Y añadi como primera linea de autenticacion:

```text
auth        sufficient    pam_howdy.so
```

La parte relevante de `/etc/pam.d/kde` quedo asi:

```text
auth        sufficient    pam_howdy.so
auth        substack      password-auth
auth        include       postlogin
```

Lo edite con:

```bash
sudo nano /etc/pam.d/kde
```

Al utilizar `sufficient`, una cara reconocida permite desbloquear la pantalla. Si Howdy no reconoce a nadie, PAM continua con `password-auth`, asi que la contraseña sigue siendo una alternativa.

No añadi Howdy a `/etc/pam.d/sudo`, `system-auth` ni `password-auth`. Tampoco lo active para el inicio de sesion inicial de SDDM. De esta forma, si la camara falla, el comportamiento importante del sistema no depende de ella.

## Bitwarden: reutilizar la autenticacion del sistema

La segunda parte del experimento fue Bitwarden.

La aplicacion estaba instalada como Flatpak, no como paquete RPM:

```bash
flatpak list | grep -i bitwarden
rpm -qa | grep -i bitwarden
which bitwarden
```

El resultado relevante fue:

```text
Bitwarden    com.bitwarden.desktop    2026.8.0    stable    system
```

Bitwarden utiliza Polkit para solicitar la autenticacion del sistema. Comprobe que la politica existia y que contenia la accion de desbloqueo:

```bash
ls -l /usr/share/polkit-1/actions/com.bitwarden.Bitwarden.policy
grep -nE 'bitwarden|polkit|system-authentication' \
    /usr/share/polkit-1/actions/com.bitwarden.Bitwarden.policy
```

La accion que buscaba era:

```text
action id="com.bitwarden.Bitwarden.unlock"
```

No habia un PAM especifico para Bitwarden:

```bash
ls -l /etc/pam.d/bitwarden /usr/lib/pam.d/bitwarden 2>/dev/null
```

La autenticacion pasaba por Polkit. El archivo proporcionado por el paquete era `/usr/lib/pam.d/polkit-1` y tenia esta estructura:

```text
#%PAM-1.0

auth       include      system-auth
account    include      system-auth
password   include      system-auth
session    include      system-auth
```

En lugar de modificar un archivo gestionado por el paquete, hice una copia local:

```bash
sudo cp /usr/lib/pam.d/polkit-1 /etc/pam.d/polkit-1
sudo nano /etc/pam.d/polkit-1
```

Y añadi Howdy antes de incluir `system-auth`:

```text
#%PAM-1.0

auth       sufficient   pam_howdy.so
auth       include      system-auth
account    include      system-auth
password   include      system-auth
session    include      system-auth
```

Asi la autenticacion de Polkit intenta primero la cara, pero conserva el flujo normal como alternativa. Esto permite que Bitwarden utilice la biometria sin convertir Howdy en un requisito global del sistema.

Bitwarden para Linux puede utilizar la autenticacion del sistema para desbloquear la aplicacion. En mi caso, primero instale la politica de Polkit que necesita el cliente de escritorio:

```bash
sudo wget -O /usr/share/polkit-1/actions/com.bitwarden.Bitwarden.policy \
    https://raw.githubusercontent.com/bitwarden/clients/main/apps/desktop/resources/com.bitwarden.desktop.policy
```

Despues ajuste el propietario:

```bash
sudo chown root:root \
    /usr/share/polkit-1/actions/com.bitwarden.Bitwarden.policy
```

Y el contexto de seguridad de SELinux:

```bash
sudo chcon system_u:object_r:usr_t:s0 \
    /usr/share/polkit-1/actions/com.bitwarden.Bitwarden.policy
```

Finalmente abri Bitwarden y fui a:

```text
File -> Settings -> Security
```

Alli active **Unlock with system authentication** y confirme el cambio cuando la aplicacion lo solicito.

La biometria no sustituye a la contraseña maestra. La primera vez que se inicia sesion, Bitwarden sigue necesitando la contraseña maestra o el PIN configurado. Una vez iniciada la sesion, la autenticacion del sistema permite desbloquear la caja fuerte de una forma mucho mas comoda.

## Comprobar el resultado

La comprobacion final fue buscar de nuevo todas las referencias a Howdy:

```bash
grep -Rni "pam_howdy" /etc/pam.d/ /etc/authselect/ 2>/dev/null
```

Las unicas ubicaciones que queria conservar eran estas:

```text
/etc/pam.d/kde:auth sufficient pam_howdy.so
/etc/pam.d/polkit-1:auth sufficient pam_howdy.so
```

El resultado practico quedo asi:

| Funcion | Howdy |
| --- | --- |
| Pantalla de bloqueo de KDE | Si |
| Bitwarden | Si |
| Firefox al pedir Bitwarden | Si |
| `sudo` | No |
| Inicio inicial de KDE/SDDM | No |
| `system-auth` | No |
| `password-auth` | No |

La configuracion que merece la pena guardar es pequeña:

```text
/etc/pam.d/kde
    auth sufficient pam_howdy.so

/etc/pam.d/polkit-1
    auth sufficient pam_howdy.so

/etc/pam.d/sudo
    sin pam_howdy

/etc/pam.d/system-auth
    sin pam_howdy

/etc/pam.d/password-auth
    sin pam_howdy
```

## Lo que he conseguido

El resultado final tiene varias capas:

- dlib compilado e instalado para Python 3.14;
- Howdy compilado con Meson y conectado con PAM;
- la camara IR seleccionada entre los dispositivos `/dev/video*`;
- un modelo facial registrado y probado;
- Bitwarden preparado para utilizar la autenticacion del sistema mediante Polkit.
- Howdy limitado deliberadamente a la pantalla de bloqueo de KDE y a Polkit.

No ha sido una instalacion de dos comandos. Ha sido mas bien una cadena de pequeñas piezas que tenian que coincidir: Fedora, Python, dlib, OpenCV, Meson, PAM, SELinux, la camara correcta y Bitwarden.

Pero ahora el portatil tiene una funcion que siempre me parecio propia de equipos mucho mas cerrados: lo miro y sabe que soy yo.

## Algunas precauciones

Howdy es comodo, pero no es tan seguro como una contraseña fuerte. Una fotografia o una persona parecida podria llegar a superar un sistema de reconocimiento facial dependiendo de la configuracion y del hardware.

Por eso lo utilizo como una funcion de comodidad, no como mi unico metodo de autenticacion.

Tambien conviene conservar una terminal de root abierta mientras se modifica PAM, hacer copias de los archivos de configuracion y revisar cualquier politica generada con `audit2allow` antes de instalarla. En este caso, dejar `sudo` fuera de Howdy tambien fue una decision de seguridad y de recuperacion: siempre puedo seguir entrando con mi contraseña si la camara deja de funcionar.

La tecnologia puede hacer que desbloquear el portatil sea mas agradable.

La prudencia sigue siendo responsabilidad nuestra. 

¡Nos vemos en el próximo log!