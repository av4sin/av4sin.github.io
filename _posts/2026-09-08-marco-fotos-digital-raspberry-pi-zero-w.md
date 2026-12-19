---
layout: post
title: "Construyendo un marco de fotos digital con una Raspberry Pi Zero W (y complicándolo más de lo necesario)"
date: 2026-09-08
categories: [proyectos, linux]
tags: [raspberrypi, linux, hardware, maker, pictureframe, waveshare, python, proyectos]
featured: true
pin: true
---

## Una idea que parecía bastante sencilla

Hay proyectos que empiezan con una especificación técnica de varias páginas.

Y luego están los que empiezan con algo así:

> «Quiero una pantalla que vaya pasando fotos automáticamente.»

Este empezó siendo de los segundos.

La idea era bastante simple. Tenía una Raspberry Pi Zero W, una pantalla Waveshare de 5 pulgadas con entrada HDMI y la intención de convertir todo aquello en un pequeño marco de fotos digital.

La Raspberry sería la encargada de arrancar automáticamente. La pantalla mostraría las fotografías. Las imágenes estarían almacenadas en una carpeta de red para poder actualizarlas desde otro ordenador sin tener que desmontar el marco cada vez que quisiera añadir una foto.

En mi cabeza era algo parecido a:

```text
Raspberry Pi
     │
     ├── HDMI ───> Pantalla
     │
     └── Wi‑Fi ──> Carpeta con fotografías
```

En realidad acabó siendo:

```text
Raspberry Pi
     │
     ├── Raspberry Pi OS
     ├── Wayland
     ├── labwc
     ├── Cog
     ├── picture-frame
     ├── backend
     ├── OpenWeatherMap
     ├── KMS
     ├── DRM
     ├── HDMI
     ├── EDID que no existe
     └── yo preguntándome por qué una pantalla de 800×480
         necesita tanta historia
```

Y precisamente por eso merece la pena documentarlo.

Porque el proyecto no ha sido simplemente «instalar un programa y ya».

Ha sido una pequeña demostración de cómo una cosa aparentemente sencilla puede acabar recorriendo prácticamente todas las capas de un sistema Linux.

---

## Elegir la Raspberry

Para este proyecto no necesitaba una Raspberry potente.

No iba a ejecutar modelos de inteligencia artificial, compilar el kernel ni montar un servidor con cientos de conexiones.

Solo necesitaba:

- arrancar Linux;
- conectarse por Wi‑Fi;
- mostrar una interfaz gráfica;
- reproducir fotografías;
- y actualizarse de vez en cuando.

Así que la Raspberry Pi Zero W parecía perfecta.

Es pequeña, consume muy poco y tiene Wi‑Fi integrado.

También tiene una característica importante para este proyecto:

**tiene HDMI.**

La pantalla que quería utilizar es una Waveshare 5inch HDMI LCD V2, con una resolución nativa de:

```text
800 × 480
```

La combinación parecía casi hecha para esto.

---

## No quería programar otro marco de fotos

Mi primera decisión fue no reinventar la rueda.

Podría haber escrito un pequeño programa en Python que hiciese algo como:

```python
while True:
    mostrar_foto()
    sleep(30)
```

Pero eso habría significado empezar a resolver problemas que ya están resueltos.

¿Cómo mostrar las imágenes?

¿Cómo hacer que ocupe toda la pantalla?

¿Cómo arrancar automáticamente?

¿Cómo gestionar la interfaz?

¿Cómo actualizar la configuración?

¿Cómo mostrar información adicional?

¿Cómo hacer que todo sobreviva a un reinicio?

Así que busqué un proyecto existente.

La elección terminó siendo `picture-frame`, de MateEke.

La instalación fue sorprendentemente sencilla:

```bash
curl -fsSL https://github.com/MateEke/picture-frame/releases/latest/download/install.sh | sudo bash
```

Y aquí apareció la primera sorpresa.

Yo esperaba encontrarme con un programa relativamente sencillo ejecutándose en una Raspberry Pi.

Pero `picture-frame` no es simplemente un proceso que abre una ventana.

La instalación monta todo un pequeño entorno gráfico.

---

## Lo que realmente había instalado

Después de instalarlo, la Raspberry tenía varios servicios relacionados con el marco.

Entre ellos:

```text
kiosk-backend.service
kiosk-browser.service
labwc.service
```

El backend.

El navegador.

Y el compositor gráfico.

Al mirar los procesos aparecía algo parecido a:

```text
/usr/bin/labwc -C /home/pi/picture-frame/labwc
```

y:

```text
/home/pi/picture-frame/picture-frame
```

y finalmente:

```text
/usr/bin/cog ... http://localhost:80/kiosk
```

Es decir, el sistema no funciona como un simple «programa de fotografías».

La arquitectura es más parecida a esto:

```text
             picture-frame
                   │
             ┌─────┴─────┐
             │           │
          Backend       Kiosk
             │           │
             │          Cog
             │           │
             └─────┬─────┘
                   │
                Wayland
                   │
                 labwc
                   │
                DRM/KMS
                   │
                  HDMI
                   │
                Pantalla
```

Y de repente el marco de fotos empezaba a parecerse bastante más a un ordenador pequeño que a un electrodoméstico.

---

## El primer problema: la pantalla no quería ser 800×480

Aquí empezó la parte divertida.

La pantalla es de 800×480.

Eso no es una opinión.

Es literalmente la resolución para la que está diseñada.

Sin embargo, Linux no parecía saberlo.

Al consultar los modos disponibles aparecía:

```text
1024x768
800x600
800x600
848x480
640x480
```

Pero no:

```text
800x480
```

La Raspberry estaba detectando la pantalla, pero no estaba recibiendo correctamente la información de sus modos.

Y ahí apareció una palabra que iba a acompañarnos bastante:

**EDID.**

---

## ¿Qué demonios es EDID?

Cuando conectas un monitor a un ordenador, normalmente el monitor le cuenta al ordenador qué es capaz de hacer.

Por ejemplo:

> «Soy un monitor de 1920×1080 y puedo funcionar a 60 Hz.»

Esa información se transmite mediante EDID.

El problema es que en esta pantalla el EDID no estaba apareciendo correctamente.

Al inspeccionar el conector HDMI mediante DRM/KMS, el conector aparecía como conectado:

```text
HDMI-A-1
```

pero la propiedad EDID estaba vacía.

Es decir:

```text
Pantalla conectada:       Sí
EDID disponible:          No
800×480 anunciado:        No
```

Y eso explica perfectamente el comportamiento.

Linux sabía que había algo conectado.

Pero no sabía exactamente qué modos soportaba.

---

## DRM, KMS y por qué una pantalla pequeña acaba siendo un problema grande

En sistemas Raspberry Pi modernos, la gestión gráfica pasa por DRM/KMS.

DRM significa **Direct Rendering Manager**.

KMS significa **Kernel Mode Setting**.

No voy a entrar aquí en toda la historia de los gráficos en Linux, porque bastante tenemos ya, pero la idea importante es que la configuración del modo de vídeo ya no es simplemente «poner una resolución en un archivo y esperar que funcione».

El kernel conoce los dispositivos gráficos.

KMS conoce los conectores.

DRM conoce los modos disponibles.

Y encima tenemos Wayland y el compositor.

Así que la ruta completa es aproximadamente:

```text
Aplicación
    ↓
Cog
    ↓
Wayland
    ↓
labwc
    ↓
KMS
    ↓
DRM
    ↓
HDMI
    ↓
Waveshare
```

Por eso una resolución incorrecta puede terminar afectando a algo mucho más profundo que el tamaño de una ventana.

---

## Intentando obligar a 800×480

La primera idea fue sencilla:

si Linux no detecta 800×480 automáticamente, vamos a decírselo nosotros.

El parámetro que acabamos utilizando fue:

```text
video=HDMI-A-1:800x480@60
```

en:

```text
/boot/firmware/cmdline.txt
```

La idea parecía completamente razonable.

El problema fue que KMS seguía sin tener realmente ese modo disponible.

Y aquí aprendí una diferencia importante:

**decirle al kernel que quieres un modo no significa necesariamente que ese modo exista.**

Especialmente cuando el dispositivo no está proporcionando un EDID correcto.

---

## Y entonces apareció el HTTP 500

Después de reiniciar apareció otra cosa inesperada:

```text
500 Internal Server Error
```

en la pantalla.

En ese momento todavía no estaba claro si el problema era la pantalla, la resolución o `picture-frame`.

Y, como suele ocurrir con los problemas de sistemas:

cuando tienes tres cosas que pueden fallar, decides cambiar una cuarta.

No.

Esta vez intenté mantener la calma.

---

## La Raspberry decidió dejar de arrancar

Porque aparentemente todavía no había suficiente emoción.

En uno de los reinicios, la Raspberry empezó a comportarse de manera extraña.

La pantalla mostraba ocasionalmente mensajes relacionados con:

```text
load/save rfkill status
```

`rfkill` es el mecanismo de Linux utilizado para gestionar el bloqueo de dispositivos inalámbricos, como Wi‑Fi y Bluetooth.

Por tanto, ver:

```text
load/save rfkill status
```

no significa automáticamente:

> «Aquí está el problema.»

Puede ser simplemente el último mensaje visible antes de que ocurra otra cosa.

Pero la Raspberry parecía entrar en un ciclo de reinicio.

Arrancaba.

Mostraba mensajes.

Se reiniciaba.

Volvía a arrancar.

Y otra vez.

Un pequeño marco de fotos empezaba a comportarse como un servidor de producción en viernes a las seis de la tarde.

---

## La pantalla tampoco ayudaba

Lo peor era que en ese momento ni siquiera tenía una forma fiable de saber si la Raspberry estaba realmente arrancando.

La pantalla no siempre mostraba correctamente el arranque.

Y tampoco podía entrar por SSH.

Así que tenía dos posibilidades:

```text
A) Raspberry rota
B) Raspberry funcionando pero pantalla rota
```

Y sin acceso remoto era bastante difícil diferenciarlas.

---

## Volver a lo básico

Aquí tocó hacer algo que muchas veces olvidamos cuando estamos trabajando con sistemas:

**deshacer el último cambio.**

Saqué la microSD.

Abrí:

```text
/boot/firmware/cmdline.txt
```

y eliminé la configuración que habíamos añadido para forzar:

```text
video=HDMI-A-1:800x480@60
```

La configuración volvió a utilizar:

```text
video=HDMI-A-1:e
```

La idea era sencilla:

primero conseguir que la Raspberry volviera a arrancar de forma estable.

Después ya solucionaríamos la resolución.

Porque intentar solucionar cinco problemas a la vez normalmente solo consigue convertir cinco problemas en quince.

---

## Y entonces volvió SSH

Después del reinicio ocurrió algo bastante tranquilizador.

La Raspberry volvió a estar disponible en la red.

Intenté conectarme mediante:

```bash
ssh pi@rpi-marco-digital.local
```

Y esta vez apareció otro mensaje:

```text
WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!
```

Por supuesto.

Después de todo el drama, SSH también decidió participar.

Pero esta vez el problema era mucho más sencillo.

---

## La clave SSH había cambiado

SSH guarda las claves de los equipos conocidos en:

```text
~/.ssh/known_hosts
```

Mi ordenador tenía registrada una clave antigua para:

```text
rpi-marco-digital.local
```

Pero la Raspberry estaba presentando una clave diferente.

SSH, correctamente, decidió desconfiar.

El mensaje decía:

```text
Host key for rpi-marco-digital.local has changed
```

y señalaba una entrada antigua en:

```text
/home/av4sin/.ssh/known_hosts
```

La solución fue eliminar solamente esa entrada:

```bash
ssh-keygen -R rpi-marco-digital.local
```

y volver a conectar:

```bash
ssh pi@rpi-marco-digital.local
```

Después de aceptar la nueva clave, recuperé el acceso.

Y eso fue importante.

Porque a partir de ese momento podía volver a investigar el problema **desde dentro de la Raspberry**, en lugar de sacar y meter la microSD cada cinco minutos.

---

## Volviendo a la resolución

Una vez recuperado el acceso, volvimos al problema original.

La pantalla seguía siendo:

```text
800 × 480
```

pero Linux no la estaba detectando como tal.

La primera comprobación fue consultar los modos que conoce DRM:

```bash
cat /sys/class/drm/card0-HDMI-A-1/modes
```

Y aquí estaba de nuevo el problema:

```text
1024x768
800x600
800x600
848x480
640x480
```

800×480 seguía sin estar.

La solución no podía consistir simplemente en escoger un modo de los disponibles.

Necesitábamos conseguir que el sistema conociera realmente el modo correcto.

---

## Mientras tanto, otra cosa: el tiempo

Porque aparentemente un marco de fotos no puede limitarse a mostrar fotos.

También tiene que decirme qué temperatura hace (todo porque yo quería, claro).

`picture-frame` permite integrar información meteorológica mediante OpenWeatherMap.

Así que apareció otro requisito:

```text
OpenWeatherMap API key
```

Para obtenerla hay que crear una cuenta y utilizar el plan gratuito.

El plan disponible ofrece:

```text
Current weather
3 hour forecast: 5 days
60 calls/minuto
```

El pronóstico horario y diario no están disponibles dentro de ese plan, pero para el marco no necesito hacer una predicción meteorológica digna de la AEMET.

Con el tiempo actual y el pronóstico de tres horas es suficiente.

---

## Y aquí aparece otro pequeño problema

Una API tiene una característica bastante obvia:

**cada vez que haces una petición, estás haciendo una petición.**

Y no tiene demasiado sentido que el marco pregunte:

> «¿Qué temperatura hace?»

cada treinta segundos.

El tiempo no cambia tan rápido.

Además, aunque el límite del plan gratuito sea de 60 llamadas por minuto, eso no significa que haya que utilizarlo.

Lo razonable es configurar el marco para actualizar la información meteorológica cada cierto tiempo.

Algo como:

```text
30 minutos
```

o:

```text
60 minutos
```

es muchísimo más lógico.

Una fotografía puede cambiar cada cierto número de segundos.

La temperatura no.

---

## La arquitectura empieza a tener sentido

Después de todas estas pruebas, el proyecto empieza a quedar bastante más claro.

La Raspberry tendrá:

```text
                    ┌──────────────────┐
                    │   Carpeta fotos  │
                    │   en la red      │
                    └────────┬─────────┘
                             │
                           Wi‑Fi
                             │
                    ┌────────▼─────────┐
                    │ Raspberry Pi Zero │
                    │        W          │
                    │                  │
                    │ Raspberry Pi OS  │
                    │ picture-frame    │
                    │ Cog              │
                    │ labwc            │
                    └────────┬─────────┘
                             │
                            HDMI
                             │
                    ┌────────▼─────────┐
                    │ Waveshare 5"     │
                    │ 800 × 480        │
                    └──────────────────┘
```

Y además:

```text
Raspberry
    │
    └── OpenWeatherMap
             │
             └── Temperatura
                 + previsión
```

La idea original sigue siendo exactamente la misma.

Solo que ahora sabemos bastante más sobre todo lo que ocurre entre «quiero ver una foto» y «aparece una foto».

---

## Lo interesante de estos proyectos

Probablemente lo más interesante de todo esto no es el resultado final.

Es todo lo que hay por debajo.

Una pantalla de 5 pulgadas parece una cosa extremadamente sencilla.

Tiene:

- un HDMI;
- alimentación;
- una resolución fija;
- y debería funcionar.

Pero cuando la conectas a Linux aparecen conceptos como:

- EDID;
- DRM;
- KMS;
- Wayland;
- compositores;
- modos de vídeo;
- conectores DRM;
- servicios systemd;
- claves SSH;
- rfkill;
- APIs;
- límites de llamadas;
- y configuraciones de arranque.

Todo eso estaba escondido detrás de una frase tan simple como:

> «Quiero hacer un marco de fotos.»

Y precisamente por eso me gusta hacer este tipo de proyectos.

No porque siempre funcionen.

De hecho, casi nunca funcionan a la primera.

---

## Lo que he aprendido esta vez

La primera lección ha sido bastante básica:

**no hay que asumir que una pantalla conectada significa que el sistema conoce correctamente sus capacidades.**

El EDID es importante.

La segunda:

**KMS no funciona exactamente como las antiguas configuraciones de vídeo de Raspberry Pi.**

No siempre basta con escribir una resolución en un archivo y esperar que aparezca.

La tercera:

**cuando algo deja de funcionar después de un cambio, deshaz primero el cambio.**

Parece una obviedad.

Pero cuando llevas dos horas investigando, es sorprendentemente fácil empezar a tocar otras diez cosas.

La cuarta:

**SSH también forma parte del diagnóstico.**

Una Raspberry sin pantalla puede seguir siendo perfectamente accesible.

Y cuando la pantalla falla, poder entrar por SSH es prácticamente tener una puerta trasera perfectamente legítima al problema.

La quinta:

**los mensajes que aparecen justo antes del fallo no tienen por qué ser la causa del fallo.**

`load/save rfkill status` fue un buen ejemplo.

Podría haber pasado horas intentando arreglar Wi‑Fi cuando el verdadero problema estaba en otro sitio.

---

## Y todavía no está terminado

El marco funciona a medias.

La Raspberry está arrancando.

`picture-frame` está instalado.

El sistema gráfico está configurado.

La pantalla está detectada.

OpenWeatherMap ya forma parte de la ecuación.

Pero todavía queda conseguir que todo esto termine de comportarse como quiero.

Especialmente:

- dejar los **800×480 reales** de la pantalla;
- conseguir que el arranque sea completamente fiable;
- configurar correctamente el intervalo de actualización meteorológica;
- configurar la ubicación;
- preparar la carpeta de fotografías;
- comprobar cómo se comporta cuando se añaden o sustituyen imágenes;
- y, sobre todo, conseguir que al encender la Raspberry no haya que hacer absolutamente nada.

La idea final es que el comportamiento sea tan sencillo como esto:

```text
Enchufar
   ↓
Raspberry arranca
   ↓
Conecta al Wi‑Fi
   ↓
Carga picture-frame
   ↓
Pantalla encendida
   ↓
Fotos
   ↓
Tiempo
   ↓
Todo funciona
```

Sin teclado.

Sin ratón.

Sin monitor externo.

Sin SSH.

Sin tocar nada.

Solo una pantalla mostrando fotografías.

---

## La ironía de todo esto

Probablemente podría haber comprado un marco de fotos digital y haber terminado en diez minutos.

Pero entonces no habría aprendido nada.

Y tampoco habría tenido que descubrir qué demonios hace `labwc`, por qué falta un EDID, qué diferencia hay entre DRM y KMS o por qué SSH de repente decide que mi propia Raspberry es sospechosa.

Además, un marco comprado no tendría una Raspberry Pi Zero W dentro.

Y eso le quita bastante gracia.

Al final, hacer proyectos de este tipo no consiste únicamente en construir algo.

Consiste en descubrir cómo funciona.

Y en documentar todos los momentos en los que **no funciona**.

Porque probablemente dentro de seis meses volveré a encontrarme con una pantalla que no muestra la resolución correcta.

Y entonces, en lugar de volver a empezar desde cero, espero poder buscar:

> `av4sin 800x480 HDMI EDID Raspberry Pi`

Y encontrarme con este mismo post.

Para eso escribo todo esto.

No porque haya encontrado la solución perfecta.

Sino porque quiero dejar constancia del camino hasta encontrarla.

Y, como siempre, si de paso alguien más se encuentra a las tres de la mañana con una Raspberry Pi que se reinicia, un `rfkill` que aparece en pantalla y una Waveshare de 800×480 que insiste en ser 1024×768...

Bueno.

Al menos ya sabrá que no es el único.

---

### Estado del proyecto

**Hardware**

- Raspberry Pi Zero W
- Waveshare 5inch HDMI LCD V2
- microSD
- conexión Wi‑Fi

**Software**

- Raspberry Pi OS Lite
- `picture-frame`
- Wayland
- labwc
- Cog
- DRM/KMS

**Resolución objetivo**

```text
800 × 480 @ 60 Hz
```

**Meteorología**

- OpenWeatherMap
- Free Plan
- Current weather
- 3-hour forecast
- 60 llamadas/minuto

**Estado actual**

En desarrollo.

La Raspberry ya arranca y vuelve a ser accesible por SSH. La parte de resolución de la pantalla y la configuración definitiva del marco todavía necesitan algunos ajustes.

Porque, evidentemente, **hacer que una Raspberry muestre fotos era demasiado fácil.**

Dicho todo esto, ¡nos vemos en el próximo log!
