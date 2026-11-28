# Simulador 3D: Sistema de Control de Acceso con ESP32 DevKit V1

Simulador interactivo 3D completo en un solo archivo (`index.html`) desarrollado con **Three.js**, **OrbitControls**, **HTML5 Canvas** y la **Web Audio API**. Modela en tiempo real un sistema embebido de control de acceso físico con cableado punto a punto, telemetría lógica de pines GPIO, teclado matricial 4x4, lector RFID MFRC522, pantalla gráfica TFT 2.8" Shield y cerradura eléctrica activada por relé.

---

## 🛠️ Hardware Simulado en 3D

1. **Microcontrolador ESP32 DevKit V1 (30 pines)**:
   - Orientación vertical con puerto Micro-USB inferior.
   - Serigrafía fotorrealista de alta definición con cada uno de los 30 pines rotulados individualmente (`3V3`, `GND`, `VIN`, `D2`, `D4`, `D5`, `D12`, `D13`, `D14`, `D15`, `RX2/16`, `TX2/17`, `D18`, `D19`, `D21`, `D22`, `D23`, `D25`, `D26`, `D27`, `D32`, `D33`, `D34`, `D35`, etc.).
   - Pulsadores táctiles funcionales: **EN (Reset)** y **BOOT**.
   - LEDs indicadores de alimentación (`PWR`) y actividad de usuario (`D2`).

2. **Pantalla 2.8" TFT LCD Shield (Bus Paralelo 8 bits)**:
   - Lienzo dinámico `CanvasTexture` (640×480 px) con actualización en tiempo real:
     - Reloj digital en vivo (`HH:MM:SS`).
     - Máquina de estados: `REPOSO`, `INGRESANDO PIN`, `ACCESO CONCEDIDO`, `ACCESO DENEGADO`, `SISTEMA BLOQUEADO`.
     - Barra de progreso temporal de apertura.
     - Diagnóstico de bus de datos y estado de bobina.

3. **Teclado Matricial 4x4**:
   - 16 teclas físicas interactuables tanto en el modelo 3D como en el HUD lateral.
   - Teclas `*` (borrar) y `#` (validar entrada).
   - Generador acústico de tonos DTMF vía Web Audio API.

4. **Lector RFID MFRC522**:
   - Módulo SPI a 13.56 MHz con bobina grabada.
   - 2 tarjetas simuladas con animación de aproximación cinemática:
     - **Tarjeta Autorizada (Master)**: UID `7A:C3:9B:12`.
     - **Tarjeta No Autorizada**: UID `44:F1:8A:90`.

5. **Módulo Relé de 1 Canal (5V) & Chapa Eléctrica (12V DC)**:
   - Cubo Songle (`SRD-05VDC-SL-C`) con borneras `NO`, `COM`, `NC` y LED de activación.
   - Fuente externa de 12V DC conectada en circuito serie.
   - **Chapa Eléctrica (Solenoid Strike)**: Pestillo mecánico móvil que se retrae físicamente 12 mm con sonido de solenoide y temporizador configurable (4 segundos por defecto).

---

## 🔌 Tabla de Mapeo de Pines y Cableado 3D

| Grupo | Señal / Función | Pin Módulo | Pin ESP32 DevKit V1 | Color Cable 3D |
| :--- | :--- | :--- | :--- | :--- |
| **Alimentación** | TFT 5V VCC | Shield `5V` | ESP32 `VIN` | Rojo |
| | TFT GND | Shield `GND` | ESP32 `GND` | Negro |
| | TFT LCD_RD | Shield `LCD_RD` | ESP32 `3V3` | Blanco |
| | RFID 3.3V VCC | MFRC522 `3V3` | ESP32 `3V3` | Rojo |
| | RFID GND | MFRC522 `GND` | ESP32 `GND` | Negro |
| | Relé VCC | Relé `VCC` | ESP32 `VIN` | Rojo |
| | Relé GND | Relé `GND` | ESP32 `GND` | Negro |
| **TFT 2.8" Shield** | LCD_RST | Shield `LCD_RST` | ESP32 `D4` (GPIO 4) | Rosa |
| | LCD_CS | Shield `LCD_CS` | ESP32 `D5` (GPIO 5) | Marrón |
| | LCD_RS | Shield `LCD_RS` | ESP32 `D2` (GPIO 2) | Gris |
| | LCD_WR | Shield `LCD_WR` | ESP32 `D15` (GPIO 15) | Naranja |
| | LCD_D0 | Shield `LCD_D0` | ESP32 `D12` (GPIO 12) | Azul Claro |
| | LCD_D1 | Shield `LCD_D1` | ESP32 `D13` (GPIO 13) | Azul Oscuro |
| | LCD_D2 | Shield `LCD_D2` | ESP32 `D26` (GPIO 26) | Verde Claro |
| | LCD_D3 | Shield `LCD_D3` | ESP32 `D25` (GPIO 25) | Verde Oscuro |
| | LCD_D4 | Shield `LCD_D4` | ESP32 `TX2` (GPIO 17) | Amarillo |
| | LCD_D5 | Shield `LCD_D5` | ESP32 `RX2` (GPIO 16) | Naranja Claro |
| | LCD_D6 | Shield `LCD_D6` | ESP32 `D27` (GPIO 27) | Violeta |
| | LCD_D7 | Shield `LCD_D7` | ESP32 `D14` (GPIO 14) | Gris Oscuro |
| **Lector RFID** | SDA / SS | MFRC522 `SDA` | ESP32 `D21` (GPIO 21) | Verde |
| | SCK | MFRC522 `SCK` | ESP32 `D18` (GPIO 18) | Azul |
| | MOSI | MFRC522 `MOSI` | ESP32 `D23` (GPIO 23) | Amarillo |
| | MISO | MFRC522 `MISO` | ESP32 `D19` (GPIO 19) | Blanco |
| | RST | MFRC522 `RST` | ESP32 `D22` (GPIO 22) | Naranja |
| **Teclado 4x4** | Filas R1..R4 | Keypad `R1..R4` | ESP32 `D32`, `D33`, `D34`, `D35` | Gris / Violeta |
| | Columnas C3, C4 | Keypad `C3`, `C4` | ESP32 `VP` (GPIO 36), `VN` (GPIO 39) | Cian / Azul |
| **Relé y Chapa** | Control Lógico | Relé `IN` | ESP32 `TX0` (GPIO 1) | Cian |
| | Alimentación 12V | Fuente `12V (+)` | Relé `COM` | Rojo Grueso |
| | Conmutación | Relé `NO` | Chapa `(+)` | Rojo Grueso |
| | Retorno Masa | Chapa `(-)` | Fuente `12V (-)` | Negro Grueso |

---

## 🚀 Cómo Ejecutar

No requiere Node.js, compilación ni instalación de paquetes adicionales:
1. Clona o descarga este repositorio.
2. Abre directamente `index.html` en tu navegador web favorito (Chrome, Edge, Firefox, Safari).
3. Opcionalmente, puedes activar **GitHub Pages** en la configuración del repositorio para tenerlo publicado online como demo en vivo.

---

## 💻 Controles y Funcionalidades

- **Cámara 3D**:
  - Clic izquierdo + arrastrar: Rotación orbital.
  - Clic derecho + arrastrar: Desplazamiento (Pan).
  - Rueda del ratón: Zoom.
  - Presets de cámara en el encabezado: *Órbita, ESP32, TFT, Teclado, RFID, Chapa/Relé, Cenital*.
- **Filtro de Cables**:
  - Filtra por categorías (*Alimentación, TFT, RFID, Teclado, Relé*) o activa/desactiva la visibilidad total.
- **Monitor Serial (115200 baud)**:
  - Registro de cambios lógicos en pines GPIO.
  - Consola interactiva con comandos: `help`, `unlock`, `lock`, `pin [nuevo_pin]`, `uid [nuevo_uid]`, `status`, `reboot`, `clear`.
- **Seguridad**:
  - Máximo 3 intentos fallidos antes de activar el bloqueo de seguridad durante 10 segundos con alarma acústica.

---

## ☁️ Integración con Firebase Realtime Database

El simulador incorpora soporte nativo para **Firebase Realtime Database** directamente desde el navegador, permitiendo:

1. **Gestión de Usuarios en Tiempo Real (`/usuarios_autorizados`)**:
   - Validación dinámica de credenciales (Nombre, Rol, PIN y RFID UID).
   - Agregar nuevos usuarios o revocar acceso en caliente sin reiniciar la aplicación.

2. **Auditoría de Accesos Cloud (`/logs_acceso`)**:
   - Cada intento (exitoso, denegado o bloqueo de seguridad) se sube inmediatamente con fecha, hora, método y credencial.

3. **Control Remoto IoT (`/control_remoto`)**:
   - Permite accionar la cerradura eléctrica a distancia enviando el comando `ABRIR` desde la nube.

4. **Modo Dual (Nube / Simulación Local)**:
   - Si no introduces credenciales de Firebase, el sistema funciona de forma idéntica en modo de **Simulación Local Reactiva** con almacenamiento en `localStorage`.
   - Al introducir tus credenciales (`apiKey`, `databaseURL`, `projectId`), se conecta automáticamente a tu base de datos de Google Firebase.
