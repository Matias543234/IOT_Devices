# Activity - Debugging

Each task below gives you buggy code for a circuit you build first. Compile it and watch it fail or misbehave. Then find and fix the bugs **one at a time**, recompiling after each fix, rather than rewriting the file from scratch. Don't just copy a fixed pattern from memory: use the Arduino IDE's error message, the line it names, and `Serial.print()` tracing to locate each bug.

> **Schematics:** for every task that has a circuit (Tasks 1-7), draw the schematic **before** you build it, using [Circuit Studio](https://circuit-studio.pages.dev/).
> - Include **every component** in that task's Components list, with the ESP32-S3 board.
> - **The GPIO pins are assigned for you.** Each task's **Assigned pins** table matches the pin constants in its code. Use exactly those pins on your schematic and in Wokwi, or the code won't work with your circuit.
> - Show the resistors, and connect every ground to GND.
> - When it's finished, use **Export → Schematic image** to save a picture and **Export → Share link** to get a link, and paste both into the Schematic box in each task.

## Task 1 - Parameterised Blink Function (Compile Errors)

**Scenario:**

A workshop bench needs two LEDs to flash different patterns, one fast and one slow, from one reusable function. The code below was meant to do this but won't compile. Even once it compiles, the two LEDs don't behave as intended.

**Components:**

- ESP32-S3 development board
- 2x LED
- 2x 220 Ω resistor
- Jumper wires

> **Schematic:**
>
>[Finished Schematic](https://circuit-studio.pages.dev/#p=zlZRbj5swEIX_SjTPZmUDCcFv1W61inrZqN2-tIoiLg7ryNisbTZNovz3yiQVkEKqfYQZn2_m-MARNkqXiQUKXFkv4zqrufWMrXOuAMEb04YrCZQgkEnJgMKX_WShnieXVkCQaZZYlgMFH_szjxCPhM94TnFIw_iOhPOfgKCu8l6T7-HZMw6pH1KC7-I4ck2pSnS-cE3MVIHvmcCreObmyFRZKcmkNUB_HYG7nh8EENh95YZqTgKC30AJxgj2QGcYgVYWKEYgkpQJoPA9mCwX90-AoNKqMkCPp3HqCV1A2drE-1RvipYn2IUWzc60EA_gPn98IB0WZEooDRQ0y-GEYCN4BXSTCMM6LItfOE6zlqWZ4cYqfQZOwzMwiAeA33o49VIaoGSKR1lBFOUq6bAKedlrPr3ey486oMevD37fxWGArG1ZNl6NGRf4w8b57zbuNd4KvzD_NS4YMs5_n3Em1qXsBuIf49q9ro0j48atEOy4Zp2Q79ZZfTgUbAYIksaKq5BU7pNypqRttY2rq35w1b_8NtW79at8C6TY9ZX7Zz9dKbeBcdXlmPKcZJYL0Vdu72do5jYpN2dm5a4gm7Kv3D97PXN7Vzdn3gZFJvjhls-kp9z8f9zrx-XiKRyTlSqMcqxuWXFDdtqXXSHIamNVea9yBlTWQriyLIBCovOaSwcSPNWJ5k2MVgjSRrpKtL0kbluXFdPNw-n0Bw)
>
>Activity 1: Parameterised Blink Function Schematic:
>
>![ESP32-S3 connected to two LEDs through separate 220-ohm resistors, with LED 1 on GPIO 4 and LED 2 on GPIO 5. Both LED cathodes are connected to GND](image.png)
> <details><summary>Schematic link</summary>
>
> [Open the example schematic in Circuit Studio]()
>
> </details>
>
> **Assigned pins** (use exactly these GPIOs on your schematic, in Wokwi and in the code; they match the pin constants in the code below):
>
> | Connection | Pin type | GPIO |
> |---|---|---|
> | LED 1 (through a 220 Ω resistor; LED cathode → GND) | Digital output | GPIO 4 |
> | LED 2 (through a 220 Ω resistor; LED cathode → GND) | Digital output | GPIO 5 |

**Buggy code (find and fix 4 bugs):**
```cpp
int ledPin1 = 4
int ledPin2 = 5;

void blink_led(int pin, int times, int onTime) {
  for (int i = 0; i < times; i++) {
    digitalWrite(pin, HIGH);
    delay(onTime);
    digitalWrite(pin, LOW);
    delay(onTime);
  }
}

voit setup() {
  pinMode(ledPin1, OUTPUT);
  blink_led(ledPin1, 6, 150);
  blink_led(ledPin2, 6, 150);
}

void loop() {
}

```

**Corrected Version: https://wokwi.com/projects/482631951959708673**

**Intended behaviour:** at startup, LED 1 blinks 6 times fast (150 ms), then LED 2 blinks 6 times noticeably slower.


**Check yourself:**
- [ ] Schematic drawn in Circuit Studio with every listed component and the assigned pins, with the image and share link pasted in the Schematic box
- [ ] The sketch compiles with no red errors
- [ ] Both LEDs are set to `OUTPUT` before either is written to
- [ ] LED 1 and LED 2 visibly blink at two different speeds
- [ ] `blink_led()` itself was not rewritten; only the bugs around it were fixed

---

## Task 2 - Debounced Toggle Button (Logic Errors)

**Scenario:**

A bench light should toggle on or off with a single press. The code below toggles several times per press, and sometimes doesn't respond at all.

**Components:**

- ESP32-S3 development board
- 1x push button (`INPUT_PULLUP`)
- 1x LED
- 1x 220 Ω resistor
- Jumper wires

> **Schematic:**
>
>[Finished Schematic](https://circuit-studio.pages.dev/#p=zfZPLbtswEEV_JZg1FZB6OeGuTYrAaJsErbtpYQSURDlMKZHlI65j-N8LOiokGZKX0ozuuXdmtIdamYY5oCCUi0phSi9cZJ2vhAIEr9xYoVqgBEHLGg4Uvu4ulmp10bUCgtJw5ngFFGIc5xEhEUlX-IrilKbXlyS9-gkIvK5GTXGE8xVOaZZTEl-m10loKhQz1TI0cauTOLJJpEUZfJSq0arlrbNAf-1BhJ4fBBC4nQ6mjl8Cgr9ACcYIdkBzjMAoBxQjkKzgEih8Ty4elzcPgEAbpS3Q_WGeekAdqHyy17vC1JueJ3lHW-TvNDKF-_LplgxYUCqpDFAwvIIDgloKDbRm0vIBy-FngYuyZxluhXXKvAOztAMuJoDfRjj13FigJMOzrGSxqBQbsDZtl-sqO80VLwagu_vbeDzFaYAUdSYKNViUd0614yhJMhHl4-p-cnaFZOXvUPAytInWRV7PT7NJvbTcTCTMk46eziUk8wnXCLbC8ME1bp9K__a24TkgYEfDJ9vU4faD0aKv9ncVqh9C9T-_P7_t05_2NWnldqw8_vbziXK_2VB9nFPeNdvM6XSs3C9tynM_0bPKFS5Klvpz0yAj5ePvHF7fPS4fCJ7T5aJ-yWp5zvEZ3XQsu0ZQeutUc6MqDrT1UoZyuwEKzFRetEFTisIwI47bXiMojtKaGdcdxotvNDfHh8PhHw)
>
>Activity 2: Debounced Toggle Button Schematic:
>
>![ESP32-S3 connected to a push button on GPIO 4 using INPUT_PULLUP and an LED on GPIO 10 through a 220-ohm resistor, with the button and LED cathode connected to GND](image-1.png)
> <details><summary>Schematic link</summary>
>
> [Open the example schematic in Circuit Studio]()
>
> </details>
>
> **Assigned pins** (use exactly these GPIOs on your schematic, in Wokwi and in the code; they match the pin constants in the code below):
>
> | Connection | Pin type | GPIO |
> |---|---|---|
> | Toggle button (other leg → GND; uses `INPUT_PULLUP`) | Digital input | GPIO 4 |
> | LED (through a 220 Ω resistor; LED cathode → GND) | Digital output | GPIO 10 |

**Buggy code (find and fix 3 bugs):**
```cpp
const int buttonPin = 4;
const int ledPin = 10;
bool ledOn = false;

void setup() {
  pinMode(buttonPin, INPUT);
  pinMode(ledPin, OUTPUT);
}

void loop() {
  if (digitalRead(buttonPin) == HIGH) {
    ledOn = !ledOn;
    digitalWrite(ledPin, ledOn);
  }
}
```
**Corrected Version: https://wokwi.com/projects/482633958354538497**

**Intended behaviour:** the LED toggles exactly once per physical press, using settle-time debouncing (`lastButtonReading`/`buttonState`/`debounceStart`, `DEBOUNCE_TIME = 40`) instead of the raw read shown above.



**Check yourself:**
- [ ] Schematic drawn in Circuit Studio with every listed component and the assigned pins, with the image and share link pasted in the Schematic box
- [ ] `INPUT_PULLUP` is used, and a press is read as `LOW`
- [ ] The LED toggles exactly once per physical press, not several times from bounce
- [ ] Settle-time debouncing (`lastButtonReading`/`buttonState`/`debounceStart`) controls the toggle, not a raw `digitalRead()` check
- [ ] Holding the button down does not keep toggling the LED

---

## Task 3 - Armed PIR Alert (Blocking and Boolean-Logic Errors)

**Scenario:**

A security node should sound an alert only when motion is detected **and** the system is armed. The code below fires on either condition alone, keeps retriggering while motion continues, and ignores the arm button while the buzzer sounds.

**Components:**

- ESP32-S3 development board
- 1x PIR sensor
- 1x push button (`INPUT_PULLUP`) for arm/disarm
- 1x LED
- 1x 220 Ω resistor
- Passive buzzer
- Jumper wires

> **Schematic:**
>
>[Finished Schematic](https://circuit-studio.pages.dev/#p=zjZTbbuIwEEB_pZrnUNm5cPHblq4qtLsUdWkfuqoqx3HAkMSp4ySFin9fmYJCoiTiEWZ8zszE4y8IpYqpBgJC6gETiuVCDzKdB0KCBQVXmZAJEGxBQmMOBP7sbmZyeXNKBQuY4lTzAAjYyB4OMB5gd4nGBLnEndxid_wKFuRpUEuyB2i4RB5xRgSNbzGyTZIvqQpmJolnqWMPMmeQCmbqYDJOZcITnQH59wXC5DxjsEDvUlPU8SRY8AkEI2TBDsgQWaCkBoIsiKjPIyDw17lZzKaPYEGqZJoB-Tp0Ww_WScTes8nOV-Gq8kX8ZBufbLhN9_vnPb5wAZORVEBA8QAOFoSRSIGENMr4hUujtUA-q1yKZyLTUn0LPfckHLUIn2o6uY4zINhDnS5nNAokvXCtknNfk2Zf9uhC9DC_t-tTbBdEIvSELy8-VK61TOqteKillbvlvHV2fkTZ1gTyyKSJRA_ytHuasZtHGVctHQ6dkx13dYiv6TC2P_YjVVaCVDS-lDNuaW8xe7oKj6izsT-zCl8w5hXfAnfUFNQ68F6uMvgTl4pQtEzozHftM39SH5BzDd-jCQ137PIK7Pe8MSN73Ka4e61dga1IDJIyLQre_cmTNMd-Hvc05KCOhtzuht4sKIXiF-9P-c7y_X7Fh2ABPV7Rxv6m5rUzdfpVtHpJTPSHiZ791YNTvn8khZNEZZ1cP_urQa522UQXXeRdXHo6devkak3baq52qJccIJ9RN--bBq6Rjw-4-fthMXvEqIvLRbjxwqiv4h6u24UtKBfeGtex1Tab8y_TaWMU1Tr2jiLeZiwZ7_vYD_P7BrtaxF52wYMVKrZ97MfnZfdAvC4wXX_yTanr4Gp7zfl5o-Rq1XpLLj9GO5ynfeRFd8HDOvbNApZnWsZTGXAgSR5FJpyszNOgglwk5lZEwldUieO-vlngH9EpVfq02ps8Trk6_jgc_gM)
>
>Activity 3: Armed PIR Alert Schematic:
>
>![ESP32-S3 connected to a PIR sensor on GPIO 3, an arm/disarm button on GPIO 4, an LED through a 220-ohm resistor on GPIO 10, and a passive buzzer on GPIO 6. All components share GND](image-2.png)
> <details><summary>Schematic link</summary>
>
> [Open the example schematic in Circuit Studio]()
>
> </details>
>
> **Assigned pins** (use exactly these GPIOs on your schematic, in Wokwi and in the code; they match the pin constants in the code below):
>
> | Connection | Pin type | GPIO |
> |---|---|---|
> | PIR sensor OUT (PIR VCC → 3V3, GND → GND) | Digital input | GPIO 5 |
> | Arm/disarm button (other leg → GND; uses `INPUT_PULLUP`) | Digital input | GPIO 4 |
> | LED (through a 220 Ω resistor; LED cathode → GND) | Digital output | GPIO 10 |
> | Passive buzzer + (buzzer − → GND) | Digital output (`tone()`) | GPIO 6 |

**Buggy code (find and fix 4 bugs):**
```cpp
const int pirPin = 5;
const int armPin = 4;
const int ledPin = 10;
const int buzzerPin = 6;

bool armed = true;

void setup() {
  pinMode(pirPin, INPUT);
  pinMode(armPin, INPUT_PULLUP);
  pinMode(ledPin, OUTPUT);
  pinMode(buzzerPin, OUTPUT);
}

void loop() {
  bool motionNow = digitalRead(pirPin) == HIGH;

  if (armed || motionNow) {
    digitalWrite(ledPin, HIGH);
    digitalWrite(buzzerPin, HIGH);
    delay(300);
    digitalWrite(buzzerPin, LOW);
    digitalWrite(ledPin, LOW);
  }
}
```
The arm/disarm button is wired but not read anywhere yet. That's expected: wiring it into the code is part of the fix.

**Corrected Version: https://wokwi.com/projects/482638722647213057**

**Intended behaviour:** pressing the (debounced) arm button toggles `armed`. The alert fires only on a new PIR motion edge while `armed` is `true`. The alert is timed with `millis()`, not `delay()`, so the arm button keeps responding the whole time.

>


**Check yourself:**
- [ ] Schematic drawn in Circuit Studio with every listed component and the assigned pins, with the image and share link pasted in the Schematic box
- [ ] The alert needs **both** `armed` **and** a new motion edge, not either one alone
- [ ] Motion is edge-detected (`motionNow && !lastMotionState`), so it doesn't retrigger on every pass while it stays high
- [ ] The alert is timed with `millis()`, never `delay()`
- [ ] The arm button toggles `armed` and still responds while an alert is sounding

---

## Task 4 - Single-Pass Min/Max/Average Scan (Type and Bounds Errors)

**Scenario:**

A workshop wants the minimum, maximum and average of ten potentiometer readings, worked out in a single pass. The code below writes outside the array, and its statistics are wrong even when it doesn't crash.

**Components:**

- ESP32-S3 development board
- Potentiometer
- Jumper wires

> **Schematic:**
>
>[Finished Schematic](https://circuit-studio.pages.dev/#p=zfZJdb9owGIX_CjrXTmXjkIFvO6niogNpbJM2IRQch3pNYs92oBTx3yenVIGKcpm8x-c578cBpXF1HiCgTUikdrLVIfGhLbQBwVY5r00DwQiavFYQeNwPpmYxOElBIJ3KgyogMKTDLGEsYemCjgVNRTq5Y-n4NwhaW1yIhgnNFjQTKRM8uxuOvkTR2uSumEaR8pYPE88Tq2XMIU1tTaOa4CH-HKCj5gcDQdjbGKp7CYIXCEYpwR4iowTOBAhKUOVrVUHgOx_Mp_czEFhnrIc4HD-nHskJJFfj2k6ySdHzrAmqCdrUKij3xh3xNy4fv4MnZ-T5bMHOsDBPte-yUnokKCttIcq88uqM6qxUu80ZdSsl3_ITLj3h2JU--U_OLpu8Tth4s3mlWU_YNMWlfTq6Yv_w7esN-yXBTjt1tqndau_1v0kRryWP3csPU7UQYIi76Kt997E6j9V3fr-a3eqpHO2ey9dbzr8unLuzib8f5tMZ-8z2ZV3WLK9u2fIPgfthXgm8JJCtD6a-N4WCaNqqiuVmA4HcFa1u4plXeu1yp7vZLQnWnbvNXTiN-W9bW-W6j-PxPw)
>
>Activity 4: Single-Pass Min/Max/Average Scan Schematic:
>
>![ESP32-S3 connected to a potentiometer, with the middle wiper connected to GPIO 1, one outer leg connected to 3V3, and the other outer leg connected to GND.](image-3.png)
> <details><summary>Schematic link</summary>
>
> [Open the example schematic in Circuit Studio]()
>
> </details>
>
> **Assigned pins** (use exactly these GPIOs on your schematic, in Wokwi and in the code; they match the pin constants in the code below):
>
> | Connection | Pin type | GPIO |
> |---|---|---|
> | Potentiometer wiper (outer legs → 3V3 and GND) | Analog input (ADC) | GPIO 1 |

**Buggy code (find and fix 3 bugs):**
```cpp
const int potPin = 1;
const int NUM_READINGS = 10;
int readings[NUM_READINGS];

void setup() {
  Serial.begin(115200);
  for (int i = 0; i <= NUM_READINGS; i++) {
    readings[i] = analogRead(potPin);
    delay(300);
  }

  int minVal = 0, maxVal = 0, sum = 0;
  for (int i = 0; i < NUM_READINGS; i++) {
    if (readings[i] < minVal) minVal = readings[i];
    if (readings[i] > maxVal) maxVal = readings[i];
    sum += readings[i];
  }
  int average = sum / NUM_READINGS;

  Serial.println(minVal);
  Serial.println(maxVal);
  Serial.println(average);
}

void loop() {
}
```
**Corrected Version: https://wokwi.com/projects/482641345121458177**

**Intended behaviour:** all ten readings are stored inside the array bounds. `minVal` and `maxVal` hold the real minimum and maximum of the readings (a reading can never be below `0`, so starting `minVal` at `0` means it never changes). The average is a proper floating-point value, not rounded down to a whole number.

>


**Check yourself:**
- [ ] Schematic drawn in Circuit Studio with every listed component and the assigned pins, with the image and share link pasted in the Schematic box
- [ ] The capture loop never writes outside `readings[0]` to `readings[NUM_READINGS - 1]`
- [ ] `minVal` and `maxVal` start from `readings[0]`, not `0`
- [ ] The average is calculated and printed as a floating-point value, not truncated integer division
- [ ] The capture loop and the scan loop are still two separate loops

---

## Task 5 - Array-Driven LED Chaser (Off-by-One and Array-Size Errors)

**Scenario:**

A control panel needs a 4-LED chase pattern driven entirely from one array. The code below leaves the LEDs lit instead of chasing, and it configures and writes to a pin that was never wired.

**Components:**

- ESP32-S3 development board
- 4x LED
- 4x 220 Ω resistor
- Jumper wires

> **Schematic:**
>
>[Finished Schematic](https://circuit-studio.pages.dev/#p=zlZZdb5swFIb_SnWuSWWD-Yjvpm6qon202rqbTVXlYCeQAKY2hCRV_vtEms2BgdtcJrbf57wvPgdeYCFVziqgkMpqEqcqrtNqoquapxIc2AilU1kAxQ4ULBdA4evuaiYfrk5bwYFYCVYJDhRc5AYTjCeYPKCIIkLJ9BqT6Bc4UJe8s8mdoPABhZQEFJFrN_TbTXPJFJ-1m4QuPXeivUmZxm0dscxLWYii0kB_v0Da7vmJwYFqV7ZFHU-CA1ugGCEHdkAD5ICSFVDkQMbmIgMKP7yr-9nNHThQKllqoC-HcerBOYHip1Axr3GF4WXiRAuDV5pLBnBfPn3EZyyIZSYVUFCCw8GBRZaWQBcs0-KMNX_eByyZWlieO8xyL2at-AJFurSwCBpmeRezENlXWcNtrGiYRS5miZzU5aYxLCV0qiupXoE-OQG9AeD3ziOTSa6BYh-NsgqieVoow1oWJ1-R3_flhmeg22-d2zEKwFhjvuNvmfHCITPuZWbwstywwreZQWNm3PeYWddhvH3O3zSDh8x4l5mZrpTPkshixnRS34z3HjPFZs88_uY1c_0hM-TCJ-NXHpsuLWbMCOqbIeNmHh1oUiXOxmrzRIJ1hBftJWDHjuu1VNkO8bb35mbVNHe7-qFd_cs3c7R52sp4XW-8rnL37OeesmmvdvV-TJkv9EYva1vNuKN8fHu0f9_ez-7ImOxa8igMe1GYhhyKwsxUexRki-fPRVe5e7YfhWlOaxSrJAgkwraaLVH4Y7K50hF3p11Z085DUZhXmTUK5CY8Xwdd5e7ZfhSmta1RFJWLA7S31WyJIhiTbfydJ5KkK2uGwVAU5gvCGgXXgfI3VVe5e_a_W_FvMFijCJsEaV3YarZEEXZlHx2Ia13J_EZyAbSos6xdLpZAgSlep0X70Zalc8VUehwujw7Mj9IlU9VpDq3qvBTq-ONw-AM)
>
>Activity 5: Array-Driven LED Chaser Schematic:
>
>![ESP32-S3 connected to four LEDs through separate 220-ohm resistors, with LED 1 on GPIO 4, LED 2 on GPIO 5, LED 3 on GPIO 6, and LED 4 on GPIO 7. All LED cathodes are connected to GND.](image-4.png)
> <details><summary>Schematic link</summary>
>
> [Open the example schematic in Circuit Studio]()
>
> </details>
>
> **Assigned pins** (use exactly these GPIOs on your schematic, in Wokwi and in the code; they match the pin constants in the code below):
>
> | Connection | Pin type | GPIO |
> |---|---|---|
> | LED 1 (through a 220 Ω resistor; LED cathode → GND) | Digital output | GPIO 4 |
> | LED 2 (through a 220 Ω resistor; LED cathode → GND) | Digital output | GPIO 5 |
> | LED 3 (through a 220 Ω resistor; LED cathode → GND) | Digital output | GPIO 6 |
> | LED 4 (through a 220 Ω resistor; LED cathode → GND) | Digital output | GPIO 7 |

**Buggy code (find and fix 3 bugs):**
```cpp
const int NUM_LEDS = 4;
int ledPins[NUM_LEDS] = {4, 5, 6, 7};

void run_chase(int stepDelay) {
  for (int i = 0; i <= NUM_LEDS; i++) {
    digitalWrite(ledPins[i], HIGH);
    delay(stepDelay);
  }
}

void setup() {
  for (int i = 0; i <= NUM_LEDS; i++) {
    pinMode(ledPins[i], OUTPUT);
  }
}

void loop() {
  run_chase(150);
}
```
**Corrected Version: https://wokwi.com/projects/482734598064945153**

**Intended behaviour:** each LED lights in turn for `stepDelay` ms and turns off before the next one lights, cycling through all four with no array access out of bounds.



**Check yourself:**
- [ ] Schematic drawn in Circuit Studio with every listed component and the assigned pins, with the image and share link pasted in the Schematic box
- [ ] Neither `setup()` nor `run_chase()` reads `ledPins[]` past index `NUM_LEDS - 1`
- [ ] Each LED turns off (`LOW`) before the next one lights
- [ ] All four LEDs visibly chase in order, with no LED left lit
- [ ] `ledPins[]` was not resized or renumbered to fix this; only the loop logic was changed

---

## Task 6 - Struct Log With Dictionary Threshold Lookup (Struct and Sentinel Errors)

**Scenario:**

A bench monitor logs potentiometer readings as timestamped records and checks each one against a named threshold. The code below won't compile. Once it does, it sorts new records into the wrong position, uses the threshold without checking whether the lookup actually found one, and logs several records for one press.

**Components:**

- ESP32-S3 development board
- Potentiometer
- 1x push button (`INPUT_PULLUP`) for logging
- 1x LED (alert indicator)
- 1x 220 Ω resistor
- Jumper wires

> **Schematic:**
>
>[Finished Schematic](https://circuit-studio.pages.dev/#p=zjZVhb5swEIb_SnWfTWVjSIi_bd1URdvaaMs2aVNVOWASN4Bd25TQKv99gqYiRJD1I9z5ed8738ELpMrk3AEDqZwXSxOX0nnWlYlUgOBJGCtVAYwgKHgugMG3-mKulheHVEAQG8GdSICBj_2JR4hHgiWOGA5YMLskQfQHEJQ66SX5Hp62SZSF0eUsIE3SSnGTzJskYTX1PUs9LePGR6xyrQpROAvs7wvIJucnAQSu1o2p9iQg2AEjGCOogU0wAqMcMIwg4yuRAYMf9GIxv7oFBNoobYG97MdV9-ggFN9Xa46nm12np5UThZMqF06YV92QvuoG0Zvw7Eh5cbskR7KgNrltvWK8R5BmUgNLeWbFkerOlg8u2naqT3FMn-hBLjjIkYE66S9K-kUOK_ipSKNV1Smsi6SPD8MB_PXNp3fh6yQTj5Xr8Jk44KeTVzwZuqWvn3t4iFWmDDAwIoFRrc22KrMo7LSMsNI6Zfr1kOmA4PehqwnHL4bWO0KqcqBtUXhalz_tN85_T-MC7miw3RzNd-mcKvqlUDpQysflzWDvVhmPm0nSZdakycJ5pR7vpqzNOsFmoMLJYcxpMFYhHa_wDkEljTha4upeWptPOAcEvDV8snAaGJDG6KqLdovRRBdN9E2_29rqHvN4Syb6HPl3j9x-UZrX14v5LRnDFkn-mIjnc1h6Yrjbs7OGd9jHjzbtk7vBbs76J-RuxZrohzFyui3SsNz2yf2zX07I3ZCf9bzZVUnCs3OeyZkm4zGuDmxN8qjP7fbiP9xg1O5k82w2s3PY0xZ3uzDQiDsEcWmdyq9UIoAVZZY14WINDLhJSlk0v69Mrgw3sh38OwSrlq65cYcdeShzLUz7sN__Aw)
>
>Activity 6: Struct Log With Dictionary Threshold Lookup Schematic:
>
>![ESP32-S3 connected to a potentiometer on GPIO 1, a push button on GPIO 4 using INPUT_PULLUP, and an LED on GPIO 10 through a 220-ohm resistor. The potentiometer and LED share GND connections, and the button connects to GND.](image-5.png)
> <details><summary>Schematic link</summary>
>
> [Open the example schematic in Circuit Studio]()
>
> </details>
>
> **Assigned pins** (use exactly these GPIOs on your schematic, in Wokwi and in the code; they match the pin constants in the code below):
>
> | Connection | Pin type | GPIO |
> |---|---|---|
> | Potentiometer wiper (outer legs → 3V3 and GND) | Analog input (ADC) | GPIO 1 |
> | Log button (other leg → GND; uses `INPUT_PULLUP`) | Digital input | GPIO 4 |
> | Alert LED (through a 220 Ω resistor; LED cathode → GND) | Digital output | GPIO 10 |

**Buggy code (find and fix 4 bugs):**
```cpp
struct Reading {
  unsigned long timestamp;
  int value;
}

const int MAX_READINGS = 10;
Reading readings[MAX_READINGS];
int reading_count = 0;

struct Threshold { String sensor; float limit; };
Threshold thresholds[1] = { {"bench", 3000.0} };

float get_threshold(String sensor) {
  for (int i = 0; i < 1; i++) {
    if (thresholds[i].sensor == sensor) return thresholds[i].limit;
  }
  return -1.0;
}

void log_reading(int value) {
  if (reading_count >= MAX_READINGS) return;
  readings[reading_count] = {millis(), value};
  reading_count++;

  int i = reading_count - 1;
  while (i > 0 && readings[i - 1].timestamp < readings[i].timestamp) {
    Reading temp = readings[i];
    readings[i] = readings[i - 1];
    readings[i - 1] = temp;
    i--;
  }
}

void setup() {
  pinMode(4, INPUT_PULLUP);
  pinMode(10, OUTPUT);
}

void loop() {
  if (digitalRead(4) == LOW) {
    int value = analogRead(1);
    log_reading(value);
    float limit = get_threshold("bench");
    if (value > limit) digitalWrite(10, HIGH);
  }
}
```
**Corrected Version: https://wokwi.com/projects/482737291421234177**

**Intended behaviour:** the sketch compiles. A debounced log button press adds one record and moves it into ascending-timestamp order using the insertion step from Week 6. The alert LED lights only when the logged value is above a threshold that was actually *found*, never for an unknown sensor name.



**Check yourself:**
- [ ] Schematic drawn in Circuit Studio with every listed component and the assigned pins, with the image and share link pasted in the Schematic box
- [ ] The `Reading` struct definition has a semicolon after its closing brace
- [ ] The insertion step moves a new record into ascending-timestamp order (the same direction as every other week's log)
- [ ] `get_threshold()`'s sentinel is checked (`limit >= 0`) before the alert comparison uses it
- [ ] The log button is debounced before `log_reading()` is called, not read raw

---

## Task 7 - Capstone: Revision Bench Station Bug Hunt

**Scenario:**

The full Week 8 revision bench station (struct log, dictionary threshold, armed PIR alert, non-blocking timing) has been copied into a new project, and it now has **six** bugs. It still compiles, which is what makes this one hard: every bug only shows up as wrong behaviour once it's running, so you'll need `Serial.print()` tracing to pin them down.

**Components:**

- ESP32-S3 development board
- Potentiometer
- PIR sensor
- 2x push button (`INPUT_PULLUP`): Log button, Arm button
- 1x LED (alert indicator)
- 1x 220 Ω resistor
- Passive buzzer
- Jumper wires

> **Schematic:**
>
>[Finished Schematic](https://circuit-studio.pages.dev/#p=zrZdRb6M4FIX_SnWfyQhjIIS3bbuqot1No9lMV5pVVRkwiRsDjjEhSZX_vnKGqQMCJg_7mNj-zj3XN8fKB6SFzIiCEFihJjGTccXUpFRVwgqwYE9lyYocQmRBTjIKIfx1vJsXq7tmK1gQS0oUTSAEx3b8CUIT5K7sILTd0J19QW7wHSyoRNLa5Ezsqd7k-aEz_RLgy6aoIDKZ6020FNiZlHgiWKzriItMFDnNVQnhvx_A9J5vCCxQR6GLupwECw4QItu24Aihb1sgCwWhbQEnEeUQwt_4bjl_eAYLhCxECeHHeVj1bDVC8Vu9JvZ0czB6olA0V6zIqKLyh67nNbrBT-HZlfLyeYWuZKHYZOWlVts-W5ByJiBMCS_pleqhrN5VsDWq-zjGe9zI-Y0c6vGJXzBqm-xXcFKaBlFtFNZ50sZPvR780-LxJvwx4XRXK4PntMEHzg886rulP39v4SEueCEhBEkTGNTabOuKB57RkrRkpSpk2w-a9gh-7bsab_hi8PGAUF31tG2Gur6cabtxzi2Nc4nC7nZzNd-VUkXetuLhHiv3q0Vv7yJOYj1JouJ6G8vVpBLD3WRHuU5s2ePQb8bcc4cc4lscBvYWZ-lh3KHbN3z3q4XzPzhcu6cyrtMRh-7gHbq3OKxxFfGyunZ4OtHOOGKvLyzuv7fucMtyjSSxYns67Aj7Sjg46HHkzhq1aZ_a0-LRu8XQNLej2D9dhSDruHH6JnI5_3pTWByoR7AjWmnn7dsGjEDrSryXmxR4XWfvER9pkDPUIH-Y_2pBzSS9epjqN1aWmU8IWEAuI9p5RASEgPRFRmbVhL1eXerVn_rmJarfbBJvkS_GyP-0yJdXUn_9tJw_oyFsnmS7hJ7GsLhTsHk7Rgs-2I69K9M22YS1Put0yObZ0Ku_DZHTbZ561bZNbp_9o0M2wT1a8-ZQJwnhYzWjkSbbQ1zhlkeUBW2uyfpfcN3Bcv3NSW5mY9hui02-jzYi4rs45rs22UT3Lwr2hrBq55IdVmPYbsEmrkcLJkIEKe_-PD6TWJ9ddGfiMzZHySVl8nAcJS-HW-EPYdcO3s2cTRtrklaff3l46GbFZ1SOlryvqp3ap2Ps52-r4aKng7_pKM5P6XEM_LR47BRt0ren6FcL4qpURfZQJBTCvOJcL-dr_e7JpGK5_hfAWSSJZJesfbUgutAFkaqJ5fcqE1RePpzP_wE)
>
>Activity 7: Capstone Revision Bench Station Bug Hunt Schematic:
>
>![ESP32-S3 connected to a potentiometer, PIR sensor, two push buttons, an LED with a 220-ohm resistor, and a passive buzzer using the assigned GPIO pins.](image-6.png)
> <details><summary>Schematic link</summary>
>
> [Open the example schematic in Circuit Studio]()
>
> </details>
>
> **Assigned pins** (use exactly these GPIOs on your schematic, in Wokwi and in the code; they match the pin constants in the code below):
>
> | Connection | Pin type | GPIO |
> |---|---|---|
> | Potentiometer wiper (outer legs → 3V3 and GND) | Analog input (ADC) | GPIO 1 |
> | PIR sensor OUT (PIR VCC → 3V3, GND → GND) | Digital input | GPIO 7 |
> | Log button (other leg → GND; uses `INPUT_PULLUP`) | Digital input | GPIO 4 |
> | Arm button (other leg → GND; uses `INPUT_PULLUP`) | Digital input | GPIO 5 |
> | Alert LED (through a 220 Ω resistor; LED cathode → GND) | Digital output | GPIO 10 |
> | Passive buzzer + (buzzer − → GND) | Digital output (`tone()`) | GPIO 6 |

**Buggy code (find and fix 6 bugs):**
```cpp
struct Reading {
  unsigned long timestamp;
  int value;
};

struct Threshold { String sensor; float limit; };

const int potPin = 1;
const int pirPin = 3;
const int logButtonPin = 4;
const int armButtonPin = 5;
const int alertLedPin = 10;
const int buzzerPin = 6;

const int MAX_READINGS = 10;
Reading readings[MAX_READINGS];
int reading_count = 0;

Threshold thresholds[1] = { {"bench", 3000.0} };

bool armed = false;
bool lastArmReading = HIGH;
bool armState = HIGH;
unsigned long armDebounceStart = 0;
const long DEBOUNCE_TIME = 40;

bool lastMotionState = false;

bool alertActive = false;
unsigned long alertStart = 0;
const long ALERT_DURATION = 300;

float get_threshold(String sensor) {
  for (int i = 0; i < 1; i++) {
    if (thresholds[i].sensor = sensor) return thresholds[i].limit;   // Bug 1
  }
  return -1.0;
}

void log_reading(int value) {
  if (reading_count > MAX_READINGS) return;   // Bug 2
  readings[reading_count] = {millis(), value};
  reading_count++;

  int i = reading_count - 1;
  while (i > 0 && readings[i - 1].timestamp > readings[i].timestamp) {
    Reading temp = readings[i];
    readings[i] = readings[i - 1];
    readings[i - 1] = temp;
    i--;
  }
}

void start_alert() {
  digitalWrite(alertLedPin, HIGH);
  tone(buzzerPin, 1000);
  alertActive = true;
  alertStart = millis();
}

void update_alert() {
  if (alertActive && millis() - alertStart >= ALERT_DURATION) {
    digitalWrite(alertLedPin, LOW);
    noTone(buzzerPin);
    // Bug 3
  }
}

void setup() {
  Serial.begin(115200);
  pinMode(logButtonPin, INPUT_PULLUP);
  pinMode(armButtonPin, INPUT_PULLUP);
  pinMode(pirPin, INPUT);
  pinMode(alertLedPin, OUTPUT);
  pinMode(buzzerPin, OUTPUT);
}

void loop() {
  // Debounced arm button
  bool armReading = digitalRead(armButtonPin);
  if (armReading != lastArmReading) armDebounceStart = millis();
  if (millis() - armDebounceStart > DEBOUNCE_TIME && armReading != armState) {
    armState = armReading;
    if (armState == LOW) armed = !armed;
  }
  lastArmReading = armReading;

  // Log button (Bug 4)
  if (digitalRead(logButtonPin) == LOW) {
    int value = analogRead(potPin);
    log_reading(value);
    float limit = get_threshold("bench");
    if (limit >= 0 && value > limit) start_alert();
  }

  // Armed PIR alert
  bool motionNow = digitalRead(pirPin) == HIGH;
  if (motionNow && !lastMotionState || armed) {   // Bug 5
    start_alert();
  }
  lastMotionState = motionNow;

  update_alert();
  delay(5);   // Bug 6
}
```
**Corrected Version: https://wokwi.com/projects/482739615838001153**

**Intended behaviour:** the same as the Week 8 Activity Task 7 capstone. A debounced Log button adds a sorted struct record and alerts only on a real, checked threshold breach. A debounced Arm button toggles `armed`. The alert also fires on a new PIR motion edge *while* armed. The alert clears itself after `ALERT_DURATION` and can fire again on the next real event. Nothing in `loop()` blocks.


**Check yourself:**
- [ ] Schematic drawn in Circuit Studio with every listed component and the assigned pins, with the image and share link pasted in the Schematic box
- [ ] `get_threshold()` compares `sensor` with `==`, not `=`
- [ ] `log_reading()`'s bounds check rejects the write as soon as `reading_count` reaches `MAX_READINGS`, not one later
- [ ] `update_alert()` sets `alertActive` back to `false` when the alert clears, so a later event can trigger it again
- [ ] The Log button is debounced with the same pattern the Arm button already uses
- [ ] The PIR alert needs motion **and** armed together (correct operator precedence), not either one alone
- [ ] `loop()` contains no `delay()` at all

---

## Task 8 - Spot-the-Bug Worksheet (Extension)

**Format:** For each round, read the snippet and write down what's wrong **before** opening the answer.

**Round 1:**
```cpp
float readHumidity() {
  sensors_event_t humidity, temp;
  aht.getEvent(&humidity, &temp);
  return humidity.relative_humidity;
}

void loop() {
  float h = readHumidity();
  if (h > 70.0) digitalWrite(alertPin, HIGH);
}
```
<details><summary>Answer</summary>The reading is never checked with `isnan()` before it's used. If the I²C sensor read fails, `humidity.relative_humidity` can come back as `NaN` (not a number). Any comparison with `NaN` is always false, so `NaN > 70.0` quietly skips the alert. A failed read looks exactly like a normal, safe reading instead of being caught and reported.</details>

**Round 2:**
```cpp
struct ShelfLimit { String tool; int maxWeight; };
ShelfLimit limits[3] = {
  {200, "drill"},     // Bug
  {"hammer", 500},
  {"saw", 350}
};
```
<details><summary>Answer</summary>The first entry's values are in the wrong order. `{200, "drill"}` tries to put an `int` (`200`) into `tool` (a `String`) and a string literal (`"drill"`) into `maxWeight` (an `int`). Struct initialisers must list values in the same order the fields were declared: `{"drill", 200}`.</details>

**Round 3:**
```cpp
const int NUM_ZONES = 5;
int zoneReadings[NUM_ZONES];

for (int i = 0; i < NUM_ZONES; i++) {
  zoneReadings[i + 1] = analogRead(zonePins[i]);   // Bug
}
```
<details><summary>Answer</summary>The write goes to `zoneReadings[i + 1]` instead of `zoneReadings[i]`. On the last pass (`i == NUM_ZONES - 1`) it writes to `zoneReadings[NUM_ZONES]`, one past the end of the array, and `zoneReadings[0]` is never written at all.</details>

**Round 4:**
```cpp
bool lastButtonReading = HIGH;
bool buttonState = HIGH;
unsigned long debounceStart = 0;

void loop() {
  bool reading = digitalRead(buttonPin);
  if (millis() - debounceStart > DEBOUNCE_TIME && reading != buttonState) {
    buttonState = reading;
    if (buttonState == LOW) count++;
  }
}
```
<details><summary>Answer</summary>`debounceStart` starts at `0` and is never updated when `reading != lastButtonReading`. After the first 40 ms the settle-time check always passes, so every reading is trusted straight away and the debouncing does nothing. The missing line is `if (reading != lastButtonReading) debounceStart = millis();`, and `lastButtonReading` also needs to be set to `reading` at the end of `loop()` (that's missing too).</details>

**Round 5:**
```cpp
int* sortedValues = new int[reading_count];
for (int i = 0; i < reading_count; i++) sortedValues[i] = readings[i].value;
// ... insertion sort, then binary_search() ...
delete sortedValues;   // Bug
```
<details><summary>Answer</summary>An array created with `new int[reading_count]` (note the `[]`) must be freed with `delete[] sortedValues;`, not plain `delete sortedValues;`. Using plain `delete` on an array is undefined behaviour. It might free only part of the memory, or corrupt the heap.</details>

**Round 6:**
```cpp
String sensorName = "temperature";

if (sensorName != "temperature") {
  Serial.println("Unknown sensor");
} else if (sensorName = "humidity") {   // Bug
  Serial.println("Humidity sensor");
}
```
<details><summary>Answer</summary>`sensorName = "humidity"` uses `=` (assignment) instead of `==` (comparison). It compiles, quietly overwrites `sensorName` with `"humidity"`, and the condition is always true (an Arduino `String` that holds text counts as true). It should be `sensorName == "humidity"`.</details>

**Round 7:**
```cpp
void checkThreshold(float temp) {
  if (temp > HIGH_TEMP) {
    Serial.println("High");
  }
  if (temp < LOW_TEMP) {
    Serial.println("Low");
  }
  if (temp >= LOW_TEMP && temp <= HIGH_TEMP)
    Serial.println("Normal");
    digitalWrite(alertLedPin, LOW);   // Bug
}
```
<details><summary>Answer</summary>The last `if` has no braces `{}`, so only the next statement (`Serial.println("Normal");`) depends on the condition. `digitalWrite(alertLedPin, LOW);` runs on *every* call, whatever the temperature, even when the alert should stay on. Indentation doesn't group statements in C++. Both lines need to be inside braces.</details>

---

## Questions

Answer these in your own words before moving on:

1. You get a compile error with wording you've never seen before. What is your first step, and why does that step matter more than guessing at the fix?
   ```
   My first step would be to identify the issue and understand what caused it. After that, I would search for a fix instead of guessing, because understanding the cause helps me find the correct solution and avoid creating more errors.

   ```

2. Why does a logic error never produce an IDE error message, even though it's often harder to find than a compile error?
   ```
   A logic error doesn't produce an IDE error message because the code is readable and can compile successfully. However, the logic behaves differently from what was intended making it harder to identify than a syntax error, which the IDE can usually detect and report.

   ```

3. Explain why `raw / 4095` and `raw / 4095.0` give different results even though `raw` holds the same value in both.
   ```
   The difference is that raw / 4095 gives a whole number result, so the decimal part is discarded. However, raw / 4095.0 gives a decimal result because the calculation uses a floating point division instead of integer division, allowing the decimal part to be kept.

   ```

4. Describe a situation where `Serial.print()` tracing would find a bug that carefully re-reading the code would not.
   ```
   Serial.print() is sometimes useful for finding bugs or errors that the IDE can't detect. For example, if a button creates multiple records from a single press, I could use Serial.print() to display readings and see if they are changing unexpectedly. This helps me to identify runtime problems that might not be obvious just by re-reading the code.

   ```

5. Why is it good practice to delete `Serial.print()` debug lines once a bug is fixed, rather than leaving them commented out forever?
   ```
   It is good practice to delete Serial.print() debugging lines once a bug is fixed because leaving them commented out can make the code messy and unorganised. If left active, they can produce unnecessary output in the Serial Monitor, removing them keeps the code cleaner and easier to read.

   ```

6. In Task 7, the PIR alert bug (`motionNow && !lastMotionState || armed`) compiles and looks almost right at a glance. What about C++ operator precedence makes this bug easy to miss when reading?
   ```
   C++ gives && higher priority than ||, so the condition is evaluated as (motionNow && !lastMotionState) || armed. This makes the bug easy to miss because the code compiles successfully, but the alert can trigger even when the intended conditions are not met.

   ```
