#include "linduino.hpp"

// LIN interface en Serial1 (Mega: RX1 = pin 19, TX1 = pin 18)
#define LIN_TX 18         // TX Pin
#define LIN_RX 19         // RX Pin
#define LIN_CS 2          // CS pin, active high
#define LIN_BAUD 1000     // Baudrate, LIN can be 1-20 Kbaud

LIN lin(Serial1, LIN_RX, LIN_CS, LIN_TX);

const byte ledPin = LED_BUILTIN;

void imprimirDatos(int id, const byte *datos, int n) {
  Serial.print("ID 0x");
  if (id < 0x10) Serial.print('0');
  Serial.print(id, HEX);
  Serial.print("  Datos:");
  for (int i = 0; i < n; i++) {
    Serial.print(' ');
    if (datos[i] < 0x10) Serial.print('0');
    Serial.print(datos[i], HEX);
  }
  Serial.println();
}

void setup() {
  pinMode(ledPin, OUTPUT);

  Serial.begin(115200);              // USB al PC
  while (!Serial) {}                 // espera al monitor serie (placas con USB nativo)
  Serial.println("Esclavo LIN listo");

  lin.begin(LIN_BAUD, LIN_NODE);
}

void loop() {
  if (lin.available()) {
    int id = lin.readID();

    if (id > 0) {
      switch (id) {
        // Añade aquí tus IDs (0-63 o 0x00-0x3F)
        case 1: {
          byte arr[8];
          if (lin.waitForData(1)) {
            int8_t inBytes = lin.readData(arr, 1);
            if (inBytes >= 1) {
              digitalWrite(ledPin, arr[0]);
              imprimirDatos(id, arr, inBytes);
            }
          } else {
            Serial.println("ID 0x01: sin datos (timeout)");
          }
          break;
        }

        default:
          // ID al que no estamos suscritos: solo lo mostramos
          Serial.print("ID 0x");
          if (id < 0x10) Serial.print('0');
          Serial.print(id, HEX);
          Serial.println("  (no suscrito)");
          break;
      }
    } else {
      Serial.print("Error de cabecera LIN: ");
      Serial.println(id);
    }
  }
}
