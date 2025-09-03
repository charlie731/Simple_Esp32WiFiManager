# Simple_Esp32WiFiManager

Un gestor WiFi sencillo para ESP32 con portal cautivo y LittleFS.  
Permite configurar redes WiFi sin reprogramar el ESP32, utilizando un portal web alojado en LittleFS.

---

## 1) Primero necesitas la instalación del LittleFS Uploader 

La carpeta `data/` de tu sketch (HTML, CSS, JS, etc.) debe subirse a la memoria flash del ESP32 usando LittleFS. Para eso necesitamos el plugin **LittleFS Uploader**.

Tutorial con imágenes:  
[https://randomnerdtutorials.com/arduino-ide-2-install-esp32-littlefs/](https://randomnerdtutorials.com/arduino-ide-2-install-esp32-littlefs/)

## 2) Preparar la carpeta `data/`

Dentro del sketch donde usarás la librería, creá una carpeta llamada `data/` y colocá allí tus archivos HTML, CSS o JS:

```
MiSketch/
├─ MiSketch.ino
└─ data/
   ├─ wifimanager.html
```

Subí los archivos a la memoria del ESP32 usando **LittleFS Uploader**.


### Windows, Linux o macOS (Arduino IDE 2.x)

1. Descargá el archivo `.vsix` del plugin desde su página de releases.  
2. Buscá la carpeta de plugins del IDE:  
   - Windows: `C:\Users\<tu_usuario>\.arduinoIDE\plugins\`  
   - Linux/macOS: `~/.arduinoIDE/plugins/`  
3. Mové el `.vsix` dentro de esa carpeta.  
4. Reiniciá Arduino IDE.  
5. Abrí el **Command Palette**:  
   - Windows/Linux: `Ctrl+Shift+P`  
   - macOS: `⌘+Shift+P`  
6. Elegí: **Upload LittleFS to Pico/ESP8266/ESP32**.  
7. Cerrá el Serial Monitor antes de subir para evitar errores.  
8. El plugin subirá automáticamente la carpeta `data/` a la memoria LittleFS del ESP32.
