# ☀️ Sol y Luna 🌙

**Despertador interactivo en castellano para FoloToy AI Passport.**

[Instalador web](https://thesky189.github.io/Sol-y-Luna/) · [Descargar firmware](https://github.com/TheSky189/Sol-y-Luna/raw/main/Sol-y-Luna-v1.0.bin) · [Notas de versión](RELEASE_NOTES.md)

## Características

- Reloj digital en formato de 24 horas.
- Tema diurno con sol y colores cálidos de 07:00 a 19:59.
- Tema nocturno con luna y colores oscuros de 20:00 a 06:59.
- Alarma diaria configurable, activación y desactivación.
- Aplazamiento de cinco minutos y aviso sonoro.
- Conservación de la configuración de alarma mediante NVS.
- Interfaz en castellano.

## Compatibilidad

FoloToy AI Passport con ESP32-C3 y 8 MB de flash. El mismo firmware sirve para instalar desde macOS (incluido Apple Silicon) y Windows. No es una aplicación para instalar directamente en el ordenador ni es compatible con cualquier placa ESP32.

## Instalación recomendada: navegador

1. Abre [el instalador](https://thesky189.github.io/Sol-y-Luna/) en Chrome o Edge de escritorio.
2. Conecta el FoloToy mediante un cable USB de datos.
3. Pulsa **Instalar Sol y Luna** y selecciona el puerto USB del dispositivo.
4. Confirma la instalación y espera hasta que termine. No desconectes el cable.
5. Reinicia el dispositivo si no se reinicia automáticamente.

No necesitas ESP-IDF para este método. Se requiere HTTPS o localhost, acceso a Internet y permiso de puerto serie. El diálogo del instalador puede aparecer en inglés.

**Advertencia:** la instalación sustituye el firmware anterior. Guarda una copia de seguridad si necesitas recuperarlo. No instales el archivo en otro modelo de dispositivo.

## Descarga e instalación manual

Descarga [Sol-y-Luna-v1.0.bin](https://github.com/TheSky189/Sol-y-Luna/raw/main/Sol-y-Luna-v1.0.bin). Es una imagen combinada para escribir desde la dirección `0x0`, no únicamente el binario de aplicación.

Instala esptool en un entorno virtual de Python si no lo tienes:

### macOS

```bash
python3 -m venv ~/sol-y-luna-venv
source ~/sol-y-luna-venv/bin/activate
python -m pip install esptool==4.14.0
ls /dev/cu.*
python -m esptool --chip esp32c3 -p /dev/cu.usbmodem1101 -b 460800 write_flash 0x0 Sol-y-Luna-v1.0.bin
```

### Windows (PowerShell)

```powershell
py -m venv sol-y-luna-venv
.\sol-y-luna-venv\Scripts\python.exe -m pip install esptool==4.14.0
.\sol-y-luna-venv\Scripts\python.exe -m esptool --chip esp32c3 -p COM3 -b 460800 write_flash 0x0 Sol-y-Luna-v1.0.bin
```

Ejecuta el comando desde la carpeta donde descargaste el BIN. Sustituye el puerto de ejemplo por el puerto real (en Windows, consulta el Administrador de dispositivos). Si falla la conexión, comprueba el cable, cierra otros programas que usen el puerto y prueba una velocidad de 115200.

## Uso del despertador

| Control | Acción prevista |
| --- | --- |
| UP | Activar o desactivar la alarma |
| OK | Entrar en la configuración y confirmar |
| UP / DOWN durante el ajuste | Cambiar horas y minutos |
| Mantener OK | Ajustar el reloj |
| OK durante el aviso | Posponer cinco minutos |
| Mantener OK durante el aviso | Detener la alarma |

Configura primero la hora local y después la hora de la alarma. El tema cambia según la hora del reloj. En esta versión el reloj requiere ajuste manual tras reiniciar; no dispone de sincronización Wi-Fi, control por voz ni múltiples alarmas.

## Archivos

| Archivo | Descripción |
| --- | --- |
| Sol-y-Luna-v1.0.bin | Firmware combinado |
| index.html | Instalador web |
| manifest.json | Configuración ESP Web Tools, ESP32-C3, offset 0 |
| RELEASE_NOTES.md | Historial de la versión |

El código fuente modificado completo todavía no está publicado en este repositorio.

## Estado de validación

- Compilación ESP-IDF 5.5.3: completada según el registro de compilación.
- Escritura USB en ESP32-C3: completada, con verificación de hashes.
- Pruebas completas de pantalla, botones, audio y persistencia: pendientes de confirmación.
- Instalación mediante navegador: pendiente de prueba real.

## Origen y referencias

Proyecto independiente desarrollado sobre [FoloToy AI Passport](https://github.com/folotoy/ai-passport), reutilizando su plataforma de hardware. No es un firmware oficial de FoloToy ni implica respaldo de sus desarrolladores.

- [Repositorio original en Gitee](https://gitee.com/FoloToy/ai-passport)
- [Guía de desarrollo de FoloToy](https://ai-passport.folotoy.cn/guides/create-a-play-with-agent/)
- [ESP-IDF](https://github.com/espressif/esp-idf)
- [ESP Web Tools](https://esphome.github.io/esp-web-tools/)
- [esptool](https://docs.espressif.com/projects/esptool/en/latest/esp32c3/)

Los derechos de los componentes originales corresponden a sus respectivos autores. Consulta las licencias originales antes de redistribuir o modificar el firmware. No se declara una licencia nueva para componentes de terceros.

## Versiones y soporte

Versión inicial: **v1.0.0**. Consulta las [notas de versión](RELEASE_NOTES.md). Para informar de errores, abre una [issue](https://github.com/TheSky189/Sol-y-Luna/issues) e indica el modelo, sistema operativo, pasos para reproducir el problema y registros relevantes.
