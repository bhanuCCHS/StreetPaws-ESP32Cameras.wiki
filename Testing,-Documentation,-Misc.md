* Arduino IDE Download: https://www.arduino.cc/en/software/

* Arduino-ESP32 support: https://espressif.github.io/arduino-esp32/package_esp32_index.json

* Installation Videos: 
https://www.youtube.com/watch?v=RCtVxZnjPmY 
https://www.youtube.com/watch?v=hSr557hppwY&t=3s
(Connect to board _AI-Thinker ESP32-Cam before connecting to CameraWebServer through examples)




**Error Problems & Solutions:**

E (40) camera: Detected camera not supported.
E (40) camera: Camera probe failed with error 0x106(ESP_ERR_NOT_SUPPORTED)
Camera init failed with error 0x106 
(Encountered while setting up on Mac Mini)

- https://forum.arduino.cc/t/esp32-cam-not-supported/1432893

Fix for slow wifi connectivity and being able to connect to the web server: 
* While setting up on Mac and Windows encountered an issue in which it was taking a long time (several minutes) to connect to wifi and show the IP address. And when I finally was able to connect, I wasn't able to connect to the web server from the ip address it did give me. Since my mini pc is in a room with a very bad wifi signal moving the esp32 cam to a room with better signal did the trick to allow me to connect to the web server. Additionally troubleshooting steps that also might have worked/ would work if encountering this issue is to:

- Power the board using a 5V wall adapter instead of relying solely on the PC USB connection to prevent brownouts.
- Make sure the wifi connection broadcasts a 2.4 GHz (a dual 5ghz and 2.4 ghz network works too since that's what I'm connected to)
- Make sure you select the right camera module in your projects: #define CAMERA_MODEL_AI_THINKER (comment all the other)
- Check your router's wireless settings and disable AP or client isolation (my at&t router doesn't have this setting so wasn't a problem)
