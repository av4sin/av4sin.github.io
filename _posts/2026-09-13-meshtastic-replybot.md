---
layout: post
title: "Meshtastic y los bots: haciendo que me conteste ... ¡NADIE!"
date: 2026-09-13
categories: [meshtastic, bots, redes, tecnico]
tags: [meshtastic, bots, mqtt, lora]
---
# De un ReplyBot sencillo a una pequeña navaja suiza para Meshtastic

Hay proyectos que empiezan con una idea muy concreta y acaban convirtiéndose en una sucesión de pequeñas pruebas, errores, cables cruzados, compilaciones que fallan por motivos aparentemente absurdos y, de vez en cuando, alguna pequeña victoria que hace que todo vuelva a tener sentido.

Este proyecto ha sido exactamente eso.

La idea original era bastante sencilla: coger un **Seeed XIAO ESP32-S3**, integrarlo con Meshtastic y crear un pequeño módulo propio que actuase como bot. Algo capaz de recibir mensajes, reconocer determinados comandos y responder automáticamente.

La parte de responder mensajes acabó funcionando bastante rápido.

La parte de los LED, no.

Y la parte de añadir funciones nuevas nos ha llevado directamente a meternos dentro de la estructura interna de Meshtastic, consultar cómo guarda las posiciones de los nodos y acabar escribiendo un pequeño cálculo de distancia geográfica.

Así que esta entrada es básicamente la historia completa del proceso.

No solo qué hemos conseguido, sino también todos los momentos de:

> “Esto debería funcionar.”

seguidos inmediatamente por:

> “Pues no.”

---

## El punto de partida

El proyecto se está desarrollando sobre el firmware de Meshtastic y el objetivo es compilar específicamente para:

```text
seeed-xiao-s3
```

utilizando PlatformIO.

El entorno que estamos utilizando funciona con:

```bash
/usr/bin/pio
```

y PlatformIO nos estaba dando:

```text
Core 6.1.19
```

La compilación básica del firmware se hace con:

```bash
pio run -e seeed-xiao-s3
```

y para subirlo al XIAO:

```bash
pio run -e seeed-xiao-s3 -t upload
```

El XIAO aparece conectado como:

```text
/dev/ttyACM0
```

Así que la cadena básica es:

```text
editar código
    ↓
pio run -e seeed-xiao-s3
    ↓
pio run -e seeed-xiao-s3 -t upload
    ↓
probar en el XIAO
```

Y así, como unas cuantas veces.

---

# Primer objetivo: conseguir que ReplyBot exista

Meshtastic tiene su propia arquitectura de módulos y, como muchos módulos opcionales, el `ReplyBotModule` estaba inicialmente excluido.

Para activarlo en esta variante añadimos en:

```text
variants/esp32s3/seeed_xiao_s3/variant.h
```

lo siguiente:

```cpp
#undef MESHTASTIC_EXCLUDE_REPLYBOT
```

Esto es importante porque el código está protegido con:

```cpp
#if !MESHTASTIC_EXCLUDE_REPLYBOT
```

Por tanto, si la macro indica que el módulo está excluido, el compilador ni siquiera incluye el código.

Después encontramos algo todavía más importante en:

```text
src/modules/Modules.cpp
```

donde teníamos:

```cpp
statusLEDModule = new StatusLEDModule();

#if !MESHTASTIC_EXCLUDE_REPLYBOT
    new ReplyBotModule();
#endif
```

Esto nos permitió comprobar que el módulo realmente estaba siendo instanciado.

No era una cuestión de:

> “He creado el archivo pero Meshtastic ni lo conoce.”

Meshtastic sí estaba creando el objeto.

---

# El problema de tener dos ReplyBot

Durante el desarrollo apareció además una cosa bastante típica cuando vas haciendo pruebas y guardando copias:

había otro fichero de ReplyBot que podía provocar confusión.

Para eliminar esa duplicidad lo movimos fuera del código fuente:

```bash
mv src/modules/ReplyBotModule-BACK.cpp ~/ReplyBotModule-BACK.cpp
```

De esta forma dejamos una única implementación activa de:

```text
src/modules/ReplyBotModule.cpp
```

Mucho mejor.

En un proyecto así, tener dos archivos con implementaciones parecidas es una receta perfecta para acabar preguntándose por qué el código que acabas de cambiar parece no tener ningún efecto.

---

# La primera victoria: el bot responde

La parte buena llegó relativamente rápido.

El módulo terminó funcionando como bot de texto.

La idea inicial era que escuchase:

```text
/ping
/hello
/test
```

y respondiese por DM.

Además, no queríamos limitarlo únicamente a mensajes directos. Queríamos que también pudiera reaccionar a mensajes de broadcast del canal principal y, durante el desarrollo, al canal:

```text
Madrid
```

La lógica terminó contemplando:

* mensajes directos al nodo;
* broadcast en el canal principal;
* broadcast en el canal `Madrid`.

Una de las partes importantes del código es:

```cpp
const uint32_t ourNode = nodeDB->getNodeNum();
const bool isDM = (mp.to == ourNode);

const bool isPrimaryChannel =
    (mp.channel == channels.getPrimaryIndex()) &&
    isBroadcast(mp.to);
```

y también:

```cpp
const char *channelName = channels.getName(mp.channel);

const bool isMadridChannel =
    isBroadcast(mp.to) &&
    channelName != nullptr &&
    strcmp(channelName, "Madrid") == 0;
```

De este modo el bot no responde absolutamente a todo lo que aparezca por la red.

Eso es importante.

Un bot que conteste a cada mensaje que pasa por un canal Meshtastic se convierte en cinco minutos en una fábrica de tráfico innecesario.

---

# También pusimos rate limiting

Otra cosa que incorporamos bastante pronto fue un sistema de limitación de respuestas.

La idea es sencilla:

Si un nodo manda:

```text
/ping
```

y el bot responde, no queremos que pueda mandar otros veinte comandos inmediatamente y obligarnos a generar veinte respuestas.

Creamos una pequeña tabla circular:

```cpp
struct ReplyBotCooldownEntry {
    uint32_t from = 0;
    uint32_t lastMs = 0;
};
```

con:

```cpp
static constexpr uint8_t REPLYBOT_COOLDOWN_SLOTS = 8;
```

Y dos tiempos diferentes:

```cpp
static constexpr uint32_t REPLYBOT_DM_COOLDOWN_MS = 15 * 1000;
static constexpr uint32_t REPLYBOT_LF_COOLDOWN_MS = 60 * 1000;
```

Esto significa:

```text
DM         → 15 segundos
broadcast  → 60 segundos
```

La función:

```cpp
static bool replybotRateLimited(uint32_t from, uint32_t cooldownMs)
```

busca al remitente y comprueba cuánto tiempo ha pasado desde su última respuesta.

No es una solución especialmente sofisticada.

Pero para un bot pequeño dentro de Meshtastic es una solución sencilla y suficiente.

---

# Los comandos dejaron de ser un simple true/false

Inicialmente teníamos:

```cpp
bool ReplyBotModule::isCommand(const char *msg) const
```

La función simplemente decía:

```text
sí, es un comando
```

o:

```text
no, no lo es
```

El problema es que cuando empezamos a querer distintas respuestas para:

```text
/ping
/hello
/test
```

necesitábamos saber **qué comando era**.

Por eso cambiamos el sistema para utilizar:

```cpp
const char *ReplyBotModule::getCommand(const char *msg) const
```

que devuelve:

```text
"ping"
"hello"
"test"
```

o:

```cpp
nullptr
```

si no reconoce el comando.

Por ejemplo:

```cpp
if (strncmp(msg, "/ping", 5) == 0 && isEndOrSpace(msg[5]))
    return "ping";
```

Y posteriormente:

```cpp
const char *command = getCommand(buf);

if (!command) {
    return ProcessMessage::CONTINUE;
}
```

Esto parece una modificación pequeña, pero cambia bastante la flexibilidad del bot.

A partir de aquí podemos hacer:

```cpp
if (strcmp(command, "ping") == 0)
```

o:

```cpp
else if (strcmp(command, "hello") == 0)
```

sin tener que hacer otra función diferente para cada comando.

---

# `/ping`, `/hello` y `/test` empiezan a ser diferentes

La primera respuesta que teníamos era básicamente:

```text
🎙️ Mic Check : 2 Hops away | RSSI -71 | SNR 8.5
```

Funcionaba.

Pero era un poco sosa.

Así que empezamos a diferenciar los comandos.

Para `/ping`:

```text
🏓 PONG | 2 hops | RSSI -71 | SNR 8.5 dB
```

Para `/hello`:

```text
👋 Hola desde ReplyBot | RSSI -71 | SNR 8.5 dB
```

Y para `/test`:

```text
🧪 TEST OK | 2 hops | RSSI -71 | SNR 8.5 dB
```

No parece una revolución.

Pero permite que cada comando tenga un propósito diferente.

Y además podemos seguir ampliando el bot sin convertir toda la función `handleReceived()` en un caos.

---

# Entonces llegaron los LED

Y aquí empezó el verdadero sufrimiento.

La idea era utilizar tres LED externos:

```text
rojo
amarillo
verde
```

conectados físicamente al XIAO.

Los conectamos a:

```text
D1
D2
D3
```

que en el XIAO ESP32-S3 corresponden a:

```text
D1 → GPIO2
D2 → GPIO3
D3 → GPIO4
```

La configuración del resto de GPIO de la variante ya utilizaba otros pines para cosas como:

```text
LoRa
I2C
GPS
botón
LED de placa
```

Por ejemplo, en `variant.h` estaban definidos:

```cpp
#define BUTTON_PIN 21
```

```cpp
#define I2C_SDA 5
#define I2C_SCL 6
```

y los pines de LoRa alrededor de:

```text
GPIO7
GPIO8
GPIO9
GPIO38
GPIO39
GPIO40
GPIO41
GPIO42
```

Por tanto, GPIO2, GPIO3 y GPIO4 no aparecían ocupados por otras definiciones directas en nuestra búsqueda.

Para comprobarlo hicimos:

```bash
grep -RInE 'GPIO2|GPIO3|GPIO4|LED_RED|LED_GREEN|LED_YELLOW|LED_POWER|LED_STATE_ON' \
  variants/esp32s3/seeed_xiao_s3 src 2>/dev/null | head -80
```

Y posteriormente una búsqueda más concreta:

```bash
grep -RInE '(^|[^0-9])(2|3|4)([^0-9]|$)|GPIO2|GPIO3|GPIO4' \
  variants/esp32s3/seeed_xiao_s3 src \
  --include='*.h' --include='*.cpp' --include='*.c' \
  2>/dev/null | grep -Ei 'pin|gpio|digital|analog|touch|adc|button|led|serial|uart' | head -100
```

El resultado importante fue que **no encontramos otra asignación directa que estuviera ocupando GPIO2, GPIO3 o GPIO4**.

Perfecto.

Teóricamente.

Porque todavía no funcionaba.

---

# El cableado era correcto

Los LED estaban conectados como:

```text
3V3
 │
resistencia
 │
LED
 │
GPIO
```

Esto significa que el GPIO actúa como sumidero de corriente.

Es decir:

```text
LOW  → LED encendido
HIGH → LED apagado
```

Los LED físicamente funcionaban y se encendían estupendamente conectados al 3V3.

Por tanto:

```text
LED → bien
resistencia → bien
alimentación → bien
cableado → aparentemente bien
```

La sospecha empezó a caer completamente sobre el software.

---

# Primer intento: inicializar los LED dentro de `setup()`

En `ReplyBotModule.cpp` definimos:

```cpp
#define LED_RED_PIN    2
#define LED_YELLOW_PIN 3
#define LED_GREEN_PIN  4
```

Y en:

```cpp
void ReplyBotModule::setup()
```

pusimos:

```cpp
pinMode(LED_RED_PIN, OUTPUT);
pinMode(LED_YELLOW_PIN, OUTPUT);
pinMode(LED_GREEN_PIN, OUTPUT);
```

y después una prueba secuencial:

```cpp
digitalWrite(LED_RED_PIN, LOW);
delay(3000);
digitalWrite(LED_RED_PIN, HIGH);

digitalWrite(LED_YELLOW_PIN, LOW);
delay(3000);
digitalWrite(LED_YELLOW_PIN, HIGH);

digitalWrite(LED_GREEN_PIN, LOW);
delay(3000);
digitalWrite(LED_GREEN_PIN, HIGH);
```

La idea era absurda de sencilla:

```text
3 segundos rojo
3 segundos amarillo
3 segundos verde
```

Pero no funcionó.

Nada.

---

# ¿Y si `setup()` no se está ejecutando?

Aquí empezamos a sospechar del ciclo de vida de los módulos de Meshtastic.

El constructor sí tenía:

```cpp
ReplyBotModule::ReplyBotModule()
    : SinglePortModule("replybot", meshtastic_PortNum_TEXT_MESSAGE_APP)
{
    Serial.println("REPLYBOT CONSTRUCTOR");

    isPromiscuous = true;
}
```

Así que añadimos:

```cpp
Serial.println("REPLYBOT SETUP");
```

al principio de:

```cpp
void ReplyBotModule::setup()
```

La intención era poder distinguir:

```text
REPLYBOT CONSTRUCTOR
```

de:

```text
REPLYBOT SETUP
```

y saber exactamente hasta dónde llegaba la ejecución.

El problema es que el monitor serie tampoco resultó especialmente colaborador durante esas pruebas.

Se abría:

```bash
pio device monitor -p /dev/ttyACM0 -b 115200
```

pero no teníamos una salida clara que nos permitiese resolver el problema.

Así que tuvimos que buscar otra manera.

---

# La prueba definitiva: olvidarnos de ReplyBot

Aquí apareció una de las pruebas más importantes de todo el proyecto.

En lugar de seguir tocando el módulo, metimos directamente el control de GPIO en el:

```text
main.cpp
```

dentro del `setup()` global.

La prueba fue:

```cpp
pinMode(2, OUTPUT);
pinMode(3, OUTPUT);
pinMode(4, OUTPUT);

digitalWrite(2, HIGH);
digitalWrite(3, LOW);
digitalWrite(4, LOW);
delay(10000);

digitalWrite(2, LOW);
digitalWrite(3, HIGH);
digitalWrite(4, LOW);
delay(10000);

digitalWrite(3, LOW);
digitalWrite(2, LOW);
digitalWrite(4, HIGH);
delay(10000);

digitalWrite(2, HIGH);
digitalWrite(3, LOW);
digitalWrite(4, LOW);
delay(10000);

digitalWrite(2, LOW);
digitalWrite(3, HIGH);
digitalWrite(4, LOW);
delay(10000);

digitalWrite(3, LOW);
digitalWrite(2, LOW);
digitalWrite(4, HIGH);
```

Y sí.

**Funcionó estupendamente.**

Los tres GPIO eran capaces de controlar sus LED.

Esta prueba fue importantísima porque eliminó de golpe una barbaridad de posibles problemas:

```text
GPIO2 → funciona
GPIO3 → funciona
GPIO4 → funciona

LED rojo → funciona
LED amarillo → funciona
LED verde → funciona

Cableado → funciona
pinMode() → funciona
digitalWrite() → funciona
```

La electrónica estaba bien.

Y Arduino podía controlar los pines.

---

# La prueba del constructor tampoco nos dio la solución

Para seguir aislando el problema probamos incluso a controlar GPIO2 desde el constructor:

```cpp
ReplyBotModule::ReplyBotModule()
    : SinglePortModule("replybot", meshtastic_PortNum_TEXT_MESSAGE_APP)
{
    pinMode(2, OUTPUT);
    digitalWrite(2, LOW);
    delay(5000);

    isPromiscuous = true;
}
```

Tampoco conseguimos que fuese visible.

Esto nos ayudó a entender algo importante:

**que el objeto se cree no significa automáticamente que la inicialización que nosotros esperamos esté ocurriendo exactamente donde pensábamos.**

Mientras tanto, lo más curioso era que el bot seguía funcionando.

---

# Y eso nos dio otra pista

Aunque los LED no cooperaban, los mensajes del bot sí.

Los comandos tipo:

```text
/ping
/hello
/test
```

seguían generando respuestas correctamente.

Eso demostraba que:

```text
ReplyBotModule
      ↓
wantPacket()
      ↓
handleReceived()
      ↓
procesamiento del mensaje
      ↓
sendDm()
```

estaba funcionando.

Por tanto, no había que seguir buscando el problema en:

```cpp
new ReplyBotModule();
```

ni en la detección de paquetes.

El bot estaba vivo.

Lo que fallaba era exclusivamente la parte de control de los LED.

Los LED quedaron, por tanto, aparcados temporalmente.

Y sinceramente, fue una buena decisión.

---

# Entramos en la siguiente fase: hacer un bot más interesante

Una vez que las respuestas de texto funcionaban, empezamos a pensar que estaría bastante más interesante si ReplyBot no fuese simplemente:

```text
/ping → PONG
```

sino una pequeña herramienta de diagnóstico de la red.

Ahí nació la idea de:

```text
/distance
```

La idea era muy simple:

> Si el nodo que manda el comando tiene GPS y nuestro nodo también, ¿por qué no calcular la distancia entre ambos?

No la distancia que ha recorrido el paquete.

No la longitud de una ruta.

No la distancia estimada de radio.

La distancia geográfica directa entre ambos puntos.

---

# Y aquí ya no queríamos inventarnos cómo funciona Meshtastic

Este punto es importante.

En lugar de empezar a asumir nombres de estructuras y funciones, buscamos dentro del propio código del firmware.

Ejecutamos:

```bash
grep -RIn "copyNodePosition\|getNodePosition\|getLocalPosition\|localPosition" \
    src/mesh/NodeDB.h src/mesh/NodeDB.cpp src/modules \
    | head -80
```

Y apareció algo especialmente interesante:

```text
src/mesh/NodeDB.h:119:extern meshtastic_Position localPosition;
src/mesh/NodeDB.h:507:    bool copyNodePosition(NodeNum n, meshtastic_PositionLite &out) const;
```

Y además:

```text
src/mesh/NodeDB.cpp:462:meshtastic_Position localPosition = meshtastic_Position_init_default;
```

Pero hubo algo todavía mejor.

Encontramos que el propio firmware ya utilizaba:

```cpp
nodeDB->copyNodePosition(...)
```

en módulos como:

```text
RangeTestModule.cpp
PositionModule.cpp
WaypointModule.cpp
```

Por ejemplo, `RangeTestModule` tenía una lógica muy parecida a la que necesitábamos:

```cpp
nodeDB->copyNodePosition(getFrom(&mp), senderPos);
```

Eso nos dio una base mucho más sólida.

No hacía falta adivinar.

Meshtastic ya sabía cómo recuperar la posición de un nodo.

---

# Cómo funciona `/distance`

El nuevo comando añade:

```cpp
if (strcmp(command, "distance") == 0)
```

Primero intentamos obtener la posición del nodo que envió el mensaje:

```cpp
meshtastic_PositionLite senderPos;

if (!nodeDB->copyNodePosition(getFrom(&mp), senderPos)) {
    sendDm(mp, "📍 No conozco la posición GPS de tu nodo.");
    return ProcessMessage::CONTINUE;
}
```

Después comprobamos nuestra propia posición:

```cpp
if (localPosition.latitude_i == 0 ||
    localPosition.longitude_i == 0) {
    sendDm(mp, "📍 No tengo una posición GPS válida.");
    return ProcessMessage::CONTINUE;
}
```

Esto es importante porque no queremos una respuesta absurda tipo:

```text
📍 Distancia: 0.00 km
```

si realmente no tenemos datos válidos.

---

# La conversión de coordenadas

Meshtastic almacena `latitude_i` y `longitude_i` en una representación entera escalada.

Para obtener grados decimales hacemos:

```cpp
const double lat1 = localPosition.latitude_i / 10000000.0;
const double lon1 = localPosition.longitude_i / 10000000.0;
const double lat2 = senderPos.latitude_i / 10000000.0;
const double lon2 = senderPos.longitude_i / 10000000.0;
```

Y a partir de ahí podemos hacer el cálculo de distancia.

---

# Haversine

Para calcular la distancia utilizamos la fórmula de Haversine.

En esencia, calculamos la distancia sobre la superficie terrestre a partir de dos coordenadas:

```text
latitud + longitud
```

El cálculo queda:

```cpp
const double dLat = (lat2 - lat1) * degToRad;
const double dLon = (lon2 - lon1) * degToRad;

const double a =
    sin(dLat / 2) * sin(dLat / 2) +
    cos(lat1 * degToRad) * cos(lat2 * degToRad) *
    sin(dLon / 2) * sin(dLon / 2);

const double c = 2.0 * atan2(sqrt(a), sqrt(1.0 - a));
const double distanceKm = 6371.0 * c;
```

Y entonces podemos construir una respuesta como:

```text
📍 Distancia: 3.42 km | 2 hops | RSSI -71 | SNR 8.5 dB
```

De esta forma tenemos de una tacada:

```text
distancia geográfica
+
hops
+
RSSI
+
SNR
```

Y eso ya empieza a parecer una herramienta de diagnóstico bastante útil.

---

# Y, naturalmente, apareció otro error

Porque no podía salir todo bien a la primera.

En un momento intentamos definir:

```cpp
const double DEG_TO_RAD = 0.017453292519943295;
```

para convertir grados a radianes.

El problema es que Arduino ya define una macro llamada:

```cpp
DEG_TO_RAD
```

Concretamente, `Arduino.h` contiene:

```cpp
#define DEG_TO_RAD 0.017453292519943295769236907684886
```

Así que el compilador hizo exactamente lo que tenía que hacer y se quejó:

```text
error: expected unqualified-id before numeric constant
```

La parte especialmente divertida era que el propio error lo explicaba:

```text
/home/av4sin/.platformio/packages/framework-arduinoespressif32/cores/esp32/Arduino.h:49:20:
#define DEG_TO_RAD ...
```

y luego señalaba nuestra línea:

```text
ReplyBotModule.cpp:163:22:
const double DEG_TO_RAD = ...
```

Nos habíamos puesto el mismo nombre que una macro ya existente.

Solución:

```cpp
const double degToRad = 0.017453292519943295;
```

y utilizar:

```cpp
const double dLat = (lat2 - lat1) * degToRad;
const double dLon = (lon2 - lon1) * degToRad;
```

Nada especialmente dramático.

Pero es el tipo de error que puede hacerte pensar durante cinco minutos:

> “Pero si esta fórmula está bien... ¿qué demonios quiere ahora?”

---

# Y antes de eso también apareció SCons

Porque el desarrollo de firmware nunca está completo sin una compilación fallando por una razón completamente distinta.

En una de las compilaciones apareció:

```text
ModuleNotFoundError : No module named 'SCons.Tool.FortranCommon'
```

Concretamente:

```text
*** [.pio/build/seeed-xiao-s3/firmware-seeed-xiao-s3-2.8.0.76788cd.elf]
ModuleNotFoundError : No module named 'SCons.Tool.FortranCommon'
```

Aquí había algo importante:

**no estaba fallando nuestro código.**

La compilación había avanzado hasta bastante lejos y el problema era una dependencia del entorno de construcción, concretamente SCons.

Lo interesante es que en una compilación posterior ya veíamos otra situación:

```text
Compiling .pio/build/seeed-xiao-s3/src/modules/ReplyBotModule.cpp.o
```

y el compilador llegó a analizar directamente nuestro fichero `ReplyBotModule.cpp`.

Así que el problema anterior del entorno de SCons dejó de ser el obstáculo que nos estaba bloqueando y volvimos al problema real del código: el conflicto con `DEG_TO_RAD`.

Esto es una buena lección cuando se trabaja con PlatformIO:

si una compilación falla, hay que mirar **en qué fase exacta falla**.

No es lo mismo:

```text
SCons roto
```

que:

```text
error de C++
```

que:

```text
error del linker
```

que:

```text
error al subir el firmware
```

Aunque PlatformIO meta todos los errores en una terminal gigantesca.

---

# La estructura actual del bot

Después de todos estos cambios, `ReplyBotModule` ha acabado teniendo una estructura bastante más interesante.

El flujo general es:

```text
                 Mensaje Meshtastic
                        │
                        ▼
                  wantPacket()
                        │
                        ▼
                handleReceived()
                        │
          ┌─────────────┴─────────────┐
          │                           │
       ¿DM /                        ¿Comando?
       canal válido?                    │
          │                            ▼
          │                       getCommand()
          │                            │
          │                ┌───────────┼────────────┐
          │                │           │            │
          │              ping        hello        test
          │                │           │            │
          │                └───────────┴────────────┘
          │                            │
          │                        distance
          │                            │
          │                            ▼
          │                    generar respuesta
          │                            │
          └────────────────────────────┤
                                       ▼
                                   sendDm()
```

Y esto nos permite seguir creciendo sin tener que rehacer el módulo entero.

---

# Lo que tenemos ahora mismo

A estas alturas ya hemos conseguido varias cosas bastante importantes.

## El módulo está integrado

Tenemos:

```cpp
#undef MESHTASTIC_EXCLUDE_REPLYBOT
```

en la variante.

Y la instancia:

```cpp
new ReplyBotModule();
```

en:

```text
src/modules/Modules.cpp
```

---

## El bot responde

Funcionan las respuestas automáticas a:

```text
/ping
/hello
/test
```

por DM y en los contextos de broadcast que hemos definido.

---

## Tenemos rate limiting

```text
DM → 15 s
broadcast → 60 s
```

---

## Tenemos detección de comandos separada

En vez de:

```cpp
bool isCommand(...)
```

utilizamos:

```cpp
const char *getCommand(...)
```

lo que hace mucho más sencillo añadir comandos nuevos.

---

## Hemos añadido `/distance`

Ahora el bot puede intentar calcular:

```text
posición del emisor
         +
posición local
         ↓
     Haversine
         ↓
distancia en kilómetros
```

Además, si no dispone de posición de alguno de los dos nodos, responde con un mensaje explicándolo.

---

# Lo que todavía está pendiente

Y aquí está la parte importante de una documentación honesta.

No todo está terminado.

El sistema de LED sigue pendiente.

Hemos demostrado que:

```text
GPIO2 funciona
GPIO3 funciona
GPIO4 funciona
```

mediante pruebas directas desde `main.cpp`.

También hemos demostrado que:

```text
ReplyBot recibe mensajes
ReplyBot procesa comandos
ReplyBot responde por DM
```

Pero todavía no hemos conseguido que la parte de control de LED funcione correctamente dentro del módulo.

Y por eso hemos decidido, de forma bastante sensata, **aparcar los LED temporalmente**.

No tiene sentido tener tres horas mirando un GPIO cuando el resto del bot ya funciona y tenemos otras partes interesantes que desarrollar.

---

# La prueba más útil de todas

Paradójicamente, una de las cosas más valiosas de todo este proceso ha sido aprender a aislar problemas.

Cuando los LED no funcionaban desde `ReplyBotModule`, había muchas hipótesis posibles:

```text
¿LED mal?
¿resistencia?
¿GPIO ocupado?
¿pinMode?
¿setup?
¿constructor?
¿Meshtastic?
¿Power HAL?
¿otra parte del firmware?
```

La prueba definitiva fue simplemente salir de toda esa arquitectura y hacer:

```cpp
pinMode(2, OUTPUT);
digitalWrite(2, LOW);
```

directamente en:

```text
main.cpp
```

Y funcionó.

A partir de ese momento sabíamos que seguir cambiando cables o soldaduras no tenía sentido.

Ese tipo de pruebas son bastante más útiles que probar diez cosas a la vez.

---

# Lo que me gusta de cómo está quedando

La idea original era hacer un bot que contestase mensajes.

Y ya ha dejado de ser únicamente eso.

Ahora la idea empieza a ser más parecida a:

> **un pequeño agente de diagnóstico dentro del nodo Meshtastic.**

Un nodo al que le puedas mandar cosas como:

```text
/ping
```

y saber cómo te llega.

```text
/test
```

y comprobar el enlace.

```text
/hello
```

y simplemente interactuar con él.

```text
/distance
```

y saber cuánto te separa geográficamente del propio nodo.

Y a partir de aquí se pueden abrir bastantes posibilidades:

```text
/info
/status
/uptime
/where
/radio
/help
```

sin necesidad de cambiar la filosofía del módulo.

---

# Conclusión

Lo que empezó como:

> “Quiero hacer un bot que responda en Meshtastic.”

ha acabado pasando por:

```text
activar un módulo excluido
        ↓
integrarlo en Modules.cpp
        ↓
eliminar una implementación duplicada
        ↓
hacer funcionar mensajes
        ↓
añadir rate limiting
        ↓
reestructurar la detección de comandos
        ↓
intentar controlar tres LED
        ↓
pelearse con GPIO2/3/4
        ↓
probarlos directamente desde main.cpp
        ↓
demostrar que la electrónica funciona
        ↓
aparcar temporalmente los LED
        ↓
investigar NodeDB
        ↓
encontrar copyNodePosition()
        ↓
añadir /distance
        ↓
calcular Haversine
        ↓
tropezarnos con DEG_TO_RAD
```

Y seguramente todavía no hemos terminado.

Porque este es precisamente el tipo de proyecto en el que cada vez que dices:

> “Vale, ahora sí que funciona todo.”

aparece un error nuevo que te obliga a aprender otra cosa.

Y, sinceramente, esa es una de las partes más interesantes de hacerlo.

No solo estamos escribiendo código para Meshtastic.

Estamos aprendiendo cómo está construido Meshtastic, cómo circulan sus mensajes, cómo se registran los módulos, cómo se almacena la información de los nodos y, sobre todo, cómo encontrar el sitio exacto donde algo deja de funcionar.

Y eso vale bastante más que conseguir que un LED se encienda a la primera.
¡Nos vemos en el próximo log!