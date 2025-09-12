# Leeme y sigue los paso para usar "Simple_Esp32WiFiManager"

 **Simple_Esp32WiFiManager**
Es un gestor WiFi para ESP32 que permite configurar redes inalámbricas sin necesidad de reprogramar el dispositivo, mediante un portal web alojado en LittleFS.

---

## 1) Lo Primero de todo, necesitamos la Instalación del "LittleFS Uploader" 

Para subir los archivos de la carpeta `data/` (HTML, CSS, JS, etc.) a la memoria flash del ESP32, necesitas el plugin **LittleFS Uploader**.

Tutorial detallado con imágenes: [Random Nerd Tutorials](https://randomnerdtutorials.com/arduino-ide-2-install-esp32-littlefs/)

### Pasos para Windows, Linux o macOS (Arduino IDE 2.x)

1. Descargá el archivo `.vsix` del plugin desde la página del tutorial de [Random Nerd Tutorials]
2. **Windows:** Localizá la carpeta de plugins de Arduino IDE.
   * Windows: `C:\Users\<tu_usuario>\.arduinoIDE\plugins\`
3. Mové el archivo `.vsix` a esa carpeta.
4. Reiniciá Arduino IDE.
5. Abrí el **Command Palette**:
   * Windows/Linux: `Ctrl+Shift+P`
6. Seleccioná **Upload LittleFS to Pico/ESP8266/ESP32**.
7. Cerrá el Serial Monitor antes de subir para evitar conflictos.
8. El plugin subirá automáticamente todos los archivos de la carpeta `data/` a la memoria LittleFS del ESP32.



11. Descargá el archivo `.vsix` del plugin desde la página del tutorial de [Random Nerd Tutorials]
22. **Linux/macOS:** Localizá la carpeta de plugins de Arduino IDE.
   * Linux/macOS: `~/.arduinoIDE/plugins/`
33. Mové el archivo `.vsix` a esa carpeta.
44. Reiniciá Arduino IDE.
55. Abrí el **Command Palette**:   
   * macOS: `⌘+Shift+P`
66. Seleccioná **Upload LittleFS to Pico/ESP8266/ESP32**.
77. Cerrá el Serial Monitor antes de subir para evitar conflictos.
88. El plugin subirá automáticamente todos los archivos de la carpeta `data/` a la memoria LittleFS del ESP32.

---

## 2) Despues instalamos las librerías para trabajar con la carpeta "data" que despues crearemos. 

Installing Libraries
Async Web Server Libraries
We’ll build the web server using the following libraries:

ESPAsyncWebServer by ESP32Async
AsyncTCP by ESP32Async
1. Instala las liberias desde Arduino: 
**Async TCP Library for ESP32** AsyncTCP -> **by ESP32 Async** (#include <AsyncTCP.h>)
**Async Web Server for ESP32** ESPAsyncWebServer -> **by ESP32 Async** (#include <ESPAsyncWebServer.h>) 

2. Ó descarga desde los repositorios e instala el archivo .zip
  **Async TCP Library for ESP32**
  https://github.com/ESP32Async/AsyncTCP.git
  `https://github.com/ESP32Async/AsyncTCP/archive/refs/heads/main.zip`.
  **Async Web Server for ESP32**
  https://github.com/ESP32Async/ESPAsyncWebServer.git
  `https://github.com/ESP32Async/ESPAsyncWebServer/archive/refs/heads/main.zip`.


3. Reiniciá Arduino IDE para que reconozca la nueva librería.

---

## 3) Preparar la carpeta `data/`

Dentro de **"Sketch"** en la barra de Arduino ide, dirigete a "Mostrar carpeta de Sketch", crea una carpeta llamada `data/` y colocá allí tus archivos HTML, CSS o JS:

```
MiSketch/
├─ MiSketch.ino
└─ data/
   ├─ wifimanager.html
   └─ index.html
```

Sube los archivos a la memoria del ESP32 usando **LittleFS Uploader**. siguiendo los pasos del punto 1.

Estos son los archivos... que tienen que estar dentro de la carpeta "data"

### wifimanager.html ###
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>WiFi Manager ESP32</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      text-align: center;
      background: #f4f4f9;
      margin: 0;
      padding: 0;
    }
    h2 {
      background: #4CAF50;
      color: white;
      padding: 15px;
      margin: 0;
    }
    form {
      background: white;
      padding: 20px;
      margin: 20px auto;
      width: 90%;
      max-width: 420px;
      border-radius: 10px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.2);
    }
    label {
      display: block;
      margin: 10px 0 5px;
      text-align: left;
    }
    input, select {
      width: 100%;
      padding: 10px;
      margin-bottom: 15px;
      border: 1px solid #ccc;
      border-radius: 5px;
    }
    button {
      background: #4CAF50;
      color: white;
      border: none;
      padding: 12px;
      width: 100%;
      border-radius: 5px;
      font-size: 16px;
      cursor: pointer;
    }
    button:hover {
      background: #45a049;
    }
    .ip-fields {
      display: none;
    }
  </style>
  <script>
    function toggleIPMode() {
      let mode = document.getElementById("ipmode").value;
      let fields = document.getElementById("ip-fields");
      if (mode === "static") {
        fields.style.display = "block";
      } else {
        fields.style.display = "none";
      }
    }
  </script>
</head>
<body>
  <h2>Configuración WiFi ESP32</h2>
  <form action="/" method="POST">
    <label for="ssid">SSID:</label>
    <input type="text" id="ssid" name="ssid" required>

    <label for="pass">Contraseña:</label>
    <input type="password" id="pass" name="pass">

    <label for="ipmode">Modo de IP:</label>
    <select id="ipmode" name="ipmode" onchange="toggleIPMode()">
      <option value="dhcp">Automática (DHCP)</option>
      <option value="static">Fija (Manual)</option>
    </select>

    <div id="ip-fields" class="ip-fields">
      <label for="ip">IP estática:</label>
      <input type="text" id="ip" name="ip" placeholder="Ej: 192.168.1.50">

      <label for="gateway">Gateway:</label>
      <input type="text" id="gateway" name="gateway" placeholder="Ej: 192.168.1.1">
    </div>

    <button type="submit">Guardar y Reiniciar</button>
  </form>
</body>
</html>



### index.html ###
<!DOCTYPE html>
<html>
  <head>
    <title>ESP WEB SERVER</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="stylesheet" type="text/css" href="style.css">
    <link rel="icon" type="image/png" href="favicon.png">
    <link rel="stylesheet" href="https://use.fontawesome.com/releases/v5.7.2/css/all.css" integrity="sha384-fnmOCqbTlWIlj8LyTjo7mOUStjsKC4pOpQbqyi7RrhN7udi9RwhKkMHpvLbHG9Sr" crossorigin="anonymous">
  </head>
  <body>
    <div class="topnav">
      <h1>ESP WEB SERVER</h1>
    </div>
    <div class="content">
      <div class="card-grid">
        <div class="card">
          <p class="card-title"><i class="fas fa-lightbulb"></i> GPIO 2</p>
          <p>
            <a href="on"><button class="button-on">ON</button></a>
            <a href="off"><button class="button-off">OFF</button></a>
          </p>
          <p class="state">State: %STATE%</p>
        </div>
      </div>
    </div>
  </body>
</html>

---

## 4) Uso básico

```cpp
#include <Arduino.h>
#include "Simple_Esp32WiFiManager.h"

void setup() {
  Serial.begin(115200);
  startWiFiManager();   // 🔹 se encarga de todo el manejo WiFi
}

void loop() {
  // Acá tu lógica principal, ya con WiFi funcionando
    if (WiFi.status() == WL_CONNECTED)
   {   
    Serial.print("Conectado !!!");
    delay(2000);

    //Pon aqui Tu codigo ya que Estas conectado a WIFI...
    //

   } 
  else
   {
    Serial.println("⚠️ No hay conexión WiFi...");
    delay(2000);
   }
}
```

* Si hay WiFi guardada → conecta automáticamente.
* Si no hay WiFi guardada o falla → crea un Access Point con el nombre configurado y un portal web para ingresar SSID y contraseña.
* Una vez guardada la configuración, reiniciá el ESP32 y se conectará automáticamente.

---

## 5) Ejemplo incluido

* Carpeta `examples/basic/` → ejemplo mínimo usando la librería.
* Carpeta `examples/horaNTP/` → ejemplo Mostrando la Hora.
* Carpeta `examples/ledWebserver/` → ejemplo usando index.html creando WebServer para encender un led.
---

## 6) Enlaces útiles

* Tutorial LittleFS Uploader: [Random Nerd Tutorials](https://randomnerdtutorials.com/arduino-ide-2-install-esp32-littlefs/)

* Tutorial ESP32 Web Server using LittleFS Filesystem (serve files from filesystem)
https://randomnerdtutorials.com/esp32-web-server-littlefs/#more-170074

---

### Info

Carlos Jimeno Lorenzo
