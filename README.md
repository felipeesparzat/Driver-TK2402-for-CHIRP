# Driver TK2402 for CHIRP

🇬🇧 [English](#english) · 🇪🇸 [Español](#español)

---

## English

A [CHIRP](https://chirpmyradio.com) driver for the **Kenwood TK-2402**
(KPG-158D family; the TK-3402 is probably the same, but it is untested).
It reads and writes the 16 conventional channels in clone mode:

* RX / TX frequency (including split and 6.25 kHz steps)
* CTCSS and DCS (normal and inverted), separate RX / TX
* High / low power, wide / narrow bandwidth, scan list
* Optional signalling: DTMF, 2-Tone 1/2/3, Fleetsync
* Open and save KPG-158D `.dat` files

**Status:** tested on a real TK-2402 (read and write verified) and against
CHIRP's driver test-suite. The radio calibration area is never written.

> ⚠️ **Use at your own risk.** Always back up the radio with the official
> KPG-158D before writing. This is an independent project, not affiliated with
> or endorsed by Kenwood or the CHIRP project.

### Development environment
Developed and tested on **Arch Linux**, with CHIRP from the distribution
packages, and a USB-serial cable with a Prolific PL2303 chip (`/dev/ttyUSB0`).
The official KPG-158D was run under Wine only to capture and compare the protocol.
Other systems should work too, but have not been tested.

### Installation
Version 1.1.0 needs a recent CHIRP (`chirp-next`). Images (`.img`) saved with
version 1.0.x are **not compatible**: do not upload them with this version,
download from the radio again.

1. Download `tk2402.py` from the [latest release](../../releases/latest).
2. Start CHIRP loading the module:
   ```
   chirp --module /path/to/tk2402.py
   ```
   or, from the CHIRP interface: *Help → Developer Mode*, then
   *File → Load Module…* and choose `tk2402.py`.
3. Connect the radio and use *Radio → Download From Radio*. Select your serial
   port, vendor **Kenwood** and model **TK-2402**.
4. Edit the channels and use *Radio → Upload To Radio*.

On Linux your user needs access to the serial port (the `uucp` group on Arch,
or `dialout` on Debian/Ubuntu), unless the device is already world-writable.

### Limitations
* The 16 channels are fixed: they cannot be deleted and have no names.
* A few constant bytes of the channel record are not understood; they are
  preserved unchanged.
* Protocol and memory map: [docs/PROTOCOL.md](docs/PROTOCOL.md).
* Test image (serial number removed): `images/Kenwood_TK-2402.img`.

### License
[GPL-3.0-or-later](LICENSE), the same family of licenses as CHIRP.

---

## Español

Un driver de [CHIRP](https://chirpmyradio.com) para la **Kenwood TK-2402**
(familia KPG-158D; la TK-3402 probablemente es igual, pero no está probada).
Lee y escribe los 16 canales convencionales en modo clon:

* Frecuencia RX / TX (incluye split y pasos de 6,25 kHz)
* CTCSS y DCS (normal e invertido), por separado en RX y TX
* Potencia alta / baja, ancho de banda ancho / estrecho, lista de exploración
* Señalización opcional: DTMF, 2-tonos 1/2/3, Fleetsync
* Abrir y guardar archivos `.dat` del KPG-158D

**Estado:** probado con una TK-2402 real (lectura y escritura verificadas) y
con la batería de pruebas de drivers de CHIRP. El área de calibración de la
radio nunca se escribe.

> ⚠️ **Úsalo bajo tu responsabilidad.** Haz siempre una copia de seguridad de
> la radio con el KPG-158D oficial antes de escribir. Es un proyecto
> independiente, sin relación ni respaldo de Kenwood ni del proyecto CHIRP.

### Entorno de desarrollo
Desarrollado y probado en **Arch Linux**, con CHIRP de los paquetes de la
distribución y un cable USB-serie con chip Prolific PL2303 (`/dev/ttyUSB0`).
El KPG-158D oficial se usó bajo Wine solo para capturar y comparar el protocolo.
En otros sistemas debería funcionar, pero no se ha probado.

### Instalación
La versión 1.1.0 requiere un CHIRP reciente (`chirp-next`). Las imágenes
(`.img`) guardadas con la versión 1.0.x **no son compatibles**: no las subas
con esta versión, vuelve a descargar desde la radio.

1. Descarga `tk2402.py` de la [última versión](../../releases/latest).
2. Inicia CHIRP cargando el módulo:
   ```
   chirp --module /ruta/a/tk2402.py
   ```
   o desde la interfaz de CHIRP: *Help → Developer Mode*, luego
   *File → Load Module…* y elige `tk2402.py`.
3. Conecta la radio y usa *Radio → Download From Radio*. Elige tu puerto serie,
   fabricante **Kenwood** y modelo **TK-2402**.
4. Edita los canales y usa *Radio → Upload To Radio*.

En Linux tu usuario necesita acceso al puerto serie (grupo `uucp` en Arch, o
`dialout` en Debian/Ubuntu), salvo que el dispositivo ya sea escribible por todos.

### Limitaciones
* Los 16 canales son fijos: no se pueden borrar y no tienen nombre.
* Algunos bytes constantes del registro de canal no están descifrados; se
  conservan sin cambios.
* Protocolo y mapa de memoria: [docs/PROTOCOL.md](docs/PROTOCOL.md).
* Imagen de prueba (sin número de serie): `images/Kenwood_TK-2402.img`.

### Licencia
[GPL-3.0-or-later](LICENSE), de la misma familia de licencias que CHIRP.
