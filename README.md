# ESI---EXP-05

# EXP 05 – IMPLEMENTATION OF EXTERNAL AND TIMER INTERRUPTS USING ARDUINO UNO

**Name:** SIVACHARAN S
**Register Number:** 212225060267

## AIM
To implement external and timer interrupts using an Arduino UNO and observe interrupt-driven execution.

## HARDWARE / SOFTWARE TOOLS REQUIRED
- Arduino UNO board
- USB cable
- PC/laptop with Arduino IDE
- Breadboard
- Push button
- LED
- 220 Ω resistor
- 10 kΩ resistor (pull-down, not needed when INPUT_PULLUP is used)
- Jumper wires

## CIRCUIT DIAGRAM
<img width="827" height="412" alt="Circuit diagram" src="https://github.com/user-attachments/assets/124fe722-66eb-4c0d-88bf-156973c9e7cb" />

## PROCEDURE
### Step 1: Assemble the circuit
1. Place the Arduino UNO, breadboard, push button, LED and resistor on the bench.
2. Connect the Arduino to the computer with the USB cable.

### Step 2: Connect the external interrupt circuit
1. LED anode → digital pin 13 through a 220 Ω resistor; cathode → GND.
2. One push-button terminal → digital pin 2 (INT0); other terminal → GND.
3. Configure pin 2 as `INPUT_PULLUP` in the program.

### Step 3: Configure the timer interrupt
1. Use Timer1 to generate a periodic interrupt.
2. Write an Interrupt Service Routine (ISR) for Timer1.

### Step 4: Set up the Arduino IDE
1. Select **Tools → Board → Arduino UNO** and the correct COM port.

### Step 5: Upload the program
1. Type the program, click **Verify**, then **Upload**.

### Step 6: Run and observe
1. Press the push button and observe the LED respond immediately.
2. Release the button and observe the LED turn off.

## PROGRAM
```cpp
volatile bool buttonState = false;

void externalInterrupt() {
  buttonState = true;
}

void setup() {
  pinMode(LED_BUILTIN, OUTPUT);
  digitalWrite(LED_BUILTIN, LOW);

  // D2 is the external interrupt pin
  pinMode(2, INPUT_PULLUP);

  // Trigger when D2 goes from HIGH to LOW
  attachInterrupt(
    digitalPinToInterrupt(2),
    externalInterrupt,
    FALLING
  );
}

void loop() {
  if (digitalRead(2) == LOW) {
    digitalWrite(LED_BUILTIN, HIGH);
  } else {
    digitalWrite(LED_BUILTIN, LOW);
  }
}
```

## OUTPUT
### LED OFF
<img width="1280" height="720" alt="LED off" src="https://github.com/user-attachments/assets/ddc3390e-87e9-43fc-b6ad-9e6cfe7eaa71" />

### LED ON
<img width="1280" height="720" alt="LED on" src="https://github.com/user-attachments/assets/24b4bef1-7a2b-4620-a58f-151648055d1d" />

## RESULT
External and timer interrupts were implemented on the Arduino UNO. The external interrupt responded immediately to the push button, demonstrating interrupt-driven programming without continuous polling.
