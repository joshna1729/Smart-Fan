Smart Fan Control PWA - README
------------------------------

Files included:
 - index.html
 - manifest.json
 - service-worker.js
 - icon-192.png
 - icon-512.png

Overview
--------
This Progressive Web App controls a smart fan via BLE (NUS UART service).
It is installable on desktop & Android (Chrome/Edge). iOS Safari lacks Web Bluetooth support.

Quick steps to host on GitHub Pages
-----------------------------------
1. Create a new GitHub repository (e.g., smart-fan-pwa).
2. Upload all files from this folder to the repository root.
3. Go to Settings -> Pages -> Source -> choose 'main' branch and root folder -> Save.
4. After a minute, your site will be available at:
   https://your-username.github.io/smart-fan-pwa/

Install on Desktop (Chrome/Edge)
--------------------------------
1. Open your site URL in Chrome/Edge.
2. Click the install icon in the address bar (a "plus/monitor" icon) or the browser menu -> Install.
3. A desktop icon will be created. Pin to taskbar/start menu if desired.

Install on Android
------------------
1. Open the site URL in Chrome on Android.
2. Tap the three-dot menu -> Add to Home screen.
3. The app will be installed and available as a shortcut/app.

ESP32 (Arduino) NUS UART BLE example
------------------------------------
// Use NimBLE-Arduino library for ESP32
#include <NimBLEDevice.h>
const int LED_PIN = 2;

#define NUS_SERVICE_UUID "6e400001-b5a3-f393-e0a9-e50e24dcca9e"
#define NUS_RX_CHAR_UUID "6e400002-b5a3-f393-e0a9-e50e24dcca9e"
#define NUS_TX_CHAR_UUID "6e400003-b5a3-f393-e0a9-e50e24dcca9e"

NimBLEServer* pServer = nullptr;
NimBLEService* pService = nullptr;
NimBLECharacteristic* pRx = nullptr;
NimBLECharacteristic* pTx = nullptr;

void setup() {
  Serial.begin(115200);
  pinMode(LED_PIN, OUTPUT);
  digitalWrite(LED_PIN, LOW);

  NimBLEDevice::init("ESP32-Fan");
  pServer = NimBLEDevice::createServer();
  pService = pServer->createService(NUS_SERVICE_UUID);
  pRx = pService->createCharacteristic(NUS_RX_CHAR_UUID, NIMBLE_PROPERTY::WRITE);
  pTx = pService->createCharacteristic(NUS_TX_CHAR_UUID, NIMBLE_PROPERTY::NOTIFY);

  pRx->setCallbacks(new class : public NimBLECharacteristicCallbacks {
    void onWrite(NimBLECharacteristic* chr) {
      std::string val = chr->getValue();
      if (val.length() > 0) {
        String s = String((char*)val.c_str());
        Serial.println(s);
        // Parse commands like POWER:ON, SPEED:3, MODE:AUTO
        // Add code to control your fan pins here.
      }
    }
  });

  pService->start();
  NimBLEAdvertising* pAdv = NimBLEDevice::getAdvertising();
  pAdv->addServiceUUID(NUS_SERVICE_UUID);
  pAdv->start();

  Serial.println("NUS BLE started");
}

void loop() {
  delay(1000);
}

Troubleshooting
---------------
- Ensure your site is served over HTTPS for Web Bluetooth to work on non-localhost.
- Use Chrome/Edge on Android or desktop for Web Bluetooth support.
- If device doesn't appear, ensure ESP32 is advertising the NUS service and not already connected.
