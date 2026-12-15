// กำหนดขา Water Sensor
const int SENSOR_POWER_PIN = 25;
const int SENSOR_SIGNAL_PIN = 34;

// กำหนดขา LED 3 สี
const int LED_GREEN = 18;
const int LED_YELLOW = 19;
const int LED_RED = 21;

// ค่า Calibrate (ปรับแก้ตามค่าจริงที่วัดได้)
int minWaterValue = 0;     // ค่าตอนเซ็นเซอร์แห้ง
int maxWaterValue = 2600;  // ค่าตอนจุ่มน้ำถึงขีดสูงสุด

void setup() {
  Serial.begin(115200);

  // ตั้งค่าขา Water Sensor
  pinMode(SENSOR_POWER_PIN, OUTPUT);
  digitalWrite(SENSOR_POWER_PIN, LOW);

  // ตั้งค่าขา LED เป็น OUTPUT
  pinMode(LED_GREEN, OUTPUT);
  pinMode(LED_YELLOW, OUTPUT);
  pinMode(LED_RED, OUTPUT);
}

void loop() {
  // 1. เปิดไฟเลี้ยงและอ่านค่าเซ็นเซอร์
  digitalWrite(SENSOR_POWER_PIN, HIGH);
  delay(10);
  int rawValue = analogRead(SENSOR_SIGNAL_PIN);
  digitalWrite(SENSOR_POWER_PIN, LOW);  // ปิดไฟเลี้ยงเพื่อลดการเกิดออกซิเดชัน (สนิม)

  // 2. แปลงค่าเป็นเปอร์เซ็นต์ (0 - 100%)
  int waterLevel = map(rawValue, minWaterValue, maxWaterValue, 0, 100);
  waterLevel = constrain(waterLevel, 0, 100);

  // แสดงผลผ่าน Serial Monitor
  Serial.print("Raw Value: ");
  Serial.print(rawValue);
  Serial.print(" | Water Level: ");
  Serial.print(waterLevel);
  Serial.println("%");

  // 3. ควบคุมไฟ LED 3 สีตามระดับน้ำ
  if (waterLevel < 30) {
    // ระดับน้ำต่ำ (ไฟสีเขียวติด)
    digitalWrite(LED_GREEN, HIGH);
    digitalWrite(LED_YELLOW, LOW);
    digitalWrite(LED_RED, LOW);
  } else if (waterLevel < 70) {
    // ระดับน้ำปานกลาง (ไฟสีเหลืองติด)
    digitalWrite(LED_GREEN, LOW);
    digitalWrite(LED_YELLOW, HIGH);
    digitalWrite(LED_RED, LOW);
  } else {
    // ระดับน้ำสูง (ไฟสีแดงติด)
    digitalWrite(LED_GREEN, LOW);
    digitalWrite(LED_YELLOW, LOW);
    digitalWrite(LED_RED, HIGH);
  }

  delay(1000);  // หน่วงเวลา 1 วินาทีก่อนอ่านค่ารอบถัดไป
}

