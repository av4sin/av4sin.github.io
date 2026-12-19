---
layout: post
title: "Meshtastic y seguridad: cifrado, claves y las cosas que no debemos dar por hechas"
date: 2026-09-12
categories: [meshtastic, seguridad, redes, tecnico]
tags: [meshtastic, seguridad, cifrado, aes, claves, mqtt, lora, privacidad]
---

## La pregunta que faltaba

Llevo unos meses metido en Meshtastic. Empece con un Heltec V2, peleandome con el puerto serie, los permisos y el firmware. Despues llegaron las antenas, las pruebas de cobertura, ATAK, los modos de nodo, el MQTT y, finalmente, un Heltec V3.

Todo ese recorrido esta contado en varios posts:

- [Operación Heltec V2: desplegar Meshtastic por CLI](/blog/2026/04/14/operacion-heltec-v2-desplegar-meshtastic-por-cli-sin-flasher-web/)
- [Heltec V2 y Meshtastic: compilar firmware oficial](/blog/2026/04/16/heltec-v2-y-meshtastic-segunda-vuelta-compilar-firmware-oficial-y-configurar-bien-desde-el-principio/)
- [El factor invisible: antenas LoRa](/blog/2026/04/17/el-factor-invisible-antenas-lora-calculos-y-por-que-no-todo-es-software/)
- [El día que la lié con la antena](/blog/2026/04/18/el-dia-que-la-lie-con-la-antena-y-por-fin-entendi-el-coaxial/)
- [SNR, RSSI, Bluetooth, WiFi y la gran duda del internet por nodo](/blog/2026/04/19/meshtastic-snr-rssi-bluetooth-wifi-y-la-gran-duda-del-internet-por-nodo/)
- [Modos de nodo: para qué sirve cada uno](/blog/2026/04/25/meshtastic-modos-de-nodo-para-que-sirve-cada-uno-y-cuando-usarlo-sin-liarla/)
- [Meshtastic y MQTT](/blog/2026/05/09/meshtastic-y-mqtt/)
- [Heltec V3, flasheo desde terminal](/blog/2026/05/14/meshtastic-otra-vez-heltec-v3-flasheo-terminal-y-usando-la-utilidad-real-de-este-blog/)

Pero me faltaba una parte. Y precisamente es una de mis partes favoritas de la informatica: **la seguridad**.

Asi que me puse a investigar la documentacion oficial de Meshtastic, el firmware, las opciones de configuracion y lo que realmente significa que una red diga que esta cifrada.

La conclusion rapida es esta:

> Meshtastic tiene mecanismos de cifrado importantes, pero no es Signal, no es HTTPS y no convierte una radio en una caja magica de privacidad.

Esto no es una critica. Es el punto de partida correcto para usarlo con cabeza.

---

## Antes de hablar de seguridad: que estoy protegiendo

Cuando decimos "seguridad" podemos estar hablando de cosas diferentes. Antes de mirar algoritmos, conviene separar objetivos:

- **Confidencialidad:** que una persona que escucha la radio no pueda leer el contenido.
- **Integridad:** que no puedan modificar un mensaje sin que el receptor lo detecte.
- **Autenticacion:** que pueda saber quien ha enviado realmente el mensaje.
- **Disponibilidad:** que la red siga funcionando cuando alguien mete ruido o la radio esta saturada.
- **Privacidad:** que no se sepa quien eres, donde estas, con quien hablas o cuando transmites.
- **Control de claves:** que una clave no termine en un nodo, una captura de pantalla o un servidor que no controlas.

Son problemas distintos. Tener AES resuelve solo una parte.

Y esto importa mucho en Meshtastic porque es una red de radio. Aunque el contenido este protegido, hay señales que salen al aire y hay dispositivos que necesitan recibirlas, procesarlas y retransmitirlas.

---

## Que cifra Meshtastic exactamente

La [documentacion oficial sobre cifrado de Meshtastic](https://meshtastic.org/docs/overview/encryption/) indica que el payload de cada paquete enviado por LoRa se cifra con **AES-256-CTR** y que se usa una clave diferente para cada canal.

Eso significa que el contenido del mensaje no viaja en claro si el canal esta configurado con una clave privada adecuada.

Pero el paquete tiene mas cosas que el contenido.

La cabecera no se cifra. La documentacion del [algoritmo de malla](https://meshtastic.org/docs/overview/mesh-algo/) explica que ahi aparecen, entre otros datos, el nodo de destino, el nodo emisor, el identificador del paquete, los flags, el hash del canal y la informacion necesaria para retransmitirlo.

Un observador que no pueda descifrar el payload puede seguir viendo que hay actividad de radio, cuando ocurre, el tamaño aproximado de los paquetes y ciertos identificadores de la red. No necesariamente podra leer el texto, pero tampoco estaremos invisibles.

La red necesita esta informacion para poder funcionar. Los nodos deben poder retransmitir paquetes que no pueden descifrar, y por eso no se puede pensar en el cifrado como si todo el paquete desapareciera del mundo.

---

## El canal por defecto no es un canal privado

Esta fue una de las partes que mas me hizo levantar la ceja.

Meshtastic crea por defecto un canal primario con la clave conocida `AQ==`. La propia documentacion dice claramente que, si quieres cifrado real en un canal privado, tienes que cambiar esa clave o crear otro canal y compartirlo solo con quienes corresponda.

Por tanto:

- Ver un candado en la interfaz no significa automaticamente que solo tu grupo pueda leer el canal.
- Un canal publico puede ser util para descubrir nodos y participar en una comunidad.
- Un canal publico no es el lugar para mandar informacion que quieras mantener privada.

En la [configuracion oficial de canales](https://meshtastic.org/docs/configuration/radio/channels/) se explica que una PSK puede ser de 16 bytes para AES-128 o de 32 bytes para AES-256. Tambien se indica que los dispositivos deben tener la misma clave para comunicarse en ese canal.

La regla practica es muy sencilla: **si el canal importa, cambia la clave y no publiques la configuracion completa en un sitio publico**.

---

## Mensajes de grupo y mensajes directos no son exactamente lo mismo

Aqui hay una diferencia importante.

### Canales compartidos

En un canal compartido, todos los participantes que tienen la PSK pueden intentar leer el contenido. Hasta ahi es lo esperable.

Lo que no conviene asumir es que la clave resuelva tambien la identidad.

La documentacion oficial advierte de que los mensajes de canal no tienen una verificacion de integridad completa y que, con acceso a la clave, alguien puede hacerse pasar por otro nodo. Dicho sin adornos: **conocer la PSK no solo puede permitir leer; tambien permite mentir sobre quien envia**.

Esto convierte la PSK en algo mas importante que una contraseña para entrar a un grupo. Es una credencial comun con consecuencias para la confidencialidad y para la confianza en los mensajes.

### Mensajes directos

En firmware 2.5.0 y posteriores, los mensajes directos usan criptografia de clave publica cuando se ha producido el intercambio de claves. El destinatario tiene su par de claves publica/privada y el mensaje se cifra para ese destinatario; ademas, los mensajes se firman con la clave privada del emisor.

Eso mejora mucho el modelo frente al comportamiento antiguo, pero hay dos matices importantes:

1. Los nodos antiguos, anteriores a 2.5.0, no tienen esas mismas protecciones para mensajes directos.
2. Sigue siendo razonable verificar que la clave publica pertenece realmente a la persona o nodo con el que creemos hablar.

Actualizar el firmware no es una garantia universal, pero en este caso si cambia las propiedades de seguridad disponibles.

---

## Lo que Meshtastic no promete

La documentacion oficial compara Meshtastic con WiFi WPA3, TLS 1.3 y Signal, y la respuesta es directa: **no es igual de seguro**.

No porque AES-256 sea falso o decorativo. Es porque la seguridad de un sistema completo depende de mas piezas:

- Meshtastic no ofrece secreto perfecto hacia adelante para este modelo de canales.
- Un atacante que capture trafico podria descifrarlo mas adelante si consigue la clave.
- En canales compartidos no hay una autenticacion fuerte del emisor.
- La cabecera del paquete permanece expuesta.
- Una señal de radio se puede localizar, interferir o grabar aunque no se pueda leer.

La falta de secreto perfecto hacia adelante merece una explicacion. Si alguien almacena hoy trafico cifrado y mañana consigue la PSK porque un nodo ha sido robado, la clave se ha compartido por error o aparece una vulnerabilidad, podria intentar descifrar las comunicaciones almacenadas. Por eso la propia documentacion recomienda cambiar las claves de los canales privados de vez en cuando.

No hace falta convertir esto en paranoia. Solo en higiene basica: una clave que ha podido salir del circulo de confianza ya no debe considerarse secreta para siempre.

---

## El problema de dejar la clave dentro de un nodo

La recomendacion oficial que mas sentido me ha parecido tiene que ver con los nodos desatendidos.

Un router en un tejado, una caja en el campo o un dispositivo instalado en un lugar publico puede ser robado. Si ese nodo tiene configurada la PSK privada, quien consiga acceso fisico podria extraerla.

Por eso Meshtastic recomienda **no configurar los canales privados en nodos desatendidos**. Esos nodos pueden retransmitir trafico sin conocer la clave. No necesitan descifrar nuestros mensajes para ayudar a transportarlos.

Esta idea rompe una intuicion muy comun: pensamos que todos los routers deben conocer todas las contraseñas. En Meshtastic no es necesario. Un nodo puede hacer de repetidor sin tener capacidad para leer el contenido.

En un despliegue pequeño, yo separaria mentalmente:

- Nodos personales que si necesitan usar el canal privado.
- Nodos de infraestructura que solo deben retransmitir.
- Nodos conectados a internet, que merecen una revision adicional.

No es lo mismo un Heltec encima de mi mesa que uno instalado fuera de casa sin supervision.

---

## Bluetooth, USB, WiFi y el punto donde el cifrado termina

Hay otro detalle que se puede pasar por alto: el nodo descifra el payload antes de entregarselo al cliente por Bluetooth, puerto serie, WiFi o Ethernet.

Esto es normal. La aplicacion necesita mostrar el mensaje y el cliente necesita poder trabajar con el contenido.

Pero significa que el tramo local tambien forma parte del modelo de seguridad.

Si alguien tiene acceso al movil, al ordenador conectado por USB, a la red local o al propio nodo, ya no estamos hablando solo de un atacante escuchando desde lejos. Estamos hablando de alguien que puede estar en el punto donde el mensaje ya esta descifrado.

Las medidas practicas son bastante poco espectaculares, que suele ser como funcionan las medidas buenas:

- No dejes el nodo conectado por USB a un equipo que no controles.
- Protege el telefono y el ordenador desde el que administras la radio.
- No actives interfaces de red que no necesites.
- Revisa que la aplicacion cliente y el firmware esten actualizados.
- Trata las claves privadas como secretos reales, no como un ajuste mas de la interfaz.

---

## MQTT: la puerta que conecta la malla con internet

En [mi post sobre MQTT](/blog/2026/05/09/meshtastic-y-mqtt/) lo explicaba como una capa de integracion. Eso sigue siendo correcto, pero desde el punto de vista de seguridad hay que mirarlo con mas cuidado.

La documentacion oficial de [configuracion MQTT](https://meshtastic.org/docs/configuration/module/mqtt/) indica que se puede elegir si los paquetes se envian cifrados o sin cifrar al broker. Y advierte de algo muy concreto: si la opcion de cifrado no esta activada, los mensajes llegan al broker sin cifrar aunque el canal de subida tenga una clave.

Esto es una diferencia fundamental entre:

- Cifrado del mensaje dentro del sistema Meshtastic.
- Cifrado del transporte entre el nodo y el broker.
- Control de acceso al broker y a sus historicos.

Activar TLS protege la conexion frente a ciertos observadores de red, pero no convierte automaticamente todo lo que guarda el broker en un secreto de extremo a extremo. Hay que comprobar que se publica, quien puede suscribirse y cuanto tiempo se conservan los datos.

Ademas, MQTT puede sacar a internet datos que no son solo texto. Posiciones, telemetria, nombres de nodos, versiones de firmware y metadatos tambien tienen valor.

La documentacion tambien explica que el map reporting envia un informe sin cifrar, con datos como el nombre del nodo, su identificador, posicion con precision configurable, modelo de hardware, rol, version de firmware y otros campos. Si activo un mapa publico, tengo que asumir que estoy haciendo publica una parte de la informacion de mi despliegue.

Y hay una ultima cosa interesante: `OK to MQTT` es una indicacion de consentimiento para que los paquetes se suban a brokers, pero la propia documentacion deja claro que no es una solucion criptografica. Es una peticion aplicada por el firmware oficial, no un muro magico contra cualquier posible reenvio.

---

## Vulnerabilidades conocidas: cuando la teoria se encuentra con el codigo

Aqui es donde la seguridad deja de ser una lista de buenas intenciones. Meshtastic ha tenido vulnerabilidades publicadas y el repositorio mantiene un [apartado oficial de avisos de seguridad](https://github.com/meshtastic/firmware/security/advisories).

No todos los avisos significan lo mismo. Algunos afectan al firmware que corre en una radio. Otros afectan a la infraestructura de compilacion del proyecto o a `meshtasticd` en Linux. Los separo porque mezclarlo todo bajo la etiqueta "Meshtastic es vulnerable" tampoco ayuda demasiado.

### CVE-2025-21608: mensajes directos falsos a traves de MQTT

Este primer caso que ví estaba en un [articulo de Hackster](https://www.hackster.io/news/mqtt-flaw-leads-to-impersonation-attack-vulnerability-in-meshtastic-firmware-2-5-18-and-lower-049f73b2d09e), y tambien esta documentado por Meshtastic como [GHSA-c967-qc39-3hf5](https://github.com/meshtastic/firmware/security/advisories/GHSA-c967-qc39-3hf5).

- **Afectaba a:** firmware desde 2.5.0 hasta 2.5.18.
- **Donde estaba:** en el camino de recepcion de paquetes procedentes de MQTT.
- **Que permitia:** un paquete MQTT construido especialmente podia aparecer como un mensaje directo aunque no hubiera sido descifrado mediante PKI. En la practica, un atacante podia elegir la identidad mostrada y hacerse pasar por otro usuario.
- **Por que ocurria:** el firmware no exigia que el paquete hubiera pasado por la autenticacion de clave publica antes de presentarlo como DM.
- **Correccion:** se publico la version 2.5.19, que impedia aceptar esos paquetes falsificados como mensajes directos.

La leccion es bastante buena: añadir PKI al protocolo no basta si existe una segunda ruta, en este caso MQTT, que puede entregar el mismo tipo de mensaje saltandose la comprobacion.

### CVE-2025-24797: desbordamiento con paquetes protobuf malformados

El aviso oficial [GHSA-33hw-xhfh-944r](https://github.com/meshtastic/firmware/security/advisories/GHSA-33hw-xhfh-944r) describe un fallo bastante mas serio que un simple mensaje falso.

- **Afectaba a:** versiones anteriores a 2.6.
- **Donde estaba:** en el manejo de paquetes de malla con datos protobuf invalidos.
- **Que permitia:** un atacante sin autenticacion podia provocar un desbordamiento de buffer controlado y, potencialmente, alterar el flujo de ejecucion. El objetivo tenia que retransmitir paquetes por el canal por defecto.
- **Por que ocurria:** la entrada malformada no se validaba correctamente antes de copiar o procesar los datos.
- **Correccion:** el aviso marca la version 2.6.2 como corregida.

Aqui hay una diferencia importante respecto al caso MQTT: no estamos hablando solo de confidencialidad o suplantacion, sino de memoria y posible ejecucion remota en un dispositivo que recibe radio.

### CVE-2025-24798: un paquete de routing podia tirar el nodo

El [aviso GHSA-4q84-546j-3mf5](https://github.com/meshtastic/firmware/security/advisories/GHSA-4q84-546j-3mf5) documenta una denegacion de servicio.

- **Afectaba a:** versiones desde 1.2.1 hasta antes de 2.6.2.
- **Donde estaba:** en `RoutingModule.cpp`, al intentar responder a un paquete de routing con `want_response=true`.
- **Que permitia:** provocar un crash del nodo cercano. El mismo camino podia alcanzar nodos a traves de MQTT si tenian habilitado el downlink.
- **Por que ocurria:** el codigo llegaba a un `assert(0)` en una ruta de respuesta que no estaba implementada.
- **Correccion:** el aviso indica 2.6.2 como version corregida.

No hacia falta descifrar los mensajes ni robar claves. Bastaba con entregar el tipo de paquete que llevaba al nodo por una ruta de codigo que nunca debio estar disponible para una entrada externa.

### CVE-2025-52464: pares de claves repetidos

Este caso me parece especialmente importante porque afecta a la base de la seguridad de los mensajes directos. El aviso oficial es [GHSA-gq7v-jr8c-mfr7](https://github.com/meshtastic/firmware/security/advisories/GHSA-gq7v-jr8c-mfr7).

- **Afectaba a:** versiones posteriores a 2.5.0 y anteriores a 2.6.11.
- **Donde estaba:** en la generacion de claves del dispositivo y, en algunos casos, en el proceso de flasheo de determinados fabricantes.
- **Que permitia:** varios nodos podian acabar con el mismo par publico/privado. Un atacante que conociera las claves duplicadas podia descifrar mensajes directos afectados o hacerse pasar por un administrador remoto.
- **Por que ocurria:** habia claves clonadas durante el flasheo y, ademas, la inicializacion de la aleatoriedad de `rweather/crypto` podia producir claves con poca entropia en ciertas plataformas.
- **Correccion:** la 2.6.11 avisa cuando detecta una clave comprometida, retrasa la generacion hasta que se establece la region LoRa y mejora las fuentes de aleatoriedad. La 2.6.12 añade el borrado automatico de claves conocidas como comprometidas.

El aviso tambien recomienda un borrado completo del dispositivo y regenerar las claves. Esto tiene una consecuencia practica: despues de corregirlo hay que volver a distribuir las nuevas claves publicas y dejar de confiar en las antiguas.

### CVE-2025-55293: sustituir la clave publica guardada en NodeDB

El [aviso GHSA-95pq-gj5v-4fg2](https://github.com/meshtastic/firmware/security/advisories/GHSA-95pq-gj5v-4fg2) afecta al almacenamiento local de claves publicas.

- **Afectaba a:** versiones anteriores a 2.6.3.
- **Donde estaba:** en `src/mesh/NodeDB.cpp`, al procesar `NodeInfo` y actualizar la clave publica de un nodo conocido.
- **Que permitia:** enviar primero una clave vacia para borrar la guardada y despues otra clave maliciosa para sustituirla.
- **Por que ocurria:** las comprobaciones trataban por separado el tamaño de la clave recibida y la existencia de una clave previa, dejando una secuencia que podia saltarse ambas protecciones.
- **Correccion:** el aviso marca 2.6.3 como corregida, evitando que una clave publica ya almacenada pudiera ser reemplazada de esa forma.

Este fallo explica por que la identidad de un nodo no puede depender solo de que el ultimo `NodeInfo` recibido parezca valido. La base de datos local tambien necesita reglas de confianza.

### CVE-2025-53627: downgrade de mensajes directos a cifrado simetrico

El [aviso GHSA-377p-prwp-4hwf](https://github.com/meshtastic/firmware/security/advisories/GHSA-377p-prwp-4hwf) es posterior y afecta a una decision de compatibilidad.

- **Afectaba a:** firmware desde 2.5 hasta antes de 2.7.15.
- **Donde estaba:** en el tratamiento de mensajes directos cuando faltaba el flag `pki_encrypted`.
- **Que permitia:** quien conociera la clave simetrica del canal podia fabricar un DM cifrado con AES del canal y hacerlo aparecer como si tuviera la proteccion PKI. Era un ataque de downgrade y suplantacion.
- **Por que ocurria:** para mantener compatibilidad con nodos antiguos, el firmware hacia fallback silencioso desde PKI a AES-256-CTR del canal. La interfaz no siempre distinguia ambos casos.
- **Correccion:** desde 2.7.15 el firmware deja de aceptar DMs heredados de esa forma; la comprobacion ya no queda delegada en que la aplicacion dibuje o no un indicador de seguridad.

Este caso conecta directamente con la idea de que una aplicacion no deberia tener que adivinar si un mensaje es seguro. Si una propiedad es critica, conviene hacerla cumplir en el firmware.

### CVE-2025-55292: falsificar el estado de HAM

El [aviso GHSA-45vg-3f35-7ch2](https://github.com/meshtastic/firmware/security/advisories/GHSA-45vg-3f35-7ch2) muestra otra limitacion del modelo de identidad antiguo.

- **Afectaba a:** versiones anteriores a 2.6.2; el aviso no declara una version corregida.
- **Donde estaba:** en la identificacion del nodo mediante el NodeID derivado de la MAC y en la forma de anunciar el modo de radioaficionado.
- **Que permitia:** forjar un `NodeInfo` para hacer creer a otros nodos que una victima estaba en HAM mode. Como HAM no usa cifrado, el atacante podia degradar la comunicacion y modificar datos visibles del nodo.
- **Por que ocurria:** el NodeID no estaba ligado criptograficamente a la clave publica, por lo que una identidad conocida podia recibir una configuracion falsa.
- **Correccion:** el propio aviso proponia cambios de diseño, como impedir que un nodo conocido cambiara a HAM de esa forma y separar su identidad. No hay una version parcheada declarada en el aviso. En la rama 2.8 se introdujo un cambio mas profundo: los NodeID pasan a derivarse de la identidad de clave publica y se añadieron firmas XEdDSA.

Conviene ser preciso aqui: ese cambio de 2.8 mejora el modelo de identidad, pero no debo presentarlo como si el aviso hubiera declarado formalmente una version corregida para todas sus variantes.

### CVE-2026-42566: un nombre mal codificado podia inutilizar la gestion por iOS

El aviso mas reciente que he encontrado es [GHSA-7ph5-2mjv-69h8](https://github.com/meshtastic/firmware/security/advisories/GHSA-7ph5-2mjv-69h8).

- **Afectaba a:** versiones hasta 2.7.22.96dd647.
- **Donde estaba:** en la propagacion y almacenamiento de `User.long_name` cuando una cadena UTF-8 quedaba truncada en mitad de un caracter multibyte.
- **Que permitia:** una entrada malformada podia hacer que la aplicacion iOS no pudiera procesar la base de datos de nodos y entrar en un bucle de fallo al sincronizar por BLE. El efecto principal era de disponibilidad y perdida temporal de control desde esa aplicacion.
- **Por que ocurria:** faltaba saneamiento suficiente de la codificacion antes de aceptar y propagar el nombre.
- **Correccion:** el estado del aviso dice que se añadieron saneamiento de entrada y pruebas de regresion para recuperar dispositivos ya contaminados; las aplicaciones tambien mejoraron el manejo de secuencias invalidas. El aviso no marca una version parcheada concreta.

Este caso tambien recuerda que un dato aparentemente inocente, como el nombre de un nodo, cruza varias capas: radio, firmware, NodeDB, BLE y aplicacion movil.

### Avisos que no son una vulnerabilidad de un nodo Meshtastic

El repositorio tambien ha publicado [CVE-2025-53637](https://github.com/meshtastic/firmware/security/advisories/GHSA-6mwm-v2vv-pp96), una inyeccion de comandos en una GitHub Action.

El problema estaba en un workflow de CI que usaba `pull_request_target` e interpolaba datos controlados por una rama o una pull request dentro de un comando. Un atacante podia intentar ejecutar comandos en el runner o exponer datos del entorno. Afectaba al flujo de desarrollo, no al firmware instalado en un Heltec, y fue corregido en la version del workflow asociada a 2.6.6.

Tambien existe [CVE-2025-54797](https://github.com/meshtastic/firmware/security/advisories/GHSA-h79j-c836-5j74), donde el `private_key.pem` generado por el servidor TLS de hosts Linux nativos podia crearse con permisos `0644`, legible por otros usuarios locales. El propio aviso lo clasifica como riesgo bajo y no declara una version corregida. Es relevante para quien ejecute `meshtasticd` en Linux, no para el firmware de una placa LoRa por el mero hecho de usarla.

---

## Disponibilidad: cifrar no evita que te callen

La confidencialidad no resuelve la disponibilidad.

Meshtastic transmite por radio y comparte un medio limitado. Un tercero puede no saber leer el contenido y aun asi:

- Detectar que hay actividad.
- Saturar el canal con transmisiones.
- Interferir la frecuencia.
- Intentar bloquear el entorno radio.
- Aprovechar una mala configuracion para generar trafico innecesario.

Esto conecta con lo que contaba en los posts de [RSSI y SNR](/blog/2026/04/19/meshtastic-snr-rssi-bluetooth-wifi-y-la-gran-duda-del-internet-por-nodo/), [antenas](/blog/2026/04/17/el-factor-invisible-antenas-lora-calculos-y-por-que-no-todo-es-software/) y [modos de nodo](/blog/2026/04/25/meshtastic-modos-de-nodo-para-que-sirve-cada-uno-y-cuando-usarlo-sin-liarla/). Una red sana no consiste en que todo el mundo retransmita todo. Los hops, los intervalos de telemetria, el rol del nodo y el preset de radio tambien afectan a la disponibilidad.

La documentacion recomienda un maximo de 3 hops por defecto y establece que no puede ser mayor que 7. No es una medida criptografica, pero si una decision que ayuda a limitar el trafico y el alcance de una retransmision mal planteada.

La seguridad tambien consiste en no convertir nuestra propia red en un ataque de denegacion de servicio accidental.

---

## Una configuracion razonable para empezar

No existe una configuracion universal, pero despues de leer la documentacion oficial yo empezaria con esta lista:

1. **Cambiar la PSK del canal privado.** No usar la clave conocida del canal por defecto para informacion sensible.
2. **Separar canales por confianza.** No mezclar un canal publico de comunidad con conversaciones privadas.
3. **Actualizar firmware y clientes.** Especialmente si queremos usar la proteccion de mensajes directos y la administracion remota de las versiones recientes.
4. **Guardar una copia segura de las claves.** La guia de seguridad explica que un borrado y reinstalacion puede regenerar las claves publicas y privadas. La CLI permite exportar la configuracion con `meshtastic --export-config > config_backup.yaml`.
5. **Proteger ese backup.** El archivo incluye secretos. No debe acabar en un repositorio publico, una carpeta compartida o una captura subida a internet.
6. **No poner PSKs privadas en routers desatendidos.** Que un nodo retransmita no significa que tenga que poder descifrar.
7. **Revisar MQTT antes de activarlo.** Broker, usuario, contraseña, TLS, cifrado de payload, ACLs, retencion y datos de posicion.
8. **Limitar la precision de posicion.** La configuracion de canales permite decidir cuanta precision se publica, o no enviar posicion por ese canal.
9. **Revisar el canal de administracion.** La configuracion oficial marca el canal de administracion heredado como menos seguro; cuando sea posible, conviene usar las opciones modernas de administracion remota y sus claves autorizadas.
10. **Pensar en la seguridad fisica.** Una radio que cualquiera puede llevarse no puede proteger secretos que cualquiera puede extraer.

No son pasos complicados. Lo complicado es acordarse de que existen antes de tener un problema.

---

## Mi modelo mental despues de investigar

Ahora, cuando veo un nodo Meshtastic, intento hacerme estas preguntas:

- ¿Que informacion necesito proteger?
- ¿Quien conoce la PSK?
- ¿El canal por defecto sigue usando una clave conocida?
- ¿El nodo esta en un lugar bajo mi control?
- ¿Puede alguien acceder al cliente por Bluetooth, USB o WiFi?
- ¿Estoy enviando posicion o telemetria sin necesitarlo?
- ¿Estoy sacando datos a MQTT o a un mapa publico?
- ¿Que podria saber un observador aunque no descifre los mensajes?
- ¿Que ocurre si pierdo este nodo mañana?

Estas preguntas me parecen mas utiles que decir simplemente "Meshtastic va cifrado".

La frase correcta seria algo mas larga:

> Meshtastic puede proteger el payload de los canales con cifrado, pero la seguridad completa depende de las claves, el firmware, los nodos, los clientes, los metadatos, la radio y todos los puentes que conectemos.

Eso no le quita valor al proyecto. Al contrario. Me parece mas interesante conocer sus limites y utilizarlo dentro de ellos.

---

## Conclusion

Cuando empece con Meshtastic, lo que me llamaba era la parte visible: una placa pequeña, una antena, una red que aparecia sin depender de una operadora y mensajes saltando entre nodos.

Ahora me interesa tanto lo que no se ve como lo que aparece en la pantalla.

Me interesa quien puede leer un mensaje. Quien puede fingir ser otra persona. Que informacion queda en la cabecera. Que pasa si roban un router. Que almacena MQTT. Que ocurre cuando una clave se comparte demasiado. Y que sigue siendo posible hacer aunque el contenido este cifrado.

La seguridad no es una pegatina que se añade al final de un proyecto. Es una forma de hacer preguntas antes de conectar cosas entre si.

Y, por lo que he podido comprobar leyendo la documentacion oficial de Meshtastic, la respuesta honesta no es "esto es completamente seguro". Es mucho mejor:

**esto tiene unas protecciones concretas, unas limitaciones concretas y depende de que lo configuremos con criterio.**

Para mi, eso ya es una base bastante buena para seguir investigando.

### Fuentes consultadas

- [Meshtastic Encryption](https://meshtastic.org/docs/overview/encryption/)
- [Mesh Broadcast Algorithm](https://meshtastic.org/docs/overview/mesh-algo/)
- [Channel Configuration](https://meshtastic.org/docs/configuration/radio/channels/)
- [Security Configuration](https://meshtastic.org/docs/configuration/radio/security/)
- [Device Configuration](https://meshtastic.org/docs/configuration/radio/device/)
- [MQTT Module Configuration](https://meshtastic.org/docs/configuration/module/mqtt/)
- [Python CLI Guide](https://meshtastic.org/docs/software/python/cli/)
- [Security Advisories de Meshtastic](https://github.com/meshtastic/firmware/security/advisories)
- [CVE-2025-21608 explicado por Hackster](https://www.hackster.io/news/mqtt-flaw-leads-to-impersonation-attack-vulnerability-in-meshtastic-firmware-2-5-18-and-lower-049f73b2d09e)

¡Nos vemos en el próximo log!