<p align="center"><img src="imagenes/logo.png" width="160" alt="Logo de HE Cam"></p>

<h1 align="center">HE Cam — Manual de uso</h1>

<p align="center">Tu celular como cámara del computador, sin marcas de agua · Windows · versión 0.2</p>

---

<p align="center"><a href="https://github.com/hectorescamillamath/hecam/raw/main/descargas/HE-Cam-0.2.zip"><b>⬇ Descargar HE Cam 0.2 para Windows (.zip)</b></a></p>

<p align="center">Gratis · Windows 10 u 11 · requiere Python 3.10 o superior · ver <a href="#1-instalación">instalación</a></p>

---

HE Cam convierte **cualquier celular** en la cámara de tu computador. En el celular **no se instala nada**: escaneas un **código QR** (o conectas el cable USB) y la cámara empieza a transmitir desde el navegador. Puedes **grabar en MP4**, **tomar fotos** o **usarla como cámara web** en Zoom, Meet, Teams o HE Character. El video viaja directo por tu red: no pasa por internet, no tiene anuncios ni marca de agua.

![Interfaz de HE Cam](imagenes/interfaz.png)

## Contenido

1. [Instalación](#1-instalación)
2. [Conectar el celular con el QR](#2-conectar-el-celular-con-el-qr)
3. [Resolución, fluidez y calidad](#3-resolución-fluidez-y-calidad)
4. [Ajustar la imagen](#4-ajustar-la-imagen)
5. [Grabar y tomar fotos](#5-grabar-y-tomar-fotos)
6. [Usarlo como cámara web](#6-usarlo-como-cámara-web)
7. [Conectar por cable o sin Wi-Fi](#7-conectar-por-cable-o-sin-wi-fi)
8. [Atajos de teclado](#8-atajos-de-teclado)
9. [Solución de problemas](#9-solución-de-problemas)
10. [Privacidad y seguridad](#10-privacidad-y-seguridad)
11. [Historial de versiones](#11-historial-de-versiones)

---

## 1. Instalación

**Requisitos**
- Windows 10 u 11.
- **Python 3.10 o superior**: descárgalo de <https://www.python.org/downloads/> y, en el instalador, marca la casilla **«Add python.exe to PATH»**.
- Un celular con un navegador actualizado: **Chrome** en Android, **Safari** en iPhone.
- **OBS Studio** (gratis, <https://obsproject.com/>), solo si quieres usarlo como cámara web. Para ver, grabar y tomar fotos no hace falta.

**Pasos**
1. **Descarga** el archivo [HE-Cam-0.2.zip](https://github.com/hectorescamillamath/hecam/raw/main/descargas/HE-Cam-0.2.zip).
2. **Desbloquéalo** antes de descomprimirlo: clic derecho sobre el archivo → *Propiedades* → marca **«Desbloquear»** → *Aceptar*.
3. **Descomprímelo** en una carpeta fija (no lo dejes dentro del .zip). Queda la carpeta **`HECam`**.
4. Entra en esa carpeta y haz doble clic en **`instalar.bat`**. Instala lo necesario y crea el acceso directo **HE Cam** en el escritorio y en el menú Inicio.
5. Abre el programa. La primera vez, **el firewall de Windows pregunta**: marca **Redes privadas** y pulsa **Permitir acceso**. Si lo cancelaste, o si tu red figura como pública, usa *Conexión → Permitir HE Cam en el firewall de Windows…*

**Actualizar a una versión nueva:** descomprime el .zip nuevo **encima** de la carpeta anterior y vuelve a ejecutar `instalar.bat`. Tus ajustes no se pierden.

## 2. Conectar el celular con el QR

![Pantalla de conexión](imagenes/conectar.png)

1. Conecta el celular a **la misma red Wi-Fi** que el computador.
2. Abre HE Cam y **escanea el código QR** con la cámara del celular.
3. El navegador mostrará **«La conexión no es privada»**. Es normal: el certificado lo creó tu propio computador. En Chrome toca **Configuración avanzada → Acceder**; en Safari, **Mostrar detalles → visitar este sitio web**.
4. Toca **📷 Empezar** y permite la **cámara** y el **micrófono**.

> Acepta esa advertencia solo cuando la dirección sea la que muestra HE Cam en tu pantalla. En otras páginas, la advertencia sí puede ser peligrosa.

![Página en el celular](imagenes/celular.png)

En el celular puedes **cambiar de cámara**, encender la **luz**, **oscurecer** la pantalla para gastar menos batería (toca para volver) y **detener**. Deja la página abierta y la pantalla encendida: si pasas a otra aplicación, la cámara se pausa.

Para otra ocasión, guarda la página en favoritos o escanea el QR otra vez. Solo transmite un celular a la vez: si conectas otro, toma el control.

## 3. Resolución, fluidez y calidad

| Resolución | Cuándo usarla |
|---|---|
| 360p, 480p | Wi-Fi lento o celulares antiguos |
| 540p, 600p, 768p | Punto intermedio |
| **720p HD ★** | La recomendada para empezar y para videollamadas |
| 960p, 1200p | Formato 4:3, útil para mostrar hojas y cuadernos |
| **1080p Full HD** | Videoclases, tablero |
| 1440p, 4K | Solo con un celular que las permita, buena red y un computador rápido |

- Las que la cámara no ofrece aparecen como **«no disponible en esta cámara»**. Si eliges una, el celular usa la más cercana. Abajo a la derecha ves la resolución **real**.
- **Fluidez:** 15, 24, 25, 30 o 60 cuadros por segundo. Muchos navegadores llegan solo a 30.
- **Calidad del envío:** *Media* sirve casi siempre. Usa *Alta* con Wi-Fi de 5 GHz o cable, y *Liviana* si la imagen se traba.
- El **zoom** y la **linterna** se activan solo si el celular y el navegador los permiten.

## 4. Ajustar la imagen

**Giro** (90°, 180°), **Espejo**, **Voltear**, **Brillo** y **Contraste** se aplican a todo: vista previa, fotos, grabaciones y cámara web.

**Cámara de documentos:** pon el celular mirando hacia abajo sobre la hoja y usa *Giro* hasta que el texto quede derecho. Deja *Espejo* desactivado.

## 5. Grabar y tomar fotos

- **● Grabar** empieza y **■ Terminar y guardar** guarda un **MP4** con la voz del micrófono del celular. **⏸ Pausar** omite lo que pase mientras tanto.
- **📸 Foto** guarda un PNG a la resolución completa que llega del celular.
- Todo queda en `Videos\HE Cam` (puedes cambiarlo en **Guardar en**).
- **Tamaño** define la forma del video: horizontal, vertical (para *shorts*) o cuadrado. *Llenar sin bordes negros* recorta para ocupar todo el cuadro.
- Si el celular se desconecta mientras grabas, la grabación sigue con la última imagen hasta que vuelva.

Desde **Mis grabaciones y fotos** puedes abrirlas, **editarlas** en HE Video o HE Imagen y **transcribirlas** en HE Transcribe. Con clic derecho: convertir, renombrar o enviar a la papelera. Las otras apps deben estar en la misma carpeta que HE Cam.

## 6. Usarlo como cámara web

1. Instala **OBS Studio**. Si es nuevo, ábrelo una vez, pulsa **Iniciar cámara virtual**, deténla y **cierra OBS**.
2. En HE Cam pulsa **🎥 Usar como cámara web**.
3. En Zoom, Meet, Teams o HE Character elige la cámara **«OBS Virtual Camera»**. Si ya estaban abiertos, ciérralos y vuelve a abrirlos.

La cámara virtual **no lleva sonido**: en la videollamada usa el micrófono del computador.

> Solo un programa puede enviar imagen a la cámara virtual a la vez. Si HE Character recibe la imagen de HE Cam, HE Character no puede usar al mismo tiempo su propia cámara virtual.

## 7. Conectar por cable o sin Wi-Fi

### Cable USB directo (Android)

La mejor opción si el celular está al lado del computador: **no usa Wi-Fi, ni datos, ni internet**, funciona en modo avión, no muestra la advertencia del navegador y carga el celular.

**Preparación (una sola vez)**
1. En HE Cam pulsa **🔌 Conectar por cable USB**. Si falta **ADB**, la herramienta gratuita de Google, pulsa **Instalar ADB…** (necesita internet solo en ese momento).
2. En el celular abre *Ajustes → Acerca del teléfono* y toca 7 veces **Número de compilación**.
3. Entra a *Ajustes → Sistema → Opciones de desarrollador* y activa **Depuración por USB**. El nombre de los menús cambia según la marca.

**Cada vez**
1. Conecta el cable y **desbloquea** el celular. La primera vez acepta **«¿Permitir depuración por USB?»**.
2. Pulsa **🔌 Conectar por cable USB** (Ctrl+U). La página se abre sola en el celular.
3. Toca **📷 Empezar**.

> La depuración por USB da mucho control sobre el celular. Autoriza solo tu propio computador y desactívala cuando no la uses. Algunas aplicaciones bancarias no abren mientras está activa.

### iPhone, o redes de colegio y universidad

En esas redes los equipos muchas veces no pueden verse entre sí, y el iPhone no admite el cable directo. Opciones:

- **Compartir internet por cable:** conecta el celular, activa **Compartir internet**, elige la red nueva en la lista **Red** y escanea el QR. Es posible que debas usar *Conexión → Permitir HE Cam en el firewall de Windows…*
- **Zona Wi-Fi:** crea una zona Wi-Fi en el celular y conecta el computador a ella.

En ambos casos el video no gasta datos, pero **el computador sí puede usar los datos del celular** para navegar.

## 8. Atajos de teclado

| Tecla | Acción |
|---|---|
| Ctrl+R | Grabar / terminar |
| Ctrl+P | Pausar / continuar |
| Ctrl+F | Tomar foto |
| Ctrl+U | Conectar por cable USB |
| Ctrl+K | Mostrar u ocultar el QR |
| Ctrl+O | Abrir la carpeta |
| F5 | Actualizar la lista |
| F1 | Abrir este manual |

Funcionan con la ventana de HE Cam activa.

## 9. Solución de problemas

- **La página no abre en el celular:** revisa que ambos estén en la misma red, apaga los datos móviles un momento, prueba otra opción en la lista **Red** y usa *Conexión → Permitir HE Cam en el firewall de Windows…*
- **«El código ya no es válido»:** escanea el QR de nuevo.
- **No aparece el permiso de cámara:** toca el candado junto a la dirección y permite la cámara. Si abriste el enlace dentro de WhatsApp u otra app, ábrelo en Chrome o Safari.
- **«No se encontró un celular Android por USB»:** usa un cable que transmita datos, desbloquea el celular y revisa la *Depuración por USB*.
- **La imagen se traba:** baja la resolución o la calidad, acércate al router o usa el cable.
- **La imagen sale de lado:** usa *Giro*.
- **La voz y la imagen no coinciden:** termina la grabación y empieza otra; si persiste, baja la resolución.
- **No enciende la cámara virtual:** cierra OBS y apaga la cámara virtual de HE Character. Revisa que OBS esté instalado.
- **El computador se pone lento al grabar:** marca *Modo ligero* o graba en 720p.
- **El celular se calienta:** usa *Oscurecer*, baja a 720p y quítale la funda.

## 10. Privacidad y seguridad

- El video va **directo del celular a tu computador**: cifrado por Wi-Fi, o por el cable USB. No se envía a ningún servidor.
- Solo puede transmitir quien tenga tu **QR o código**. Para invalidar los anteriores usa *Conexión → Generar un código nuevo*.
- No publiques capturas de la pantalla donde se vea tu QR.
- La carpeta `datos` guarda la llave de tu conexión: no la compartas si copias el programa a otra persona.

## 11. Historial de versiones

| Versión | Fecha | Cambios |
|---|---|---|
| 0.2 | 17/12/2026 | Conexión directa por cable USB en Android, sin Wi-Fi ni internet. |
| 0.1 | 17/12/2026 | Primera versión: conexión por QR sin instalar nada en el celular; de 360p a 4K y de 15 a 60 cuadros/s; cámara trasera, frontal y adicionales; zoom y linterna; giro, espejo, brillo y contraste; grabación MP4 con voz y pausa; fotos; cámara virtual con OBS; reconexión automática. |

---

Parte de la familia de herramientas HE: [HE Video](https://github.com/hectorescamillamath/hevideo) · [HE Imagen](https://github.com/hectorescamillamath/heimagen) · [HE Animate](https://github.com/hectorescamillamath/heanimate) · [HE Character](https://github.com/hectorescamillamath/hecharacter) · [HE Rec](https://github.com/hectorescamillamath/herec) · [HE Transcribe](https://github.com/hectorescamillamath/hetranscribe) · [HE Convertir](https://github.com/hectorescamillamath/heconvertir) · [HE Biblio](https://github.com/hectorescamillamath/hebiblio)
