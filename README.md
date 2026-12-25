
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64

Adafruit_SSD1306 display(
  SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1
);

#define IR_PIN 2

int coinCount = 0;

// Most IR obstacle sensors are LOW when detected.
// Change to HIGH if your sensor works oppositely.
const int DETECTED = LOW;

bool coinDetected = false;

unsigned long lastCoinTime = 0;

// Prevent rapid duplicate counting
const unsigned long debounceTime = 250;

void showDisplay() {

  display.clearDisplay();

  display.setTextColor(SSD1306_WHITE);

  display.setTextSize(1);
  display.setCursor(15, 5);
  display.println("ONE RUPEE COIN");

  display.drawLine(0, 18, 128, 18, SSD1306_WHITE);

  display.setTextSize(2);
  display.setCursor(5, 26);
  display.print("Coins: ");
  display.println(coinCount);

  display.setTextSize(2);
  display.setCursor(5, 48);
  display.print("Rs: ");
  display.println(coinCount);

  display.display();
}

void setup() {

  Serial.begin(9600);

  pinMode(IR_PIN, INPUT);

  if (!display.begin(
    SSD1306_SWITCHCAPVCC, 0x3C
  )) {
    Serial.println("OLED ERROR");
    while (1);
  }

  display.clearDisplay();
  display.setTextColor(SSD1306_WHITE);

  showDisplay();

  Serial.println("IR COIN COUNTER STARTED");
}

void loop() {

  int sensorValue = digitalRead(IR_PIN);

  unsigned long currentTime = millis();

  // Detect coin entering sensor zone
  if (sensorValue == DETECTED &&
      !coinDetected &&
      currentTime - lastCoinTime >= debounceTime) {

    coinCount++;

    coinDetected = true;
    lastCoinTime = currentTime;

    Serial.print("Coin detected! Count: ");
    Serial.println(coinCount);

    showDisplay();
  }

  // Rearm only after coin leaves sensor zone
  if (sensorValue != DETECTED) {
    coinDetected = false;
  }
}
