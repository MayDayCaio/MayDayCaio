# Caio Silva

[English](README.md) · **Español** · [Português (Brasil)](README.pt-BR.md)

<p align="center"><img src="assets/banner.svg" alt="Una placa de circuito con un chip que lleva el nombre Caio F A Silva, conectado a una cadena de App, API, Edge y PLC" width="100%"></p>

Desarrollador full-stack que también baja hasta el hardware: desde la app que usa la gente, pasando por la API y el dispositivo edge, hasta el relé del PLC que enciende una máquina de verdad. Brasileño, vivo en España.

Cojo procesos antiguos y los modernizo de verdad. Cuando el problema no está en el código, está en la placa, y bajo hasta ahí.

## SinSin

*Fundador · En producción*

Un SaaS multi-tenant con edge IoT para lavaderos de coches de autoservicio. Lo fundé y lo desarrollé yo, y está en producción en varios lavaderos de España. El código es privado, así que aquí te cuento cómo funciona.

### Cómo funciona

```text
app + panel web ↔ API ↔ MQTT
  ↔ Edge ↔ Modbus ↔ PLC
```

- **Box**: una placa propia en cada box, con el selector de monedas, los botones, los relés y una pantalla LCD. Su firmware lo escribo yo. Se comunica con el edge por MQTT en la red local.
- **Edge**: un mini PC dentro del lavadero, con Python 3.12. Es el cerebro: guarda en local el saldo, los tiempos y los programas de lavado, y controla un PLC de 30 relés por Modbus TCP.
- **Nube**: un VPS que aloja un broker MQTT Mosquitto con control de acceso por rol, una API en Laravel 11, una PWA en React + Vite (panel del dueño, app del cliente y quiosco) y Postgres con Supabase Auth. Registra los ingresos, envía órdenes (créditos en la app, actualizaciones) y sirve el panel multiempresa.

### Reglas de diseño

- Si se cae internet, el lavadero sigue funcionando. Los tickets esperan en la cola offline del edge y se reenvían cuando vuelve la conexión.
- Cada cambio pasa por una rama y sus tests antes de llegar a main. Después el servidor coge main con un merge solo fast-forward. En producción no se edita nada.
- Los edges se actualizan en remoto. El propio edge rechaza la actualización mientras haya alguna máquina en uso.
- No hay secretos en el repositorio. Cada edge se autentica con su propio token.

### Qué hace

**Para los clientes**

- Pagar en el box con monedas, fichas, tarjeta o la app.
- Recargar la app con tarjeta, Google Pay, Apple Pay o Bizum, y ganar saldo extra con cada recarga.
- Elegir un programa de lavado y dejar que el sistema ajuste el tiempo de cada fase.

**Para los dueños**

- Seguir los ingresos desde un único panel multiempresa.
- Poner en marcha cualquier máquina y, si una se avería, pasar al cliente a otra.

## UT61 Viewer

*Código abierto · macOS*

[UT61 Viewer](https://github.com/MayDayCaio/ut61-viewer) es una app nativa de macOS (Swift, SwiftUI) que muestra en directo las lecturas de los multímetros UNI-T UT61B+/D+/E+ por USB. El software oficial solo funciona en Windows, así que hice una para Mac: gráfica en directo, estadísticas, modo hold y relativo, alarmas, lectura en la barra de menús, miniventana y exportación a CSV. Disponible en inglés, español y portugués de Brasil.

## Orla

*Gratis · macOS · Código privado*

[Orla](https://orla.dustdevs.es/) es una app nativa de barra de menús que convierte los bordes del trackpad del Mac en controles: volumen a la derecha, brillo a la izquierda, luz del teclado arriba y música abajo. Con un doble toque en una esquina abres Claude o la app que elijas, silencias el sonido o el micrófono, o bloqueas la pantalla. Con dos dedos sobre la parte de arriba de una ventana, la colocas. El puntero no se mueve durante el gesto y el trackpad vibra en cada paso. Escrita desde cero en Rust, con AppKit a través de objc2, y con 663 pruebas automáticas. No se conecta a Internet: sin cuentas, estadísticas ni actualizador. Disponible en español e inglés, para portátiles Mac con Apple silicon.

## caiosilva.me

[caiosilva.me](https://caiosilva.me) es mi web, en inglés, español y portugués de Brasil. Sigue la ruta de la señal de SinSin, de la moneda a la nube, con una sesión de lavado simulada en la que puedes cortar internet.

## Stack

Firmware de microcontroladores para mis propias placas · Python 3.12 · Modbus TCP · MQTT (Mosquitto) · Laravel 11 · React + Vite · Postgres · Supabase Auth · Swift · SwiftUI · Rust · AppKit

## Contacto

¿Tienes un proceso que todavía funciona con monedas, papel o a ojo? Hablemos.

- Web: [caiosilva.me](https://caiosilva.me)
- Instagram: [@mayday_caio](https://instagram.com/mayday_caio)
- Correo: [caiofabriciodearaujosilva@gmail.com](mailto:caiofabriciodearaujosilva@gmail.com)
